# Odoo Website Patterns

## Controller Discovery

Before adding a route, inspect the nearest standard controller and answer:

1. Which module owns the business flow?
2. Is the route public, portal, or internal?
3. Does it need `type='http'` for pages, forms or plain JSON GET (`request.make_json_response`), or JSON-RPC POST (`type='json'` on 17/18, `type='jsonrpc'` on 19/20)?
4. Which recordset and ownership checks protect the requested resource?
5. Which template, asset bundle, and translation conventions already exist?

Prefer extending a standard controller or calling a model method over duplicating business logic in a controller. `website=True` is independent of authentication. Keep the default CSRF protection on HTTP form submissions; JSON-RPC has no form token check by default.

## Public Page

This example assumes `website_sale`. Use the shop domain for the current site (`request.website` on 19, `request.env.website` on 20) and require publication even for signed-in staff.

```python
from odoo import http
from odoo.fields import Domain
from odoo.http import request


class CatalogController(http.Controller):
    @http.route('/catalog', type='http', auth='public', website=True, methods=['GET'])
    def catalog(self, **kwargs):
        website = request.env.website  # Odoo 20; use request.website on 19
        if not website.has_ecommerce_access():
            return request.redirect('/web/login?redirect=/catalog')
        products = request.env['product.template'].search(
            website.sale_product_domain() & Domain('is_published', '=', True),
            limit=20,
        )
        return request.render('my_module.catalog_page', {
            'products': products,
        })
```

Public routes must only expose records intentionally made public. Do not accept a record ID and call `sudo()` without an explicit publication and ownership policy.

## Portal Record Access

Use the portal user's access and ownership model as the source of truth. A typical flow is:

```python
from werkzeug.exceptions import NotFound

# Inside an auth='user' route with an <int:record_id> parameter.
record = request.env['my.record'].search([
    ('id', '=', record_id),
    ('partner_id', '=', request.env.user.partner_id.id),
], limit=1)
if not record:
    raise NotFound()
```

The exact helper, token flow, and exception should follow the detected Odoo version and nearby standard portal controllers. Do not rely on an ID being difficult to guess.

## Website Assets

Declare only the files needed by the page or client:

```python
'assets': {
    'web.assets_frontend': [
        'my_module/static/src/js/catalog.js',
        'my_module/static/src/scss/catalog.scss',
        'my_module/static/src/xml/catalog.xml',
    ],
},
```

Check bundle choice, dependency order, template loading, debug-assets behavior, and cache invalidation before debugging frontend code.

## Review Checklist

- Route auth and request type match the user flow.
- Inputs are normalized and validated before ORM calls.
- Record access is checked before rendering or mutation.
- Errors do not reveal whether another user's record exists.
- Templates escape user-controlled values and include translations.
- Forms work on mobile and preserve CSRF protection where applicable.
- Controller, access, template, and asset tests cover the behavior seam.
