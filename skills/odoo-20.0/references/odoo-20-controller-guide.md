# Odoo 20 Controller Guide

Guide for creating HTTP controllers and routes in Odoo 20.

## Table of Contents

- [Controllers](#controllers)
- [Routes](#routes)
- [Request](#request)
- [Response](#response)
- [Authentication](#authentication)
- [JSON-RPC](#json-rpc)

---

## Controllers

Controllers provide extensibility similar to models, but with a separate mechanism (since database may not be available).

Odoo 20 split HTTP internals into the `odoo/http/` package. Keep custom code on public APIs such as `http.Controller`, `http.route`, `http.request`, and `http.Response`.

Controllers are created by inheriting from `odoo.http.Controller`:

```python
from odoo import http

class MyController(http.Controller):
    @http.route('/some_url', auth='public', methods=['GET'])
    def handler(self):
        return stuff()
```

### Controller Inheritance

To override a controller, inherit from its class and override methods:

```python
class Extension(MyController):
    @http.route()
    def handler(self):
        do_before()
        return super(Extension, self).handler()
```

**Important**:

- Always re-apply `@http.route()` decorator to keep route visible
- Do not rely on omitting the decorator to disable a route. The route builder can warn and reapply it.
- Decorator arguments override previous ones

### Change Authentication

```python
class Restrict(MyController):
    @http.route(auth='user')
    def handler(self):
        return super(Restrict, self).handler()
```

This changes `/some_url` from public to user (requires login).

---

## Routes

### Route Decorator

`@http.route()` defines routing for controller methods.

```python
@http.route('/hello', auth='public', website=True, methods=['GET'])
def hello(self):
    return "Hello World!"
```

### Route Parameters

| Parameter | Description                                    |
| --------- | ---------------------------------------------- |
| `route`   | Route path(s) (string or list)                 |
| `auth`    | Authentication mode (`public`, `user`, `bearer`, `none`) |
| `bearer_scope` | Required for `auth='bearer'` only; must match the API key scope |
| `methods` | Allowed HTTP methods (`GET`, `POST`, etc.)     |
| `type`    | Use `http` or `jsonrpc` for ordinary controllers (`json` is deprecated). The external JSON-2 API uses a separate `json2` dispatcher without a JSON-RPC envelope. |
| `website` | Boolean: bind to current website               |
| `csrf`    | Enabled by default for unsafe `http` methods; disabled by default for `jsonrpc` |
| `save_session` | Defaults to `False` for `bearer`, `True` otherwise |
| `sitemap` | Boolean or sitemap config                      |

### Multiple Routes

```python
@http.route(['/hello', '/bonjour'], auth='public', methods=['GET'])
def hello_bonjour(self):
    return "Hello or Bonjour!"
```

### HTTP Methods

For a plain JSON response to GET, use the HTTP dispatcher. For a JSON-RPC call, accept POST with a JSON-RPC envelope.

```python
@http.route('/api/data', methods=['GET'], auth='user', type='http')
def get_data(self):
    return http.request.make_json_response({'data': 'value'})

@http.route('/api/data', methods=['POST'], auth='user', type='jsonrpc')
def post_data(self):
    return {'data': 'value'}
```

---

## Authentication

### Authentication Types

| Type      | Description                   |
| --------- | ----------------------------- |
| `public`  | Uses the signed-in user or the shared Public user |
| `user`    | Requires an authenticated non-public user; includes portal users |
| `bearer`  | `Authorization: Bearer <token>` runs as the API key owner with the route's `bearer_scope` |
| `none`    | Can run without a database. No current user; a session may still exist. |

`website=True` enables website handling independently of `auth`. Keep `auth='none'` handlers independent of the ORM.

Without a bearer token, fallback requires an authenticated session and `Sec-Fetch-*` headers indicating a user-initiated document navigation from the same origin or no origin. A token conflicting with the session user is rejected. Token authentication disables session saving.

### Examples

```python
# Public route
@http.route('/page', auth='public', methods=['GET'])
def public_page(self):
    return "Everyone can see this"

# User-only route
@http.route('/my-account', auth='user', methods=['GET'])
def user_page(self):
    return "Only logged users can see this"

# No authentication
@http.route('/api/status', auth='none', type='http', methods=['GET'])
def status(self):
    return http.request.make_json_response({'status': 'ok'})
```

### Odoo 20 Website/Portal Notes

- Website URLs support translated/static-page behavior and Unicode normalization improvements. When adding public routes, test each website language and avoid assuming a single ASCII-only URL is canonical.
- Portal cards can be customized and reordered. Prefer existing portal extension points before replacing portal templates wholesale.
- Website forms have stronger field-level limits in standard flows, including file-type, character, email-domain, dynamic date, and property-field behavior. If a custom controller accepts equivalent data, enforce the same limits server-side.
- SEO defaults changed around adaptive images, structured data, sitemap eligibility, and `llms.txt`. Do not hardcode sitemap or meta behavior without checking the target website source.

### Current User

```python
@http.route('/profile', auth='user', methods=['GET'])
def profile(self):
    # Access current user
    user = http.request.env.user
    return http.request.make_json_response({'name': user.name})
```

---

## Request

The request object is automatically set on `odoo.http.request` at the start of each request.

### Request Properties

| Property      | Description                          |
| ------------- | ------------------------------------ |
| `httprequest` | Original Werkzeug request            |
| `env`         | Odoo environment for database-backed requests |
| `db`          | Current database                     |
| `env.uid`     | Current user ID |
| `env.context` | Request context |
| `session`     | Session                              |
| `env.cr`      | Database cursor |
| `env.lang`    | Language code or `None` |
| `registry`    | Model registry                       |

Since 19.0, use `request.env.uid`, `request.env.context` and `request.env.cr` instead of the deprecated `request.uid`, `request.context` and `request.cr`. Use `request.env.lang` for the code. On frontend routes, `http_routing` can set `request.lang` to a `LangData` mapping with attributes such as `.code`, not a `res.lang` recordset.

### Session

```python
@http.route('/my/dismiss-tip', type='http', auth='user', methods=['POST'])
def dismiss_tip(self):
    http.request.session['my_module_tip_dismissed'] = True
    return "OK"
```

---

## Response

### HTTP Response

Return a string for static HTML or a response object for HTTP. Render dynamic HTML with QWeb and escaped `t-out` values.

```python
# HTML response
@http.route('/html', auth='public', type='http', methods=['GET'])
def html_response(self):
    return "<h1>Hello</h1>"
```

### Redirect

```python
@http.route('/old-url', auth='public', methods=['GET'])
def old_url(self):
    return http.request.redirect('/new-url')
```

### File Response

```python
@http.route('/download', auth='user', methods=['GET'])
def download_file(self):
    file_content = b'file data'
    headers = [
        ('Content-Type', 'application/pdf'),
        ('Content-Disposition', 'attachment; filename="file.pdf"'),
    ]
    return http.request.make_response(
        file_content,
        headers
    )
```

---

## JSON-RPC

### JSON-RPC Controller

Send `application/json` with a JSON-RPC 2.0 body and named `params`. The dispatcher wraps the return value in `result`. Keep the model, domain and returned fields under server control.

```python
@http.route('/my/contact', auth='user', type='jsonrpc', methods=['POST'])
def my_contact(self):
    partner = http.request.env.user.partner_id
    return {'name': partner.name}
```

### Call from JavaScript

```javascript
import { rpc } from "@web/core/network/rpc";

async function getContactName() {
    const contact = await rpc("/my/contact", {});
    return contact.name;
}
```

---

## Website Routes

### Website Page

```python
class WebsiteController(http.Controller):
    @http.route('/my-page', auth='public', website=True, methods=['GET'])
    def my_page(self):
        return http.request.render('my_module.my_page_template', {
            'title': 'My Page',
        })
```

### Template

```xml
<template id="my_page_template" name="My Page">
    <t t-call="website.layout">
        <div id="wrap">
            <div class="oe_structure"/>
            <h1 t-out="title"/>
            <div class="oe_structure"/>
        </div>
    </t>
</template>
```

---

## Controllers Best Practices

### Always Return a Value

```python
# BAD: no return
@http.route('/bad', auth='public')
def bad(self):
    pass

# GOOD: return something
@http.route('/good', auth='public')
def good(self):
    return "Response"
```

### Use Proper Authentication

`auth='user'` alone does not authorize access to sensitive records. Use the caller's ORM environment and enforce ownership, company and operation checks before returning data.

### CSRF Protection

HTTP checks CSRF by default except for GET, HEAD, OPTIONS and TRACE. Keep those methods read-only. For the session example above, submit a QWeb form with the session token:

```xml
<form action="/my/dismiss-tip" method="post">
    <input type="hidden" name="csrf_token" t-att-value="request.csrf_token()"/>
    <button type="submit">Dismiss</button>
</form>
```

JSON-RPC POST does not perform the HTTP form token check. Prefer protected HTTP forms for browser mutations. For external webhooks, verify the sender's signature and reject replays before processing any data.

---

## References

- Odoo 20 HTTP source: `odoo/http/routing_map.py`, `odoo/http/dispatcher.py`, `odoo/http/requestlib.py`.
- Authentication and frontend: `odoo/addons/base/models/ir_http.py`, `odoo/addons/base/models/res_users.py`, `addons/http_routing/models/ir_http.py`, `odoo/addons/base/models/res_lang.py`, `addons/web/static/src/core/network/rpc.js`.
