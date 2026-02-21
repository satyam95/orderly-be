# Mobile API Contract — Orderly eCommerce

Single source of truth for the mobile application API (Android, iOS, Web). Headless commerce, production-grade, high scale, low latency.

---

## Global Conventions

| Item | Value |
|------|--------|
| **Base URL** | `/api/v1/storefront` (recommended) or `/api/v1` |
| **Auth (customer)** | `Authorization: Bearer <access_token>` |
| **Guest cart** | `X-Guest-Token: <token>` or `X-Session-Id: <id>` (optional) |
| **Content-Type** | `application/json` |
| **Pagination** | `page` (default 1), `pageSize` (default 20, max 50) |
| **Response envelope** | `{ "data": {} \| [], "meta": { "pagination": {} } }` |
| **Error envelope** | `{ "error": { "code": string, "message": string, "details": object } }` |

**Design goals:** High scale, low latency, headless, multi-platform (Android + iOS + Web), production-grade.

---

## 1. Authentication & User Management

**Purpose:** Customer identity, session lifecycle, guest support, optional OTP. Enables secure access to profile, addresses, orders, wishlist.

### Endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/auth/register` | Public | Customer signup |
| POST | `/auth/login` | Public | Customer login |
| POST | `/auth/refresh` | Public | Refresh access token |
| POST | `/auth/logout` | Required | Revoke refresh token |
| GET | `/auth/me` | Required | Current customer profile |
| PATCH | `/auth/me` | Required | Update profile |
| POST | `/auth/guest` | Public | Create guest session (cart) |
| POST | `/auth/merge` | Required | Merge guest cart into customer |
| POST | `/auth/otp/send` | Public | Send OTP (optional) |
| POST | `/auth/otp/verify` | Public | Verify OTP (optional) |
| GET | `/auth/me/addresses` | Required | List addresses |
| POST | `/auth/me/addresses` | Required | Add address |
| PATCH | `/auth/me/addresses/:id` | Required | Update address |
| DELETE | `/auth/me/addresses/:id` | Required | Delete address |

### Request / Response

**POST /auth/register**

- Request: `{ "email": string, "password": string, "name": string, "phone"?: string }`
- Response: Same as login (tokens + user).

**POST /auth/login**

- Request: `{ "email": string, "password": string }`
- Response (200):

```json
{
  "data": {
    "accessToken": "eyJ...",
    "refreshToken": "opaque_or_jwt",
    "expiresIn": 900,
    "user": {
      "id": 1,
      "email": "user@example.com",
      "name": "Jane Doe",
      "phone": "+1234567890"
    }
  }
}
```

**POST /auth/refresh**

- Request: `{ "refreshToken": string }`
- Response: `{ "data": { "accessToken", "refreshToken", "expiresIn" } }`

**POST /auth/logout**

- Request: `{ "refreshToken"?: string }` (optional; server may use token from header)
- Response: `{ "data": { "success": true } }`

**GET /auth/me**

- Response: `{ "data": { "id", "email", "name", "phone", "createdAt" } }`

**POST /auth/guest**

- Request: none or `{}`
- Response: `{ "data": { "guestToken": string, "expiresIn": number } }`

**POST /auth/merge**

- Request: `{ "guestToken"?: string, "sessionId"?: string }`
- Response: `{ "data": { "cart": { ... } } }` (merged cart)

**POST /auth/otp/send** (optional)

- Request: `{ "phone"?: string, "email"?: string }`
- Response: `{ "data": { "expiresIn": number } }`

**POST /auth/otp/verify** (optional)

- Request: `{ "phone"?: string, "email"?: string, "code": string }`
- Response: Same as login (tokens + user) or link to existing session.

**Addresses**

- List: `GET /auth/me/addresses` → `{ "data": [ { "id", "label", "type", "street", "city", "state", "postalCode", "country", "isDefault" } ] }`
- Add: `POST /auth/me/addresses` body `{ "label", "type", "street", "city", "state", "postalCode", "country", "isDefault"?: boolean }`
- Update: `PATCH /auth/me/addresses/:id` (same fields)
- Delete: `DELETE /auth/me/addresses/:id`

