# Odoo 20 Migration Guide

Guide to version-sensitive core patterns to review when migrating modules to
Odoo 20. Use [`odoo-migration`](../../odoo-migration/SKILL.md) for the
repository-level OCA migration workflow.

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

- **Major version upgrade**: Odoo 17 → 18 → 19 → 20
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

### Earlier Changes to Check

| Since | Change |
|-------|--------|
| 12.0 | `@api.model_create_multi` passes a list of dicts to `create` overrides. Callers can still pass a single dict. |
| 15.0 | Use `@api.ondelete(at_uninstall=False)` for business checks that block deletion. |
| 17.0 | XML view `attrs` and `states` were removed. Use direct expressions. For necessary raw SQL, use `odoo.tools.SQL` with correct flushing and cache invalidation. |
| 18.0 | Replace `<tree>` with `<list>` and `group_operator=` with `aggregator=`. Preserve existing XML IDs. |
| 19.0 | Review `models.Constraint`, `models.Index` and `models.UniqueIndex` declarations. |
| 19.0 | Create or reuse a `res.groups.privilege` with the old `category_id`. Point `res.groups.privilege_id` to the privilege XML ID, not the category. |
| 19.0 | Rename `groups_id` to `group_ids` on views, menus, actions and reports. On users, write direct assignments to `group_ids`; check effective membership with `has_group()` or `all_group_ids`. |
| 19.0 | Rename `Product Unit of Measure` to `Product Unit` in `digits=`, `precision_get()` and QWeb `t-options` (`decimal_precision`). An unknown name silently falls back to 2 decimals. |

### Odoo 20 Release-Note Watchlist

These are development-relevant release-note items to check during 20.0 work. Verify exact field names in the target source before editing production modules.

