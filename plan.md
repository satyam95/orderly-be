# Orderly Backend Development Plan

> **Stack:** Node.js · Express.js · PostgreSQL · REST API (JSON)
> **Admin Base URL:** `/api/v1`
> **Mobile Base URL:** `/api/v1/storefront`

---

## Overview

This document is the single source of truth for building the Orderly backend. It covers **two distinct API surfaces** that serve different actors:

| API Surface | Actor | Base Path |
|---|---|---|
| **Admin Panel API** | Admin staff (RBAC-controlled) | `/api/v1` |
| **Mobile / Storefront API** | Customers (registered + guest) | `/api/v1/storefront` |

---

## Endpoint Count Summary

| Surface | Count |
|---------|-------|
| Admin Panel API | 132 endpoints |
| Mobile / Storefront API | 57 endpoints |
| Health / Infrastructure | 2 endpoints |
| **Total** | **191 endpoints** |

---

---

# Admin Panel API

---

## Phase 1 — Foundation

### Module 1.1 · Admin Authentication
**Base:** `/api/v1/auth`

| # | Method | Path | Auth | Description |
|---|--------|------|------|-------------|
| 1 | POST | `/auth/login` | Public | Admin credential login → access + refresh tokens |
| 2 | POST | `/auth/refresh` | Public | Rotate refresh token → new access + refresh tokens |
| 3 | POST | `/auth/logout` | Bearer | Revoke refresh token |
| 4 | GET | `/auth/me` | Bearer | Current admin profile + roles + permissions |
| 5 | POST | `/auth/change-password` | Bearer | Change password → invalidate all refresh tokens |

**Request bodies:**
- Login: `{ email, password }`
- Refresh: `{ refreshToken }`
- Change-password: `{ currentPassword, newPassword }`

**Token Model:**
- Access token: short-lived JWT (15 min) — claims: `sub`, `roles`, `permissions[]`, `store_id`, `jti`
- Refresh token: opaque string (7–30 days), stored hashed in `refresh_tokens`

**Error codes:** `INVALID_CREDENTIALS`, `ACCOUNT_SUSPENDED`, `TOKEN_EXPIRED`, `TOKEN_REVOKED`

---

### Module 1.2 · Admin Users, Roles & Permissions
**Base:** `/api/v1/admin`

#### Admin Users

| # | Method | Path | Permission | Description |
|---|--------|------|-----------|-------------|
| 6 | GET | `/admin/users` | `admin:users:view` | List admins (filter: role, status, q) |
| 7 | POST | `/admin/users` | `admin:users:create` | Create/invite admin |
| 8 | GET | `/admin/users/:id` | `admin:users:view` | Admin detail |
| 9 | PATCH | `/admin/users/:id` | `admin:users:edit` | Update role/status |
| 10 | DELETE | `/admin/users/:id` | `admin:users:delete` | Soft delete |

#### Roles & Permissions

| # | Method | Path | Permission | Description |
|---|--------|------|-----------|-------------|
| 11 | GET | `/admin/roles` | `admin:roles:view` | List roles |
| 12 | POST | `/admin/roles` | `admin:roles:create` | Create role |
| 13 | GET | `/admin/roles/:id` | `admin:roles:view` | Role detail |
| 14 | PATCH | `/admin/roles/:id` | `admin:roles:edit` | Update role |
| 15 | DELETE | `/admin/roles/:id` | `admin:roles:delete` | Soft delete |
| 16 | GET | `/admin/roles/:id/permissions` | `admin:roles:view` | Get permissions matrix |
| 17 | PUT | `/admin/roles/:id/permissions` | `admin:roles:edit` | Replace permissions matrix |

> RBAC Resources: `orders`, `products`, `customers`, `content`, `settings`, `reports`, `support`, `coupons`, `push`, `taxes`, `shipping`, `returns`, `payments`, `reviews`
> Actions: `view`, `create`, `edit`, `delete`, `refund`, `publish`, `moderate`, `reply`

---

## Phase 2 — Catalog & Inventory

### Module 2.1 · Products