### Error codes

- `INVALID_CREDENTIALS`, `ACCOUNT_SUSPENDED`, `EMAIL_ALREADY_EXISTS`, `TOKEN_EXPIRED`, `TOKEN_REVOKED`, `VALIDATION_ERROR`

### Mobile usage notes

- Store refresh token securely (secure storage / keychain).
- Use short-lived access token; refresh before expiry.
- After login, if guest cart exists, call `POST /auth/merge` with guest token/session id.
- Send `X-Guest-Token` or `X-Session-Id` on cart requests when not logged in.

---

## 2. Product Discovery & Browsing

**Purpose:** Read-only catalog: list, detail, search, filter, sort, pagination. Categories, attributes, variations, tags for browsing and filters.

### Endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/products` | Optional | List products |
| GET | `/products/:id` | Optional | Product detail (id or slug) |
| GET | `/categories` | Public | List categories (optional tree) |
| GET | `/categories/:id` | Public | Category detail |
| GET | `/categories/:id/products` | Public | Products in category |
| GET | `/attributes` | Public | List attributes (filters) |
| GET | `/attributes/:id/values` | Public | Values for attribute |
| GET | `/products/:id/variations` | Public | Variations for product |
| GET | `/tags` | Public | List tags |
| GET | `/search` | Public | Unified search |

### Query parameters (GET /products)

- `categoryId`, `tagId`, `minPrice`, `maxPrice`, `sortBy` (e.g. `price`, `name`, `createdAt`), `sortDir` (`asc`|`desc`), `page`, `pageSize`, `q` (search text)

### Request / Response

**GET /products** — No body. Query as above.

- Response (200):

```json
{
  "data": [
    {
      "id": 1,
      "name": "Product Name",
      "slug": "product-name",
      "price": "29.99",
      "salePrice": null,
      "stockStatus": "in_stock",
      "mainImageUrl": "https://cdn.example.com/p/1.jpg",
      "images": ["https://..."],
      "categories": [{ "id": 1, "name": "Electronics" }],
      "tags": [],
      "attributes": [{ "name": "Color", "value": "Red" }],
      "averageRating": 4.2,
      "reviewCount": 10
    }
  ],
  "meta": {
    "pagination": { "page": 1, "pageSize": 20, "total": 100 }
  }
}
```

**GET /products/:id** — Single product; same shape as above with full `description`, `variations` summary if any.

**GET /categories** — Query: `tree=true` for nested. Response: `{ "data": [ { "id", "name", "slug", "parentId", "children"?: [] } ] }`

**GET /categories/:id/products** — Same pagination as products. Query: `page`, `pageSize`, `sortBy`, `sortDir`.

**GET /attributes** — `{ "data": [ { "id", "name", "slug" } ] }`

**GET /attributes/:id/values** — `{ "data": [ { "id", "value", "slug" } ] }`

**GET /products/:id/variations** — `{ "data": [ { "id", "attributes": {}, "price", "stockStatus", "sku" } ] }`

**GET /search** — Query: `q`, `categoryId`, `minPrice`, `maxPrice`, `attributeId`, `attributeValueId`, `sortBy`, `sortDir`, `page`, `pageSize`. Response: same list shape as `GET /products`.

### Error codes

- `PRODUCT_NOT_FOUND`, `CATEGORY_NOT_FOUND`, `VALIDATION_ERROR`

### Mobile usage notes

- Cache product list and detail; invalidate on app foreground or pull-to-refresh.
- Use pagination; avoid loading more than 50 per page.
- Use search for search bar; use `/products` with filters for category/filter screens.
- Use `GET /products/:id/variations` for product detail when user selects attributes.

---

## 3. Cart Architecture (Custom API Layer)

**Purpose:** Add, remove, update quantity, get cart, guest cart merge, session handling, price recalculation. Cart is keyed by customer id (when authenticated) or guest token / session id.

### Endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/cart` | Guest or Customer | Get current cart |
| POST | `/cart/items` | Guest or Customer | Add item |
| PATCH | `/cart/items/:id` | Guest or Customer | Update quantity |
| DELETE | `/cart/items/:id` | Guest or Customer | Remove line |
| DELETE | `/cart` | Guest or Customer | Clear cart |
| POST | `/cart/coupon` | Guest or Customer | Apply coupon |
| DELETE | `/cart/coupon` | Guest or Customer | Remove coupon |

### Request / Response

**GET /cart**

- Headers: `Authorization: Bearer <token>` or `X-Guest-Token: <token>` or `X-Session-Id: <id>`
- Response (200):

```json
{
  "data": {
    "id": "cart_uuid",
    "items": [
      {
        "id": "line_id",
        "productId": 1,
        "variationId": null,
        "name": "Product Name",
        "sku": "SKU-001",
        "quantity": 2,
        "unitPrice": "29.99",
        "total": "59.98",
        "imageUrl": "https://..."
      }
    ],
    "subtotal": "59.98",
    "discount": "0.00",
    "tax": "6.00",
    "shippingEstimate": "5.99",
    "total": "71.97",
    "currency": "USD",
    "appliedCoupon": null
  }
}
```

**POST /cart/items**

- Request: `{ "productId": number, "variationId"?: number, "quantity": number }`
- Response: Full cart object (same as GET /cart).

**PATCH /cart/items/:id**

- Request: `{ "quantity": number }`
- Response: Full cart object.

**DELETE /cart/items/:id** — Response: Full cart object.

**DELETE /cart** — Response: `{ "data": { "items": [], "subtotal": "0.00", ... } }`

**POST /cart/coupon**

- Request: `{ "code": string }`
- Response: Full cart object with `appliedCoupon` and updated `discount`, `total`.

**DELETE /cart/coupon** — Response: Full cart object.

### Error codes

- `CART_NOT_FOUND`, `PRODUCT_NOT_FOUND`, `INSUFFICIENT_STOCK`, `COUPON_INVALID`, `COUPON_EXPIRED`, `VALIDATION_ERROR`

### Mobile usage notes

- Send guest token or session id on every cart request until user logs in.
- After login, call `POST /auth/merge` to merge guest cart into customer.
- Re-fetch or use response cart after every add/update/remove/coupon.
- Show subtotal, discount, tax, shipping estimate, and total before checkout.

---

## 4. Checkout & Orders

**Purpose:** Create order from cart, list and detail for customer, tracking, cancel, refund visibility. All order endpoints are customer-scoped when authenticated.

### Endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/orders` | Required | Create order from cart |
| GET | `/orders` | Required | My orders (list) |
| GET | `/orders/:id` | Required | Order detail |
| GET | `/orders/:id/tracking` | Required | Tracking info |
| POST | `/orders/:id/cancel` | Required | Cancel order |
| GET | `/orders/:id/refunds` | Required | Refund status |

### Request / Response

**POST /orders**

- Request:

```json
{
  "shippingAddress": { "label", "street", "city", "state", "postalCode", "country" },
  "billingAddress": { "label", "street", "city", "state", "postalCode", "country" },
  "shippingMethodId": 1,
  "notes": "Leave at door",
  "paymentMethod": "card"
}
```

- Response (201): Full order object (see below).

**GET /orders**

- Query: `status` (pending, processing, shipped, delivered, cancelled), `page`, `pageSize`
- Response:

```json
{
  "data": [
    {
      "id": 1,
      "orderNumber": "ORD-1001",
      "status": "processing",
      "paymentStatus": "paid",
      "total": "71.97",
      "currency": "USD",
      "placedAt": "2025-02-20T12:00:00Z",
      "itemCount": 2
    }
  ],
  "meta": { "pagination": { "page": 1, "pageSize": 20, "total": 5 } }
}
```

**GET /orders/:id**

- Response (200):

