# Ecommerce Admin Backend Blueprint (Node.js + Express + PostgreSQL)

## 1. Scope & Principles

- **Scope**
  - Backend for an ecommerce **admin panel** managing:
    - Orders, returns & refunds
    - Products, categories, tags, attributes, inventory
    - Customers & support tickets
    - Admin staff users, roles & permissions
    - Payments & transactions
    - Shipping zones & rates
    - Coupons / discounts & push notifications
    - Content / CMS (pages, posts, banners, menus)
    - Taxes & reports / analytics
- **Tech stack**
  - Node.js, Express.js, PostgreSQL, REST API (JSON)
- **Key design decisions**
  - **Single-tenant, single-store** for now, but core tables ready for multi-store via optional `store_id`.
  - **Soft deletes** via `deleted_at` + status columns (`draft/published/trash/...`); hard delete only for low-risk/ephemeral data.
  - **Auditability**:
    - History tables for critical flows (orders, returns, payments, tickets).
    - Generic `audit_log` table for admin actions.
  - **RBAC**:
    - `roles` + `permissions` + `role_permissions` join, mirroring the UI’s resource/action matrix (Orders, Products, Customers, Content, Settings, etc.).

## 2. Database Schema (PostgreSQL)

### 2.1 Conventions

- **PKs**: `BIGSERIAL PRIMARY KEY id`.
- **Timestamps**: `created_at`, `updated_at` (TIMESTAMPTZ, default `now()`); DB trigger to auto-update `updated_at`.
- **Soft delete**: `deleted_at TIMESTAMPTZ NULL`; all “active” queries include `deleted_at IS NULL`.
- **Status enums**: use PostgreSQL enums (recommended) for `order_status`, `product_status`, etc.
- **Multi-store**: core business tables include `store_id BIGINT NULL REFERENCES stores (id)` when/if you add a `stores` table.

### 2.2 Auth, Admins, Roles & Permissions

**Enums**

- `admin_status_enum`: `('active','suspended','invited')`

**Core tables**

- `admins`
  - `id`, `store_id`, `name`, `email (CITEXT UNIQUE)`, `phone`, `password_hash`, `status`, `last_login_at`,
    `invited_at`, `created_at`, `updated_at`, `deleted_at`.
  - Indexes: `UNIQUE (email)`, `INDEX (status)`, `INDEX (store_id)`.

- `roles`
  - `id`, `store_id`, `name`, `key` (e.g. `admin`, `manager`), `description`, `is_system`, `users_count`,
    `created_at`, `updated_at`, `deleted_at`.
  - Indexes: `UNIQUE (key, store_id)`.

- `permissions`
  - `id`, `resource` (`orders`, `products`, `customers`, `content`, `settings`, etc.), `action` (`view`, `create`, `edit`, `delete`, `refund`, `publish`, ...), `description`.
  - Index: `UNIQUE (resource, action)`.

- `role_permissions`
  - `role_id`, `permission_id`, `created_at`.
  - PK: `(role_id, permission_id)`.

- `admin_roles`
  - `admin_id`, `role_id`, `created_at`.
  - PK: `(admin_id, role_id)`.

- `refresh_tokens`
  - `id`, `admin_id`, `token_hash`, `user_agent`, `ip_address (INET)`, `expires_at`, `revoked_at`, `created_at`.
  - Indexes: `INDEX (admin_id)`, `INDEX (token_hash)`.

- `audit_log`
  - `id`, `admin_id`, `action` (e.g. `order.status_change`), `entity_type` (`order`, `coupon`, `ticket`, ...),
    `entity_id`, `metadata JSONB`, `ip_address`, `created_at`.
  - Indexes: `(entity_type, entity_id)`, `(admin_id, created_at)`.

### 2.3 Customers & Support

**Enums**

- `customer_type_enum`: `('registered','guest')`
- `customer_status_enum`: `('active','suspended','terminated')`
- `address_type_enum`: `('billing','shipping')`
- `ticket_priority_enum`: `('low','medium','high')`
- `ticket_status_enum`: `('open','in_progress','resolved','closed')`
- `message_author_enum`: `('admin','customer')`