| # | Method | Path | Permission | Description |
|---|--------|------|-----------|-------------|
| 18 | GET | `/products` | `products:view` | List products (filter: status, categoryId, tagId, stockStatus, q) |
| 19 | POST | `/products` | `products:create` | Create product |
| 20 | GET | `/products/:id` | `products:view` | Product detail |
| 21 | PATCH | `/products/:id` | `products:edit` | Update product |
| 22 | DELETE | `/products/:id` | `products:delete` | Soft delete (move to trash) |
| 23 | POST | `/products/:id/restore` | `products:edit` | Restore from trash |
| 24 | POST | `/products/bulk` | `products:edit` | Bulk status/trash updates |

### Module 2.2 · Categories, Tags, Attributes

| # | Method | Path | Permission | Description |
|---|--------|------|-----------|-------------|
| 25 | GET | `/product-categories` | `products:view` | List categories (filter: status) |
| 26 | POST | `/product-categories` | `products:create` | Create category |
| 27 | GET | `/product-categories/:id` | `products:view` | Category detail |
| 28 | PATCH | `/product-categories/:id` | `products:edit` | Update |
| 29 | DELETE | `/product-categories/:id` | `products:delete` | Soft delete |
| 30 | GET | `/product-tags` | `products:view` | List tags |
| 31 | POST | `/product-tags` | `products:create` | Create tag |
| 32 | GET | `/product-tags/:id` | `products:view` | Tag detail |
| 33 | PATCH | `/product-tags/:id` | `products:edit` | Update |
| 34 | DELETE | `/product-tags/:id` | `products:delete` | Soft delete |
| 35 | GET | `/product-attributes` | `products:view` | List attributes |
| 36 | POST | `/product-attributes` | `products:create` | Create attribute |
| 37 | GET | `/product-attributes/:id` | `products:view` | Attribute + values |
| 38 | PATCH | `/product-attributes/:id` | `products:edit` | Update |
| 39 | DELETE | `/product-attributes/:id` | `products:delete` | Soft delete |
| 40 | POST | `/product-attributes/:id/values` | `products:create` | Add attribute value |
| 41 | PATCH | `/product-attributes/:id/values/:vid` | `products:edit` | Update attribute value |
| 42 | DELETE | `/product-attributes/:id/values/:vid` | `products:delete` | Delete attribute value |

### Module 2.3 · Inventory

| # | Method | Path | Permission | Description |
|---|--------|------|-----------|-------------|
| 43 | GET | `/inventory/stock-alerts` | `products:view` | Low / out-of-stock list |
| 44 | PATCH | `/inventory/products/:id/stock` | `products:edit` | Adjust stock quantity + status |

### Module 2.4 · Reviews (Admin Moderation)

| # | Method | Path | Permission | Description |
|---|--------|------|-----------|-------------|
| 45 | GET | `/product-reviews` | `reviews:view` | List reviews (filter: status, productId, rating, q) |
| 46 | PATCH | `/product-reviews/:id` | `reviews:moderate` | Approve / reject review |
| 47 | DELETE | `/product-reviews/:id` | `reviews:delete` | Soft delete |

---

## Phase 3 — Orders, Returns & Payments

### Module 3.1 · Orders (Admin)

| # | Method | Path | Permission | Description |
|---|--------|------|-----------|-------------|
| 48 | GET | `/orders` | `orders:view` | List orders (filter: status, paymentStatus, from, to, customerId, q) |
| 49 | POST | `/orders` | `orders:create` | Create manual order |
| 50 | GET | `/orders/:id` | `orders:view` | Order detail + items + history |
| 51 | PATCH | `/orders/:id` | `orders:edit` | Update notes / addresses |
| 52 | POST | `/orders/:id/status` | `orders:edit` | Change order status (logs history) |
| 53 | POST | `/orders/:id/cancel` | `orders:edit` | Cancel order |
| 54 | DELETE | `/orders/:id` | `orders:delete` | Soft delete |

### Module 3.2 · Returns & Refunds

| # | Method | Path | Permission | Description |
|---|--------|------|-----------|-------------|
| 55 | GET | `/returns` | `returns:view` | List returns (filter: status, orderId, q) |
| 56 | POST | `/returns` | `returns:create` | Create return request |
| 57 | GET | `/returns/:id` | `returns:view` | Return detail + items + history |
| 58 | POST | `/returns/:id/status` | `returns:edit` | Update return status |
| 59 | POST | `/returns/:id/refund` | `payments:refund` | Trigger refund |

