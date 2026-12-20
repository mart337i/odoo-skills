# Odoo Web Security Checklist

## Route Boundary

- Is `auth` intentional? `public` can run as the shared Public user, `user` includes portal users, and `none` provides no current user and can run without a database. `website=True` is separate.
- For `bearer` where supported, have you checked token ownership, scope and session fallback? In 19/20, `save_session` defaults to `False` for bearer routes; fallback requires an authenticated session and interactive `Sec-Fetch-*` headers. Odoo 19 checks `rpc`; Odoo 20 requires an explicit `bearer_scope`.
- For plain JSON over GET, does `type='http'` return `request.make_json_response(...)`? For JSON-RPC POST, use `type='json'` on 17/18 and `type='jsonrpc'` on 19/20.
- Are methods and route parameters constrained?
- Are authentication failures and missing records indistinguishable where enumeration matters?
- Are redirects restricted to safe local destinations?

## Record Boundary

- Does the current user have access to the model and operation?
- Is ownership, publication, company, or token validation explicit?
- Does the code browse with the current environment before any elevation?
- If `sudo()` is required, is the elevated recordset limited to the validated record and fields?
- Can another user's record be guessed, enumerated, or mutated?

## Input Boundary

- Are IDs, domains, sort fields, filters, and pagination bounded and validated?
- Are uploaded files limited by size, type, name, and storage policy?
- Are external URLs checked against an allowlist or safe scheme policy?
- Is user content parsed with a safe parser rather than `eval()`?

## Output Boundary

- Are text values rendered with escaped output such as `t-out`?
- Is any intentional HTML sanitized and narrowly sourced?
- Are JSON responses limited to fields the caller is allowed to see?
- Are secrets, internal IDs, debug details, and cross-company data excluded?
- Are translations and error messages safe for the output context?

## Browser Boundary

- Are GETs read-only? Unsafe HTTP methods have CSRF checks by default; JSON-RPC does not. Keep form tokens for browser mutations and verify signatures and replay protection for external webhooks.
- Are cookies, tokens, and sensitive values kept out of URLs and logs?
- Are DOM insertion, `innerHTML`, and unsafe client-side URL uses reviewed?
- Are security controls tested with anonymous, portal, internal, and cross-company users?