```json
{
  "data": {
    "id": 1,
    "orderNumber": "ORD-1001",
    "status": "processing",
    "paymentStatus": "paid",
    "items": [
      { "productId", "name", "sku", "quantity", "unitPrice", "total" }
    ],
    "subtotal": "59.98",
    "discount": "0.00",
    "tax": "6.00",
    "shipping": "5.99",
    "total": "71.97",
    "currency": "USD",
    "shippingAddress": { ... },
    "billingAddress": { ... },
    "placedAt": "2025-02-20T12:00:00Z",
    "paidAt": "2025-02-20T12:01:00Z"
  }
}
```

**GET /orders/:id/tracking**

- Response: `{ "data": { "carrier", "trackingNumber", "trackingUrl", "status", "estimatedDelivery", "events": [] } }` or 404 if not shipped.

**POST /orders/:id/cancel**

- Request: `{ "reason"?: string }`
- Response: Updated order object. Returns 400 if order not cancellable.

**GET /orders/:id/refunds**

- Response: `{ "data": [ { "id", "amount", "reason", "status", "createdAt" } ] }`

### Error codes

- `CART_EMPTY`, `CART_EXPIRED`, `ADDRESS_INVALID`, `SHIPPING_METHOD_INVALID`, `ORDER_NOT_FOUND`, `ORDER_NOT_CANCELLABLE`, `VALIDATION_ERROR`

### Mobile usage notes

- Validate cart (non-empty, in-stock) before showing checkout; call create order only after user confirms.
- Show clear status and tracking; deep link to carrier URL when available.
- Disable cancel button when status is not cancellable (e.g. already shipped).

---

## 5. Payments Flow

**Purpose:** Initiate payment, gateway callback handling, order confirmation, failure handling, retry. Client never trusted for final payment state.

### Endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/payments/init` | Required | Initiate payment for order |
| GET | `/payments/orders/:orderId/status` | Required | Payment status for order |
| POST | `/payments/orders/:orderId/retry` | Required | Retry failed payment |

Gateway callback is server-to-server (e.g. `POST /payments/webhook` or gateway-specific URL); not called by mobile.

### Request / Response

**POST /payments/init**

- Request: `{ "orderId": number, "method": "card" | "paypal" | "cod", "returnUrl"?: string, "cancelUrl"?: string, "metadata"?: object }`
- Response (200):

```json
{
  "data": {
    "paymentId": "pay_xxx",
    "paymentUrl": "https://gateway.example.com/checkout/...",
    "clientSecret": null,
    "expiresAt": "2025-02-20T12:15:00Z"
  }
}
```

For SDK-based gateways (e.g. Stripe), `clientSecret` may be returned instead of `paymentUrl`.

**GET /payments/orders/:orderId/status**

- Response: `{ "data": { "status": "pending" | "paid" | "failed", "paidAt"?: string, "errorCode"?: string } }`

**POST /payments/orders/:orderId/retry**

- Request: `{ "method"?: string }`
- Response: Same as init (new paymentUrl or clientSecret).

### Error codes

- `ORDER_NOT_FOUND`, `ORDER_ALREADY_PAID`, `PAYMENT_FAILED`, `GATEWAY_ERROR`, `VALIDATION_ERROR`

### Mobile usage notes

- Open `paymentUrl` in browser or WebView, or use native SDK with `clientSecret`.
- On return to app, call `GET /payments/orders/:orderId/status` to confirm state; never trust client redirect alone.
- On failure, show error and offer retry via `POST /payments/orders/:orderId/retry`.

---

## 6. Shipping & Delivery

**Purpose:** Get shipping methods for an address, delivery fee, ETA. Used after address selection and before order creation.

### Endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/shipping/methods` | Optional | Get methods and cost for address |
| GET | `/shipping/zones` | Public | List zones (optional) |

### Request / Response

**POST /shipping/methods**

- Request: `{ "country": "US", "region"?: "CA", "postalCode"?: "90210" }` (and optionally cart id or items for weight/value rules)
- Response (200):

```json
{
  "data": [
    {
      "id": 1,
      "name": "Standard",
      "price": "5.99",
      "currency": "USD",
      "deliveryEstimate": "3-5 business days"
    },
    {
      "id": 2,
      "name": "Express",
      "price": "12.99",
      "currency": "USD",
      "deliveryEstimate": "1-2 business days"
    }
  ]
}
```

