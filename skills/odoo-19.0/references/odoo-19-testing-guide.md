# Odoo 19 Testing Guide

Guide for testing Odoo 19: Python unit tests, JS tests, and tours (integration tests).

## Table of Contents
- [Test Types](#test-types)
- [Python Tests](#python-tests)
- [Test Classes](#test-classes)
- [Test Decorators](#test-decorators)
- [Test Selection](#test-selection)
- [JS Tests](#js-tests)
- [Integration Tests (Tours)](#integration-tests-tours)
- [Performance Testing](#performance-testing)

---

## Test Types

Odoo has three kinds of tests:

| Type | Purpose |
|------|---------|
| **Python unit tests** | Test model business logic |
| **JS unit tests** | Test JavaScript code in isolation |
| **Tours** | Integration testing (Python + JS together) |

---

## Python Tests

### Test Structure

Create a `tests` sub-package in your module:

```
your_module/
├── ...
├── tests/
│   ├── __init__.py
│   ├── test_bar.py
│   └── test_foo.py
```

**Important**: Import test modules from `tests/__init__.py`

```python
# tests/__init__.py
from . import test_foo, test_bar
```

### Test Methods

Test methods must start with `test_`:

```python
class TestModelA(TransactionCase):
    def test_some_action(self):
        record = self.env['model.a'].create({'field': 'value'})
        record.some_action()
        self.assertEqual(record.field, expected_value)
```

---

## Test Classes

### TransactionCase

`TransactionCase` opens one transaction per class. Build shared fixtures after `super().setUpClass()`. Each method runs in a savepoint and rolls back to the fixture state. Class cleanup closes the cursor without committing. Never commit or roll back the test cursor yourself.

Method cleanup clears record and registry caches. It does not undo mutations to Python class attributes. For temporary registry models or fields, register `self.addCleanup(self.registry.reset_changes)`.

```python
from odoo.tests import TransactionCase

class TestMyModel(TransactionCase):
    def test_create_record(self):
        partner = self.env['res.partner'].create({'name': 'Test'})
        self.assertRecordValues(partner, [{'name': 'Test', 'active': True}])
```

For expected failures, put only the failing operation inside `with self.assertRaises(ValidationError):`. Odoo rolls back that operation to a nested savepoint. For `AccessError`, it also clears the cache before the check. In 19, `assertRaisesRegex` does not provide this Odoo-specific isolation.

### SingleTransactionCase

There is no per-method savepoint. Writes can leak into later tests; the transaction rolls back only at class cleanup. Prefer `TransactionCase` even for expensive fixtures. `SingleTransactionCase` is removed in 20.

### HttpCase

`HttpCase` extends `TransactionCase`. `url_open` and `make_jsonrpc_request` make HTTP requests without a browser. `browser_js` and its `start_tour` wrapper launch Chrome (headless by default).

```python
from odoo.tests import HttpCase, tagged

@tagged('post_install', '-at_install')
class TestWebsite(HttpCase):
    def test_login_page(self):
        self.authenticate(None, None)  # Bind the anonymous session to the test database.
        response = self.url_open('/web/login', allow_redirects=False)
        self.assertEqual(response.status_code, 200)
        self.assertIn('name="login"', response.text)
```

---

## Test Decorators

### tagged

Add or remove tags from test classes.

```python
from odoo.tests import TransactionCase, tagged

@tagged('-standard', 'nice')
class NiceTest(TransactionCase):
    pass
```

### Default Tags

Odoo base cases default to `standard` and `at_install`. `post_install` is opt-in. Remove `at_install` to run only after all modules are installed:

```python
@tagged('-at_install', 'post_install')
class WebsiteVisitorTests(HttpCase):
    def test_create_visitor(self):
        pass
```

---

## Test Selection

`--test-enable` selects `standard` by default. `--test-tags` enables tests and filters them within the applicable install phase. Comma-separated inclusions are alternatives; any matching exclusion wins. An omitted tag means `standard` on inclusion and any tag on exclusion. With only exclusions, selection starts from `standard`.

Use a disposable database with the target modules installed. The examples below assume a configured database; otherwise add `-d test_db` to each command. Without a database no tests run.

### By Tag

```bash
# Run only nice tests
odoo-bin --test-tags nice

# Run nice and standard tests
odoo-bin --test-tags nice,standard

# Run standard except slow
odoo-bin --test-tags standard,-slow
```

### By Module

```bash
# Standard sale tests
odoo-bin --test-tags /sale

# All sale tests, including nonstandard ones
odoo-bin --test-tags '*/sale'

# Standard sale tests except slow ones
odoo-bin --test-tags '/sale,-slow'

# All stock tests OR slow tests from any module
odoo-bin --test-tags '*/stock,slow'
```

### By Specific Test

```bash
# Standard tests with this method name across modules
odoo-bin --test-tags .test_my_tour

# Narrow to the class and module below
odoo-bin -d test_db -u your_module --test-tags /your_module:TestMyTour.test_my_tour --stop-after-init
```

### Tag Format

```
[+|-][tag][/module][:class][.method]
```

| Prefix | Meaning |
|--------|---------|
| `-` | Exclude matching tests |
| `+` | Include matching tests (implicit) |
| `*` | Match any tag |
| `/module` | Specific module |
| `:class` | Specific class |
| `.method` | Specific method |

---

## Test Utilities

### browse_ref

Browse an external ID:

```python
record = self.browse_ref('base.user_admin')
self.assertEqual(record.login, 'admin')
```

### ref

Get database ID from external ID:

```python
user_id = self.ref('base.user_admin')
```

### Form

Helper for testing form views:

```python
from odoo.tests import Form

with Form(self.env['sale.order']) as form:
    form.partner_id = self.partner
    with form.order_line.new() as line:
        line.product_id = self.product
        line.product_uom_qty = 10

order = form.record  # Successful context exit already saved the form.
self.assertEqual(order.partner_id, self.partner)
```

---

## JS Tests

Use HOOT for new tests. The legacy QUnit suite at `/web/tests/legacy` uses a different bundle.

Register `your_module/static/tests/partner.test.js` in `__manifest__.py`:

```python
'assets': {
    'web.assets_unit_tests': ['your_module/static/tests/partner.test.js'],
},
```

Open `/web/tests` as a logged-in user and filter for the test name. HOOT discovers bundled `.test.js` modules. Register the mock before creating the environment:

```javascript
import { expect, test } from "@odoo/hoot";
import { makeMockEnv, onRpc } from "@web/../tests/web_test_helpers";

test("reads the requested partner name", async () => {
    onRpc("res.partner", "read", ({ args }) => {
        expect(args).toEqual([[7], ["name"]]);
        return [{ id: 7, name: "Ada" }];
    });
    const { services } = await makeMockEnv();
    const [partner] = await services.orm.read("res.partner", [7], ["name"]);
    expect(partner.name).toBe("Ada");
});
```

---

## Integration Tests (Tours)

This desktop tour edits a test partner. Start directly on its form so the test needs no menu or demo data. The field name belongs to the widget wrapper, not the input.

### Tour Structure

```
your_module/
├── static/
│   └── tests/
│       └── tours/
│           └── my_tour.js
├── tests/
│   ├── __init__.py
│   └── test_my_tour.py
└── __manifest__.py
```

### Register Tour (JavaScript)

```javascript
import { registry } from "@web/core/registry";
import { stepUtils } from "@web_tour/tour_utils";

registry.category("web_tour.tours").add("your_module.partner_city", {
    steps: () => [
        {
            trigger: '.o_form_editable .o_field_widget[name="city"] input',
            run: "edit Aarhus",
        },
        ...stepUtils.saveForm(),
        { trigger: '.o_form_saved .o_field_widget[name="city"] input:value(Aarhus)' },
    ],
});
```

### Add to Manifest

Merge these entries into the existing dependencies and assets. Keep tours separate from `web.assets_unit_tests`.

```python
'depends': ['web_tour'],
'assets': {
    'web.assets_tests': [
        'your_module/static/tests/tours/my_tour.js',
    ],
},
```

### Start Tour (Python)

Import `test_my_tour` in `tests/__init__.py` with `from . import test_my_tour`. In `tests/test_my_tour.py`:

```python
from odoo.tests import HttpCase, tagged

@tagged('post_install', '-at_install')
class TestMyTour(HttpCase):
    def test_my_tour(self):
        partner = self.env['res.partner'].create({'name': 'Tour Partner', 'city': 'Odense'})
        url = f'/odoo/res.partner/{partner.id}'
        self.start_tour(url, 'your_module.partner_city', login='admin')
        partner.invalidate_recordset(['city'])
        self.assertEqual(partner.city, 'Aarhus')
```

`saveForm()` clicks Save and waits for completion. The last trigger checks the displayed value. Invalidate the fixture's cached field before checking the browser's write in the test transaction.

### Tour Step Options

| Option | Description |
|--------|-------------|
| `trigger` | Selector/element to run action on |
| `run` | Action to perform (see helpers below) |
| `id` | Step identifier |
| `isActive` | Array of `mobile`, `desktop`, `enterprise`, `community`, `auto`, `manual` or selectors that must match |
| `content` | Tooltip content |
| `tooltipPosition` | `top`, `right`, `bottom`, or `left` |
| `timeout` | Wait time in ms (default: 10000) |
| `debugHelp` | Accepted but omitted from failure reports. Use `content` for visible context. |
| `expectUnloadPage` | Set to `true` for a full page unload |
| `break`, `pause` | Debug only: break before the step or pause after it (`play()` resumes) |

### Run Actions

| Action | Description |
|--------|-------------|
| `click` | Clicks the element |
| `dblclick` | Double-clicks the element |
| `drag_and_drop {target}` | Drags to target |
| `edit {content}` | Clears and fills |
| `editor {content}` | WYSIWYG editor fill |
| `fill {content}` | Fills the element |
| `hover` | Hovers over element |
| `press {content}` | Keyboard input |
| `range {content}` | Range slider value |
| `select {value}` | Select by value |
| `selectByIndex {index}` | Select by index |
| `selectByLabel {label}` | Select by label |
| `check` | Checks checkbox |
| `uncheck` | Unchecks checkbox |
| `clear` | Clears input |
| `goToUrl {url}` | Navigate to a URL; set `expectUnloadPage: true` |
| `canvasNotEmpty {selector}` | Check that a canvas contains drawing data |

### Run Tour from Browser

As admin on a test database, open `/odoo/res.partner/ID?debug=tests` for an editable, disposable partner whose city differs from Aarhus. Replace `ID` with its numeric ID. `?debug=tests` loads `web.assets_tests` but does not start a tour. Once the form loads, use the console:

```javascript
odoo.startTour("your_module.partner_city");
```

The `tour_service` service exposes this helper. The example omits `url` to stay on the fixture form; a registry `url` can redirect the browser. Console runs really save changes. `/odoo?tour=NAME` starts a database-backed `web_tour.tour` in manual mode.

### Debug Tours

Add `watch=True` to the Python `start_tour` call to see Chrome, or `debug=True` for DevTools, debug assets and an initial breakpoint. In the console with DevTools open, use `odoo.startTour("your_module.partner_city", { debug: true })`.

### Onboarding Tours

Onboarding tours are interactive guides for users.

Create `web_tour.tour` record:

```xml
<record id="my_tour" model="web_tour.tour">
    <field name="name">my_tour</field>
    <field name="sequence">10</field>
    <field name="rainbow_man_message">Great job!</field>
</record>
```

Add to manifest:

```python
'data': [
    'data/my_tour.xml',
],
'assets': {
    'web.assets_backend': [
        'your_module/static/src/js/tours/my_tour.js',
    ],
},
```

---

## Performance Testing

### Query Count Testing

Pass the query limit positionally. Exceeding it fails; fewer queries are logged. Invalidate the fields being measured first if a fixture has already populated the record cache.

```python
with self.assertQueryCount(11):
    do_something()
```

### Per-Login Limits

Keyword arguments are login names. Supply a positional fallback for other users:

```python
with self.assertQueryCount(11, admin=9):
    do_something()
```

---

## Running Tests

Select a disposable database in the configuration or add `-d test_db` to each command:

```bash
# Enable tests
odoo-bin --test-enable

# With specific tags
odoo-bin --test-tags post_install

# Specific module
odoo-bin -i my_module --test-enable

# Update and test
odoo-bin -u my_module --test-enable
```

---

## Screenshot and Screencast

When `HttpCase.browser_js` tests fail:

- Screenshot saved to: `/tmp/odoo_tests/{db_name}/screenshots/`

CLI options:

```bash
odoo-bin --screenshots /tmp/screenshots
odoo-bin --screencasts /tmp/screencasts
```

---

## Special Tags Reference

| Tag | Description |
|-----|-------------|
| `standard` | Default tag for BaseCase subclasses |
| `at_install` | Run after module installation (default) |
| `post_install` | Run after all modules installed |
| `-standard` | Remove from default |
| `-at_install` | Don't run at install (use with `post_install`) |

---

## References

- [Odoo 19 testing documentation](https://www.odoo.com/documentation/19.0/developer/reference/backend/testing.html)
- [Test cases](https://github.com/odoo/odoo/blob/19.0/odoo/tests/common.py) · [Tag selector](https://github.com/odoo/odoo/blob/19.0/odoo/tests/tag_selector.py)
- [HOOT helpers](https://github.com/odoo/odoo/blob/19.0/addons/web/static/tests/web_test_helpers.js) · [Tour service](https://github.com/odoo/odoo/blob/19.0/addons/web_tour/static/src/js/tour_service.js) · [Tour steps](https://github.com/odoo/odoo/blob/19.0/addons/web_tour/static/src/tour_utils.js)
