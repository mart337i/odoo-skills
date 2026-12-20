# Odoo 20 Data Files Guide

Guide for working with Odoo 20 data files (XML and CSV), records, and shortcuts.

## Table of Contents

- [XML Data Files Structure](#xml-data-files-structure)
- [Record Tag](#record-tag)
- [Field Tag](#field-tag)
- [Delete Tag](#delete-tag)
- [Function Tag](#function-tag)
- [Shortcuts](#shortcuts)
- [CSV Data Files](#csv-data-files)

---

## XML Data Files Structure

The main way to define data in Odoo is via XML data files:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<odoo>
    <!-- Operations such as <record> go here. -->
</odoo>
```

### noupdate Flag

Use `noupdate="1"` to preserve existing `<record>` values on upgrade. For an existing `<menuitem>`, check its stored `ir.model.data.noupdate` flag. If it is false, set it in a pre-migration before loading the menu to preserve customizations.

`noupdate` does not guard `<delete>`: the loader runs deletions on each import. Put one-time cleanup in a migration script.

```xml
<odoo>
    <data noupdate="1">
        <!-- Existing records are not updated on upgrade. -->
    </data>

    <!-- (Re)Loaded at install and update -->
</odoo>
```

---

## Record Tag

`record` - Defines or updates a database record.

### Attributes

| Attribute     | Type   | Required | Description                                                |
| ------------- | ------ | -------- | ---------------------------------------------------------- |
| `model`       | string | Yes      | Name of the model to create/update                         |
| `id`          | string | No\*     | External identifier for this record (strongly recommended) |
| `context`     | dict   | No       | Context to use when creating                               |
| `uid`         | ref    | No       | External ID of the user for this operation                |
| `forcecreate` | bool   | No       | Requires `id`. Checked on update for `noupdate` or another module's XML ID. To keep a deleted local record from being recreated, combine `noupdate="1"` with `forcecreate="False"`. |

\*Required for record updates; recommended for creation

### Example

```xml
<record id="partner_1" model="res.partner">
    <field name="name">Odoo</field>
    <field name="is_company" eval="True"/>
    <field name="customer_rank" eval="1"/>
</record>
```

---

## Field Tag

Each `record` can have `field` tags defining values.

### Attributes

| Attribute | Type   | Description                               |
| --------- | ------ | ----------------------------------------- |
| `name`    | string | **Required**. Name of the field to set    |
| `ref`     | string | External ID to look up and set            |
| `search`  | domain | Search domain, result set as field value  |
| `model`   | string | Search model (defaults to the comodel) or explicit model for `obj` in `eval` |
| `use`     | string | Field to read from `search` results (default: `id`) |
| `file`    | string | Read contents from an add-on path including the module name |
| `eval`    | string | Python expression to evaluate             |
| `type`    | string | Interpret field content (see types below) |

### Value Methods

#### Nothing (False)

```xml
<field name="description"/>
```

#### search

For relational fields, evaluates a domain and sets the result:

```xml
<field name="partner_id" search="[('name', '=', 'Odoo')]"/>
```

Many2one takes the first match. Many2many uses all matches.

#### ref

Look up an external ID:

```xml
<field name="country_id" ref="base.vn"/>
<field name="user_id" ref="base.user_admin"/>
```

#### type

Available types:

| Type            | Description                                            |
| --------------- | ------------------------------------------------------ |
| `xml`, `html`   | Extract children as document, evaluate external IDs    |
| `file`          | Ensure content is valid file path, saves `module,path` |
| `char`          | Set content directly without alterations               |
| `bytes`         | Load binary file content (`file` required)             |
| `base64`        | Base64-encode a binary file (`file` required; deprecated) |
| `int`, `float`  | Convert to number                                      |
| `list`, `tuple` | Contains `value` elements                              |

```xml
<field name="description" type="xml">
    <p>Hello <t t-out="user.name"/></p>
</field>

<field name="image_1920" type="bytes" file="my_module/static/description/icon.png"/>
<field name="web_icon" type="file">static/description/icon.png</field>
```

`file="my_module/..."` reads a file. With `type="file"`, the **value** is a path relative to the current module. The loader checks that path and stores `my_module,static/description/icon.png`. Use inline text for this path; a `file` attribute would read the path from another file.

Odoo 20 supports `type="bytes" file="..."` for binary file data. `type="base64" file="..."` still works but emits migration warnings; use `bytes` for new or migrated XML.

#### eval

Evaluate a Python expression:

```xml
<field name="active" eval="True"/>
<field name="date_today" eval="datetime.now().date()"/>
<field name="partner_id" eval="ref('base.main_partner')"/>
<field name="name" model="res.partner" eval="obj(ref('base.main_partner')).name"/>
```

Evaluation context:

- `datetime` and `DateTime` are the `datetime.datetime` class. Also available: `timedelta`, `relativedelta`, wrapped `time` and a `zoneinfo`-based `pytz` compatibility helper.
- `version` is `release.major_version`; `Command` provides x2many operations.
- `ref(xmlid)` resolves a database ID. `obj` is `env[model].browse` and takes database IDs. For `eval`, set `model` on the evaluating node (`field`, `value` or `function`); a parent record's model is not inherited.

---

## Delete Tag

`delete` - Removes records.

### Attributes

| Attribute | Type   | Required | Description                      |
| --------- | ------ | -------- | -------------------------------- |
| `model`   | string | Yes      | Model in which to delete         |
| `id`      | string | No\*     | External ID of record to remove  |
| `search`  | domain | No\*     | Domain to find records to remove |

\*`odoo/import_xml.rng` requires exactly one of `id` or `search`.

### Examples

```xml
<!-- Delete by external ID -->
<delete model="ir.ui.view" id="my_module.unwanted_view"/>

<!-- Delete by search -->
<delete model="ir.ui.menu" search="[('name', '=', 'Old Menu')]"/>
```

---

## Function Tag

`function` - Calls a method on a model.

### Attributes

| Attribute | Type   | Required | Description             |
| --------- | ------ | -------- | ----------------------- |
| `model`   | string | Yes      | Model to call method on |
| `name`    | string | Yes      | Name of method to call  |

### Parameters

For a record method, the first argument is a list of IDs on the same model. These examples assume your addon defines `res.partner.send_inscription_notice()` and the two partner XML IDs.

```xml
<function model="res.partner" name="send_inscription_notice"
    eval="[[ref('partner_1'), ref('partner_2')]]"/>
```

Alternatively, pass arguments as `<value>` or nested `<function>` elements:

```xml
<function model="res.partner" name="send_inscription_notice">
    <function model="res.partner" name="search"
              eval="[[('id', 'in', [ref('partner_1'), ref('partner_2')]), ('email', '!=', False)]]"/>
</function>
```

Odoo 20 blocks XML function names containing `__` and unsafe attributes. Non-model XML function calls skip falsy record ids, so migration scripts should not depend on falsy placeholder ids being passed through.

---

## Shortcuts

Because some structural models are complex, data files provide shorter alternatives.

### menuitem

Defines an `ir.ui.menu` record with defaults:

| Attribute | Description                                                               |
| --------- | ------------------------------------------------------------------------- |
| `parent`  | Parent menu XML ID; omit when nesting menus directly                     |
| `name`    | Menu name (or get from linked action)                                     |
| `groups`  | Comma-separated external IDs for `res.groups` (prefix `-` removes group)  |
| `action`  | External ID of action to execute                                          |
| `id`      | Required external identifier                                              |
| `sequence` | Integer menu order |
| `active`   | Whether the menu is active (default: True) |
| `web_icon` | Root menus only: `module,path` |

Only a root menu can have both an action and child menus. A slash in `name` does not create a hierarchy.

```xml
<menuitem id="my_module_menu_root" name="My Module" web_icon="my_module,static/description/icon.png"/>
<menuitem id="my_module_menu" name="My Model" parent="my_module_menu_root" action="my_module_action"/>
```

### template

Creates a QWeb view requiring only the `arch` section:

| Attribute    | Description                                    |
| ------------ | ---------------------------------------------- |
| `id`         | Set an explicit XML ID for file-backed templates. Import can fall back to `t-name`, but `--dev=xml` looks up the file node by `id`. |
| `name`       | View name (defaults to the identifier)         |
| `key`        | View key (defaults to the full XML ID)         |
| `inherit_id` | External ID of parent view                     |
| `priority`   | View priority                                  |
| `primary`    | Only `primary="True"` with `inherit_id`       |
| `groups`     | Comma-separated group XML IDs; for extension views put `groups` on elements inside the view instead |
| `active`     | `True` or `False`; updates preserve the existing state |
| `website_id` | Website XML ID (`website` add-on) |
| `track`      | Enable page tracking (`website`) |
| `customize_show` | Show as an optional inherited view (`portal`) |
| `forcecreate`, `context` | Forwarded to the generated record |
| `technical_usage` | Selection value supplied by an installed add-on |

Odoo 20 also accepts specific website snippet attributes such as `data-number-of-elements` and `data-thumb`. Check `odoo/import_xml.rng` for the allowed names.

```xml
<template id="my_template" name="My Template">
    <t t-call="website.layout">
        <div class="oe_structure">
            <h1>My Content</h1>
        </div>
    </t>
</template>
```

### asset

Creates an `ir.asset` record. The schema requires `id`, `name`, `<bundle>` and `<path>`. The bundle accepts an optional `directive` (e.g. `prepend`). Additional `<field>` children pass through to the record.

```xml
<asset id="website_something.some_style_asset" name="Some style asset" active="False">
    <bundle>web.assets_frontend</bundle>
    <path>website_something/static/src/some_style.scss</path>
</asset>
```

---

## CSV Data Files

XML is verbose for bulk creation. CSV files are simpler for same-model records.

### Odoo 20 Access CSV

Security access files use `ir.access` in Odoo 20:

```csv
id,name,model_id,group_id/id,operation,domain
access_my_model_user,my.model user,my.model,base.group_user,cru,"[('create_uid', '=', user.id)]"
access_my_model_manager,my.model manager,my.model,my_module.group_my_module_manager,crud,
```

Use `operation` letters `c`, `r`, `u`, and `d`; do not use older `perm_read`, `perm_write`, `perm_create`, or `perm_unlink` columns in new 20.0 examples.

### Odoo 20 Translatable Imports

Odoo 20 import/export understands translated field columns such as `name@fr_FR`. Export metadata includes whether fields are translatable. Custom import/export code should preserve translation dict/list structures instead of flattening them to one language.

For XLS/XLSX imports, HTML fields can receive HTML-like values after newline or rich-text conversion. Test validators and cleanup hooks with at least one `Html` field containing newlines and rich formatting.

### Structure

- File name: `{model_name}.csv`
- First row: fields to write, special field `id` for external IDs
- Each row: creates a new record

### Example: `res.country.state.csv`

```csv
id,country_id,name,code
state_1_us,country_us,Alabama,AL
state_2_us,country_us,Alaska,AK
state_3_us,country_us,Arizona,AZ
```

### Notes

- First column: external ID for creation/update
- Second column: external ID of country object to link to
- Third column: `name` field value
- Fourth column: `code` field value

---

## References

- [Odoo 20 data files](https://www.odoo.com/documentation/20.0/developer/reference/backend/data.html)
- XML schema and loader: `odoo/import_xml.rng`, `odoo/tools/convert.py`