**Tables**

- `customers`
  - `id`, `store_id`, `name`, `email (CITEXT, nullable for guests)`, `phone`, `type`, `status`,
    `last_login_at`, `created_at`, `updated_at`, `deleted_at`.
  - Indexes: `(email)`, `(status)`.

- `customer_addresses`
  - `id`, `customer_id`, `label`, `type`, `street`, `city`, `state`, `postal_code`, `country`,
    `is_default`, `created_at`, `updated_at`, `deleted_at`.

- `support_tickets`
  - `id`, `store_id`, `customer_id (nullable)`, `subject`, `description`, `priority`, `status`,
    `assigned_to (admin)`, `due_date`, `last_updated_at`, `created_at`, `updated_at`, `deleted_at`.
  - Indexes: `(status, priority)`, `(assigned_to)`.

- `support_ticket_messages`
  - `id`, `ticket_id`, `author_type`, `admin_id (nullable)`, `customer_id (nullable)`, `body`, `created_at`.

### 2.4 Catalog, Categories, Tags, Attributes, Reviews

**Enums**

- `product_status_enum`: `('published','draft','scheduled')`
- `stock_status_enum`: `('in_stock','out_of_stock','preorder')`
- `category_status_enum`: `('active','inactive')`
- `tag_status_enum`: `('active','inactive')`
- `review_status_enum`: `('pending','approved','rejected')`

**Tables**

- `products`
  - `id`, `store_id`, `name`, `slug (UNIQUE)`, `sku (UNIQUE)`, `description`, `price NUMERIC(12,2)`,
    `status`, `stock_status`, `stock_quantity`, `low_stock_threshold`, `published_at`,
    `expiry_start_at`, `expiry_end_at`, `main_image_url`, `metadata JSONB`,
    `created_at`, `updated_at`, `deleted_at`.
  - Indexes: `(status, deleted_at)`, `(stock_status, stock_quantity)`, `(published_at)`.

- `product_images`
  - `id`, `product_id`, `url`, `position`, `created_at`.

- `categories` (product)
  - `id`, `store_id`, `name`, `slug (UNIQUE)`, `parent_id`, `status`, `products_count`,
    `created_at`, `updated_at`, `deleted_at`.

- `tags` (product)
  - `id`, `store_id`, `name`, `slug (UNIQUE)`, `status`, `products_count`,
    `created_at`, `updated_at`, `deleted_at`.

- `product_categories`
  - `product_id`, `category_id`, PK `(product_id, category_id)`.

- `product_tags`
  - `product_id`, `tag_id`, PK `(product_id, tag_id)`.

- `attributes`
  - `id`, `store_id`, `name`, `slug`, `created_at`, `updated_at`, `deleted_at`.

- `attribute_values`
  - `id`, `attribute_id`, `value`, `slug`, `created_at`, `updated_at`, `deleted_at`.

- `product_attribute_values`
  - `product_id`, `attribute_value_id`, PK `(product_id, attribute_value_id)`.

- `product_reviews`
  - `id`, `product_id`, `customer_id (nullable)`, `rating INT CHECK 1–5`, `title`, `body`,
    `status`, `created_at`, `updated_at`, `deleted_at`.
  - Indexes: `(product_id, status)`.

### 2.5 Orders, Returns, Payments

**Enums**

- `order_status_enum`: `('pending','processing','shipped','delivered','cancelled')`
- `payment_status_enum`: `('unpaid','paid','refunded','failed','pending')`
- `return_status_enum`: `('requested','approved','in_transit','refunded','rejected')`
- `return_method_enum`: `('original_payment','wallet')`
- `transaction_status_enum`: `('success','failed','pending','refunded')`
- `payment_method_enum`: `('card','paypal','bank_transfer','cod')`

**Order tables**

