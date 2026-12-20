# Odoo 20 Security Guide

Guide for Odoo 20 security: access rights with domains, groups, field permissions, and security pitfalls.

## Table of Contents

- [Security Overview](#security-overview)
- [Groups](#groups)
- [Access Rights](#access-rights)
- [Access Domains](#access-domains)
- [Access APIs](#access-apis)
- [Field Access](#field-access)
- [Security Pitfalls](#security-pitfalls)

---

## Security Overview

Odoo 20 consolidates model access and record filtering into access records:

1. **Access Rights** - `ir.access` records grant operations on a model.
2. **Access Domains** - the `domain` on each access record restricts which records that operation applies to.

Both are linked to users through **groups**. Legacy `ir.model.access`/`perm_*` CSVs and `ir.rule` examples are not the Odoo 20 shape; verify existing migrated modules against the target source before copying older snippets.

---

## Groups

`res.groups` - Users belong to groups, security mechanisms are associated to groups.

Use the group and category/privilege model exposed by the target Odoo 20
source and existing module conventions. Do not infer a security model change
from a third-party pattern library; verify XML IDs, fields, and user-form
behavior before changing group definitions.

### Key Attributes

| Attribute      | Description                                        |
| -------------- | -------------------------------------------------- |
| `name`         | User-readable identification (role/purpose)        |
| `privilege_id` | Permission section; replaces direct `category_id`  |
| `implied_ids`  | Other groups implied by this one                   |
| `comment`      | Additional notes                                   |

### Example

```xml
<record id="privilege_my_module" model="res.groups.privilege">
    <field name="name">My Module</field>
    <field name="category_id" ref="base.module_category_my_module"/>
</record>

<record id="group_my_module_user" model="res.groups">
    <field name="name">My Module User</field>
    <field name="privilege_id" ref="privilege_my_module"/>
    <field name="implied_ids" eval="[(4, ref('base.group_user'))]"/>
    <field name="comment">Users can access my module features.</field>
</record>
```

---

## Access Rights

Access rights **grant** operations on a model. If no `ir.access` record grants an operation to the user for the target record, access is denied.

`ir.access` replaces the old `ir.model.access`/`perm_read`/`perm_write`/`perm_create`/`perm_unlink` shape in Odoo 20. A single record uses an `operation` string containing any of `c`, `r`, `u`, and `d`, and may include a record `domain`.

`security/ir.access.csv` - access records.

### Key Attributes

| Attribute   | Description                                                     |
| ----------- | --------------------------------------------------------------- |
| `name`      | Purpose or role of the access record                            |
| `model_id`  | Model technical name in CSV, or model record in XML             |
| `group_id`  | Group granted access; use `base.group_everyone` for all users; leave empty only for global restrictions |
| `operation` | Combination of `c`, `r`, `u`, `d` for create/read/update/delete |
| `domain`    | Optional domain limiting records for this access                |

### Example CSV (Common Format)

File: `security/ir.access.csv`

```csv
id,name,model_id,group_id/id,operation,domain
access_my_model_user,my.model user,my.model,my_module.group_my_module_user,ru,"[('create_uid', '=', user.id)]"
access_my_model_manager,my.model manager,my.model,my_module.group_my_module_manager,crud,
```

### Example XML

```xml
<record id="access_my_model_user" model="ir.access">
    <field name="name">my.model.user</field>
    <field name="model_id" ref="my_module.model_my_model"/>
    <field name="group_id" ref="group_my_module_user"/>
    <field name="operation">ru</field>
    <field name="domain">[('create_uid', '=', user.id)]</field>
</record>
```

---

## Access Domains

Access domains are the Odoo 20 replacement for separate record-rule records in normal module security data. Put record restrictions directly on the relevant `ir.access` row.

For each operation, `_access_domain()` combines matching group permissions with OR, then intersects them with all global restrictions (AND). No matching permission means no access. An empty `domain` matches every record, so a broad group grant can defeat a narrower group grant.

### Domain Variables

| Variable      | Description                                     |
| ------------- | ----------------------------------------------- |
| `time`        | Time helper from `odoo.tools.safe_eval` (present in `ir.access._eval_context()`, unlike Odoo 19's `ir.rule`) |
| `user`        | Current user (singleton recordset)              |
| `company_id`  | Current user's selected company (single id)     |
| `company_ids` | Currently enabled companies (`env.companies.ids`) |

### Example: Multi-Company Restriction

Leave the group empty to restrict existing grants to enabled companies. The CSV and XML are alternatives. When updating an existing XML ID, explicitly clear `group_id`: omitting it preserves the old grant.

```csv
id,name,model_id,group_id/id,operation,domain
my_model_company_access,my.model company,my.model,,crud,"[('company_id', 'in', company_ids)]"
```

```xml
<record id="my_model_company_access" model="ir.access">
    <field name="name">My Module: multi-company</field>
    <field name="model_id" ref="model_my_model"/>
    <field name="group_id" eval="False"/>
    <field name="operation">crud</field>
    <field name="domain">[('company_id', 'in', company_ids)]</field>
</record>
```

### Example: Grant Access to Assigned Records

Use this instead of the creator-based user grant above if assignment determines access. Installing both would allow records matching either condition.

```xml
<record id="my_model_user_access" model="ir.access">
    <field name="name">My Module: user records</field>
    <field name="model_id" ref="model_my_model"/>
    <field name="group_id" ref="group_my_module_user"/>
    <field name="operation">ru</field>
    <field name="domain">[('user_id', '=', user.id)]</field>
</record>
```

Group-less `ir.access` rows are for global restrictions, not normal global grants. For access intended for all users, set `group_id/id` to `base.group_everyone`. Treat any group-less row as high-risk: test portal/public/internal users, multi-company users, and negative cases whenever a domain is added or changed.

---

## Access APIs

Odoo 20 access checks are centered on access domains composed from `ir.access` records. Use the new recordset APIs when writing module code:

| API | Purpose |
| --- | ------- |
| `check_access(operation)` | Raise if the recordset is not allowed for `operation` |
| `has_access(operation)` | Return whether the recordset is allowed |
| `_filtered_access(operation)` | Return only records accessible for `operation` |
| `_access_domain(operation)` | Return the domain expressing access for `operation` |
| `has_field_access(field, operation)` | Return whether a field is accessible |
| `check_field_access(field, operation)` | Raise if a field is not accessible |

When migrating from older versions, audit calls to `check_access_rights`, `check_access_rule`, `_filter_access_rules`, `_filter_access_rules_python`, `check_field_access_rights`, and custom `_check_access` overrides. Custom model-level access behavior should usually extend `_access_domain()` so it composes with `ir.access` grants and restrictions.

---

## Field Access

An ORM field can have a `groups` attribute providing a list of groups (comma-separated external identifiers).

If the current user is not in one of the listed groups:

- Restricted fields are removed from views
- Restricted fields are removed from `fields_get()` responses
- Attempts to read/write restricted fields result in an access error

```python
notes = fields.Text('Internal Notes', groups='base.group_system')

# Only users in base.group_system can see/edit this field
```

---

## Security Pitfalls

### Unsafe Public Methods

Treat public model methods, record IDs and arguments as RPC inputs. Prefix new internal helpers with `_`. Use `@api.private` to block RPC on an existing public name or ORM method. Neither convention authorizes the caller.

Check record access and business permissions in the caller's environment. If the transition itself is restricted, enforce it on direct writes too.

```python
from odoo.exceptions import AccessError, UserError

def action_done(self):
    self.ensure_one()
    self.check_access('write')
    if not self.env.user.has_group('base.group_system'):
        raise AccessError(self.env._('Administrator access required.'))
    if self.state != 'draft':
        raise UserError(self.env._('Only drafts can be completed.'))
    return self.write({'state': 'done'})
```

### Bypassing the ORM

**Never** use the database cursor directly when the ORM can do the same thing!

#### Preferred: use the ORM

```python
auction_lots_ids = self.search([
    ('auction_id', 'in', ids),
    ('state', '=', 'draft'),
    ('obj_price', '>', 0)
]).ids
```

#### SQL injection and access control

If SQL is unavoidable, bind values with `odoo.tools.SQL`. Never concatenate or interpolate input into SQL. Parameter binding does not enforce `ir.access` domains or field permissions. Limit SQL to authorized records and readable fields. For example, given the lot IDs from the ORM search above:

```python
from odoo.tools import SQL

ordered_ids = []
if auction_lots_ids:
    self.flush_model(['obj_price'])
    rows = self.env.execute_query(SQL(
        'SELECT id FROM %s WHERE id IN %s ORDER BY obj_price DESC, id',
        SQL.identifier(self._table), tuple(auction_lots_ids),
    ))
    ordered_ids = [row[0] for row in rows]
```

Skip empty ID lists to avoid `IN ()`. `execute_query()` returns `list[tuple]`, even for one column. Use `execute_query_dict()` for named columns. For this simple ordering, prefer `search(..., order='obj_price DESC, id')`.

### Building Domains

Use `odoo.fields.Domain` to handle domain manipulation safely.

```python
# BAD: the user can pass ['|', ('id', '>', 0)] to access all
domain = ...  # passed by user
security_domain = [('user_id', '=', self.env.uid)]
domain += security_domain  # can have side effects
self.search(domain)

# GOOD: combine server-defined filters rather than accepting a raw domain
from odoo.fields import Domain
domain = Domain('state', '=', 'draft')
domain &= Domain('user_id', '=', self.env.uid)
self.search(domain)
```

### Unescaped Field Content

Avoid using `t-raw` for rich-text content - it's an XSS vector.

#### Bad XML

```xml
<div t-name="insecure_template">
    <div id="information-bar"><t t-raw="info_message" /></div>
</div>
```

#### Good XML

```xml
<div t-name="secure_template">
    <div class="info"><t t-out="message" /></div>
    <div class="subject"><t t-out="subject" /></div>
</div>
```

### Escaping vs Sanitizing

**Escaping** (always mandatory) converts TEXT to CODE.

```python
from markupsafe import Markup
from odoo.tools import html_escape

# data is TEXT
code = html_escape(data)  # Convert to CODE
self.website_description = Markup("<strong>%s</strong>") % code
```

**Sanitizing** converts CODE to SAFER CODE (but not necessarily safe).

```python
from markupsafe import Markup
from odoo.tools import html_sanitize

code = Markup("<p class='text-warning'>Important</p>")
html_sanitize(code, strip_classes=True)  # => Markup('<p>Important</p>')
```

### Evaluating Content

Never evaluate untrusted expressions with `eval()` or `safe_eval()`. For bounded Python literal data, use `ast.literal_eval()` and validate the resulting structure and allowed fields before use.

```python
from ast import literal_eval
domain = literal_eval(self.filter_domain)
```

### Accessing Object Attributes

Allowlist field names and use `record[field_name]` in the caller's environment. `getattr()` also exposes non-field attributes.

```python
def _get_display_value(self, field_name):
    self.ensure_one()
    if field_name not in ('name', 'state'):
        raise ValueError('Unsupported field')
    self.check_access('read')
    return self[field_name]
```

---

## References

- Odoo 20 source: `odoo/addons/base/models/ir_access.py`, `odoo/addons/base/security/ir.access.csv`, `odoo/orm/models.py`, `odoo/orm/decorators.py`, `odoo/orm/environments.py`, `odoo/tools/misc.py`.
