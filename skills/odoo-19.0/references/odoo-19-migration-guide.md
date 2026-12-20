# Odoo 19 Migration Guide

Guide for migrating modules from Odoo 17/18 to Odoo 19.

## Table of Contents
- [Migration Overview](#migration-overview)
- [Key Changes](#key-changes)
- [Migration Scripts](#migration-scripts)
- [Module Hooks](#module-hooks)
- [Common Migrations](#common-migrations)
- [Testing](#testing-migrations)

---

## Migration Overview

### When to Migrate

- **Major version upgrade**: Odoo 17 → 18 → 19
- **Module dependencies changed**
- **API breaking changes**

### Migration Strategy

1. Review changelog and breaking changes
2. Update `__manifest__.py` version
3. Run migration scripts
4. Test thoroughly
5. Update documentation

---

## Key Changes

### Odoo 19 Key Changes

| Area | Change |
|------|--------|
| Domains | Replace deprecated `odoo.osv.expression` helpers with `from odoo.fields import Domain`. |
| ORM | Replace `_sql_constraints` with `models.Constraint`. For deprecated `read_group`, use `_read_group` for tuples or `formatted_read_group` for dictionaries. |
| Privileges | Create or reuse a `res.groups.privilege` with the old `category_id`. Point `res.groups.privilege_id` to the privilege XML ID, not the category. |
| Groups | Rename `groups_id` to `group_ids` on views, menus, actions and reports. On users, write direct assignments to `group_ids`; check effective membership with `has_group()` or `all_group_ids`. |
| Precision | Rename `Product Unit of Measure` to `Product Unit` in `digits=`, `precision_get()` and QWeb `t-options` (`decimal_precision`). An unknown name silently falls back to 2 decimals. |

### Earlier Changes to Check

| Since | Change |
|-------|--------|
| 12.0 | `@api.model_create_multi` passes a list of dicts to `create` overrides. Callers can still pass a single dict. |
| 15.0 | Use `@api.ondelete(at_uninstall=False)` for business checks that block deletion. |
| 17.0 | XML view `attrs` and `states` were removed. Use direct expressions. For necessary raw SQL, use `odoo.tools.SQL`. |
| 18.0 | Replace `<tree>` with `<list>` and `group_operator=` with `aggregator=`. Preserve existing XML IDs. |

---

## Migration Scripts

### Migration Script Location

```
my_module/
└── migrations/
    └── 19.0.1.0/
        ├── pre-migration.py
        ├── end-migration.py
        └── post-migration.py
```

### Migration Script Naming

| Script | When it runs |
|--------|--------------|
| `pre-migration.py` | Before module update |
| `post-migration.py` | After module update |
| `end-migration.py` | After all migrations |

### Migration Script Template

```python
def migrate(cr, version):
    """
    Migration script for Odoo 19
    """
    # Your migration code here
    pass
```

---

## Common Migrations

### Tree to List View

**Odoo 17 and earlier**:

```xml
<tree string="Records">
    <field name="name"/>
</tree>
```

**Odoo 18+**:

```xml
<list>
    <field name="name"/>
</list>
```

### XML attrs and states to Direct Attributes

**Odoo 16 and earlier**:

```xml
<field name="state" attrs="{'invisible': [('state', '!=', 'draft')]}"/>
```

**Odoo 17+**:

```xml
<field name="state" invisible="state != 'draft'"/>
```

### Delete Validation

**Odoo 14 and earlier**:

```python
def unlink(self):
    for record in self:
        if record.state != 'draft':
            raise UserError("Cannot delete non-draft records")
    return super().unlink()
```

**Odoo 15+**:

```python
@api.ondelete(at_uninstall=False)
def _unlink_if_not_draft(self):
    if any(rec.state != 'draft' for rec in self):
        raise UserError("Cannot delete non-draft records")
```

### Field Aggregation

**Odoo 17 and earlier**:

```python
amount_total = fields.Monetary(group_operator="sum")
```

**Odoo 18+**:

```python
amount_total = fields.Monetary(aggregator="sum")
```

---

## Module Hooks

### pre_init_hook

```python
def pre_init_hook(env):
    """Called before module installation"""
    # Create custom tables, etc.
    pass
```

### post_init_hook

```python
def post_init_hook(env):
    """Called after module installation"""
    # Set default values, create records, etc.
    pass
```

### uninstall_hook

```python
def uninstall_hook(env):
    """Called before module data is removed"""
    # Clean up custom tables, files, etc.
    pass
```

### Register Hooks in Manifest

Define the hooks in the addon's `__init__.py` or export them there from `hooks.py`.
The loader looks up each bare name on the addon package.

```python
# __init__.py
from .hooks import pre_init_hook, post_init_hook, uninstall_hook

# __manifest__.py
{
    'pre_init_hook': 'pre_init_hook',
    'post_init_hook': 'post_init_hook',
    'uninstall_hook': 'uninstall_hook',
}
```

---

## Migration Checklist

- [ ] Review Odoo 19 changelog
- [ ] Update `__manifest__.py` version
- [ ] Update dependencies
- [ ] Apply [key changes](#key-changes) for each version crossed
- [ ] Run migration scripts
- [ ] Test all functionality
- [ ] Update documentation

---

## Testing Migrations

### Test Migration Script

```python
from odoo.tests import TransactionCase

class TestMigration(TransactionCase):
    def test_migration(self):
        # Test migration script
        pass
```

### Manual Testing

1. Install previous version with sample data
2. Update to Odoo 19
3. Verify all data migrated correctly
4. Test all features

---

## References

- [Odoo 19 ORM changelog](https://www.odoo.com/documentation/19.0/developer/reference/backend/orm/changelog.html) and [OCA 19.0 guide](https://github.com/OCA/maintainer-tools/wiki/Migration-to-version-19.0)
- Odoo 19 source: [decorators](https://github.com/odoo/odoo/blob/19.0/odoo/orm/decorators.py), [hook lookup](https://github.com/odoo/odoo/blob/19.0/odoo/modules/loading.py), [precision data](https://github.com/odoo/odoo/blob/19.0/addons/uom/data/uom_data.xml)
