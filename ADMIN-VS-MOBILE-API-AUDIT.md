# Admin Backend vs Mobile API — Audit Report

**Reference:** [CONTEXT.md](CONTEXT.md) (Admin Backend Blueprint)  
**Comparison baseline:** Required WooCommerce / mobile API endpoint blueprint for production-grade eCommerce mobile application.

---

## 1. Summary

| Aspect | Finding |
|--------|--------|
| **Scope of CONTEXT.md** | Admin panel API only (staff CRUD, dashboard, RBAC). No customer or mobile-specific endpoints. |
| **Missing systems** | Customer auth, cart API, checkout flow, wishlist, guest merge, payment initiation/callbacks, notifications API, webhooks, store config for app. |
| **Incomplete for mobile** | Products/categories are admin CRUD; mobile needs read-only catalog + search/filters/pagination/sorting and variations. Orders are admin list/detail/status; mobile needs create order, my orders, tracking, cancel. |
| **Redundant** | None; admin and mobile serve different actors. Overlap is only in domain entities (products, orders, customers) that both touch via different APIs. |
| **Architecture gap** | No defined **mobile/customer API** layer. Backend folder layout in CONTEXT.md has no `mobile/` or `storefront/` module; no webhook handlers; no cart or session store. |

---

## 2. Feature-by-Feature Audit

| Feature | Expected (Mobile) Endpoints | Present in CONTEXT.md? | Missing APIs | Required Action |
|--------|-----------------------------|------------------------|--------------|------------------|
| **Authentication & Customers** | Customer login, signup, JWT, refresh, guest session, OTP (optional), profile, addresses | **No.** Only admin `/auth/login`, `/auth/refresh`, `/auth/logout`, `/auth/me`. Customers: admin list/detail/patch/delete only. | Customer login, signup, refresh, guest token, OTP verify, get/update profile, list/add/edit/delete addresses | Add mobile auth module (customer JWT + refresh), customer profile and address endpoints; optional OTP. |
| **Product Catalog** | List products, product by ID, search, filters, pagination, sorting | **Partial.** Admin: full CRUD `/products`, `/products/:id`, bulk. No read-only public catalog contract. | Public/authenticated product list, single product, search, filter, sort, pagination (clearly defined for app) | Define read-only catalog API (or document proxy to WooCommerce); align response shape with mobile. |
| **Categories** | List categories, category by ID/slug, tree, products by category | **Partial.** Admin: CRUD `/product-categories`. No public category tree or products-by-category. | Public category list, tree, category detail, products by category | Add public category endpoints and products-by-category. |
| **Variations & Attributes** | Product variations, attribute list, values per attribute | **Partial.** Schema has attributes/attribute_values/product_attribute_values; admin has `/product-attributes` CRUD. No variation or attribute read API for storefront. | Get variations for product, list attributes, list values for attribute | Add storefront variation and attribute read APIs. |
| **Search & Filtering** | Search query, filters (category, price, attributes), sort, pagination | **No.** Admin has `q` and filters on `/products` but no dedicated search or filter spec for mobile. | Search endpoint, filter params, sort options, pagination meta | Define search and filter API (query, facets, sort, page). |
| **Cart** | Add, remove, update quantity, get cart, guest cart merge, session, price recalc | **No.** No cart tables or endpoints in CONTEXT.md. | Entire cart API and session/guest merge flow | Design custom cart API and persistence (cart/cart_items tables or equivalent); document in mobile-context. |
| **Orders & Checkout** | Create order, update (pre-confirm), get my orders, order detail, tracking, history, cancel, refund flow | **Partial.** Admin: list/create/get/patch/status/cancel/delete orders; returns and refunds. No customer “create order” or “my orders” or tracking. | Create order from cart, get my orders, order detail (customer-scoped), status/tracking, cancel, refund status | Add customer order APIs: create from cart, list/detail by customer, tracking, cancel; document refund flow for app. |
| **Payments** | Initiate payment, gateway callback, confirm order, failure, retry | **Partial.** Admin: list transaction, transaction detail, refund. No customer-facing initiate or callback. | Payment init, callback URL contract, confirm/failure handling, retry | Add payment initiation and callback endpoints; document gateway contract and retry. |
| **Shipping** | Shipping zones, methods, delivery fee, ETA | **Partial.** Admin: zones and rates CRUD. No storefront “get methods for address” or “calculate fee/ETA”. | Get shipping methods for address, calculate shipping cost, ETA | Add storefront shipping calculation API (address in, methods + price + ETA out). |
| **Coupons** | Validate, apply, remove | **Partial.** Admin: full coupon CRUD. TODO mentions “Coupon validation logic (mobile app use)”. No apply/remove in API. | Validate coupon, apply to cart/session, remove coupon | Add coupon validate and apply/remove endpoints; document in mobile-context. |
| **Reviews & Ratings** | Get reviews for product, submit review, rating aggregation | **Partial.** Admin: list/moderate/delete reviews. No storefront list or create. | List reviews by product, post review, rating summary | Add storefront review list and create; rating aggregate (e.g. in product or separate). |
| **Media** | Product images, banners, upload (if any) | **Partial.** Schema: product_images, banners. Admin content CRUD. No dedicated media URLs or CDN contract for app. | Product images list/URLs, banner list for app, optional upload contract | Define media base URLs and response shapes for product images and banners. |
| **Store Settings** | Currency, taxes, store config, app UI config | **No.** Taxes in admin only. No store meta or app config endpoint. | Store meta (currency, tax display), app config (feature flags, UI) | Add store meta and app config endpoints (read-only for app). |
| **Webhooks** | Inventory, order, status, payment events | **No.** No webhook tables or handlers. | Webhook registration, delivery contract, events (inventory, order, payment) | Design webhook system (events, payload, signing) and document for sync. |
| **Reports & Analytics** | Dashboard for admin; mobile may need minimal (e.g. “my stats”) | **Yes** for admin. Dashboard summary/orders/stock-alerts/customers/payments. No mobile “my orders” analytics. | Optional: customer-facing “my orders” summary | If needed, add lightweight “my orders” stats for app; else N/A. |

