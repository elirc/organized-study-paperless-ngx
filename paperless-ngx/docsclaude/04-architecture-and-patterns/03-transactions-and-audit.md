# Transactions and Audit Logging

---

## Transaction Boundaries

The codebase's critical transaction is in `ConsumerPlugin.run()`:

[src/documents/consumer.py:586-758](../../src/documents/consumer.py#L586-L758) — one `with transaction.atomic():` block that is much bigger than it first looks. In order, **all of this runs inside it**:

1. Row creation — `_store(...)` for a new document, or `_create_version_from_root(...)` + `save()` + a manual audit `LogEntry` for a new version (lines 589-648).
2. `document_consumption_finished.send(...)` (lines 656-664) — i.e. all eight receivers wired in `apps.py:24-31`: inbox tags, classifier-driven correspondent/type/tags/storage path, `add_to_index`, `run_workflows_added`, and the LLM-index hook.
3. File placement under `FileLock(settings.MEDIA_LOCK)` — `_write()` of the original, the thumbnail and the archive PDF into their final paths (lines 668-724). The code comment is explicit: *"After everything is in the database, copy the files into place. If this fails, we'll also rollback the transaction."*
4. A final `document.save()` (line 729), the `document_updated` signal for versions, and **deletion of the input file and working copy** (`unlink()`, lines 737-748).

Only progress messages and the `except` branch sit outside.

**The design question:** files can't take part in a DB transaction, so which failure mode do you prefer?

- If any step *before commit* raises, the DB rolls back — but files already written in step 3 stay on disk as orphans. The sanity checker (`sanity_checker.py`) is the compensating mechanism that reports them.
- If the *commit itself* fails (connection drop, serialization error), the input file has already been unlinked in step 4 — the only surviving copy is the orphan written in step 3.
- The transaction stays open across classifier matching, search indexing and file I/O, so on slow storage (NFS) it holds row locks for seconds.

> **Senior-review finding — side effects escape the transaction.** There is no `transaction.on_commit` anywhere in non-test `src/` (grep it). So inside this block, `run_workflows_added` can reach the webhook action, which builds the payload eagerly (including the file bytes when `include_document` is set) and calls `send_webhook.apply_async(...)` immediately ([src/documents/workflows/actions.py:245-263](../../src/documents/workflows/actions.py#L245-L263)); `add_or_update_document_in_llm_index` likewise enqueues at [src/documents/signals/handlers.py:1331-1339](../../src/documents/signals/handlers.py#L1331-L1339). If a later step rolls back, an external system has already been told about a document that does not exist. **Check:** list every receiver in `apps.py:24-31` and classify each as "DB-only (rolls back cleanly)", "external effect (escapes)", or "index write (separate store)". Then sketch the smallest change that defers only the escaping ones.

---

## Audit Logging with django-auditlog

Audit logging is enabled when `settings.AUDIT_LOG_ENABLED` is `True`. The `django-auditlog` library records create/update/delete events for registered models.

[src/documents/models.py:18-19](../../src/documents/models.py#L18-L19):
```python
if settings.AUDIT_LOG_ENABLED:
    from auditlog.registry import auditlog
```

This conditional import is necessary because `auditlog.registry` registers model signals, and the registration happens at import time. If `AUDIT_LOG_ENABLED` is `False`, the signals are never registered and the import never runs.

The audit log is used in two places:
1. **Automatic:** `auditlog.registry.register(Document)` captures all model changes via Django signals
2. **Manual:** `LogEntry.objects.log_create(instance, ...)` for custom events like version additions ([src/documents/consumer.py:630-641](../../src/documents/consumer.py#L630-L641))

---

## `transaction.on_commit()`: Deferred Side Effects

The correct pattern for side effects that should only run if the transaction succeeds:

```python
# Illustrative — not from the repo
with transaction.atomic():
    document = Document.objects.create(...)
    transaction.on_commit(lambda: send_webhook.delay(document.pk))
```

`transaction.on_commit()` queues a callback that runs only after the transaction commits. If the transaction rolls back, the callback is discarded.

This is the correct way to dispatch Celery tasks that depend on newly created data. Without `on_commit`, the task might execute before the transaction commits, and the worker can't find the just-created object (it's not visible yet because the transaction is open).

The paperless-ngx codebase does **not** use `transaction.on_commit()` anywhere outside tests — webhook dispatch, LLM-index updates and WebSocket progress messages are all sent immediately, even from inside the consumer's atomic block (see the finding above).

---

## The Audit Log Actor

When a Celery task saves a document with an audit log entry, who is the "actor"? The task doesn't have a request object with a user.

[src/documents/consumer.py:605-620](../../src/documents/consumer.py#L605-L620):
```python
if settings.AUDIT_LOG_ENABLED and self.metadata.actor_id is not None:
    actor = User.objects.filter(pk=self.metadata.actor_id).first()
    if actor is not None:
        with set_actor(actor):
            original_document.save()
```

The `actor_id` is passed through `DocumentMetadataOverrides` from the API request that triggered the consumption. `set_actor(actor)` is a django-auditlog context manager that sets the current actor for audit log entries.

This means: when a user uploads a document via the API, the audit log records them as the actor. When a document is consumed from the consume folder (no user), there is no actor in the audit log.

---

## The `django-soft-delete` and Audit Consistency

When a document is soft-deleted (moved to trash), the `deleted_at` field is set. The audit log records this change. If the document is later hard-deleted (permanently removed), the audit log entries for the document remain (they reference the document PK by string, not a FK).

This is "audit log tombstoning": even after the document is deleted, the audit trail is preserved. This is the correct behavior for compliance purposes — you should always be able to answer "who deleted document 1234 and when?"

---

## Fail-Closed Design

"Fail-closed" means: if something unexpected happens, the default behavior is to do nothing (safe) rather than proceeding (potentially dangerous).

Examples in the codebase:
- Missing parser → `UNSUPPORTED_TYPE` error (don't process unknown file types)
- Duplicate document → reject with `DOCUMENT_ALREADY_EXISTS` (don't create duplicates silently)
- Workflow template error → log and skip the template, use original value (don't crash the whole consumption)

The contrast: "fail-open" design would accept unknown file types and try to process them anyway. This might seem more user-friendly but hides errors and could process malicious files.

---

## Pitfall Checklist

- **Dispatching Celery tasks inside `transaction.atomic()` without `on_commit`:** The task executes in a worker that can't see the uncommitted data. Always use `transaction.on_commit(lambda: task.delay(...))`.
- **Long transactions holding locks:** `transaction.atomic()` holds a database row lock. Don't put long-running operations (file I/O, HTTP calls) inside a transaction. The lock blocks concurrent reads/writes.
- **Audit log and `update_fields`:** If you call `document.save(update_fields=("title",))`, django-auditlog records only the title change. If you then call `document.save(update_fields=("correspondent",))`, that's a second audit log entry. Multiple `save()` calls in one logical operation produce multiple audit entries — potentially confusing.
- **`on_commit` callbacks in tests:** Django's test runner wraps tests in transactions that are rolled back. `on_commit` callbacks don't run in tests because the transaction never commits. Use `TestCase` with `@transaction.non_atomic_requests` or mock `transaction.on_commit` if you need to test callback behavior.
- **Audit log disabled in tests:** The coverage report excludes `if settings.AUDIT_LOG_ENABLED:` branches. This means audit-log-specific code paths are never tested in normal test runs. If you add logic guarded by `AUDIT_LOG_ENABLED`, write a separate test with the flag enabled.
- **Soft delete and unique constraints:** If `archive_serial_number` has a unique constraint and a document with ASN 42 is soft-deleted, a new document can't be assigned ASN 42 until the old one is hard-deleted (or the unique constraint filters by `deleted_at IS NULL`). Check the `UniqueConstraint` conditions.

---

## Drills

1. Find the `transaction.atomic()` block in `ConsumerPlugin.run()`. After the block, what operations happen? What is the failure mode if the server crashes between the transaction commit and the file move?

2. The sanity checker (`src/documents/sanity_checker.py`) detects orphaned files and orphaned DB records. Read how it detects them. Would it detect a file that was renamed on disk but not in the DB?

3. Run `grep -rn "on_commit" src --include=*.py` and confirm it only hits tests. Then, for each `apply_async` reachable from the consumer's atomic block (`workflows/actions.py:256`, `signals/handlers.py:1339`), state the failure mode if the transaction rolls back after it runs, and whether the task re-reads the DB (fails with `DoesNotExist`) or carries its payload with it (succeeds against a ghost).

4. Open `LogEntry.objects.log_create` at [src/documents/consumer.py:630-641](../../src/documents/consumer.py#L630-L641). What data does it log for a version addition? Is this enough to reconstruct a document's version history?

5. The `AUDIT_LOG_ENABLED` setting conditionally imports and registers models. What happens if you set `AUDIT_LOG_ENABLED=True` in tests that normally run with it disabled? Write the test setup needed to test audit log entries.
