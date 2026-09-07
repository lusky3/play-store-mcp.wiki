# Orders & Purchases

Tools for inspecting orders and transactions, and for managing purchases — acknowledging and consuming in-app product purchases, refunding orders, and canceling, deferring, or revoking subscriptions.

## Orders

An order represents a single transaction (a purchase, refund, or other billing event). Both tools here are read-only.

---

## get_order

Get detailed order/transaction information for a specific order ID.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `order_id` | string | Yes | Order ID to retrieve |

### Response

Returns order details:
- `order_id` — Order ID
- `package_name` — App package name
- `state` — Order state (e.g. `PENDING`, `PROCESSED`, `CANCELED`, `PARTIALLY_REFUNDED`, `REFUNDED`)
- `line_items` — Line items making up the order, each with `product_id` and `product_title`
- `product_ids` — Product IDs across all line items
- `purchase_token` — Purchase token
- `create_time` — Time the order was created

### Example

```
get_order("com.example.myapp", order_id="GPA.1234-5678-9012-34567")
```

---

## batch_get_orders

Get detailed information for multiple orders at once.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `order_ids` | array of string | Yes | Order IDs to retrieve (1–1000) |

### Response

Returns a list of orders, each with the same shape as [`get_order`](#get_order)'s response.

### Example

```
batch_get_orders(
    package_name="com.example.myapp",
    order_ids=["GPA.1234-5678-9012-34567", "GPA.9876-5432-1098-76543"],
)
```

---

## Product Purchases

Check the status of, acknowledge, and consume one-time (managed) in-app product purchases using the purchase token supplied by the client app. `get_product_purchase` and `get_product_purchase_v2` are read-only; `acknowledge_product_purchase` and `consume_product_purchase` are writes and are disabled in [read-only mode](Configuration#read-only-mode).

---

## get_product_purchase

Check the status of a one-time (managed) in-app product purchase.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `product_id` | string | Yes | In-app product SKU |
| `purchase_token` | string | Yes | Purchase token from the client app |

### Response

Returns purchase state, consumption state, acknowledgement state, order ID, and region.

### Example

```
get_product_purchase(
    package_name="com.example.myapp",
    product_id="premium_upgrade",
    purchase_token="token-from-client-app",
)
```

---

## acknowledge_product_purchase

Acknowledge an in-app product purchase. **Purchases not acknowledged within 3 days are automatically refunded.**

### Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `package_name` | string | Yes | — | App package name |
| `product_id` | string | Yes | — | In-app product SKU |
| `purchase_token` | string | Yes | — | Purchase token from the client app |
| `developer_payload` | string | No | `null` | Optional payload to associate with the purchase |

### Example

```
acknowledge_product_purchase(
    package_name="com.example.myapp",
    product_id="premium_upgrade",
    purchase_token="token-from-client-app",
)
```

---

## consume_product_purchase

Consume an in-app product purchase (for consumable products), marking it as consumed so the user can purchase it again.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `product_id` | string | Yes | In-app product SKU |
| `purchase_token` | string | Yes | Purchase token from the client app |

### Example

```
consume_product_purchase(
    package_name="com.example.myapp",
    product_id="coins_100",
    purchase_token="token-from-client-app",
)
```

---

## get_product_purchase_v2

Get the status of an in-app product purchase using the v2 API. Unlike `get_product_purchase`, this identifies the purchase by token alone (no product ID) and returns line items and acknowledgement state.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `purchase_token` | string | Yes | Purchase token from the client app |

### Example

```
get_product_purchase_v2(
    package_name="com.example.myapp",
    purchase_token="token-from-client-app",
)
```

---

## Subscription Purchase Actions

Refund orders and manage existing subscription purchases — cancel, defer the next renewal, or revoke (refund) a subscription. All four tools here are writes and are disabled in [read-only mode](Configuration#read-only-mode); `refund_order` and `revoke_subscription_purchase` move money.

---

## refund_order

Refund an order, optionally revoking the user's entitlement.

### Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `package_name` | string | Yes | — | App package name |
| `order_id` | string | Yes | — | Order ID to refund |
| `revoke` | boolean | No | `false` | Also revoke the user's entitlement |

### Example

```
refund_order(
    package_name="com.example.myapp",
    order_id="GPA.1234-5678-9012-34567",
    revoke=True,
)
```

---

## cancel_subscription_purchase

Cancel a subscription purchase.

### Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `package_name` | string | Yes | — | App package name |
| `purchase_token` | string | Yes | — | Purchase token from the client app |
| `cancellation_type` | string | No | `USER_REQUESTED_STOP_RENEWALS` | `USER_REQUESTED_STOP_RENEWALS`, `DEVELOPER_REQUESTED_STOP_PAYMENTS`, or `CANCELLATION_TYPE_UNSPECIFIED` |

### Example

```
cancel_subscription_purchase(
    package_name="com.example.myapp",
    purchase_token="token-from-client-app",
)
```

---

## defer_subscription_purchase

Defer a subscription purchase's next renewal.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `purchase_token` | string | Yes | Purchase token from the client app |
| `defer_duration` | string | Yes | Duration to defer, e.g. `604800s` for 7 days |
| `etag` | string | Yes | Current etag of the subscription purchase |

### Response

Returns a result with success status and the new expiry details.

### Example

```
defer_subscription_purchase(
    package_name="com.example.myapp",
    purchase_token="token-from-client-app",
    defer_duration="604800s",
    etag="current-etag-value",
)
```

---

## revoke_subscription_purchase

Revoke (refund) a subscription purchase.

### Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `package_name` | string | Yes | — | App package name |
| `purchase_token` | string | Yes | — | Purchase token from the client app |
| `refund_type` | string | No | `full` | `full` or `prorated` |

### Example

```
revoke_subscription_purchase(
    package_name="com.example.myapp",
    purchase_token="token-from-client-app",
    refund_type="prorated",
)
```

---

## External Transactions

Manage external (alternative billing) transactions. `get_external_transaction` is read-only; `create_external_transaction` and `refund_external_transaction` are writes and are disabled in [read-only mode](Configuration#read-only-mode). The client builds the `applications/{packageName}/externalTransactions/{externalTransactionId}` resource name for you from `package_name` and `external_transaction_id`.

---

## get_external_transaction

Get an external (alternative billing) transaction.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `external_transaction_id` | string | Yes | External transaction ID |

### Response

Returns external transaction details including state, amounts, and create time.

### Example

```
get_external_transaction("com.example.myapp", external_transaction_id="tx123")
```

---

## create_external_transaction

Create an external (alternative billing) transaction.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `external_transaction_id` | string | Yes | External transaction ID to assign |
| `transaction` | object | Yes | ExternalTransaction resource body |

### Example

```
create_external_transaction(
    package_name="com.example.myapp",
    external_transaction_id="tx123",
    transaction={
        "originalPreTaxAmount": {"currencyCode": "USD", "units": "1", "nanos": 990000000},
        "originalTaxAmount": {"currencyCode": "USD", "units": "0", "nanos": 100000000},
        "transactionTime": "2026-01-01T00:00:00Z",
        "oneTimeTransaction": {"externalTransactionToken": "token123"},
    },
)
```

---

## refund_external_transaction

Refund an external (alternative billing) transaction.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `external_transaction_id` | string | Yes | External transaction ID to refund |
| `refund` | object | Yes | RefundExternalTransactionRequest body (`refundTime` plus `fullRefund` or `partialRefund`) |

### Example

```
refund_external_transaction(
    package_name="com.example.myapp",
    external_transaction_id="tx123",
    refund={"refundTime": "2026-01-02T00:00:00Z", "fullRefund": {}},
)
```
