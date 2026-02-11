# Subscriptions & In-App Products

Tools for managing monetization — subscriptions, in-app products, and voided purchases.

---

## list_subscriptions

List all subscription products for an app.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |

### Response

Each subscription includes:
- `product_id` — Subscription product ID
- `package_name` — App package name
- `status` — Subscription status
- `base_plans` — List of base plan definitions

### Example

```
list_subscriptions("com.example.myapp")
```

---

## get_subscription_status

Check the status of a specific subscription purchase.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `subscription_id` | string | Yes | Subscription product ID |
| `purchase_token` | string | Yes | Purchase token from the client app |

### Response

Returns purchase details:
- `order_id` — Order ID
- `start_time` / `expiry_time` — Subscription period
- `auto_renewing` — Whether auto-renewing
- `cancel_reason` — Cancellation reason code (if cancelled)
- `payment_state` — Payment state code
- `price_currency` / `price_amount_micros` — Price info

### Example

```
get_subscription_status(
    package_name="com.example.myapp",
    subscription_id="premium_monthly",
    purchase_token="token-from-client-app"
)
```

---

## list_voided_purchases

List voided purchases (refunds, chargebacks).

### Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `package_name` | string | Yes | — | App package name |
| `max_results` | int | No | `100` | Maximum results to return |

### Response

Each voided purchase includes:
- `purchase_token` — Original purchase token
- `order_id` — Order ID
- `voided_time` — When the purchase was voided
- `voided_reason` — Reason code
- `voided_source` — Source of voiding

### Example

```
list_voided_purchases("com.example.myapp", max_results=50)
```

---

## list_in_app_products

List all in-app products (managed products) for an app.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |

### Response

Each product includes:
- `sku` — Product SKU
- `product_type` — `managed_product` or `subscription`
- `status` — Product status
- `title` / `description` — Product text
- `default_price` — Price information

### Example

```
list_in_app_products("com.example.myapp")
```

---

## get_in_app_product

Get details of a specific in-app product.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `sku` | string | Yes | Product SKU identifier |

### Example

```
get_in_app_product("com.example.myapp", sku="premium_upgrade")
```
