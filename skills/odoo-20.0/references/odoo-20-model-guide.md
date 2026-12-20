# Odoo 20 Model Guide

Guide for working with Odoo 20 ORM, recordsets, CRUD operations, and domain filters.

## Table of Contents

- [Models](#models)
- [Fields](#fields)
- [SQL Constraints](#sql-constraints)
- [Database Indexes](#database-indexes)
- [Recordsets](#recordsets)
- [CRUD Operations](#crud-operations)
- [Search Domains](#search-domains)
- [Environment](#environment)
- [SQL Execution](#sql-execution)
- [Inheritance](#inheritance)

---

## Models

### Defining a Model

Declare `_name` for new models. A string `_inherit` supplies the name for an in-place extension. Otherwise, omitting `_name` triggers a warning and a fallback derived from the class name (`MyModel` → `my.model`).

```python
from odoo import models, fields

class MyModel(models.Model):
    _name = 'my.model'
    _description = 'My Model'

    field1 = fields.Char()
    field2 = fields.Integer(string="Field Label")
```

```python
class CustomNameModel(models.Model):
    _name = 'custom.different.name'
    _description = 'Custom Named Model'

    name = fields.Char()
```

### Model Attributes

| Attribute       | Description                                                                   |
| --------------- | ----------------------------------------------------------------------------- |
| `_name`         | Explicit model name for a new model                                      |
| `_description`  | Model description                                                             |
| `_order`        | Default sort order                                                            |
| `_rec_name`     | Field to use as name representation                                           |
| `_inherit`      | Model(s) to inherit from                                                      |
| `_inherits`     | Delegation inheritance                                                        |
| `_table`        | Database table name                                                           |
| `_log_access`   | Enable create_date, write_date, create_uid, write_uid                         |
| `_auto`         | Auto-create database table                                                    |
| `_abstract`     | Abstract model                                                                |
| `_transient`    | Transient model                                                               |
| `_parent_store` | Maintain the declared `parent_path` field                                     |
| `_fold_name`    | Field for kanban fold                                                         |

### Model Types

| Class                   | Description                        |
| ----------------------- | ---------------------------------- |
| `models.Model`          | Regular database model             |
| `models.TransientModel` | Temporary/wizard model             |
| `models.AbstractModel`  | Abstract model (no database table) |

### Odoo 20 Model Notes

- Contacts support multiple partner identifiers through the Multi-ID feature. Before adding custom DUNS/VAT/local identifier fields to `res.partner`, inspect the target source for the standard identifier model and validation hooks.
- If a model participates in offline-capable web flows, treat create/write/archive/delete operations as potentially replayed after reconnection and make server-side constraints idempotent.
- Access filtering is handled through `ir.access` domains in Odoo 20. When adding model methods that call `sudo()`, re-check whether the access domain should still apply manually.

---

## Fields

### Field Definition

Fields are defined as class attributes on the model.

```python
from odoo import models, fields

class MyModel(models.Model):
    _name = 'my.model'

    name = fields.Char(required=True)
    description = fields.Text()
    active = fields.Boolean(default=True)
    count = fields.Integer()
    price = fields.Float(digits='Product Price')
```

### Default Values

```python
# Value
name = fields.Char(default="A value")

# Function
def _default_name(self):
    return self.get_value()

name = fields.Char(default=lambda self: self._default_name())
```

### Field Types

| Type              | Class                        | Description                 |
| ----------------- | ---------------------------- | --------------------------- |
| **Basic**         |                              |                             |
| Boolean           | `fields.Boolean()`           | True/False                  |
| Char              | `fields.Char()`              | Single-line string          |
| Float             | `fields.Float()`             | Floating-point number       |
| Integer           | `fields.Integer()`           | Integer                     |
| **Advanced**      |                              |                             |
| Binary            | `fields.Binary()`            | Binary data (files)         |
| Html              | `fields.Html()`              | HTML content                |
| Image             | `fields.Image()`             | Image (enhanced Binary)     |
| Monetary          | `fields.Monetary()`          | Monetary amount             |
| Selection         | `fields.Selection()`         | Selection from list         |
| Text              | `fields.Text()`              | Long text                   |
| **Date**          |                              |                             |
| Date              | `fields.Date()`              | Date (no time)              |
| Datetime          | `fields.Datetime()`          | Date and time               |
| **Relational**    |                              |                             |
| Many2one          | `fields.Many2one()`          | Many-to-one                 |
| One2many          | `fields.One2many()`          | One-to-many                 |
| Many2many         | `fields.Many2many()`         | Many-to-many                |
| **Pseudo**        |                              |                             |
| Reference         | `fields.Reference()`         | Reference to any model      |
| Many2oneReference | `fields.Many2oneReference()` | Many2one with dynamic model |

### Computed Fields

```python
from odoo import api

total = fields.Float(compute='_compute_total', store=True)

@api.depends('value', 'tax')
def _compute_total(self):
    for record in self:
        record.total = record.value + record.value * record.tax
```

### Related Fields

```python
nickname = fields.Char(related='partner_id.name', store=True)
```

### Automatic Fields

| Field          | Type     | Description           |
| -------------- | -------- | --------------------- |
| `id`           | int      | Identifier            |
| `display_name` | char     | Display name          |
| `create_date`  | datetime | Creation timestamp    |
| `create_uid`   | Many2one | Creator               |
| `write_date`   | datetime | Last update timestamp |
| `write_uid`    | Many2one | Last modifier         |

The four access log fields require `_log_access`.

### Field Name Conventions

Declare these fields on your model; the ORM does not create them automatically.

| Name          | Type      | Purpose                   |
| ------------- | --------- | ------------------------- |
| `name`        | Char      | Default `_rec_name` |
| `active`      | Boolean   | Archive flag (`_active_name` also recognizes `x_active`) |
| `state`       | Selection | Lifecycle convention, no automatic workflow |
| `parent_id`   | Many2one  | Default `_parent_name` |
| `parent_path` | Char      | Declare `parent_path = fields.Char(index=True)` with `_parent_store = True` |
| `company_id`  | Many2one  | Multi-company field       |

---

## SQL Constraints

Since Odoo 18.1, `_sql_constraints` is unsupported. Use `models.Constraint` for constraints and `models.Index` or `models.UniqueIndex` for indexes. See `odoo/upgrade_code/18.1-00-sql-constraint.py` for conversion.

### models.Constraint (Odoo 20)

SQL constraints are now defined as model attributes using `models.Constraint`:

```python
from odoo import models, fields

class MyModel(models.Model):
    _name = 'my.model'
    _description = 'My Model'

    name = fields.Char(required=True)
    code = fields.Char()
    quantity = fields.Integer()

    # UNIQUE constraint
    _unique_name = models.Constraint(
        'UNIQUE(name)',
        'Name must be unique!',
    )

    # UNIQUE on multiple fields
    _unique_name_code = models.Constraint(
        'UNIQUE(name, code)',
        'The combination of name and code must be unique!',
    )

    # CHECK constraint
    _check_quantity = models.Constraint(
        'CHECK(quantity > 0)',
        'Quantity must be positive!',
    )
```

### Constraint Naming

The attribute must start with `_`. Odoo derives the SQL identifier from the table and attribute (`_unique_name` → `my_model_unique_name`). `models.Constraint` has no `_name` argument.

### Migrating legacy constraint declarations

```python
# Legacy (through Odoo 18.0)
class MyModel(models.Model):
    _name = 'my.model'
    _sql_constraints = [
        ('name_uniq', 'UNIQUE(name)', 'Name must be unique!'),
        ('check_qty', 'CHECK(quantity > 0)', 'Quantity must be positive!'),
    ]

# Declarative form documented for Odoo 20.
class MyModel(models.Model):
    _name = 'my.model'

    _name_uniq = models.Constraint(
        'UNIQUE(name)',
        'Name must be unique!',
    )

    _check_qty = models.Constraint(
        'CHECK(quantity > 0)',
        'Quantity must be positive!',
    )
```

### Constraints in Inherited Models

When changing a constraint on an inherited model, verify the framework's
attribute replacement and database upgrade behavior. Do not assume that
redeclaring a Python attribute removes an already-installed database constraint:

```python
class ExtendedModel(models.Model):
    _inherit = 'my.model'

    # Override constraint with different check
    _check_qty = models.Constraint(
        'CHECK(quantity >= 0)',
        'Quantity cannot be negative!',
    )
```

---

## Database Indexes

### Field-Level Index

```python
name = fields.Char(index=True)  # Simple btree index
```

### Declarative Index (Odoo 18.1+)

For composite or custom indexes, use `models.Index`:

```python
class MyModel(models.Model):
    _name = 'my.model'

    name = fields.Char()
    code = fields.Char()
    date = fields.Date()

    # Composite index on multiple fields
    _name_code_idx = models.Index('(name, code)')

    # Index with specific method
    _date_idx = models.Index('(date DESC)')
```

> **Warning**: Don't over-index — indexes consume space and impact INSERT/UPDATE/DELETE performance.

---

## Recordsets

### Active Record Interface

```python
# Read field
record.name
record.company_id.name

# Write field
record.name = "Bob"

# Dynamic field access
field = "name"
record[field]
```

### Iteration

```python
def do_operation(self):
    for record in self:
        # record is a single record
        print(record.name)
```

### Record Cache and Prefetching

Iterating a recordset lets Odoo prefetch stored fields in batches and reuse cached values. Query counts depend on the fields, cache and batch size.

```python
partners = self.env['res.partner'].search([])
for partner in partners:
    print(partner.name)
    print(partner.lang)
```

---

## CRUD Operations

### Create

```python
# Single record
record = self.env['model.name'].create({'field': 'value'})

# Multiple records (batch)
records = self.env['model.name'].create([
    {'field': 'value1'},
    {'field': 'value2'},
])
```

### Read

```python
# Browse
record = self.env['model.name'].browse(record_id)
records = self.env['model.name'].browse([id1, id2, id3])

# Read
data = records.read(['field1', 'field2'])
```

### Write

```python
# Single record
record.write({'field': 'value'})

# Multiple records
records.write({'field': 'value'})
```

### Unlink (Delete)

```python
# Single record
record.unlink()

# Multiple records
records.unlink()
```

---

## Search Domains

A search domain is a first-order logical predicate for filtering.

### Domain Condition

```python
# Simple condition
domain = [('name', '=', 'ABC')]

# Multiple conditions
domain = [('name', '=', 'ABC'), ('phone', 'like', '7620')]
```

### Operators

| Operator                             | Description        |
| ------------------------------------ | ------------------ |
| `=`                                  | equals             |
| `!=`                                 | not equals         |
| `>`, `>=`, `<`, `<=`                 | comparison         |
| `=?`                                 | unset or equals    |
| `=like`, `like`, `ilike`, `=ilike`   | pattern matching   |
| `in`, `not in`                       | in list            |
| `child_of`, `parent_of`              | tree traversal     |
| `any`, `any!`, `not any`, `not any!` | relation traversal |

### Logical Operators

```python
# AND (implicit)
domain = [('name', '=', 'ABC'), ('state', '=', 'draft')]

# OR
domain = '|', [('name', '=', 'ABC')], [('name', '=', 'XYZ')]

# NOT
domain = '!', [('state', '=', 'draft')]
```

### Domain Class

Legacy imports from `odoo.osv.expression` are not valid for Odoo 20 migrations. Use `odoo.fields.Domain` or the target source's `odoo.orm.domains.Domain` helpers instead of `from odoo.osv import expression`.

```python
from odoo.fields import Domain

# Create domain
d1 = Domain('name', '=', 'abc')
d2 = Domain('phone', 'like', '7620')

# Combine
d3 = d1 & d2  # AND
d4 = d1 | d2  # OR
d5 = ~d1      # NOT

# Parse from list
domain = Domain([('name', '=', 'abc'), ('phone', 'like', '7620')])

# Serialize to list
domain_list = list(domain)
```

### Search Methods

```python
# Search
records = self.env['model'].search(domain)

# Search with limit
records = self.env['model'].search(domain, limit=10)

# Search with offset
records = self.env['model'].search(domain, offset=20)

# Search with order
records = self.env['model'].search(domain, order='name ASC')

# Search count
count = self.env['model'].search_count(domain)

# Search and read
records = self.env['model'].search_read(domain, ['field1', 'field2'])

# Search and populate the cache for selected fields (Odoo 16.2+)
records = self.env['model'].search_fetch(domain, ['field1', 'field2'])

# Name search
records = self.env['model'].name_search('keyword', operator='ilike')
```

### Grouped Reads

Odoo 20 finalizes the backend `read_group` API:

```python
results = self.env['sale.order'].read_group(
    domain=[('state', '=', 'sale')],
    groupby=['partner_id'],
    aggregates=['amount_total:sum'],
    having=[],
    order='partner_id',
)
```

Here `read_group()` returns `(partner_id, total)` tuples with IDs; `_read_group()` returns partner recordsets instead of IDs. The old `read_group(domain, fields, groupby, lazy=True)` signature is gone. Use `formatted_read_group()` for web-style dictionaries.

---

## Environment

The environment holds:

- Database cursor (`cr`)
- Current user (`user`, `uid`)
- Context (`context`)
- Record cache

### Accessing Environment

```python
# From recordset
env = record.env

# Create new recordset in another model
model = env['another.model']

# Access properties
env.uid         # Current user id
env.user        # Current user recordset
env.company     # Current company
env.companies   # Allowed companies
env.lang        # Current language
```

### Altering Environment

```python
# Change context
records.with_context(lang='fr_FR')

# Change user
records.with_user(user_id)

# Change company
records.with_company(company_id)

# Change environment completely
records.with_env(new_env)

# Sudo (superuser mode)
records.sudo()
```

---

## SQL Execution

### Raw SQL

```python
# Execute query
self.env.cr.execute("SELECT id FROM table WHERE field = %s", (value,))

# Fetch results
results = self.env.cr.fetchall()
row = self.env.cr.fetchone()
```

### SQL Class (Recommended)

```python
from odoo.tools import SQL

# Build query
query = SQL("SELECT id FROM table WHERE field = %s", value)

# Execute
self.env.cr.execute(query)
```

### Flush and Invalidate

Before SQL queries, flush pending data:

```python
# Flush all records of a model
self.env['model'].flush_model(['field1', 'field2'])

# Flush specific recordset
records.flush_recordset(['field1', 'field2'])
```

After SQL modifications, invalidate cache:

```python
# Invalidate all records of a model
self.env['model'].invalidate_model(['field1', 'field2'])

# Invalidate specific recordset
records.invalidate_recordset(['field1', 'field2'])

# Notify field modification
records.modified(['field1', 'field2'])
```

---

## Inheritance

### Classical Inheritance

Create new model from existing one:

```python
class Inheritance1(models.Model):
    _name = 'inheritance.1'
    _description = 'Inheritance One'

    name = fields.Char()

class Inheritance2(models.Model):
    _name = 'inheritance.2'
    _inherit = ['inheritance.1']
    _description = 'Inheritance Two'

    # Inherits name field from inheritance.1
    # Adds new fields/methods
```

### Extension

Extend existing model in-place:

```python
class Extension0(models.Model):
    _name = 'extension.0'
    _description = 'Extension zero'

    name = fields.Char(default="A")

class Extension0(models.Model):
    _inherit = 'extension.0'

    description = fields.Char(default="Extended")
```

### Delegation

Delegate fields to child records:

```python
class Screen(models.Model):
    _name = 'delegation.screen'

    size = fields.Float(string='Screen Size')

class Laptop(models.Model):
    _name = 'delegation.laptop'

    _inherits = {
        'delegation.screen': 'screen_id',
    }

    name = fields.Char(string='Name')
    screen_id = fields.Many2one('delegation.screen', required=True, ondelete="cascade")

# Can access size directly on laptop
laptop.size
```

---

## References

- [Odoo 20 ORM](https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html) · `odoo/orm/models.py`, `odoo/orm/table_objects.py`
