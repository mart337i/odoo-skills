# Odoo 20 Transaction Guide

Guide for handling database transactions in Odoo 20: errors, savepoints, and serialization failures.

## Table of Contents
- [Transaction Overview](#transaction-overview)
- [Database Errors](#database-errors)
- [Savepoints](#savepoints)
- [Transaction APIs](#transaction-apis)
- [Error Handling](#error-handling)
- [Serialization Failures](#serialization-failures)
- [Best Practices](#best-practices)

---

## Transaction Overview

Odoo uses database transactions to ensure data consistency.

### Transaction Properties

| Property | Description |
|-----------|-------------|
| **Atomicity** | All or nothing |
| **Consistency** | Data remains valid |
| **Isolation** | Concurrent transactions don't interfere |
| **Durability** | Committed data persists |

### Transaction Flow

```
Begin Transaction
├── Execute Operations
├── (Commit or Rollback)
└── End Transaction
```

---

## Database Errors

### Common Errors

| Error | When |
|-------|------|
| `UniqueViolation` | Duplicate unique constraint |
| `NotNullViolation` | NULL in NOT NULL column |
| `ForeignKeyViolation` | Invalid foreign key |
| `CheckViolation` | CHECK constraint failed |
| `SerializationFailure` | Concurrent modification |

### Catch Database Errors

```python
from odoo.exceptions import ValidationError
from psycopg2 import errors

def _update_code(self, code):
    self.env.cr.flush()  # Let failures from earlier work propagate separately
    try:
        with self.env.cr.savepoint():
            self.write({'code': code})
    except errors.UniqueViolation as exc:
        if exc.diag.constraint_name != 'my_model_unique_code':
            raise
        raise ValidationError(self.env._('Duplicate code.')) from exc
```

SQL can run during `write()` or later at flush. Match the actual constraint name and catch outside the block so the savepoint handles failures from both the write and the exit flush.

---

## Savepoints

By default `cr.savepoint()` flushes before creating the savepoint and again before releasing it. On a block or exit-flush failure, Odoo rolls back to the savepoint and restores the saved ORM transaction state. Release does not commit the transaction.

### Using Savepoints

Only skip an item if its validation failure is recoverable and the items are independent.

```python
def _process_records(self):
    self.env.cr.flush()
    for record in self:
        try:
            with self.env.cr.savepoint():
                record.write({'state': 'done'})
        except ValidationError as exc:
            _logger.warning("Skipped record %s: %s", record.id, exc)
```

---

## Transaction APIs

Odoo 20 centralizes registry and cache transaction operations under `env.transaction`:

| API | Use |
| --- | --- |
| `env.transaction.will_change_registry()` | Call before tests/tools mutate the registry |
| `env.transaction.invalidate_ormcache(cache_name='default')` | Invalidate a named subset of `@api.ormcache` method caches |
| `env.transaction.clear()` | Internal/test use; discards pending updates and computations |
| `env.transaction.reset()` | Automatic after commit or rollback; reassigns the registry |
| `env.transaction.invalidate_access_cache(model_name='')` | Clear access checks for one model or all models |

These are not substitutes for savepoints or record-level field invalidation. See `odoo/orm/environments.py`.

---

## Error Handling

### Retry on Serialization Failure

Let `SerializationFailure`, `DeadlockDetected`, `LockNotAvailable` and Odoo's `ConcurrencyError` propagate. `retrying()` in `odoo/http/retrying.py` can retry the whole request transaction with backoff (up to five attempts total). Do not retry a model method in isolation. Keep external side effects safe to repeat.

### Handle Validation Errors

`@api.constrains` validates during `create()` or `write()` when a declared field is supplied. For a pre-write check, validate explicitly before calling `write()`.

```python
from odoo import api
from odoo.exceptions import ValidationError
from odoo.tools.mail import single_email_re

@api.constrains('email')
def _check_email(self):
    for record in self:
        if record.email and not single_email_re.fullmatch(record.email):
            raise ValidationError("Invalid email: %s" % record.email)
```

---

## Serialization Failures

### What is Serialization Failure?

Concurrent updates can conflict even with batched writes. Batching reduces round trips, but does not prevent conflicts.

### Batch Updates

```python
# When all items must succeed together, write the batch at once.
self.filtered_domain([('state', '=', 'draft')]).write({'state': 'done'})
```

### Lock Records for Update

`lock_for_update()` ignores empty recordsets and raises `LockError` if it cannot lock all requested rows. Use `try_lock_for_update()` only when processing a subset is acceptable.

```python
if self.ids:
    self.lock_for_update()
    self.write({'state': 'done'})
```

---

## Commit and Rollback

Odoo commits a successful request transaction, not each ORM call. Flushing sends changes to PostgreSQL without committing them. Let failures propagate to abort the request; do not commit or roll back the framework's cursor yourself. Use a savepoint for partial recovery.

---

## Best Practices

### Batch Operations

```python
# GOOD: Batch create
def create_records(self, values_list):
    return self.create(values_list)

# BAD: Create in loop
def create_records(self, values_list):
    for values in values_list:
        self.create(values)
```

### Use Context for Special Cases

```python
# Disable mail.thread features, including tracking, for this write
records.with_context(tracking_disable=True).write({'field': 'value'})
```

---

## References

- PostgreSQL documentation on transactions
- [Odoo 20 ORM](https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html) · `odoo/sql_db.py`, `odoo/orm/models.py`