### Module 3.3 · Payments & Transactions

| # | Method | Path | Permission | Description |
|---|--------|------|-----------|-------------|
| 60 | GET | `/payments/transactions` | `payments:view` | List transactions (filter: status, method, orderId, from, to) |
| 61 | GET | `/payments/transactions/:id` | `payments:view` | Transaction detail |
| 62 | POST | `/payments/transactions/:id/refund` | `payments:refund` | Manual refund |

---

## Phase 4 — Shipping

### Module 4.1 · Shipping Zones & Rates

| # | Method | Path | Permission | Description |
|---|--------|------|-----------|-------------|
| 63 | GET | `/shipping/zones` | `shipping:view` | List zones |
| 64 | POST | `/shipping/zones` | `shipping:edit` | Create zone |
| 65 | PATCH | `/shipping/zones/:id` | `shipping:edit` | Update zone |
| 66 | DELETE | `/shipping/zones/:id` | `shipping:edit` | Soft delete zone |
| 67 | GET | `/shipping/rates` | `shipping:view` | List rates (filter: zoneId) |
| 68 | POST | `/shipping/rates` | `shipping:edit` | Create rate |
| 69 | PATCH | `/shipping/rates/:id` | `shipping:edit` | Update rate |
| 70 | DELETE | `/shipping/rates/:id` | `shipping:edit` | Soft delete rate |

---

## Phase 5 — Customers & Support

### Module 5.1 · Customers (Admin View)

| # | Method | Path | Permission | Description |
|---|--------|------|-----------|-------------|
| 71 | GET | `/customers` | `customers:view` | List customers (filter: type, status, q) |
| 72 | GET | `/customers/:id` | `customers:view` | Customer detail + addresses + order summary |
| 73 | PATCH | `/customers/:id` | `customers:edit` | Update status / info |
| 74 | DELETE | `/customers/:id` | `customers:delete` | Soft delete |

### Module 5.2 · Support Tickets

| # | Method | Path | Permission | Description |
|---|--------|------|-----------|-------------|
| 75 | GET | `/support/tickets` | `support:view` | List tickets (filter: status, priority, assignedTo, q) |
| 76 | POST | `/support/tickets` | `support:create` | Create ticket |
| 77 | GET | `/support/tickets/:id` | `support:view` | Ticket detail + messages thread |
| 78 | PATCH | `/support/tickets/:id` | `support:edit` | Update status / priority / assignee |
| 79 | POST | `/support/tickets/:id/messages` | `support:reply` | Add reply message |

---

## Phase 6 — Marketing

### Module 6.1 · Coupons

| # | Method | Path | Permission | Description |
|---|--------|------|-----------|-------------|
| 80 | GET | `/marketing/coupons` | `coupons:view` | List coupons (filter: status, type, q, from, to) |
| 81 | POST | `/marketing/coupons` | `coupons:edit` | Create coupon |
| 82 | GET | `/marketing/coupons/:id` | `coupons:view` | Coupon detail + redemptions |
| 83 | PATCH | `/marketing/coupons/:id` | `coupons:edit` | Update coupon |
| 84 | DELETE | `/marketing/coupons/:id` | `coupons:edit` | Soft delete |
| 85 | POST | `/marketing/coupons/:id/duplicate` | `coupons:edit` | Duplicate coupon |

### Module 6.2 · Push Notifications

| # | Method | Path | Permission | Description |
|---|--------|------|-----------|-------------|
| 86 | GET | `/marketing/push` | `push:view` | List campaigns |
| 87 | POST | `/marketing/push` | `push:edit` | Create / schedule campaign |
| 88 | GET | `/marketing/push/:id` | `push:view` | Campaign detail + stats |
| 89 | PATCH | `/marketing/push/:id` | `push:edit` | Update campaign |
| 90 | POST | `/marketing/push/:id/cancel` | `push:edit` | Cancel scheduled campaign |
| 91 | POST | `/marketing/push/:id/duplicate` | `push:edit` | Duplicate campaign |

---

## Phase 7 — Content / CMS

### Module 7.1 · Pages

