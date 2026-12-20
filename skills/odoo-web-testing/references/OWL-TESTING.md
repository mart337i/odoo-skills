# OWL Testing Patterns

Use this reference for Odoo JavaScript and OWL tests. Test utility imports,
service mocks, registry helpers, and asset bundles are version-sensitive; copy
the shape of an existing test in the target Odoo source first.

## Choose The Seam

- Component rendering and state transitions: JavaScript component test.
- Service, registry, or field-widget integration: JavaScript integration test.
- Asset/template loading and navigation: browser tour or `HttpCase` flow.
- Business rules and access rights: ORM/security test, not a frontend mock.
- Public or portal behavior: combine browser/HTTP testing with the access matrix.

## Test Runner And Discovery

- **17:** use QUnit and `web.qunit_suite_tests`. Follow the [17.0 web manifest](https://github.com/odoo/odoo/blob/17.0/addons/web/__manifest__.py) and neighboring tests for helpers.
- **18+:** use HOOT (`@odoo/hoot`). Register `.test.js` files in `web.assets_unit_tests` and open `/web/tests` while logged in. Filter by test name. In 19, `/web/tests/legacy` is a separate QUnit suite; it is gone in 20.

For `my_module/static/tests/partner_label.test.js`, merge this into `__manifest__.py`:

```python
'assets': {
    'web.assets_unit_tests': ['my_module/static/tests/partner_label.test.js'],
},
```

## Component Test With An ORM Mock

In 18–19, register `onRpc` before mounting. `mountWithCleanup` starts the test environment and handles teardown. The component calls the ORM service, so both the request and its rendered result are observable.

```javascript
import { expect, test } from "@odoo/hoot";
import { Component, onWillStart, xml } from "@odoo/owl";
import { mountWithCleanup, onRpc } from "@web/../tests/web_test_helpers";
import { useService } from "@web/core/utils/hooks";

class PartnerLabel extends Component {
    static props = {};
    static template = xml`<span class="o_partner_label" t-out="this.name"/>`;
    setup() {
        const orm = useService("orm");
        onWillStart(async () => {
            const [partner] = await orm.read("res.partner", [7], ["name"]);
            this.name = partner.name;
        });
    }
}

test("renders the requested partner name", async () => {
    onRpc("res.partner", "read", ({ args }) => {
        expect(args).toEqual([[7], ["name"]]);
        return [{ id: 7, name: "Ada" }];
    });
    await mountWithCleanup(PartnerLabel);
    expect(".o_partner_label").toHaveText("Ada");
});
```

For a native **20** component, omit `static props = {}`, import `usePlugin` from `@odoo/owl` and `ORM` from `@web/core/orm_plugin`, and replace `useService("orm")` with `usePlugin(ORM)`. Keep the same RPC mock and assertions.

For tests without a mounted component, compare [19.0 environment helpers](https://github.com/odoo/odoo/blob/19.0/addons/web/static/tests/_framework/env_test_helpers.js) (`makeMockEnv`, `getService("orm")`) with [20.0 app helpers](https://github.com/odoo/odoo/blob/20.0/addons/web/static/tests/_framework/app_test_helpers.js) (`makeTestApp`, `getService(ORM)`). String keys in 20 access compatibility services, not plugins by class.

## State Cases

For data-loading components, cover:

- Loading state before the request resolves.
- Successful data state.
- Empty result state.
- Request failure and visible recovery action.
- Retry behavior.
- Response arriving after unmount or cancellation.

For field widgets, also cover readonly mode, empty values, invalid options, and
the exact `record.update()` payload.

## Registry And Asset Tests

- Verify the component, service, action, or field widget is registered under the expected key.
- Verify the XML template is included in the bundle used by the test.
- Verify the manifest asset path matches the actual file path.
- Use a browser/tour test when the failure could only be detected after real asset loading.

## Browser Boundary

Use stable semantic selectors and user-visible assertions. Avoid generated IDs,
implementation-only CSS classes, arbitrary sleeps, and assertions on minified
asset filenames. For portal/public flows, test anonymous, owning, non-owning,
internal, and cross-company users as applicable.

## Test Review Checklist

- [ ] Test helpers match the target Odoo version.
- [ ] Services and RPC are mocked at the boundary.
- [ ] Async work is awaited and cancellation is covered.
- [ ] Loading, success, empty, and error states are covered.
- [ ] Registry and template loading are verified.
- [ ] Browser tests cover the real asset/template seam where needed.
- [ ] Tests assert behavior rather than DOM implementation details.
