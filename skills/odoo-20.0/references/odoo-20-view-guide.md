# Odoo 20 View Guide

Guide for creating views in Odoo 20: list, form, search, kanban, calendar, graph, pivot, and QWeb templates.

## Table of Contents

- [View Types](#view-types)
- [List Views](#list-views)
- [Form Views](#form-views)
- [Search Views](#search-views)
- [Kanban Views](#kanban-views)
- [Calendar Views](#calendar-views)
- [Graph Views](#graph-views)
- [Pivot Views](#pivot-views)
- [View Inheritance](#view-inheritance)
- [QWeb Templates](#qweb-templates)

---

## View Types

| Type     | Tag          | Description                    |
| -------- | ------------ | ------------------------------ |
| List     | `<list>`     | Table view (formerly `<tree>`) |
| Form     | `<form>`     | Single record view             |
| Search   | `<search>`   | Search/filter view             |
| Kanban   | `<kanban>`   | Card-based view                |
| Card     | `<card>`     | Reusable card fragment for supported views |
| Calendar | `<calendar>` | Calendar view                  |
| Gantt    | `<gantt>`    | Timeline/scheduling view       |
| Map      | `<map>`      | Geographic view                |
| Graph    | `<graph>`    | Chart view                     |
| Pivot    | `<pivot>`    | Pivot table view               |
| Activity | `<activity>` | Activity view                  |
| QWeb     | `<template>` | HTML/PDF template              |

Use the window action's `name` for the navigation title. Omit root `string` on list, form and search views for this purpose. The list schema marks it deprecated; graph and pivot parsers read it as a title.

### Odoo 20 View Notes

- List and Kanban views support multi-record drag and drop in standard flows. If a module depends on record ordering or stage moves, test multi-select drag/drop, not only single-record moves.
- Odoo 20 adds reusable `card` views. Kanban and calendar popovers can reuse card views through `card_id` where the target RNG exposes it.
- List views support grouped `<column>` nodes and `dialog_size`; validate custom XML against the target 20.0 RNG when using those additions.
- Search filters support `end_date`, with stricter validation that the referenced date fields are valid search fields.
- Calendar and Gantt scheduling can use side panels for unscheduling/scheduling records, and Gantt supports buffer visualization. Verify whether a feature is a declarative view attribute or standard app behavior before documenting XML snippets.
- Map views can expose unlocated records. Custom address domains should account for records with incomplete geocoding data.
- Use Material Symbols rather than Font Awesome classes when adding new Odoo 20 web-client icons, after checking the target template/component convention.

---

## List Views

### Basic List View

```xml
<record id="my_model_view_list" model="ir.ui.view">
    <field name="name">my.model.list</field>
    <field name="model">my.model</field>
    <field name="arch" type="xml">
        <list>
            <field name="name"/>
            <field name="code"/>
            <field name="date"/>
        </list>
    </field>
</record>
```

### List View Options

```xml
<list editable="bottom" multi_edit="1" limit="80">
    <field name="name"/>
    <field name="code"/>
</list>
```

| Option       | Description                        |
| ------------ | ---------------------------------- |
| `editable`   | `top` or `bottom`: inline editing  |
| `multi_edit` | Enable multi-row editing           |
| `limit`      | Default records per page           |
| `create`     | Show create button (default: true) |
| `dialog_size` | Dialog size for forms opened from the list |

Grouped list columns are available in Odoo 20 where supported by the target RNG:

```xml
<list>
    <column string="Main">
        <field name="name"/>
        <field name="code"/>
    </column>
</list>
```

### Decoration

```xml
<list>
    <field name="state" decoration-success="state == 'done'"
                       decoration-warning="state == 'pending'"
                       decoration-danger="state == 'cancelled'"/>
    <field name="name"/>
</list>
```

| Decoration           | Description   |
| -------------------- | ------------- |
| `decoration-success` | Green         |
| `decoration-warning` | Yellow/Orange |
| `decoration-danger`  | Red           |
| `decoration-info`    | Blue          |
| `decoration-muted`   | Grey          |
| `decoration-bf`      | Bold font     |
| `decoration-it`      | Italic font   |

### Optional Fields

```xml
<list>
    <field name="name"/>
    <field name="description" optional="show"/>
    <field name="notes" optional="hide"/>
</list>
```

---

## Form Views

### Basic Form View

```xml
<record id="my_model_view_form" model="ir.ui.view">
    <field name="name">my.model.form</field>
    <field name="model">my.model</field>
    <field name="arch" type="xml">
        <form>
            <sheet>
                <group>
                    <group>
                        <field name="name"/>
                        <field name="code"/>
                    </group>
                    <group>
                        <field name="active"/>
                        <field name="date"/>
                    </group>
                </group>
                <notebook>
                    <page string="Description">
                        <field name="description"/>
                    </page>
                    <page string="Notes">
                        <field name="notes"/>
                    </page>
                </notebook>
            </sheet>
        </form>
    </field>
</record>
```

### Form Attributes

```xml
<form create="false" edit="false" delete="false">
    ...
</form>
```

| Attribute | Description        |
| --------- | ------------------ |
| `create`  | Show create button |
| `edit`    | Show edit button   |
| `delete`  | Show delete button |

### Chatter

For a model that inherits `mail.thread`, place `<chatter/>` after `<sheet>` as a sibling.

```xml
<form>
    <sheet>
        <!-- Form content -->
    </sheet>
    <chatter/>
</form>
```

### Statusbar

Use `invisible` expressions instead of the removed `states` attribute. Include `state` in the view.

```xml
<form>
    <header>
        <button name="action_confirm" string="Confirm" type="object" invisible="state != 'draft'"/>
        <button name="action_done" string="Done" type="object" invisible="state != 'confirmed'"/>
        <field name="state" widget="statusbar"/>
    </header>
    <sheet>
        <!-- Form content -->
    </sheet>
</form>
```

---

## Search Views

### Basic Search View

```xml
<record id="my_model_view_search" model="ir.ui.view">
    <field name="name">my.model.search</field>
    <field name="model">my.model</field>
    <field name="arch" type="xml">
        <search>
            <field name="name"/>
            <field name="code"/>
            <filter string="Active" name="active" domain="[('active','=',True)]"/>
            <separator/>
            <group name="group_by">
                <filter string="State" name="state" context="{'group_by': 'state'}"/>
            </group>
        </search>
    </field>
</record>
```

### Custom Filters

Standard filters require `name`. Search groups allow `name`, but not `expand` or `string`.

```xml
<search>
    <field name="name"/>
    <field name="partner_id"/>

    <!-- Simple filter -->
    <filter string="Active" name="active" domain="[('active','=',True)]"/>

    <!-- Advanced filter -->
    <filter name="my_partners" string="My Partners" domain="[('partner_id.user_id', '=', uid)]"/>

    <!-- Separator -->
    <separator/>

    <!-- Group by -->
    <group name="group_by">
        <filter string="State" name="state" context="{'group_by': 'state'}"/>
        <filter string="Partner" name="partner_id" context="{'group_by': 'partner_id'}"/>
    </group>
</search>
```

Date filters can use `end_date` when both date fields are valid search fields in the target model/view definition.

---

## Kanban Views

### Basic Kanban View

```xml
<record id="my_model_view_kanban" model="ir.ui.view">
    <field name="name">my.model.kanban</field>
    <field name="model">my.model</field>
    <field name="arch" type="xml">
        <kanban default_group_by="state">
            <field name="name"/>
            <field name="state"/>
            <templates>
                <t t-name="card">
                    <div class="oe_kanban_card">
                        <div class="oe_kanban_content">
                            <strong><field name="name"/></strong>
                            <div><field name="state"/></div>
                        </div>
                    </div>
                </t>
            </templates>
        </kanban>
    </field>
</record>
```

### Kanban with Colors

`highlight_color` names an integer field, e.g. `color = fields.Integer()`, not a selection such as priority.

```xml
<kanban default_group_by="state" highlight_color="color">
    <field name="name"/>
    <field name="color"/>
    <field name="state"/>
    <templates>
        <t t-name="card">
            <div class="oe_kanban_card">
                <div class="oe_kanban_content">
                    <field name="name"/>
                </div>
            </div>
        </t>
    </templates>
</kanban>
```

---

## Calendar Views

### Calendar View

```xml
<record id="my_model_view_calendar" model="ir.ui.view">
    <field name="name">my.model.calendar</field>
    <field name="model">my.model</field>
    <field name="arch" type="xml">
        <calendar date_start="date_start" date_stop="date_end">
            <field name="name"/>
            <field name="user_id"/>
        </calendar>
    </field>
</record>
```

| Attribute    | Description                              |
| ------------ | ---------------------------------------- |
| `date_start` | Start date field                         |
| `date_stop`  | End field (`date_end` here); defaults to the start field |
| `color`      | Field for color                          |
| `mode`       | Default view (year, month, week, day)    |
| `schedule`   | Enable scheduling behavior where supported |

Odoo 20 no longer accepts `date_delay`. Put `card_id` on the `<popover>` child, not on `<calendar>`.

---

## Graph Views

### Graph View

```xml
<record id="my_model_view_graph" model="ir.ui.view">
    <field name="name">my.model.graph</field>
    <field name="model">my.model</field>
    <field name="arch" type="xml">
        <graph string="Sales Analysis" type="bar">
            <field name="date" interval="month"/>
            <field name="product_id"/>
            <field name="price_total" type="measure"/>
        </graph>
    </field>
</record>
```

| Attribute | Description          |
| --------- | -------------------- |
| `type`    | `bar`, `pie`, `line` |
| `stacked` | Stack bars           |

---

## Pivot Views

### Pivot View

```xml
<record id="my_model_view_pivot" model="ir.ui.view">
    <field name="name">my.model.pivot</field>
    <field name="model">my.model</field>
    <field name="arch" type="xml">
        <pivot string="Sales Analysis">
            <field name="date" interval="month" type="row"/>
            <field name="product_id" type="col"/>
            <field name="price_total" type="measure"/>
        </pivot>
    </field>
</record>
```

---

## View Inheritance

### Extend View

```xml
<record id="my_model_view_form_inherit" model="ir.ui.view">
    <field name="name">my.model.form.inherit</field>
    <field name="model">my.model</field>
    <field name="inherit_id" ref="my_model_view_form"/>
    <field name="arch" type="xml">
        <xpath expr="//field[@name='name']" position="after">
            <field name="new_field"/>
        </xpath>
    </field>
</record>
```

### Position Options

| Position     | Description       |
| ------------ | ----------------- |
| `inside`     | Inside element    |
| `replace`    | Replace element   |
| `before`     | Before element    |
| `after`      | After element     |
| `attributes` | Modify attributes |

### Example: Add Field

```xml
<xpath expr="//field[@name='name']" position="after">
    <field name="new_field"/>
</xpath>
```

### Example: Replace Field

```xml
<xpath expr="//field[@name='name']" position="replace">
    <field name="name" widget="char" required="1"/>
</xpath>
```

### Example: Modify Attributes

```xml
<xpath expr="//field[@name='name']" position="attributes">
    <attribute name="required">True</attribute>
</xpath>
```

---

## QWeb Templates

### Basic Template

```xml
<template id="my_template" name="My Template">
    <div class="my-class">
        <h1>Hello World</h1>
    </div>
</template>
```

### Template Inheritance

```xml
<template id="my_template_inherit" inherit_id="my_template" name="My Template Inherit">
    <xpath expr="//div[@class='my-class']" position="inside">
        <p>This is inherited content</p>
    </xpath>
</template>
```

### QWeb Directives

| Directive   | Description                                     |
| ----------- | ----------------------------------------------- |
| `t-out`     | Escape and output (replaces deprecated `t-esc`) |
| `t-field`   | Output formatted field                          |
| `t-if`      | Conditional                                     |
| `t-elif`    | Else if                                         |
| `t-else`    | Else                                            |
| `t-foreach` | Loop                                            |
| `t-as`      | Loop variable                                   |
| `t-set`     | Set variable                                    |
| `t-call`    | Call template                                   |
| `t-att-*`   | Set attribute                                   |

---

## References

- [Odoo 20 view architectures](https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html)
- View schemas: `odoo/addons/base/rng/`; client parsers: `addons/web/static/src/views/`