| # | Method | Path | Permission | Description |
|---|--------|------|-----------|-------------|
| 92 | GET | `/content/pages` | `content:view` | List pages |
| 93 | POST | `/content/pages` | `content:edit` | Create page |
| 94 | GET | `/content/pages/:id` | `content:view` | Page detail |
| 95 | PATCH | `/content/pages/:id` | `content:edit` | Update page |
| 96 | DELETE | `/content/pages/:id` | `content:edit` | Soft delete |

### Module 7.2 · Blog Posts

| # | Method | Path | Permission | Description |
|---|--------|------|-----------|-------------|
| 97 | GET | `/content/posts` | `content:view` | List posts |
| 98 | POST | `/content/posts` | `content:edit` | Create post |
| 99 | GET | `/content/posts/:id` | `content:view` | Post detail |
| 100 | PATCH | `/content/posts/:id` | `content:edit` | Update |
| 101 | DELETE | `/content/posts/:id` | `content:edit` | Soft delete |
| 102 | GET | `/content/posts/categories` | `content:view` | List post categories |
| 103 | POST | `/content/posts/categories` | `content:edit` | Create post category |
| 104 | PATCH | `/content/posts/categories/:id` | `content:edit` | Update post category |
| 105 | DELETE | `/content/posts/categories/:id` | `content:edit` | Delete post category |
| 106 | GET | `/content/posts/tags` | `content:view` | List post tags |
| 107 | POST | `/content/posts/tags` | `content:edit` | Create post tag |
| 108 | DELETE | `/content/posts/tags/:id` | `content:edit` | Delete post tag |

### Module 7.3 · Banners

| # | Method | Path | Permission | Description |
|---|--------|------|-----------|-------------|
| 109 | GET | `/content/banners` | `content:view` | List banners |
| 110 | POST | `/content/banners` | `content:edit` | Create banner |
| 111 | GET | `/content/banners/:id` | `content:view` | Banner detail |
| 112 | PATCH | `/content/banners/:id` | `content:edit` | Update |
| 113 | DELETE | `/content/banners/:id` | `content:edit` | Soft delete |

### Module 7.4 · Menus

| # | Method | Path | Permission | Description |
|---|--------|------|-----------|-------------|
| 114 | GET | `/content/menus` | `content:view` | List menus |
| 115 | POST | `/content/menus` | `content:edit` | Create menu |
| 116 | GET | `/content/menus/:id` | `content:view` | Menu detail |
| 117 | PATCH | `/content/menus/:id` | `content:edit` | Update |
| 118 | DELETE | `/content/menus/:id` | `content:edit` | Delete |
| 119 | GET | `/content/menus/:id/items` | `content:view` | List menu items |
| 120 | POST | `/content/menus/:id/items` | `content:edit` | Add menu item |
| 121 | PATCH | `/content/menus/:id/items/:itemId` | `content:edit` | Update item |
| 122 | DELETE | `/content/menus/:id/items/:itemId` | `content:edit` | Delete item |

---

## Phase 8 — Taxes & Analytics

### Module 8.1 · Tax Rules

| # | Method | Path | Permission | Description |
|---|--------|------|-----------|-------------|
| 123 | GET | `/taxes/rules` | `taxes:view` | List tax rules |
| 124 | POST | `/taxes/rules` | `taxes:edit` | Create rule |
| 125 | PATCH | `/taxes/rules/:id` | `taxes:edit` | Update rule |
| 126 | DELETE | `/taxes/rules/:id` | `taxes:edit` | Soft delete |
| 127 | GET | `/taxes/reports` | `taxes:view` | Tax report (filter: from, to, region, type) |

### Module 8.2 · Dashboard & Analytics

| # | Method | Path | Permission | Description |
|---|--------|------|-----------|-------------|
| 128 | GET | `/dashboard/summary` | `reports:view` | Summary KPIs (sales, orders, customers, refunds) |
| 129 | GET | `/dashboard/orders` | `reports:view` | Orders over time (chart data) |
| 130 | GET | `/dashboard/stock-alerts` | `products:view` | Stock alert widgets |
| 131 | GET | `/dashboard/customers` | `reports:view` | Customer metrics |
| 132 | GET | `/dashboard/payments` | `reports:view` | Payment method breakdown |

---

---

# Mobile / Storefront API

> **Base:** `/api/v1/storefront`
> **Auth (customer):** `Authorization: Bearer <access_token>`
> **Guest:** `X-Guest-Token: <token>` or `X-Session-Id: <id>`

