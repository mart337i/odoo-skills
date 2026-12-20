# Odoo 20 Translation Guide

Guide for adding translations and localization in Odoo 20: Python, JavaScript, and QWeb templates.

## Table of Contents

- [Translation Overview](#translation-overview)
- [Python Translations](#python-translations)
- [JavaScript Translations](#javascript-translations)
- [QWeb Translations](#qweb-translations)
- [Translated Fields](#translated-fields)
- [Export/Import](#exportimport)
- [Odoo 20 Translation UI](#odoo-20-translation-ui)
- [Languages](#languages)

---

## Translation Overview

Odoo supports multi-language through:

- Python `_()` function
- JavaScript `_t()` function
- Translatable fields
- QWeb translation mechanisms

### Supported File Formats

| Format | Use                           |
| ------ | ----------------------------- |
| `.po`  | Portable Object (import/export) |
| `.pot` | Empty template (export only) |
| `.csv` | Translation rows (import/export) |
| `.tgz` | PO/POT archive (export only) |

Odoo 20 also offers [Translation Mode](#odoo-20-translation-ui) for interactive Weblate reviews on test databases.

---

## Python Translations

### Basic Translation

In model methods, prefer `self.env._()` to translate immediately in the environment's language. `from odoo import _` also translates immediately but infers the language from the caller.

```python
def my_method(self):
    return self.env._("Hello World")
```

### Translation with Parameters

```python
message = self.env._("Hello %s", name)
message = self.env._("Hello %(name)s", name=name)
```

### Lazy Translation

For module-level constants, defer translation until an environment is available:

```python
from odoo.tools.translate import LazyTranslate

_lt = LazyTranslate(__name__)
ERROR_MESSAGE = _lt("Error occurred")

def my_method(self):
    return {'error': self.env._(ERROR_MESSAGE)}
```

### Multi-Line Translation

```python
message = self.env._(
    "This is a long message "
    "that spans multiple lines"
)
```

### Translation Context

Odoo looks up a literal source string within the caller's module. Keyword arguments supply placeholder values, not translation context. Use distinct wording for different meanings.

---

## JavaScript Translations

Pass a literal to `_t()` so the extractor can find it. Supply dynamic values separately.

### Basic Translation

```javascript
import { _t } from "@web/core/l10n/translation";

const message = _t("Hello World");
```

### Translation with Parameters

```javascript
const message = _t("Hello %(name)s", { name: "John" });
```

### Lazy Translation

Before translations load, `_t()` returns a `LazyTranslatedString`. Avoid early string conversion. A getter can translate at the point of use:

```javascript
import { _t } from "@web/core/l10n/translation";

class MyClass {
  get errorMessage() {
    return _t("Error occurred");
  }
}
```

---

## QWeb Translations

### Translate Static Text

```xml
<template id="my_template">
    <h1>Hello World</h1>
</template>
```

### Translate Formatted Text

Server QWeb extracts static text and attributes such as `t-valuef.translate`, not literals inside `t-out` expressions. Use `t-translation="off"` to exclude static text.

```xml
<template id="my_template">
    <t t-set="greeting" t-valuef.translate="Hello {{ record.name }}"/>
    <h1 t-out="greeting"/>
</template>
```

### Translate Field Content

```xml
<template id="my_template">
    <span t-field="record.name"/>
</template>
```

### Translate Template Content

```xml
<template id="my_template">
    <div>
        <p>This content is translatable</p>
    </div>
</template>
```

---

## Translated Fields

### Define Translated Field

```python
name = fields.Char(translate=True)
description = fields.Text(translate=True)
```

### Translation Options

`translate=True` translates a whole `Char` or `Text` value (`model` entries). With default sanitization, `fields.Html(translate=True)` automatically uses `html_translate` to extract individual terms (`model_terms` entries). The explicit equivalent is:

```python
from odoo.tools.translate import html_translate

notes = fields.Html(translate=html_translate)
```

### Read Translated Field

```python
# Record is fetched in user's language
record = self.env['my.model'].browse(record_id)
print(record.name)  # Translated name
```

### Read in Specific Language

```python
# Read in French
record_fr = record.with_context(lang='fr_FR')
print(record_fr.name)  # French name
```

---

## Export/Import

### Export Translations

Export an installed module. Language-specific exports and CLI imports require an active language (see [Languages](#languages)).

```bash
odoo-bin i18n export my_module -d mydb -o my_module.pot
odoo-bin i18n export my_module -d mydb -l fr -o fr.po
```

Without `-o`, Odoo writes each module's `i18n/<module>.pot` by default or `i18n/<iso_code>.po` for a selected language. `-o` combines modules into one file for one language.

**Developer mode:** Settings → Translations → Import / Export → Export Translation. Choose a language or New Language (empty template), format and scope (Module or Model).

### Import Translations

```bash
odoo-bin i18n import /path/to/fr.po -d mydb -l fr
```

CLI import accepts `.po` and `.csv` and preserves existing translations by default. Add `--overwrite` to replace eligible values. Existing translations on `noupdate` records remain protected.

**Developer mode:** Settings → Translations → Import / Export → Import Translation. Enter the language name and code (`fr_FR`), attach the file and review **Overwrite Existing Terms** (on by default). The wizard can activate or create the language.

### Update Translations

For a module update, `--i18n-overwrite` requires `-u` and respects `noupdate`. Omit it to preserve existing terms.

```bash
odoo-bin -d mydb -u my_module --i18n-overwrite --stop-after-init
```

**Python and JavaScript:** Database imports process `model` and `model_terms` rows and skip `code`, even with overwrite. Keep code translations in the addon's `i18n/fr.po` with the exported `odoo-python` or `odoo-javascript` comments. Odoo caches these terms from PO files. Restart workers after changes and reload the browser for JavaScript.

**Website JavaScript:** Website pages load a subset of backend translations. If your addon is missing, extend the `ir.http` class method `_get_translation_frontend_modules_name()` and return `super()._get_translation_frontend_modules_name() + ['my_module']`.

### Multilingual Field Import/Export

Odoo 20 can import multilingual values for translatable text fields through Excel or CSV and export translatable fields per language with their ISO language code. Headers can include language suffixes such as `name@fr_FR`. Use this for customer-owned content or one-off content migration, but keep module translations in `.po` files when they belong to source control.

When testing multilingual import/export:

- Include at least one `Char`, `Text`, or `Html` field with `translate=True`.
- Verify generated import/export metadata marks translatable fields correctly.
- Verify the fallback language value and one translated value after import.
- Export the same records and confirm the language code is preserved in headers such as `name@fr_FR`.
- Preserve translation dict/list structures in custom import/export code instead of converting them to a single string.
- For XLS/XLSX import of `Html` fields, test newline and rich-text values because Odoo 20 may convert them to HTML-like content before validation hooks run.

---

## Odoo 20 Translation UI

- Install `test_translation_mode` only on a test database with multiple languages. It inserts invisible metadata in translated strings.
- Activate translation mode from the command palette and use the contextual UI for text and HTML fields.
- Use the translation wizard for business records with translatable text/HTML content.
- For QWeb reports, prefer block-level review that keeps technical context visible; then render the report in each target language to catch layout regressions.

---

## Languages

### Install Language

```bash
odoo-bin i18n loadlang -d mydb -l fr
```

`loadlang` and the Python helper below use `base.language.install` to activate the language and load installed modules' terms. The wizard defaults to `overwrite=True`, so reloading can replace custom translations.

```python
from odoo.tools.translate import load_language

load_language(self.env.cr, 'fr_FR')
```

For activation alone, `self.env['res.lang']._activate_lang('fr_FR')` enables an existing language without loading terms. `_activate_and_install_lang('fr_FR')` loads terms only when reactivating an inactive language.

### Available Languages

```python
languages = self.env['res.lang'].search([])
for lang in languages:
    print(lang.code, lang.name)
```

### Get User Language

```python
user_lang = self.env.user.lang
context_lang = self.env.context.get('lang', 'en_US')
```

---

## Translation Best Practices

### Always Use Translation Functions

```python
# GOOD
message = self.env._("Hello World")

# BAD
message = "Hello World"
```

### Use Parameters for Dynamic Content

```python
# GOOD
message = self.env._("Hello %(name)s", name=name)

# BAD
message = self.env._("Hello ") + name
```

### Provide Context When Needed

```python
# GOOD (specific action)
message = self.env._("Cancel refund")

# BAD (ambiguous)
message = self.env._("Cancel")
```

### Don't Concatenate Translations

```python
# BAD
message = self.env._("Hello ") + name + self.env._("!")

# GOOD
message = self.env._("Hello %(name)s!", name=name)
```

---

## Common Translation Terms

| English | French      | German     | Spanish  |
| ------- | ----------- | ---------- | -------- |
| Save    | Enregistrer | Speichern  | Guardar  |
| Cancel  | Annuler     | Abbrechen  | Cancelar |
| Delete  | Supprimer   | Löschen    | Eliminar |
| Edit    | Modifier    | Bearbeiten | Editar   |
| Create  | Créer       | Erstellen  | Crear    |
| Search  | Rechercher  | Suchen     | Buscar   |

---

## References

- [Odoo 20 translations](https://www.odoo.com/documentation/20.0/developer/howtos/translations.html)
- Source: `odoo/cli/i18n.py`, `odoo/tools/translate.py`, `odoo/addons/base/models/res_lang.py`, `addons/web/static/src/core/l10n/translation.js`
- GNU gettext documentation