---

## 3. Architecture Gaps (Bullet Summary)

- **No customer identity layer:** Only admin auth; no customer JWT, guest tokens, or OTP.
- **No cart system:** No tables, no add/remove/update/merge, no session handling.
- **No storefront API boundary:** All current routes are admin; no `/api/v1/storefront/` or `/api/v1/mobile/` or public base path.
- **No webhooks:** No event definitions, no registration or delivery.
- **No payment gateway integration contract:** No init/callback/confirm/fail/retry for customers.
- **No app-facing config:** No currency, tax display, or UI config endpoints.

---

## 4. Redundant Endpoints

**None.** Admin and mobile consume different endpoints; overlap is conceptual (same entities, different APIs).

---

## 5. Admin Endpoints Extracted from CONTEXT.md (Reference)

For completeness, all backend API endpoints described in CONTEXT.md:

### Auth (admin only)
- `POST /api/v1/auth/login`
- `POST /api/v1/auth/refresh`
- `POST /api/v1/auth/logout`
- `GET /api/v1/auth/me`
- `POST /api/v1/auth/change-password`

### Admin users, roles, permissions
- `GET|POST /api/v1/admin/users`, `GET|PATCH|DELETE /api/v1/admin/users/:id`
- `GET|POST /api/v1/admin/roles`, `GET|PATCH|DELETE /api/v1/admin/roles/:id`
- `GET|PUT /api/v1/admin/roles/:id/permissions`

### Products, categories, inventory, reviews
- `GET|POST /api/v1/products`, `GET|PATCH|DELETE /api/v1/products/:id`, `POST /api/v1/products/:id/restore`, `POST /api/v1/products/bulk`
- `/api/v1/product-categories`, `/api/v1/product-tags`, `/api/v1/product-attributes` (CRUD each)
- `GET /api/v1/inventory/stock-alerts`, `PATCH /api/v1/inventory/products/:id/stock`
- `GET /api/v1/product-reviews`, `PATCH|DELETE /api/v1/product-reviews/:id`

### Orders, returns, payments
- `GET|POST /api/v1/orders`, `GET|PATCH|DELETE /api/v1/orders/:id`, `POST /api/v1/orders/:id/status`, `POST /api/v1/orders/:id/cancel`
- `GET|POST /api/v1/returns`, `GET /api/v1/returns/:id`, `POST /api/v1/returns/:id/status`, `POST /api/v1/returns/:id/refund`
- `GET /api/v1/payments/transactions`, `GET /api/v1/payments/transactions/:id`, `POST /api/v1/payments/transactions/:id/refund`

### Shipping
- `GET|POST|PATCH|DELETE /api/v1/shipping/zones`, `GET|POST|PATCH|DELETE /api/v1/shipping/rates`

### Customers & support
- `GET /api/v1/customers`, `GET|PATCH|DELETE /api/v1/customers/:id`
- `GET|POST /api/v1/support/tickets`, `GET|PATCH /api/v1/support/tickets/:id`, `POST /api/v1/support/tickets/:id/messages`

### Coupons & push
- `GET|POST /api/v1/marketing/coupons`, `GET|PATCH|DELETE /api/v1/marketing/coupons/:id`, `POST /api/v1/marketing/coupons/:id/duplicate`
- `GET|POST /api/v1/marketing/push`, `GET|PATCH /api/v1/marketing/push/:id`, `POST /api/v1/marketing/push/:id/cancel`, `POST /api/v1/marketing/push/:id/duplicate`

### Content / CMS
- `/api/v1/content/pages`, `/api/v1/content/posts`, `/api/v1/content/posts/categories`, `/api/v1/content/posts/tags`, `/api/v1/content/banners`, `/api/v1/content/menus`, `/api/v1/content/menus/:id/items`

### Taxes & dashboard
- `GET|POST|PATCH|DELETE /api/v1/taxes/rules`, `GET /api/v1/taxes/reports`
- `GET /api/v1/dashboard/summary`, `GET /api/v1/dashboard/orders`, `GET /api/v1/dashboard/stock-alerts`, `GET /api/v1/dashboard/customers`, `GET /api/v1/dashboard/payments`