---

## Phase 9 — Customer Auth & Profile

### Module 9.1 · Customer Authentication

| # | Method | Path | Auth | Description |
|---|--------|------|------|-------------|
| 133 | POST | `/auth/register` | Public | Customer signup |
| 134 | POST | `/auth/login` | Public | Customer login → tokens + user |
| 135 | POST | `/auth/refresh` | Public | Rotate refresh token |
| 136 | POST | `/auth/logout` | Required | Revoke refresh token |
| 137 | GET | `/auth/me` | Required | Get customer profile |
| 138 | PATCH | `/auth/me` | Required | Update name / phone |
| 139 | POST | `/auth/guest` | Public | Create guest session for cart |
| 140 | POST | `/auth/merge` | Required | Merge guest cart into customer account |
| 141 | POST | `/auth/otp/send` | Public | Send OTP (email or phone) |
| 142 | POST | `/auth/otp/verify` | Public | Verify OTP → tokens |

### Module 9.2 · Customer Addresses

| # | Method | Path | Auth | Description |
|---|--------|------|------|-------------|
| 143 | GET | `/auth/me/addresses` | Required | List saved addresses |
| 144 | POST | `/auth/me/addresses` | Required | Add address |
| 145 | PATCH | `/auth/me/addresses/:id` | Required | Update address |
| 146 | DELETE | `/auth/me/addresses/:id` | Required | Delete address |

---

## Phase 10 — Product Catalog (Storefront)

### Module 10.1 · Catalog & Search

| # | Method | Path | Auth | Description |
|---|--------|------|------|-------------|
| 147 | GET | `/products` | Optional | List published products (filter: categoryId, tagId, minPrice, maxPrice, sortBy, sortDir, page, pageSize, q) |
| 148 | GET | `/products/:id` | Optional | Product detail by id or slug |
| 149 | GET | `/products/:id/variations` | Public | Variations for product |
| 150 | GET | `/products/:id/reviews` | Public | Reviews for product |
| 151 | GET | `/products/:id/reviews/summary` | Public | Rating summary aggregation |
| 152 | POST | `/products/:id/reviews` | Required | Submit review |
| 153 | GET | `/categories` | Public | List categories (query: `tree=true` for nested) |
| 154 | GET | `/categories/:id` | Public | Category detail |
| 155 | GET | `/categories/:id/products` | Public | Products in category (paginated) |
| 156 | GET | `/attributes` | Public | List attributes (for filter UI) |
| 157 | GET | `/attributes/:id/values` | Public | Values for a given attribute |
| 158 | GET | `/tags` | Public | List product tags |
| 159 | GET | `/search` | Public | Unified search (q, filters, sort, page) |

---

## Phase 11 — Cart

### Module 11.1 · Cart API (Guest + Customer)

> Cart keyed by `customer_id` (auth) or guest token / session id

| # | Method | Path | Auth | Description |
|---|--------|------|------|-------------|
| 160 | GET | `/cart` | Guest or Customer | Get current cart with totals |
| 161 | POST | `/cart/items` | Guest or Customer | Add item `{ productId, variationId?, quantity }` |
| 162 | PATCH | `/cart/items/:id` | Guest or Customer | Update quantity |
| 163 | DELETE | `/cart/items/:id` | Guest or Customer | Remove line item |
| 164 | DELETE | `/cart` | Guest or Customer | Clear entire cart |
| 165 | POST | `/cart/coupon` | Guest or Customer | Apply coupon code |
| 166 | DELETE | `/cart/coupon` | Guest or Customer | Remove applied coupon |

**Cart response includes:** `id`, `items[]`, `subtotal`, `discount`, `tax`, `shippingEstimate`, `total`, `currency`, `appliedCoupon`

**New tables required:**
- `carts` — `id (uuid)`, `customer_id?`, `guest_token?`, `session_id?`, `coupon_id?`, `expires_at`, `created_at`, `updated_at`
- `cart_items` — `id`, `cart_id`, `product_id`, `variation_id?`, `quantity`, `unit_price`, `created_at`, `updated_at`

---

## Phase 12 — Checkout & Orders (Customer)

### Module 12.1 · Customer Orders

