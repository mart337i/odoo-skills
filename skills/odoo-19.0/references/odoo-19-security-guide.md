# Odoo 19 Security Guide

Guide for Odoo 19 security: access rights, record rules, field permissions, and security pitfalls.

## Table of Contents

- [Security Overview](#security-overview)
- [Groups](#groups)
- [Access Rights (ACL)](#access-rights-acl)
- [Record Rules](#record-rules)
- [Field Access](#field-access)
- [Security Pitfalls](#security-pitfalls)

---

## Security Overview

Odoo provides two main data-driven mechanisms to manage access:

1. **Access Rights (ACL)** - Grants access to an entire model for operations
2. **Record Rules** - Conditions that must be satisfied for operations

Both are linked to users through **groups**.

---

## Groups

`res.groups` - Users belong to groups, security mechanisms are associated to groups.

> **Odoo 19 Breaking Change**: `category_id` has been **removed** from `res.groups`. Replaced by a new **privilege-based system** using `res.groups.privilege`.

### Key Attributes

| Attribute      | Description                                                               |
| -------------- | ------------------------------------------------------------------------- |
| `name`         | User-readable identification (role/purpose)                               |
| `privilege_id` | **Odoo 19**: Reference to `res.groups.privilege` (replaces `category_id`) |
| `implied_ids`  | Other groups to set on the user alongside this one                        |
| `comment`      | Additional notes                                                          |

### 3-Tier Security Architecture (Odoo 19)

```
ir.module.category → res.groups.privilege → res.groups → res.users
```

### Example

```xml
<!-- Step 1: Define privilege -->
<record id="privilege_my_module" model="res.groups.privilege">
    <field name="name">My Module Access</field>
    <field name="category_id" ref="base.module_category_my_module"/>
</record>

<!-- Step 2: Define group with privilege -->
<record id="group_my_module_user" model="res.groups">
    <field name="name">My Module User</field>
    <field name="privilege_id" ref="privilege_my_module"/>
    <field name="implied_ids" eval="[(4, ref('base.group_user'))]"/>
    <field name="comment">Users can access my module features.</field>
</record>
```

> **Migration**: Replace `category_id` with `privilege_id` in `security.xml` and create corresponding `res.groups.privilege` records.

---

## Access Rights (ACL)

Access rights **grant** access to an entire model for operations. If no access rights matches an operation, the user doesn't have access.

Access rights are **additive** - a user's accesses are the union of all groups.

`ir.model.access` - Access control list entries.

### Key Attributes

| Attribute     | Description                               |
| ------------- | ----------------------------------------- |
| `name`        | Purpose or role of the group              |
| `model_id`    | Model whose access the ACL controls       |
| `group_id`    | Group granted access (empty = every user) |
| `perm_create` | Grant create access                       |
| `perm_read`   | Grant read access                         |
| `perm_write`  | Grant write access                        |
| `perm_unlink` | Grant unlink (delete) access              |

### Example CSV (Common Format)

File: `security/ir.model.access.csv`

```csv
id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink
access_my_model_user,my.model.user,model_my_model,group_my_module_user,1,1,0,0
access_my_model_manager,my.model.manager,model_my_model,group_my_module_manager,1,1,1,1
```

### Example XML

```xml
<record id="access_my_model_user" model="ir.model.access">
    <field name="name">my.model.user</field>
    <field name="model_id" ref="model_my_model"/>
    <field name="group_id" ref="group_my_module_user"/>
    <field name="perm_read" eval="1"/>
    <field name="perm_write" eval="1"/>
    <field name="perm_create" eval="0"/>
    <field name="perm_unlink" eval="0"/>
</record>
```

---

## Record Rules

Record rules are **conditions** which must be satisfied for operations. They are evaluated record-by-record, following access rights.

Record rules are **default-allow**: if access rights grant access and no rule applies, access is granted.

`ir.rule` - Record rules.

### Key Attributes

| Attribute                                               | Description                                        |
| ------------------------------------------------------- | -------------------------------------------------- |
| `name`                                                  | Description of the rule                            |
| `model_id`                                              | Model to which the rule applies                    |
| `groups`                                                | Groups to which access is granted (empty = global) |
| `domain_force`                                          | Domain predicate (Python expression)               |
| `perm_read`, `perm_write`, `perm_create`, `perm_unlink` | Operations the rule applies to (all by default)    |

### Domain Force Variables

| Variable      | Description                                     |
| ------------- | ----------------------------------------------- |
| `user`        | Current user (singleton recordset)              |
| `company_id`  | Current user's selected company (single id)     |
| `company_ids` | Currently enabled companies (`env.companies.ids`) |

Odoo 19's `ir.rule._eval_context()` does not supply `time` to `domain_force`. Server action code has a different evaluation context.

### Example: Multi-Company Rule

```xml
<record id="my_model_company_rule" model="ir.rule">
    <field name="name">My Module: multi-company</field>
    <field name="model_id" ref="model_my_model"/>
    <field name="domain_force">['|', ('company_id', '=', False), ('company_id', 'in', company_ids)]</field>
</record>
```

### Example: User-Only Records

```xml
<record id="my_model_user_rule" model="ir.rule">
    <field name="name">My Module: user records</field>
    <field name="model_id" ref="model_my_model"/>
    <field name="domain_force">[('user_id', '=', user.id)]</field>
    <field name="groups" eval="[(4, ref('group_my_module_user'))]"/>
</record>
```

### Global vs Group Rules

There's a large difference between global and group rules:

| Rule Type              | Behavior                                           |
| ---------------------- | -------------------------------------------------- |
| **Global** (no groups) | **Intersect** - all global rules must be satisfied |
| **Group** rules        | **Unify** - any group rule can be satisfied        |
| **Global + Group**     | **Intersect** - first group rule restricts access  |

> **Danger**: Creating multiple global rules is risky - possible to create non-overlapping rulesets which will remove all access.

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

If SQL is unavoidable, bind values with `odoo.tools.SQL`. Never concatenate or interpolate input into SQL. Parameter binding does not enforce ACLs, record rules or field permissions. Limit SQL to authorized records and readable fields. For example, given the lot IDs from the ORM search above:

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

- [Odoo 19 security](https://www.odoo.com/documentation/19.0/developer/reference/backend/security.html)
- Odoo 19 source: `odoo/addons/base/models/ir_model.py`, `odoo/addons/base/models/ir_rule.py`, `odoo/service/model.py`, `odoo/orm/decorators.py`, `odoo/orm/environments.py`, `odoo/tools/misc.py`.
