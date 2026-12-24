# Tools

Generated from the server's tool list. Every tool has a `title` and a `readOnlyHint` or `destructiveHint` annotation; tools that reach people or services outside the store also set `openWorldHint`.

## Merchant connector (`https://api.tescommerce.com/mcp`)

114 tools. The merchant chooses which permission groups (scopes) to allow when connecting; a tool appears only when its scope is allowed.

| Tool | Title | Scope | Kind |
|---|---|---|---|
| `get_store` | Get store | `store:read` | read-only |
| `get_theme` | Get theme design | `store:read` | read-only |
| `get_home_section` | Get home page section | `store:read` | read-only |
| `update_theme` | Change theme design | `theme:write` | write, destructive |
| `update_menu` | Change site menu | `theme:write` | write, destructive |
| `update_home_section` | Change home page section | `theme:write` | write, destructive |
| `publish_theme` | Publish theme | `theme:write` | write, destructive |
| `list_products` | List products | `store:read` | read-only |
| `get_product` | Get product | `store:read` | read-only |
| `update_product_text` | Change product text | `products:write` | write, destructive |
| `list_pages` | List pages | `store:read` | read-only |
| `get_page` | Get page | `store:read` | read-only |
| `create_page` | Create page | `content:write` | write |
| `update_page` | Change page | `content:write` | write, destructive |
| `update_store_seo` | Change store SEO | `content:write` | write, destructive |
| `list_recent_orders` | List recent orders | `store:read` | read-only |
| `list_collections` | List collections | `store:read` | read-only |
| `create_product` | Create product | `products:write` | write |
| `update_product` | Update product | `products:write` | write, destructive |
| `set_inventory` | Set stock | `products:write` | write, destructive |
| `add_product_images` | Add product photos | `products:write` | write |
| `archive_product` | Archive product | `products:write` | write, destructive |
| `delete_product` | Delete product | `products:write` | write, destructive |
| `get_order` | Get order | `store:read` | read-only |
| `ship_order` | Mark order shipped | `orders:write` | write, destructive |
| `add_order_note` | Add order note | `orders:write` | write |
| `cancel_order` | Cancel unpaid order | `orders:write` | write, destructive |
| `get_sales_report` | Sales report | `store:read` | read-only |
| `list_low_stock` | Low stock | `store:read` | read-only |
| `search_customers` | Find customers | `customers:read` | read-only |
| `get_customer` | Get customer | `customers:read` | read-only |
| `create_draft_order` | Create order for a buyer | `orders:write` | write |
| `create_payment_link` | Payment link for an order | `orders:write` | write, destructive |
| `mark_order_paid` | Record cash payment | `orders:write` | write, destructive |
| `list_returns` | List returns | `store:read` | read-only |
| `update_return` | Approve, decline or receive a return | `orders:write` | write, destructive |
| `list_discounts` | List discounts | `store:read` | read-only |
| `create_discount_code` | Create promo code | `marketing:write` | write |
| `update_discount_code` | Change promo code | `marketing:write` | write, destructive |
| `create_sale` | Create automatic sale | `marketing:write` | write |
| `end_sale` | Turn off sale | `marketing:write` | write, destructive |
| `create_collection` | Create collection | `products:write` | write |
| `update_collection` | Change collection | `products:write` | write, destructive |
| `bulk_change_prices` | Change prices in bulk | `products:write` | write, destructive |
| `bulk_update_products` | Update products in bulk | `products:write` | write, destructive |
| `set_product_translation` | Save product translation | `products:write` | write, destructive |
| `create_telegram_campaign` | Telegram campaign | `marketing:write` | write, destructive |
| `create_email_campaign` | Email campaign | `marketing:write` | write, destructive |
| `get_checkout_settings` | Shipping, tax and payment settings | `store:read` | read-only |
| `create_shipping_zone` | Create shipping zone | `settings:write` | write |
| `update_shipping_zone` | Change shipping zone | `settings:write` | write, destructive |
| `set_shipping_rate` | Add or change shipping rate | `settings:write` | write, destructive |
| `delete_shipping_zone` | Delete shipping zone | `settings:write` | write, destructive |
| `update_tax_settings` | Change tax settings | `settings:write` | write, destructive |
| `update_payment_options` | Change payment options | `settings:write` | write, destructive |
| `list_customer_segments` | Customer segments and tags | `customers:read` | read-only |
| `tag_customers` | Tag customers | `customers:write` | write, destructive |
| `add_customer_note` | Add customer note | `customers:write` | write |
| `list_customer_notes` | Customer notes | `customers:read` | read-only |
| `export_customers` | Export customers | `customers:read` | read-only |
| `get_sales_channels` | Sales channels | `store:read` | read-only |
| `push_catalog_to_channels` | Send catalog to Meta and TikTok | `marketing:write` | write, destructive |
| `sync_marketplace` | Sync marketplace | `marketing:write` | write, destructive |
| `list_team` | Team | `store:read` | read-only |
| `invite_staff` | Invite staff member | `team:write` | write, destructive |
| `set_staff_access` | Change staff role | `team:write` | write, destructive |
| `get_activity_log` | Activity log | `store:read` | read-only |
| `list_domains` | Domains | `store:read` | read-only |
| `connect_domain` | Connect domain | `settings:write` | write |
| `check_domain_dns` | Check domain DNS | `settings:write` | write |
| `get_payouts` | Balance and payouts | `finance:read` | read-only |
| `list_automations` | Automations | `store:read` | read-only |
| `create_automation` | Create automation | `automations:write` | write |
| `update_automation` | Change automation | `automations:write` | write, destructive |
| `delete_automation` | Delete automation | `automations:write` | write, destructive |
| `test_automation` | Test automation | `automations:write` | write |
| `list_reviews` | List reviews | `store:read` | read-only |
| `reply_to_review` | Reply to a review | `content:write` | write, destructive |
| `set_review_status` | Publish or hide a review | `content:write` | write, destructive |
| `get_abandoned_cart_report` | Abandoned cart report | `store:read` | read-only |
| `get_abandoned_cart_settings` | Abandoned cart reminder settings | `store:read` | read-only |
| `update_abandoned_cart_settings` | Set up abandoned cart reminders | `marketing:write` | write, destructive |
| `list_abandoned_carts` | List abandoned carts | `customers:read` | read-only |
| `send_cart_reminder` | Send a cart reminder now | `marketing:write` | write, destructive |
| `start_store_wizard` | Draft a store from a description | `products:write` | write |
| `get_store_wizard` | Get store wizard draft | `store:read` | read-only |
| `apply_store_wizard` | Create the drafted store | `products:write` | write, destructive |
| `cancel_store_wizard` | Drop a store wizard preview | `products:write` | write, destructive |
| `undo_store_wizard` | Undo the store wizard | `products:write` | write, destructive |
| `add_home_section` | Add a home page section | `theme:write` | write |
| `move_home_section` | Move a home page section | `theme:write` | write, destructive |
| `remove_home_section` | Remove a home page section | `theme:write` | write, destructive |
| `create_blog_post` | Write a blog post | `content:write` | write |
| `list_product_images` | Product photos | `store:read` | read-only |
| `get_cohorts` | Customer cohorts | `store:read` | read-only |
| `get_customer_ltv` | Customer lifetime value | `store:read` | read-only |
| `get_conversion_funnel` | Conversion funnel | `store:read` | read-only |
| `compare_periods` | Compare two periods | `store:read` | read-only |
| `explain_sales_change` | Why sales changed | `store:read` | read-only |
| `list_warehouses` | Warehouses | `store:read` | read-only |
| `list_incoming_stock` | Incoming deliveries | `store:read` | read-only |
| `receive_stock` | Receive a delivery | `products:write` | write, destructive |
| `transfer_stock` | Move stock between warehouses | `products:write` | write, destructive |
| `receive_transfer` | Receive a transfer | `products:write` | write, destructive |
| `forecast_stock` | When stock runs out | `store:read` | read-only |
| `create_product_from_photo` | Create product from a photo | `products:write` | write |
| `list_gift_cards` | Gift cards and balances | `store:read` | read-only |
| `create_bundle` | Create product set | `products:write` | write |
| `list_waiting_buyers` | Pre-orders and back-in-stock requests | `store:read` | read-only |
| `notify_back_in_stock` | Tell waiting buyers it is back | `marketing:write` | write, destructive |
| `list_subscriptions` | Product subscriptions and MRR | `store:read` | read-only |
| `update_subscription` | Pause, resume or cancel a subscription | `orders:write` | write, destructive |
| `list_product_questions` | Buyer questions about products | `store:read` | read-only |
| `answer_product_question` | Answer a buyer question | `content:write` | write, destructive |

