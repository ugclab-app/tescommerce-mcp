# Security policy

## Reporting a vulnerability

Email **info@tescommerce.com** with the subject "Security". Include the URL or tool name, the steps to reproduce, and what an attacker could reach. Do not test against stores you do not own, and do not read, change, or keep other people's data.

We answer within 3 working days and tell you when the issue is fixed.

## How the connectors are protected

- OAuth 2.1 with PKCE S256 only. Public clients, no client secrets. Redirect URIs must be HTTPS, or http on localhost for native apps.
- Only SHA-256 hashes of authorization codes, access tokens, and refresh tokens are stored. Refresh tokens rotate on every use.
- A connection works only while the person who approved it is still the store owner or an admin.
- Every token is bound to one store and to the permission groups the merchant chose. A tool outside those groups returns an error.
- Bulk edits, campaigns, deleting products, shipping zones and automations, order cancellations, theme publishing, tax and payment settings, and staff access need `confirm: true` in the call. Single edits take effect on the first call. Every tool that changes or deletes existing data carries `destructiveHint: true`.
- HTML from the assistant is sanitized: no scripts, styles, event handlers, or iframes.
- Links the assistant passes for photos are fetched with SSRF protection: public addresses only, redirects checked hop by hop, size limits.
- Requests are rate limited per connection, per IP address, and per store.
- The shopper connector reads only published products and store policies. An order lookup needs the order number and the email or phone used at checkout.

## Supported versions

Both connectors are hosted services. The live version at `api.tescommerce.com` is the only supported version.