- `orders`
  - `id`, `store_id`, `order_number (UNIQUE)`, `customer_id`, `customer_name`, `customer_email`,
    `customer_phone`, `status`, `payment_status`,
    `subtotal_amount`, `discount_amount`, `tax_amount`, `shipping_amount`, `total_amount`, `currency`,
    `shipping_address JSONB`, `billing_address JSONB`,
    `shipping_method_id`, `coupon_id`, `placed_at`, `paid_at`, `cancelled_at`,
    `notes`, `created_at`, `updated_at`, `deleted_at`.
  - Indexes: `(status, placed_at)`, `(payment_status)`, `(customer_id, created_at)`.

- `order_items`
  - `id`, `order_id`, `product_id (nullable)`, `sku`, `name`, `quantity`,
    `unit_price`, `discount_amount`, `tax_amount`, `total_amount`, `metadata JSONB`.

- `order_status_history`
  - `id`, `order_id`, `from_status`, `to_status`, `changed_by (admin)`, `reason`, `created_at`.

**Returns & refunds**

- `returns`
  - `id`, `store_id`, `return_number (UNIQUE)`, `order_id`, `customer_id (nullable)`,
    `reason`, `status`, `method`, `refund_amount`,
    `requested_at`, `processed_at`, `created_at`, `updated_at`, `deleted_at`.

- `return_items`
  - `id`, `return_id`, `order_item_id`, `quantity`, `reason`.

- `return_status_history`
  - `id`, `return_id`, `from_status`, `to_status`, `changed_by`, `reason`, `created_at`.

**Payments**

- `payments`
  - `id`, `store_id`, `transaction_id (UNIQUE)`, `order_id`, `customer_id (nullable)`,
    `method`, `amount`, `currency`, `status`,
    `error_code`, `error_message`, `raw_response JSONB`,
    `captured_at`, `created_at`, `updated_at`.

- `payment_refunds`
  - `id`, `payment_id`, `return_id (nullable)`, `amount`, `reason`, `created_by (admin)`, `created_at`.

### 2.6 Shipping

**Enums**

- `shipping_rate_type_enum`: `('flat','weight_based','order_value_based')`

**Tables**

- `shipping_zones`
  - `id`, `store_id`, `name`, `description`, `created_at`, `updated_at`, `deleted_at`.

- `shipping_zone_regions`
  - `id`, `zone_id`, `country CHAR(2)`, `region`, `created_at`, `updated_at`.

- `shipping_rates`
  - `id`, `store_id`, `zone_id`, `name`, `type`, `description`,
    `min_value`, `max_value`, `price`, `currency`, `delivery_estimate`,
    `created_at`, `updated_at`, `deleted_at`.

### 2.7 Coupons & Marketing (Push)

**Enums**

- `coupon_type_enum`: `('percentage','fixed','free_shipping')`
- `coupon_status_enum`: `('active','expired','scheduled','draft','trash')`
- `coupon_scope_enum`: `('all_products','specific_products','categories')`
- `push_status_enum`: `('sent','scheduled','failed','draft','trash')`

**Coupons**

- `coupons`
  - `id`, `store_id`, `code (UNIQUE)`, `type`, `value`, `min_order`, `max_discount`,
    `description`, `usage_limit`, `used_count`, `valid_from`, `valid_to`,
    `status`, `scope_type`, `created_at`, `updated_at`, `deleted_at`.

- `coupon_products`
  - `coupon_id`, `product_id`, PK `(coupon_id, product_id)`.

- `coupon_categories`
  - `coupon_id`, `category_id`, PK `(coupon_id, category_id)`.

- `coupon_redemptions`
  - `id`, `coupon_id`, `order_id`, `customer_id`, `amount`, `created_at`.

**Push notifications**

- `push_campaigns`
  - `id`, `store_id`, `title`, `body`, `segment`,
    `scheduled_at`, `sent_at`, `sent_count`, `click_count`,
    `status`, `created_by (admin)`, `created_at`, `updated_at`, `deleted_at`.

### 2.8 Content / CMS

**Enums**

- `content_status_enum`: `('published','draft','scheduled','trash','archived')`
- `banner_status_enum`: same/compatible set as above.

**Tables**

- `pages`
  - `id`, `store_id`, `title`, `slug (UNIQUE)`, `content`,
    `status`, `author_id`, `last_updated_at`, `published_at`,
    `created_at`, `updated_at`, `deleted_at`.

