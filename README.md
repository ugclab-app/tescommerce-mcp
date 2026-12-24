# Tescommerce connectors for Claude and other AI assistants

[Tescommerce](https://tescommerce.com) is an online store platform and Merchant of Record. These two remote servers speak the [Model Context Protocol](https://modelcontextprotocol.io) over Streamable HTTP, so Claude, ChatGPT and other MCP clients can work with a Tescommerce store.

| | Merchant connector | Shopper connector |
|---|---|---|
| URL | `https://api.tescommerce.com/mcp` | `https://api.tescommerce.com/mcp/storefront/{store}` |
| Who uses it | Store owner and admins | Anyone shopping at that store |
| Sign-in | OAuth 2.1 with PKCE (S256) | None |
| Tools | 114, by permission group, and 5 prompts | 5, all read-only |
| Guide | [tescommerce.com/developers/claude](https://tescommerce.com/developers/claude) | [tescommerce.com/developers/claude/shoppers](https://tescommerce.com/developers/claude/shoppers) |

`{store}` is the store handle (for example `loom`) or its own domain (for example `shop.example.com`). The merchant turns the shopper connector on in the admin: Settings → Claude.

The full tool list with annotations is in [TOOLS.md](TOOLS.md).

## Connect the merchant connector

**Claude (claude.ai, desktop, mobile):** Customize → Connectors → Add custom connector → paste `https://api.tescommerce.com/mcp` → Connect. Sign in to Tescommerce, pick the store and the permissions to allow, and approve.

**Claude Code:**

```bash
claude mcp add --transport http tescommerce https://api.tescommerce.com/mcp
```

Then run `/mcp` and choose Authenticate.

**Other MCP clients:** point the client at the URL. Without a token the server answers `401` with a `WWW-Authenticate` header that names `/.well-known/oauth-protected-resource/mcp` (RFC 9728). The authorization server metadata is at `/.well-known/oauth-authorization-server` (RFC 8414). Clients can register with dynamic client registration (RFC 7591) or use an HTTPS Client ID Metadata Document as `client_id`.

Only the store owner or an admin can connect. Access tokens last one hour; refresh tokens rotate and last 60 days. Remove a connection at any time in the admin (Settings → Claude) or in the client.

## What the merchant connector can do

- Read the store, products, orders, customers (with permission), stock, reports and analytics
- Add and edit products as drafts, change prices and stock, collections, translations
- Change the theme draft and publish it after the merchant agrees
- Pages, blog, SEO, replies to reviews
- Ship orders, add notes, cancel unpaid orders
- Discounts, sales, email and Telegram campaigns, abandoned cart reminders
- Shipping zones, tax and payment options, domains, team, automations

### What it can send, publish, delete, or change access to

- **Sends:** email and Telegram campaigns, abandoned cart reminders, back-in-stock messages, staff invitations, and emails to a buyer when an order is shipped with a tracking number, an unpaid order is cancelled, a return is answered, or a subscription is cancelled.
- **Publishes:** the theme, products, pages, blog posts, reviews, replies and answers, and the catalog to Meta and TikTok.
- **Deletes:** products (30 days in the trash), shipping zones, automations, home page sections in the theme draft, and what the store wizard created.
- **Payments:** makes payment links for buyers, records cash payments, and turns cash on delivery or pay later on or off. It does not move money.
- **Changes access:** invites staff and changes their roles (store owner only).

Bulk edits, campaigns, deleting products, shipping zones and automations, cancelling orders, publishing the theme, tax and payment settings, and staff access run only when the call has `confirm: true`; without it the tool changes nothing. `confirm` is sent by the assistant, so the merchant should also keep approval prompts on in the client. Other write tools take effect on the first call, for example one product's price, stock or status, a page, a promo code, a shipping rate, or marking an order shipped. Every tool that changes or deletes existing data has `destructiveHint: true`, so clients can ask before running it.

**Not available through the connector:** refunds, store credit and bonus points, payouts, and AI image generation. These are done in the Tescommerce admin.

## Example prompts

Merchant connector:

1. "What sold best last week, and how does it compare with the week before?"
2. "Add a linen apron for 1,900 with sizes S, M, L and 10 of each, as a draft. Use this photo: https://…"
3. "Which products will run out in the next two weeks? Make a list for my supplier."

Shopper connector:

1. "Find a wool scarf under 3,000 in this store."
2. "Does the grey felt slipper come in size 40, and is it in stock?"
3. "Where is my order 1042? My email is …"

## Privacy and terms

- Privacy Policy: https://tescommerce.com/privacy (section "Claude and other AI assistants")
- Merchant Agreement: https://tescommerce.com/terms (section "AI connectors")

The connector receives only the tool name and arguments of each call. It never receives the conversation. Tescommerce does not sell connector data or use it to train AI models.

## Support

- Email: info@tescommerce.com
- Security reports: see [SECURITY.md](SECURITY.md)

## License

The documentation and configuration files in this folder are under the [MIT License](LICENSE). The servers themselves are a hosted service of Tescommerce.
