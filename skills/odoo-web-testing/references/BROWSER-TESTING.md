# Odoo Browser Testing

## HTTP Controller Tests

Use `HttpCase`. In 19–20, `url_open` and `make_jsonrpc_request` do not launch Chrome. For a route that returns 404 for another user's record, create a portal fixture with a known test password and authenticate before checking ownership:

```python
def test_portal_user_sees_only_owned_record(self):
    self.authenticate(self.portal_user.login, self.portal_password)
    response = self.url_open(f'/my/records/{self.record.id}', allow_redirects=False)
    self.assertEqual(response.status_code, 200)
    self.assertIn(self.record.name.encode(), response.content)

    other_response = self.url_open(f'/my/records/{self.other_record.id}', allow_redirects=False)
    self.assertEqual(other_response.status_code, 404)
```

Use the actual login and request helpers for the target Odoo version. Do not use an elevated environment in the assertion path when the purpose is access testing.

## Browser and Tour Tests

Use a browser test when the behavior depends on:

- Asset bundle registration or template loading.
- Form validation and submission.
- Navigation, dialogs, menus, or responsive behavior.
- OWL state updates, services, registries, or asynchronous RPC.
- The final rendered result rather than a controller return value.

Prefer stable semantic selectors and user-visible assertions. Avoid selectors tied to generated IDs or unrelated CSS structure.

For a complete partner edit and save, see the [19 tour](../../odoo-19.0/references/odoo-19-testing-guide.md#integration-tests-tours) or [20 tour](../../odoo-20.0/references/odoo-20-testing-guide.md#integration-tests-tours).

- Register JS in `web_tour.tours` and include it in `web.assets_tests`. Import the Python test in `tests/__init__.py`. `HttpCase.start_tour` wraps `browser_js` and launches Chrome. Pass the fixture URL and login. Wait for save completion, then invalidate affected fixture fields and assert the stored values in Python.
- For a console run, load the starting page with `?debug=tests`, then call `odoo.startTour("your_module.partner_city")` on the test partner form. The query parameter loads assets only. In 19 the tour service provides the helper; in 20 a compatibility service delegates to `TourPlugin`.

## Access Matrix

For web-facing data, build a small matrix:

| Actor | Expected result |
| --- | --- |
| Anonymous visitor | Public content only |
| Owning portal user | Own records and allowed actions |
| Other portal user | No access to the record |
| Internal user | Access governed by ACL/rules |
| User in another company | No unintended cross-company access |

## Failure Diagnosis

When a browser test fails, separate these causes:

1. Route/authentication mismatch.
2. ORM access or record-rule failure.
3. Template inheritance or QWeb rendering failure.
4. Missing or misordered assets.
5. Client-side state, service, or asynchronous behavior.

Capture the failing URL, user identity, response status, browser console errors, asset mode, and relevant server log before changing code.

For an OWL-specific diagnosis tree, see
`../../odoo-owl/OWL-DEBUGGING.md`.