| Area | Migration impact |
| ---- | ---------------- |
| Runtime | Use Python 3.12+ and PostgreSQL 16+ in dev containers, CI, test databases, and deployments. |
| Security | Merge `ir.model.access.csv` and `ir.rule` XML into `ir.access` rows in `security/ir.access.csv`. Update the manifest and verify permissions by group, operation and domain. |
| Access APIs | Replace old access checks with `check_access`, `has_access`, `_filtered_access`, `_access_domain`, `has_field_access`, and `check_field_access`. |
| ORM grouping | `read_group` uses the final backend signature and tuple-style results; use `formatted_read_group` for old web-style dictionaries. |
| Domains | `odoo.osv.expression`, deprecated in 19, is gone. Use `from odoo.fields import Domain`. |
| Reports | Remove `report_file` from report actions. Keep `report_name` and `qweb-pdf`. Review custom `_run_wkhtmltopdf` overrides against the new `_run_pdf_engine*` methods. |
| Tests | Untagged tests default to `standard, post_install`; `SingleTransactionCase` is removed. |
| `BaseCommon` | `_test_user_groups` defaults to `('base.group_user',)`. Specify the group XML IDs each test class needs. Use `None` only to retain the setup user intentionally, never to bypass access tests. |
| XML/data | Use `type="bytes" file="..."`, remove legacy manifest keys, and review XML function calls for unsafe names. |
| OWL/frontend | OWL 3 uses `useProps`, plugin/resource APIs, Hoot tests, and website `Interaction` classes instead of old public widgets. |
| Mail tracking | Stored tracking values were removed from the default tracking framework; tracking messages are generated on the fly. Audit code that queries `mail.tracking.value`. |
| Outgoing mail | `mail.mail` keeps source content in `body_html`; `body_content` is computed from it. |
| Many2one fields | Backend synchronization and large-list behavior changed; test custom widgets/domains after onchange/save. |
| Icons | Convert web client `fa-*` icons to [Material Symbols](https://www.odoo.com/documentation/20.0/developer/reference/user_interface/icons.html#migration-from-font-awesome). |
| Badges | Replace `selection_badge` with `badges_selection` on `selection` fields and `badges_many2one` on `many2one` fields. |
| Push notifications | Firebase is no longer the default push path; use Odoo internal push tooling where applicable. |
| Offline mode | Standard web flows can create, edit, archive, unarchive, delete, and repeat previous searches offline; custom web code should account for retry/conflict behavior. |
| Translations | Translation mode, multilingual import/export, and a text/HTML translation wizard affect data-import and report-review workflows. |
| Website/portal | Review translated/static URLs, Unicode normalization, website form limits, SEO defaults, portal card customization, and page-specific body classes. |

### App And Model Changes To Audit

- Accounting: parent accounts replace account groups; asset models are replaced by depreciation models; payment statuses were renamed; payment reconciliation and bank-origin constraints changed; taxes are constrained by fiscal positions.
- Inventory/MRP/POS: review return wizard removal, retroactive COGS valuation behavior, valuation without Inventory, removed flexible consumption setting, HTML manufacturing notes, and POS end-session accounting changes.
- Sales/eCommerce/Rental/Subscriptions: sale order lines no longer require products by default; Sales, Subscription, and Rental use a unified pricelist engine; Mondial Relay eCommerce is replaced by Sendcloud; guest-order contacts are archived by default.
- HR/Planning/Payroll: Field Service moved into Planning; work entries and some Planning/Payroll integration flows were removed; salary rules can belong to multiple categories/structures.
- Payments: SOFORT is removed; review provider tokenization, webhook, OAuth, PayPal/Auth.net, and provider restriction changes before touching payment modules.

---

## Migration Scripts

### Migration Script Location

```
my_module/
└── migrations/
    └── 20.0.1.0/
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
    Migration script for Odoo 20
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

Odoo 20 no longer translates deprecated `group_operator=` to `aggregator=`. Search and replace it during migration instead of relying on warnings.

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

### Highest-Risk First Pass

1. Migrate security files and record rules to `ir.access`.
2. Scan Python for old access APIs, old `read_group`, and `odoo.osv.expression`.
3. Scan XML/QWeb for `t-esc`, `t-raw`, old manifest keys, report overrides, and old binary data loading.
4. Scan frontend code for OWL 2 props/effects/env usage and legacy public widgets.
5. Migrate JS tests from QUnit/env helpers to Hoot/app helpers.
6. Update CI/dev environment to Python 3.12+ and PostgreSQL 16+.

### Framework Search Patterns

```text
security/ir.model.access.csv
<record model="ir.rule"
check_access_rights
check_access_rule
_filter_access_rules
_filter_access_rules_python
check_field_access_rights
_check_access
read_group(
odoo.osv.expression
t-esc
t-raw
init_xml
update_xml
demo_xml
api.deprecated
SingleTransactionCase
auth="bearer"
type="base64" file=
group_operator=
```

### Frontend Search Patterns

```text
static props
defaultProps
useEffect(
env.debug
env.isSmall
Component.env
@web/legacy/js/public/public_widget
root.widget
@web/legacy/js/public/minimal_dom
_service.js
env_test_helpers
QUnit.
web.qunit_suite_tests
/web/tests/legacy
```

### Migration Direction

- Convert ACLs and record rules into `ir.access` rows with `operation` and `domain`.
- Use `base.group_everyone` for all-user grants; keep empty `group_id/id` only for global restrictions.
- Replace old access checks with `check_access`, `has_access`, `_filtered_access`, and `_access_domain`.
- Replace old `read_group` signatures with Odoo 20 aggregate/groupby signatures or `formatted_read_group`.
- Replace `odoo.osv.expression` helpers with `odoo.fields.Domain`.
- Replace `t-esc` and `t-raw` with `t-out` and explicit safe markup where needed.
- Move legacy manifest data keys into `data` or `demo`.
- Replace `group_operator` with `aggregator`.
- Update bearer routes to provide `bearer_scope`.
- Replace XML binary file data with `type="bytes"`.
- Convert OWL 2 props to `useProps(...)` and migrate OWL 2 effects.
- Replace public widgets with `Interaction` classes registered in `public.interactions`.
- Prefer plugin-aware APIs for converted frontend services.
- Migrate JS tests from QUnit-era helpers to Hoot/app helpers.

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
2. Update to Odoo 20
3. Verify all data migrated correctly
4. Test all features

---

## References

- [Odoo 20 ORM changelog](https://www.odoo.com/documentation/20.0/developer/reference/backend/orm/changelog.html) and [OCA 20.0 guide](https://github.com/OCA/maintainer-tools/wiki/Migration-to-version-20.0)
- Odoo 20 source: [decorators](https://github.com/odoo/odoo/blob/20.0/odoo/orm/decorators.py), [hook lookup](https://github.com/odoo/odoo/blob/20.0/odoo/modules/loading.py), [access](https://github.com/odoo/odoo/blob/20.0/odoo/addons/base/models/ir_access.py), [BaseCommon](https://github.com/odoo/odoo/blob/20.0/odoo/addons/base/tests/common.py)