| # | Method | Path | Auth | Description |
|---|--------|------|------|-------------|
| 167 | POST | `/orders` | Required | Create order from cart |
| 168 | GET | `/orders` | Required | My orders list (filter: status, page, pageSize) |
| 169 | GET | `/orders/:id` | Required | Order detail (customer-scoped) |
| 170 | GET | `/orders/:id/tracking` | Required | Carrier tracking info |
| 171 | POST | `/orders/:id/cancel` | Required | Customer cancel (if allowed) |
| 172 | GET | `/orders/:id/refunds` | Required | Refund status |

**Create order payload:** `{ shippingAddress, billingAddress, shippingMethodId, paymentMethod, notes? }`

---

## Phase 13 — Payments (Customer & Webhooks)

### Module 13.1 · Payment Flow

| # | Method | Path | Auth | Description |
|---|--------|------|------|-------------|
| 173 | POST | `/payments/init` | Required | Initiate payment (returns paymentUrl or clientSecret) |
| 174 | GET | `/payments/orders/:orderId/status` | Required | Poll payment status |
| 175 | POST | `/payments/orders/:orderId/retry` | Required | Retry failed payment |
| 176 | POST | `/payments/webhook` | Gateway-signed | Gateway S2S callback — update order + payment status |

**Payment init payload:** `{ orderId, method: card|paypal|cod, returnUrl?, cancelUrl? }`

---

## Phase 14 — Shipping Methods (Storefront)

### Module 14.1 · Shipping Calculation

| # | Method | Path | Auth | Description |
|---|--------|------|------|-------------|
| 177 | POST | `/shipping/methods` | Optional | Get available methods + price + ETA for address |
| 178 | GET | `/shipping/zones` | Public | List zones (optional, for UI) |

**Request payload:** `{ country, region?, postalCode? }` + optional cartId for weight/value-based rates

---

## Phase 15 — Coupons (Storefront)

### Module 15.1 · Coupon Validation

| # | Method | Path | Auth | Description |
|---|--------|------|------|-------------|
| 179 | POST | `/coupons/validate` | Public | Validate code + preview discount |

*(Apply and remove are via the Cart API — endpoints 165 & 166)*

---

## Phase 16 — Wishlist

### Module 16.1 · Wishlist

> **New table:** `wishlist_items` — `id`, `customer_id`, `product_id`, `variation_id?`, `added_at`

| # | Method | Path | Auth | Description |
|---|--------|------|------|-------------|
| 180 | GET | `/wishlist` | Required | List wishlist items with product DTOs |
| 181 | POST | `/wishlist` | Required | Add product `{ productId, variationId? }` |
| 182 | DELETE | `/wishlist/items/:id` | Required | Remove by line id |
| 183 | DELETE | `/wishlist/items` | Required | Remove by `?productId=x` |

---

## Phase 17 — Notifications

### Module 17.1 · Push & In-App Notifications

> **New tables:**
> - `device_tokens` — `id`, `customer_id`, `token`, `platform (ios|android)`, `created_at`
> - `in_app_notifications` — `id`, `customer_id`, `title`, `body`, `type`, `reference_id`, `read_at`, `created_at`

| # | Method | Path | Auth | Description |
|---|--------|------|------|-------------|
| 184 | POST | `/notifications/register` | Required | Register device push token |
| 185 | DELETE | `/notifications/register` | Required | Unregister device token |
| 186 | GET | `/notifications` | Required | In-app notification list |
| 187 | PATCH | `/notifications/:id/read` | Required | Mark notification as read |

---

## Phase 18 — Store Config

### Module 18.1 · Store Meta & App Config

| # | Method | Path | Auth | Description |
|---|--------|------|------|-------------|
| 188 | GET | `/store/config` | Public | Store meta: currency, locale, tax display, timezone |
| 189 | GET | `/store/config/ui` | Public | App UI config: feature flags, banners, menus |

---

---

# Additional Systems

## Webhooks (Backend)

> Triggered by backend events; not called by mobile.

| Event | Trigger |
|-------|---------|
| `order.created` | New order placed |
| `order.updated` | Status or payment status change |
| `order.cancelled` | Order cancellation |
| `payment.completed` | Payment gateway callback success |
| `payment.failed` | Gateway failure |
| `product.updated` | Product save |
| `stock.updated` | Stock quantity change |