Not available through the connector: refunds (including refunds of returns), issuing gift cards, store credit and bonus points, payouts, and AI image generation. Merchants do those in the Tescommerce admin.

### Prompts

Ready-made requests that Claude shows as buttons. Titles follow the store's language (Russian for ru, ky, kk and uz stores).

| Prompt | Title | Arguments |
|---|---|---|
| `morning_report` | Morning report / Утренний отчёт | none |
| `prepare_sale` | Prepare a sale / Подготовь распродажу | `discount`, `until`, `products` (all optional) |
| `review_feedback` | Go through reviews / Разбери отзывы | `product` (optional) |
| `answer_buyer_questions` | Answer buyer questions / Ответь на вопросы покупателей | none |
| `order_from_chat` | Order from a chat / Заказ из переписки | `request` (required) |

## Shopper connector (`https://api.tescommerce.com/mcp/storefront/{store}`)

5 read-only tools, no sign-in.

| Tool | Title | Description |
|---|---|---|
| `get_store` | About this store | The store's name, website, currency, collections, and its shipping and returns policies. Call this first to learn what the store sells. |
| `search_products` | Search products | Find products in this store by words, collection and price, best match first. Typos, another language of the store and the wrong keyboard layout are understood. Prices are in the store currency. Leave query empty to list the newest products. |
| `get_product` | Product details | Full details of one product: description, photos, price, stock and variants with their ids. Use a variant id in create_checkout_link. |
| `create_checkout_link` | Checkout link | Make a link that opens the store's checkout with these products in the cart. The shopper pays on the store website; nothing is charged here. Give the link to the shopper. |
| `get_order_status` | Order status | Status and tracking of the shopper's own order. Needs the order number and the email (or, for an order without email, the phone) used at checkout. Ask the shopper for both; never guess. |