**GET /shipping/zones** — Optional; returns list of zone names/ids for UI. Response: `{ "data": [ { "id", "name" } ] }`

### Error codes

- `ADDRESS_REQUIRED`, `NO_METHODS_AVAILABLE`, `VALIDATION_ERROR`

### Mobile usage notes

- Call after user enters or selects shipping address; show methods and ETA before order create.
- Pass selected `shippingMethodId` in `POST /orders`.

---

## 7. Coupons & Offers

**Purpose:** Validate coupon, apply to cart, remove. Discount reflected in cart totals.

### Endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/coupons/validate` | Public | Validate code and get discount preview |
| POST | `/cart/coupon` | Guest or Customer | Apply coupon (see Cart) |
| DELETE | `/cart/coupon` | Guest or Customer | Remove coupon (see Cart) |

### Request / Response

**POST /coupons/validate**

- Request: `{ "code": string, "cartId"?: string }`
- Response (200):

```json
{
  "data": {
    "valid": true,
    "code": "SAVE10",
    "discountAmount": "10.00",
    "message": "10% off your order",
    "type": "percentage"
  }
}
```

If invalid: `valid: false`, `message` with reason.

### Error codes

- `COUPON_INVALID`, `COUPON_EXPIRED`, `COUPON_USAGE_LIMIT`, `COUPON_MIN_ORDER_NOT_MET`, `VALIDATION_ERROR`

### Mobile usage notes

- Validate before apply; show discount in cart and checkout summary.
- Apply via `POST /cart/coupon`; remove via `DELETE /cart/coupon`.

---

## 8. Reviews & Ratings

**Purpose:** Fetch reviews for product, post review (authenticated), rating aggregation for product cards and detail.

### Endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/products/:id/reviews` | Public | List reviews |
| GET | `/products/:id/reviews/summary` | Public | Rating summary |
| POST | `/products/:id/reviews` | Required | Create review |

### Request / Response

**GET /products/:id/reviews**

- Query: `page`, `pageSize`, `sortBy` (e.g. `createdAt`, `rating`), `sortDir`
- Response:

```json
{
  "data": [
    {
      "id": 1,
      "customerName": "Jane",
      "rating": 5,
      "title": "Great product",
      "body": "Exactly as described.",
      "createdAt": "2025-02-01T10:00:00Z",
      "status": "approved"
    }
  ],
  "meta": { "pagination": { "page": 1, "pageSize": 20, "total": 10 } }
}
```

**GET /products/:id/reviews/summary**

- Response: `{ "data": { "averageRating": 4.2, "totalCount": 10, "countByRating": { "5": 6, "4": 2, "3": 1, "2": 0, "1": 1 } } }`

**POST /products/:id/reviews**

- Request: `{ "rating": number (1-5), "title": string, "body": string }`
- Response: Created review object (may include `status: "pending"` until moderation).

### Error codes

- `PRODUCT_NOT_FOUND`, `ALREADY_REVIEWED`, `PURCHASE_REQUIRED` (if policy requires purchase), `VALIDATION_ERROR`

### Mobile usage notes

- Show summary on product card and detail; list reviews on product page.
- Optional: allow post only for purchased products (enforce in backend).

---

## 9. Wishlist (Custom API)

**Purpose:** Add, remove, fetch wishlist. Customer-only; persisted per account.

### Endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/wishlist` | Required | List wishlist items |
| POST | `/wishlist` | Required | Add item |
| DELETE | `/wishlist/items/:id` | Required | Remove by line id |
| DELETE | `/wishlist/items` | Required | Remove by productId (query) |

### Request / Response

**GET /wishlist**

- Response: `{ "data": [ { "id", "productId", "variationId", "product": { ... product DTO ... }, "addedAt" } ] }`

**POST /wishlist**

- Request: `{ "productId": number, "variationId"?: number }`
- Response: Updated wishlist array or `{ "data": { "id", "productId", "variationId", "addedAt" } }`

**DELETE /wishlist/items/:id** — Response: `{ "data": { "success": true } }` or updated list.

