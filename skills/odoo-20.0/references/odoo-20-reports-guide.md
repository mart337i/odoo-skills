# Odoo 20 Reports Guide

Guide for creating QWeb reports in Odoo 20: PDF/HTML reports, templates, and paper formats.

## Table of Contents

- [Report Basics](#report-basics)
- [Report Declaration](#report-declaration)
- [Report Templates](#report-templates)
- [Custom Reports](#custom-reports)
- [Paper Formats](#paper-formats)
- [Translatable Reports](#translatable-reports)
- [Barcodes](#barcodes)

---

## Report Basics

Reports are written in HTML/QWeb. PDF rendering is engine-based in Odoo 20. The wkhtmltopdf implementation lives in `base_report_wkhtmltox`, and engine-specific report types include values such as `qweb-pdf-wkhtmltopdf`.

Reports consist of:

1. A **report action** (`ir.actions.report`)
2. A **QWeb template** for the report content

---

## Report Declaration

Declare the action with `record`. The XML import schema has no report shortcut. The record's `id` identifies the action; `report_name` identifies the template. This example requires `base_report_wkhtmltox`.

```xml
<record id="my_report" model="ir.actions.report">
    <field name="name">My Report</field>
    <field name="model">my.model</field>
    <field name="report_type">qweb-pdf-wkhtmltopdf</field>
    <field name="report_name">my_module.my_template</field>
    <field name="print_report_name">'My Report - %s' % (object.name)</field>
    <field name="binding_model_id" ref="model_my_model"/>
    <field name="paperformat_id" ref="base.paperformat_euro"/>
</record>
```

### Report Fields

| Field               | Description                               |
| ------------------- | ----------------------------------------- |
| `name`              | Display name of the action                |
| `model`             | Model for the report                      |
| `report_type`       | `qweb-pdf`, `qweb-html`, `qweb-text` or an installed engine's type such as `qweb-pdf-wkhtmltopdf` or `qweb-pdf-paper-muncher` |
| `report_name`       | External ID of the QWeb template          |
| `print_report_name` | Python expression for filename            |
| `paperformat_id`    | Paper format                              |
| `binding_model_id`  | Model to show in Print menu               |
| `group_ids`         | Filters the Print menu. For direct rendering, enforce report permissions and record access on the server. |
| `binding_view_types` | Set to `list` for a list-only Print menu binding. Do not rely on `multi` to hide the form entry. |
| `attachment_use`    | Generate once, reprint from stored        |
| `attachment`        | Python expression for attachment          |

Override `_run_pdf_engine()` or `_run_pdf_engine_without_processing()` for engine-specific rendering behavior. Odoo 20 removed the `report_file` field from `ir.actions.report`. Remove it from action XML and use `report_name` for the template.

---

## Report Templates

### Template Variables

The default report context includes:

| Variable            | Description                                   |
| ------------------- | --------------------------------------------- |
| `docs`              | Records for the current report                |
| `doc_ids`           | List of ids for `docs`                        |
| `doc_model`         | Model name for `docs`                         |
| `time`              | Time helpers                                  |
| `user`              | User printing the report                      |
| `res_company`       | Current environment company                   |
| `web_base_url`      | Base URL for webserver                        |
| `context_timestamp` | Function to convert datetime to user timezone |

With a custom report model, return `docs`, `doc_ids` and `doc_model` from `_get_report_values` if the template uses them. Website rendering can supply `website`; backend reports and PDFs cannot assume it exists. Pass it explicitly if needed.

### Minimal Template

For the action above, define `my_module.my_template` in `my_module`. The custom report below shows an alternative body for the same template.

```xml
<template id="my_template">
    <t t-call="web.html_container">
        <t t-foreach="docs" t-as="o">
            <t t-call="web.external_layout">
                <div class="page">
                    <h2 t-field="o.name"/>
                </div>
            </t>
        </t>
    </t>
</template>
```

### External Layout

Calling `web.external_layout` adds default header and footer.

```xml
<t t-call="web.external_layout">
    <div class="page">
        <!-- Your content here -->
    </div>
</t>
```

#### Layout Variants

`web.external_layout` calls the company's chosen layout, falling back to `web.external_layout_standard`. Other variants in `addons/web/views/report_templates.xml` are `web.external_layout_center`, `web.external_layout_dual`, `web.external_layout_lines`, `web.external_layout_compact`, `web.external_layout_folder`, `web.external_layout_wave` and `web.external_layout_bubble`.

---

## Custom Reports

For custom reports, create a report class that overrides `_get_report_values`:

```python
from odoo import models

class MyReport(models.AbstractModel):
    _name = 'report.my_module.my_template'
    _description = 'My Custom Report'

    def _get_report_values(self, docids, data=None):
        docs = self.env['my.model'].browse(docids)

        return {
            'doc_ids': docids,
            'doc_model': 'my.model',
            'docs': docs,
            'data': data,
            'my_custom_value': self._compute_custom(docs),
        }

    def _compute_custom(self, docs):
        # Custom computation
        return sum(doc.amount for doc in docs)
```

Use custom values in template:

```xml
<template id="my_template">
    <t t-call="web.html_container">
        <t t-foreach="docs" t-as="o">
            <t t-call="web.external_layout">
                <div class="page">
                    <h2>My Report</h2>
                    <p>Total: <span t-out="my_custom_value"/></p>
                </div>
            </t>
        </t>
    </t>
</template>
```

---

## Paper Formats

### Built-in Paper Formats

| XML ID                  | Format | Width × height (mm) |
| ----------------------- | ------ | ------------------- |
| `base.paperformat_euro` | A4     | 210 × 297           |
| `base.paperformat_us`   | Letter | 215.9 × 279.4       |

For US Legal (215.9 × 355.6 mm), create a `report.paperformat` with `format` set to `Legal`. Base provides no Legal XML ID. Omit `page_width` and `page_height` for named sizes; nonzero dimensions require `format="custom"`.

### Custom Paper Format

```xml
<record id="paperformat_my_format" model="report.paperformat">
    <field name="name">My Custom Format</field>
    <field name="format">custom</field>
    <field name="page_height">297</field>
    <field name="page_width">210</field>
    <field name="orientation">Portrait</field>
    <field name="margin_top">40</field>
    <field name="margin_bottom">20</field>
    <field name="margin_left">7</field>
    <field name="margin_right">7</field>
    <field name="header_line" eval="False"/>
    <field name="header_spacing">35</field>
    <field name="dpi">90</field>
</record>
```

### Format Attributes

| Attribute        | Description                             |
| ---------------- | --------------------------------------- |
| `format`         | Named size or `custom` for explicit dimensions |
| `page_height`    | Page height in mm                       |
| `page_width`     | Page width in mm                        |
| `orientation`    | Portrait or Landscape                   |
| `margin_top`     | Top margin in mm                        |
| `margin_bottom`  | Bottom margin in mm                     |
| `margin_left`    | Left margin in mm                       |
| `margin_right`   | Right margin in mm                      |
| `header_line`    | Show header line                        |
| `header_spacing` | Header spacing in mm                    |
| `dpi`            | Resolution (default: 90)                |

---

## Translatable Reports

Odoo 20 release notes call out improved report translation review: translated report content can be edited in larger contextual blocks with technical context visible. After editing translations, render the same report in each target language and check pagination, labels, amounts, RTL/LTR layout, and attachment names.

### Two-Template Approach

1. Main template (wrapper)
2. Translatable document template

```xml
<!-- Main template -->
<template id="report_saleorder">
    <t t-call="web.html_container">
        <t t-foreach="docs" t-as="doc">
            <t t-set="doc_lang" t-value="doc.partner_id.lang or user.lang"/>
            <t t-call="my_module.report_saleorder_document" t-lang="doc_lang"/>
        </t>
    </t>
</template>

<!-- Translatable template -->
<template id="report_saleorder_document">
    <t t-set="doc" t-value="doc.with_context(lang=doc_lang)"/>
    <t t-call="web.external_layout">
        <div class="page">
            <div class="row">
                <div class="col-6">
                    <strong>Invoice address:</strong>
                    <div t-field="doc.partner_invoice_id" t-options='{"widget": "contact", "no_marker": True}'/>
                </div>
            </div>
        </div>
    </t>
</template>
```

### Language Attribute

`t-lang` must be on the same node as `t-call`. It translates the called template, not the caller's inline body. For translated field values, use the same language in `with_context` as above. Quote fixed language codes as Python strings, e.g. `t-lang="'fr_FR'"`.

---

## Barcodes

### Embed Barcode

Use `quote_plus` to URL-encode each dynamic query value. XML `&amp;` escapes the separators only.

```xml
<img t-if="o.name" alt="QR code"
     t-att-src="'/report/barcode?barcode_type=QR&amp;value=%s&amp;width=200&amp;height=200' % quote_plus(o.name)"/>
```

### Barcode Controller Parameters

| Parameter       | Values                                           |
| --------------- | ------------------------------------------------ |
| `barcode_type`  | Examples: `QR`, `Code128`, `EAN13`, `EAN8`. Avoid `UPCA` for 12-digit values: Odoo prefixes a zero and can fall back to Code128 with that extra digit. |
| `value`         | Barcode value                                    |
| `width`         | Width in pixels                                  |
| `height`        | Height in pixels                                 |
| `humanreadable` | `1` or `0` (show text below)                     |
| `quiet`         | `1` or `0` (white margins)                        |
| `mask`          | Available QR overlay code                        |
| `barLevel`      | QR error correction: `L` (default), `M`, `Q`, `H` |

### Example

```xml
<div class="page">
    <h2>Product: <span t-field="o.name"/></h2>
    <img t-if="o.barcode"
        t-att-src="'/report/barcode?barcode_type=EAN13&amp;value=%s&amp;width=600&amp;height=100&amp;humanreadable=1' % quote_plus(o.barcode)"
        alt="Barcode"/>
</div>
```

---

## QWeb Tips

### Directives

| Directive   | Description                                           |
| ----------- | ----------------------------------------------------- |
| `t-out`     | Escape and output value (replaces deprecated `t-esc`) |
| `t-att-*`, `t-attf-*` | Dynamic attributes (expression or format string) |
| `t-field`   | Output field value (formatted)                        |
| `t-if`      | Conditional display                                   |
| `t-elif`    | Else if condition                                     |
| `t-else`    | Else condition                                        |
| `t-foreach` | Loop over collection                                  |
| `t-as`      | Variable name for foreach                             |
| `t-set`     | Set variable                                          |
| `t-call`    | Call another template                                 |
| `t-lang`    | Set the called template's language on `t-call`        |

### t-field Options

```xml
<span t-field="o.date" t-options='{"widget": "date"}'/>
<span t-field="o.amount" t-options='{"widget": "monetary", "display_currency": o.currency_id}'/>
<div t-field="o.partner_id" t-options='{"widget": "contact", "no_marker": True}'/>
```

---

## References

- [Odoo 20 QWeb reports](https://www.odoo.com/documentation/20.0/developer/reference/backend/reports.html)
- Reports and barcodes: `odoo/addons/base/models/ir_actions_report.py`, `addons/web/controllers/report.py`
- Paper formats: `odoo/addons/base/models/report_paperformat.py`, `odoo/addons/base/data/report_paperformat_data.xml`