- `posts`
  - `id`, `store_id`, `title`, `slug (UNIQUE)`, `content`, `image_url`,
    `status`, `author_id`, `category_id`, `published_at`,
    `created_at`, `updated_at`, `deleted_at`.

- `post_categories`
  - `id`, `store_id`, `name`, `slug (UNIQUE)`, `parent_id`,
    `created_at`, `updated_at`, `deleted_at`.

- `post_tags`
  - `id`, `store_id`, `name`, `slug (UNIQUE)`, `created_at`, `updated_at`, `deleted_at`.

- `post_post_tags`
  - `post_id`, `tag_id`, PK `(post_id, tag_id)`.

- `banners`
  - `id`, `store_id`, `name`, `image_url`,
    `status`, `author_id`, `last_updated_at`, `published_at`,
    `created_at`, `updated_at`, `deleted_at`.

- `menus`
  - `id`, `store_id`, `name`, `key`, `created_at`, `updated_at`.

- `menu_items`
  - `id`, `menu_id`, `parent_id`, `label`, `url`, `position`,
    `created_at`, `updated_at`.

### 2.9 Taxes & Analytics

**Enums**

- `tax_product_type_enum`: `('all','digital','physical')`

**Tables**

- `tax_rules`
  - `id`, `store_id`, `name`, `region`, `rate NUMERIC(5,2)`,
    `product_type`, `priority`, `enabled`,
    `created_at`, `updated_at`, `deleted_at`.

- `order_taxes`
  - `id`, `order_id`, `tax_rule_id`, `amount`, `created_at`.

- `daily_metrics`
  - `id`, `store_id`, `date`,
    `orders_count`, `sales_amount`, `customers_count`,
    `refunds_amount`, `tax_amount`, `created_at`.

---

## 3. REST API Specification (by Module)

**Global conventions**

- Base URL: `/api/v1`.
- Auth: `Authorization: Bearer <access_token>` (admin).
- Pagination: `page`, `pageSize` (default 1, 20; max 100).
- Sorting: `sortBy` (whitelist), `sortDir` (`asc`/`desc`).
- Response envelope:

```json
{
  "data": {},
  "meta": {
    "pagination": {
      "page": 1,
      "pageSize": 20,
      "total": 135
    }
  }
}
```