**Delivery contract:** POST to subscriber URL · `X-Webhook-Signature: HMAC-SHA256(payload, secret)` · Exponential backoff retries · `X-Delivery-Id` for idempotency.

## Health & Observability

| # | Method | Path | Auth | Description |
|---|--------|------|------|-------------|
| 190 | GET | `/healthz` | Public | Liveness check |
| 191 | GET | `/readyz` | Public | Readiness check (DB + Redis) |

---

---

# Database — New Tables Required for Mobile

Beyond the tables in CONTEXT.md, mobile requires:

| Table | Purpose |
|-------|---------|
| `customer_refresh_tokens` | Customer JWT refresh token store (mirrors `refresh_tokens` for admins) |
| `guest_sessions` | Guest token / session → cart linkage |
| `carts` | Cart header keyed by customer or guest |
| `cart_items` | Cart line items |
| `wishlist_items` | Per-customer wishlist |
| `product_variations` | Product variant (color/size/etc.) with own SKU, price, stock |
| `device_tokens` | FCM/APN push device tokens |
| `in_app_notifications` | In-app notification inbox per customer |

---

---

# Folder Architecture

```
src/
  app.ts
  server.ts

  config/
    index.ts

  db/
    index.ts
    migrations/
    seeds/

  modules/
    # --- Admin ---
    auth/
    admins/
    roles/
    products/
    product-categories/
    product-tags/
    product-attributes/
    inventory/
    orders/
    returns/
    payments/
    shipping/
    customers/
    support/
    marketing/
    content/
    taxes/
    dashboard/
    reviews/

    # --- Mobile / Storefront ---
    storefront/
      auth/          # customer auth, OTP, guest
      catalog/       # products, categories, search
      cart/
      checkout/
      payments/      # init, status, retry, webhook
      shipping/      # methods calculation
      coupons/
      wishlist/
      notifications/
      store-config/

  middlewares/
    auth.middleware.ts
    customer-auth.middleware.ts
    guest.middleware.ts
    rbac.middleware.ts
    audit.middleware.ts
    rate-limit.middleware.ts
    error.middleware.ts
    request-logger.middleware.ts

  utils/
    crypto.ts
    jwt.ts
    pagination.ts
    logger.ts
    validation.ts

  lib/
    queue.ts        # push, email jobs
    mailer.ts
    push.ts         # FCM / APN adapter
    gateway.ts      # payment gateway adapter

  types/
    express.d.ts    # augment Request with admin user + customer user
```

Each module exposes: `*.routes.ts` · `*.controller.ts` · `*.service.ts` · `*.repository.ts` · `*.validators.ts`

---

---

# Security

| Concern | Implementation |
|---------|---------------|
| SQL injection | Parameterized queries only (pg / Knex / Prisma) |
| Input validation | Zod per endpoint — IDs, enums, date ranges, pagination bounds |
| Rate limiting | 100 req/15 min/IP global; stricter on `/auth/login`, `/auth/refresh`, OTP |
| Secure headers | `helmet` — HSTS, no-sniff, frameguard, XSS filter |
| CORS | Admin panel origin(s) only for `/api/v1`; open for storefront public routes |
| Password hashing | `bcrypt` cost 10–12 or `argon2id` |
| Refresh tokens | Stored hashed, `expires_at` + `revoked_at`, invalidated on password change |
| Webhook signing | HMAC-SHA256 `X-Webhook-Signature` on delivery |
| Secrets | `.env` / Vault / AWS SSM; never committed to git |
| HTTPS | Enforced at load balancer / reverse proxy |
| Audit log | All write operations recorded in `audit_log` with before/after diffs |

---

---

# Delivery Phases

| Phase | Modules | Priority |
|-------|---------|----------|
| **A** | Admin Auth + RBAC + Products + Inventory | 🔴 Critical |
| **B** | Orders + Returns + Payments + Customers + Support + Shipping | 🔴 Critical |
| **C** | Marketing (Coupons + Push) + CMS + Taxes + Dashboard | 🟠 High |
| **D** | Customer Auth + Catalog + Cart + Checkout + Payments (storefront) | 🔴 Critical |
| **E** | Wishlist + Reviews + Notifications + Store Config + Webhooks | 🟠 High |
| **F** | Observability + Rate Limiting + Audit Log + Health endpoints | 🟡 Medium |