**DELETE /wishlist/items?productId=1** — Response: same.

### Error codes

- `PRODUCT_NOT_FOUND`, `ALREADY_IN_WISHLIST`, `UNAUTHORIZED`, `VALIDATION_ERROR`

### Mobile usage notes

- Auth required; sync wishlist after login.
- Optional: cache locally and merge with server on next fetch.

---

## 10. Notifications

**Purpose:** Push registration, in-app list, read state. Order updates and offers triggered by backend/webhooks.

### Endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/notifications/register` | Required | Register device for push |
| DELETE | `/notifications/register` | Required | Unregister token |
| GET | `/notifications` | Required | In-app notification list |
| PATCH | `/notifications/:id/read` | Required | Mark as read |

### Request / Response

**POST /notifications/register**

- Request: `{ "deviceToken": string, "platform": "ios" | "android", "topics"?: string[] }`
- Response: `{ "data": { "success": true } }`

**DELETE /notifications/register**

- Request: `{ "deviceToken": string }`
- Response: `{ "data": { "success": true } }`

**GET /notifications**

- Query: `page`, `pageSize`, `unreadOnly`
- Response: `{ "data": [ { "id", "title", "body", "type", "referenceId", "readAt", "createdAt" } ], "meta": { "pagination": {} } }`

**PATCH /notifications/:id/read**

- Request: `{}`
- Response: `{ "data": { "id", "readAt": "..." } }`

### Webhook triggers (backend)

- Order status change, payment completed/failed, promotion (from admin push campaigns). Payload can include `referenceId`, `type`, deep link path.

### Error codes

- `VALIDATION_ERROR`, `UNAUTHORIZED`

### Mobile usage notes

- Register device token after login; unregister on logout.
- Handle order and offer topics; use deep link from payload to open order or offer screen.

---

## 11. Store Meta & Config

**Purpose:** Currency, tax display, locale, app UI config (feature flags, banners, menus). Load on app init.

### Endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/store/config` | Public | Store meta (currency, tax, locale) |
| GET | `/store/config/ui` | Public | App UI config (features, banners, menus) |

### Request / Response

**GET /store/config**

- Response (200):

```json
{
  "data": {
    "currency": "USD",
    "currencySymbol": "$",
    "taxDisplay": "inclusive",
    "locale": "en-US",
    "timezone": "America/Los_Angeles"
  }
}
```

**GET /store/config/ui**

- Response (200):

```json
{
  "data": {
    "features": { "wishlist": true, "reviews": true },
    "banners": [
      { "id": 1, "imageUrl": "https://...", "link": "/category/1", "position": 1 }
    ],
    "menus": {
      "footer": [ { "label": "About", "url": "/about" } ],
      "main": [ { "label": "Categories", "url": "/categories" } ]
    }
  }
}
```

### Error codes

- None expected (public, always available).

### Mobile usage notes

- Load on app init; drive currency format, tax label, feature toggles, banner carousel, menu links.

---

## 12. Webhooks & Sync (Backend / Admin)

**Purpose:** Inventory sync, order sync, status updates, payment events. For external systems or admin; not called by mobile app.

### Event types

- `order.created`, `order.updated`, `order.cancelled`
- `payment.completed`, `payment.failed`
- `product.updated`, `stock.updated`

### Contract (typical)

- **Registration:** Admin or config stores delivery URL and subscribed events.
- **Delivery:** POST to subscriber URL with payload (e.g. `event`, `entity`, `id`, `payload`, `timestamp`).
- **Signing:** Header e.g. `X-Webhook-Signature: HMAC-SHA256(payload, secret)` for verification.
- **Retries:** Exponential backoff; optional `X-Delivery-Id` for idempotency.

### Payload example

```json
{
  "event": "order.updated",
  "entity": "order",
  "id": 1001,
  "payload": { "orderNumber": "ORD-1001", "status": "shipped", "previousStatus": "processing" },
  "timestamp": "2025-02-20T12:00:00Z"
}
```

### Mobile usage notes

- Not called by mobile; document for backend and integration developers.