- Error envelope:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid payload",
    "details": { "field": "email", "reason": "Invalid email" }
  }
}
```

> Below, “Auth” indicates required permission(s); all endpoints are admin-only unless noted.

### 3.1 Auth

| Method | Path                    | Auth   | Description           |
| ------ | ----------------------- | ------ | --------------------- |
| POST   | `/auth/login`           | Public | Admin login           |
| POST   | `/auth/refresh`         | Public | Refresh access token  |
| POST   | `/auth/logout`          | Auth   | Revoke refresh token  |
| GET    | `/auth/me`              | Auth   | Current admin profile |
| POST   | `/auth/change-password` | Auth   | Change own password   |

- Request bodies:
  - Login: `{ "email": string, "password": string }`
  - Refresh: `{ "refreshToken": string }`
  - Change password: `{ "currentPassword": string, "newPassword": string }`
- Error cases: `INVALID_CREDENTIALS`, `ACCOUNT_SUSPENDED`, `TOKEN_EXPIRED`, `TOKEN_REVOKED`.

### 3.2 Admin Users, Roles & Permissions

**Admin users**

| Method | Path               | Auth                 | Notes                       |
| ------ | ------------------ | -------------------- | --------------------------- |
| GET    | `/admin/users`     | `admin:users:view`   | List admins                 |
| POST   | `/admin/users`     | `admin:users:create` | Create/invite admin         |
| GET    | `/admin/users/:id` | `admin:users:view`   | Details                     |
| PATCH  | `/admin/users/:id` | `admin:users:edit`   | Update (role, status, etc.) |
| DELETE | `/admin/users/:id` | `admin:users:delete` | Soft delete                 |

- Filters: `role`, `status`, `q` (name/email).

**Roles & permissions**

| Method | Path                           | Auth                 | Description                |
| ------ | ------------------------------ | -------------------- | -------------------------- |
| GET    | `/admin/roles`                 | `admin:roles:view`   | List roles                 |
| POST   | `/admin/roles`                 | `admin:roles:create` | Create role                |
| GET    | `/admin/roles/:id`             | `admin:roles:view`   | Role details               |
| PATCH  | `/admin/roles/:id`             | `admin:roles:edit`   | Update                     |
| DELETE | `/admin/roles/:id`             | `admin:roles:delete` | Soft delete                |
| GET    | `/admin/roles/:id/permissions` | `admin:roles:view`   | Get permissions matrix     |
| PUT    | `/admin/roles/:id/permissions` | `admin:roles:edit`   | Replace permissions matrix |

- Permissions payload: `{ "permissions": [ { "resource": "orders", "actions": ["view","edit"] }, ... ] }`.

### 3.3 Products, Categories, Inventory, Reviews

**Products**

| Method | Path                    | Auth              | Notes                     |
| ------ | ----------------------- | ----------------- | ------------------------- |
| GET    | `/products`             | `products:view`   | List products             |
| POST   | `/products`             | `products:create` | Create product            |
| GET    | `/products/:id`         | `products:view`   | Detail                    |
| PATCH  | `/products/:id`         | `products:edit`   | Update                    |
| DELETE | `/products/:id`         | `products:delete` | Soft delete (Trash)       |
| POST   | `/products/:id/restore` | `products:edit`   | Restore from Trash        |
| POST   | `/products/bulk`        | `products:edit`   | Bulk status/trash updates |

- Filters: `status`, `categoryId`, `tagId`, `stockStatus`, `q`.
- Typical response: `data` includes list of product DTOs matching UI fields (name, SKU, stock, price, categories, tags, status, publishedAt, etc.).

**Categories / Tags / Attributes**

- Similar CRUD under:
  - `/product-categories`
  - `/product-tags`
  - `/product-attributes`

Each supports listing with status filters, creation, update, and soft-delete.

**Inventory**

| Method | Path                            | Auth            | Description           |
| ------ | ------------------------------- | --------------- | --------------------- |
| GET    | `/inventory/stock-alerts`       | `products:view` | Low/out-of-stock list |
| PATCH  | `/inventory/products/:id/stock` | `products:edit` | Adjust stock & status |

**Reviews**

| Method | Path                   | Auth               | Description    |
| ------ | ---------------------- | ------------------ | -------------- |
| GET    | `/product-reviews`     | `reviews:view`     | List reviews   |
| PATCH  | `/product-reviews/:id` | `reviews:moderate` | Approve/reject |
| DELETE | `/product-reviews/:id` | `reviews:delete`   | Soft delete    |

- Filters: `status`, `productId`, `rating`, `q`.

### 3.4 Orders, Returns, Payments

**Orders**

| Method | Path                 | Auth            | Description            |
| ------ | -------------------- | --------------- | ---------------------- |
| GET    | `/orders`            | `orders:view`   | List orders            |
| POST   | `/orders`            | `orders:create` | Create order (manual)  |
| GET    | `/orders/:id`        | `orders:view`   | Order details          |
| PATCH  | `/orders/:id`        | `orders:edit`   | Update notes/addresses |
| POST   | `/orders/:id/status` | `orders:edit`   | Change status          |
| POST   | `/orders/:id/cancel` | `orders:edit`   | Cancel order           |
| DELETE | `/orders/:id`        | `orders:delete` | Soft delete (Trash)    |

- Filters: `status`, `paymentStatus`, `from`, `to`, `customerId`, `q` (order number/customer/product).

**Returns & refunds**

| Method | Path                  | Auth              | Description           |
| ------ | --------------------- | ----------------- | --------------------- |
| GET    | `/returns`            | `returns:view`    | List returns          |
| POST   | `/returns`            | `returns:create`  | Create return request |
| GET    | `/returns/:id`        | `returns:view`    | Return details        |
| POST   | `/returns/:id/status` | `returns:edit`    | Update status         |
| POST   | `/returns/:id/refund` | `payments:refund` | Trigger refund        |

**Payments / transactions**

| Method | Path                                | Auth              | Description        |
| ------ | ----------------------------------- | ----------------- | ------------------ |
| GET    | `/payments/transactions`            | `payments:view`   | List transactions  |
| GET    | `/payments/transactions/:id`        | `payments:view`   | Transaction detail |
| POST   | `/payments/transactions/:id/refund` | `payments:refund` | Refund transaction |

- Filters: `status`, `method`, `orderId`, `q` (txn or order), `from`, `to`.

### 3.5 Shipping

| Method | Path                  | Auth            | Description |
| ------ | --------------------- | --------------- | ----------- |
| GET    | `/shipping/zones`     | `shipping:view` | List zones  |
| POST   | `/shipping/zones`     | `shipping:edit` | Create zone |
| PATCH  | `/shipping/zones/:id` | `shipping:edit` | Update zone |
| DELETE | `/shipping/zones/:id` | `shipping:edit` | Delete zone |
| GET    | `/shipping/rates`     | `shipping:view` | List rates  |
| POST   | `/shipping/rates`     | `shipping:edit` | Create rate |
| PATCH  | `/shipping/rates/:id` | `shipping:edit` | Update rate |
| DELETE | `/shipping/rates/:id` | `shipping:edit` | Delete rate |

- Filters: `zoneId`.

### 3.6 Customers & Support

**Customers**

| Method | Path             | Auth               | Description        |
| ------ | ---------------- | ------------------ | ------------------ |
| GET    | `/customers`     | `customers:view`   | List customers     |
| GET    | `/customers/:id` | `customers:view`   | Customer details   |
| PATCH  | `/customers/:id` | `customers:edit`   | Update status/info |
| DELETE | `/customers/:id` | `customers:delete` | Soft delete        |

- Filters: `type`, `status`, `q`.

**Support tickets**

| Method | Path                            | Auth             | Description                     |
| ------ | ------------------------------- | ---------------- | ------------------------------- |
| GET    | `/support/tickets`              | `support:view`   | List tickets                    |
| POST   | `/support/tickets`              | `support:create` | Create ticket                   |
| GET    | `/support/tickets/:id`          | `support:view`   | Ticket detail + messages        |
| PATCH  | `/support/tickets/:id`          | `support:edit`   | Update status/priority/assignee |
| POST   | `/support/tickets/:id/messages` | `support:reply`  | Add reply                       |

- Filters: `status`, `priority`, `assignedTo`, `q`.

### 3.7 Coupons & Push Notifications

**Coupons**

| Method | Path                               | Auth           | Description      |
| ------ | ---------------------------------- | -------------- | ---------------- |
| GET    | `/marketing/coupons`               | `coupons:view` | List coupons     |
| POST   | `/marketing/coupons`               | `coupons:edit` | Create coupon    |
| GET    | `/marketing/coupons/:id`           | `coupons:view` | Coupon detail    |
| PATCH  | `/marketing/coupons/:id`           | `coupons:edit` | Update coupon    |
| DELETE | `/marketing/coupons/:id`           | `coupons:edit` | Soft delete      |
| POST   | `/marketing/coupons/:id/duplicate` | `coupons:edit` | Duplicate coupon |

- Filters: `status`, `type`, `q`, `from`, `to`.

**Push notifications**

| Method | Path                            | Auth        | Description             |
| ------ | ------------------------------- | ----------- | ----------------------- |
| GET    | `/marketing/push`               | `push:view` | List campaigns          |
| POST   | `/marketing/push`               | `push:edit` | Create (send/schedule)  |
| GET    | `/marketing/push/:id`           | `push:view` | Campaign detail + stats |
| PATCH  | `/marketing/push/:id`           | `push:edit` | Update                  |
| POST   | `/marketing/push/:id/cancel`    | `push:edit` | Cancel scheduled        |
| POST   | `/marketing/push/:id/duplicate` | `push:edit` | Duplicate               |

### 3.8 Content / CMS

**Pages**

| Method | Path                 | Auth           | Description |
| ------ | -------------------- | -------------- | ----------- |
| GET    | `/content/pages`     | `content:view` | List pages  |
| POST   | `/content/pages`     | `content:edit` | Create page |
| GET    | `/content/pages/:id` | `content:view` | Page detail |
| PATCH  | `/content/pages/:id` | `content:edit` | Update page |
| DELETE | `/content/pages/:id` | `content:edit` | Soft delete |

**Posts, banners, menus**

- Similar CRUD under:
  - `/content/posts`, `/content/posts/categories`, `/content/posts/tags`
  - `/content/banners`
  - `/content/menus`, `/content/menus/:id/items`

### 3.9 Taxes & Dashboard Analytics

**Tax rules & reports**

| Method | Path               | Auth         | Description         |
| ------ | ------------------ | ------------ | ------------------- |
| GET    | `/taxes/rules`     | `taxes:view` | List rules          |
| POST   | `/taxes/rules`     | `taxes:edit` | Create rule         |
| PATCH  | `/taxes/rules/:id` | `taxes:edit` | Update rule         |
| DELETE | `/taxes/rules/:id` | `taxes:edit` | Soft delete         |
| GET    | `/taxes/reports`   | `taxes:view` | Region/date summary |

- Report filters: `from`, `to`, `region`, `type` (`gst_summary`,`by_order`,`by_rate`).

**Dashboard**

| Method | Path                      | Auth            | Description                      |
| ------ | ------------------------- | --------------- | -------------------------------- |
| GET    | `/dashboard/summary`      | `reports:view`  | Main cards (sales, orders, etc.) |
| GET    | `/dashboard/orders`       | `reports:view`  | Orders over time (chart)         |
| GET    | `/dashboard/stock-alerts` | `products:view` | Stock alerts                     |
| GET    | `/dashboard/customers`    | `reports:view`  | Customer metrics                 |
| GET    | `/dashboard/payments`     | `reports:view`  | Payment breakdown                |

---

## 4. Auth & Authorization Design

### 4.1 Token Model

- **Access token**
  - Short-lived JWT (e.g. 15min).
  - Claims: `sub` (admin id), `roles`, maybe `store_id`, `jti`.
- **Refresh token**
  - Long-lived (7–30 days).
  - Random opaque string or JWT; stored hashed in `refresh_tokens`.
  - Supports rotation and revocation.

### 4.2 Flows

- **Login**
  - Verify credentials; check `status`/`deleted_at`.
  - Create `refresh_tokens` row; issue access + refresh tokens.
  - Include resolved roles and permissions in login response (and optionally access token claims).

- **Refresh**
  - Validate refresh token; look up `refresh_tokens.token_hash`.
  - Check `expires_at` & `revoked_at`.
  - Rotate token: revoke old, create new.

- **Logout**
  - Revoke refresh token (set `revoked_at`).

- **Password change**
  - Verify current password; hash new password.
  - Invalidate all existing refresh tokens for that admin.

### 4.3 RBAC

- Permissions are `{resource, action}` pairs (e.g. `orders:view`, `orders:edit`, `orders:refund`).
- Roles bundle permissions:
  - `Admin`: all.
  - `Manager`: orders/products/customers/marketing/content – but not role/permission/system settings.
  - `Support`: support tickets, customers (view), orders (view).
  - `ContentManager`: content + marketing only.

- On login:
  - Load roles → role_permissions → permissions.
  - Cache in memory/Redis and/or embed into JWT.

### 4.4 Middleware

- `authMiddleware`
  - Parse and verify JWT.
  - Attach `req.user = { id, email, roles, permissions, storeId }`.

- `requireRole(roleKey)`
  - Ensure `roleKey` in `req.user.roles`.

- `requirePermission(resource, action)`
  - Ensure `{resource, action}` in `req.user.permissions`.
  - Used on routes: e.g. orders routes call `requirePermission('orders', 'view')`.

- `auditMiddleware` / helpers
  - For mutating endpoints, record `audit_log` with:
    - `admin_id`, `action`, `entity_type`, `entity_id`, `metadata` (before/after diffs, status changes).

---

## 5. Backend Folder Architecture (Node + Express)

Recommended layout:

src/
app.ts # Express app setup
server.ts # HTTP server bootstrap

config/
index.ts # env loading, configuration

db/
index.ts # DB client (pg/knex/prisma)
migrations/ # SQL or migration scripts
seeds/ # seed scripts (roles, perms, superadmin)

modules/
auth/
auth.routes.ts
auth.controller.ts
auth.service.ts
auth.repository.ts
auth.validators.ts
admins/
admins.routes.ts
admins.controller.ts
admins.service.ts
admins.repository.ts
admins.validators.ts
roles/
products/
customers/
orders/
payments/
shipping/
coupons/
marketing/
content/
support/
taxes/
dashboard/
... # each module mirrors this pattern

middlewares/
auth.middleware.ts
rbac.middleware.ts
error.middleware.ts
rate-limit.middleware.ts
request-logger.middleware.ts

utils/
crypto.ts # hashing helpers
jwt.ts # token helpers
pagination.ts
logger.ts
validation.ts

types/
express.d.ts # augment Request with user

lib/
queue.ts # background jobs
mailer.ts # email/push integration

- Each module exposes:
  - `*.routes.ts` — Express routes + middleware
  - `*.controller.ts` — HTTP-level logic (parse & validate request, call service, shape response)
  - `*.service.ts` — Business logic (transactions, workflows)
  - `*.repository.ts` — Database queries
  - `*.validators.ts` — Schema validation

---

## 6. Security Best Practices

### 6.1 SQL Injection & Validation

- Use **parameterized queries only** (`pg` / `Knex` / `Prisma`).
- Whitelist `sortBy` and other dynamic fields; reject unknown columns.
- Centralize validation using a schema library (**Zod / Joi / Yup**) per endpoint.

**Validate:**

- ID params (numeric, positive)
- Enums (status / type / method)
- Date ranges (`from <= to`)
- Pagination bounds

---

### 6.2 Rate Limiting & Abuse Protection

- Global rate limit: **100 req / 15 min per IP**
- Stronger limits on:
  - `/auth/login`
  - `/auth/refresh`
  - Password reset endpoints
- Consider **CAPTCHA** if login abuse is detected.

---

### 6.3 Secure Headers & CORS

- Use `helmet`:
  - HSTS
  - No-sniff
  - Frameguard
  - XSS filters

- Configure **CORS**:
  - Restrict origins to **admin panel domain(s)**
  - Allow credentials **only where needed**

---

### 6.4 Password & Token Security

**Password hashing:**

- `bcrypt` (cost **10–12**) or `argon2id`

**Tokens:**

- Strong secrets from **environment variables** (rotatable)
- Short-lived **access tokens**
- Limited-lifetime **refresh tokens**
- Store refresh tokens **hashed**
- Track:
  - `expires_at`
  - `revoked_at`
- Invalidate **all refresh tokens** on:
  - Password change
  - Account compromise

---

### 6.5 Authorization & Multi-Tenancy

- Enforce **authentication + permission checks** on all non-public routes.
- Double-check `store_id` on all queries once multi-store is enabled.
- Ensure **superadmin** bypasses store filters where appropriate.

---

### 6.6 Logging, Monitoring & Auditing

- Use **structured logs (JSON)** with:
  - Correlation IDs
  - Timestamps
  - Levels
  - Route
  - Latency

**Log:**

- Auth events:
  - Login success/failure
  - Password changes
- All writes:
  - Create / Update / Delete
  - Status changes via `audit_log`

- Obfuscate or skip **sensitive data**:
  - Passwords
  - Full card details

- Integrate centralized monitoring:
  - Datadog
  - ELK stack

---

### 6.7 Transport & Secrets

- Enforce **HTTPS** in production (load balancer / reverse proxy).
- Store secrets in:
  - Environment variables
  - Secret managers (Vault / AWS SSM)
- Never commit secrets to **git**.
- Implement health checks:
  - `/healthz`
  - `/readyz`
