# Subscriptions & In-App Products

Tools for managing monetization — subscriptions, in-app products, one-time
products, purchases, and voided purchases.

---

## list_subscriptions

List all subscription products for an app.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `include_regional_prices` | boolean | No | Include each base plan's full `regionalConfigs` price table (default: `false`) |

### Response

Each subscription includes:
- `product_id` — Subscription product ID
- `package_name` — App package name
- `status` — Subscription status
- `base_plans` — List of base plan definitions

By default each base plan carries a `regionalConfigCount` instead of the per-region price table, because the full table made a response for an app with several subscriptions tens of kilobytes long. Pass `include_regional_prices=True` to get the `regionalConfigs` table back.

### Example

```
list_subscriptions("com.example.myapp")
list_subscriptions("com.example.myapp", include_regional_prices=True)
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

Checking, acknowledging, and consuming individual product purchases (`get_product_purchase`, `acknowledge_product_purchase`, `consume_product_purchase`) is covered on the [Orders & Purchases](Orders-and-Purchases) page.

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

---

## Subscription Catalog Management

Create, patch, and delete subscription products (`monetization.subscriptions`)
in your catalog. All tools below except `get_subscription` and
`batch_get_subscriptions` are writes and are disabled in
[read-only mode](Configuration).

The `subscription` parameter is a
[Subscription](https://developers.google.com/android-publisher/api-ref/rest/v3/monetization.subscriptions)
resource body — for example `basePlans` and `listings`. Write operations take
a `regions_version` (default `"2022/02"`) identifying the version of
available regions used for regional prices.

---

## get_subscription

Get details of a specific subscription product.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `product_id` | string | Yes | Subscription product ID |

### Example

```
get_subscription("com.example.myapp", product_id="premium_monthly")
```

---

## create_subscription

Create a new subscription product in the catalog. Disabled in
[read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `package_name` | string | Yes | — | App package name |
| `product_id` | string | Yes | — | Subscription product ID |
| `subscription` | object | Yes | — | Subscription resource body |
| `regions_version` | string | No | `"2022/02"` | Version of available regions for regional prices |

### Example

```
create_subscription(
    package_name="com.example.myapp",
    product_id="premium_monthly",
    subscription={
        "basePlans": [
            {
                "basePlanId": "monthly",
                "autoRenewingBasePlanType": {"billingPeriodDuration": "P1M"},
            }
        ],
        "listings": [{"languageCode": "en-US", "title": "Premium Monthly"}],
    },
)
```

---

## patch_subscription

Partially update an existing subscription product. Disabled in
[read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `package_name` | string | Yes | — | App package name |
| `product_id` | string | Yes | — | Subscription product ID |
| `subscription` | object | Yes | — | Partial Subscription body with only the fields to change |
| `update_mask` | string | Yes | — | Comma-separated list of fields to update |
| `regions_version` | string | No | `"2022/02"` | Version of available regions for regional prices |

### Example

```
patch_subscription(
    package_name="com.example.myapp",
    product_id="premium_monthly",
    subscription={"listings": [{"languageCode": "en-US", "title": "Premium (Monthly)"}]},
    update_mask="listings",
)
```

---

## delete_subscription

Delete a subscription product from the catalog. Disabled in
[read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `product_id` | string | Yes | Subscription product ID |

### Example

```
delete_subscription("com.example.myapp", product_id="premium_monthly")
```

---

## batch_get_subscriptions

Get details for multiple subscription products at once.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `product_ids` | array of string | Yes | Subscription product IDs to retrieve (up to 100) |

### Example

```
batch_get_subscriptions("com.example.myapp", product_ids=["premium_monthly", "premium_yearly"])
```

---

## batch_update_subscriptions

Update multiple subscription products in a single operation. Disabled in
[read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `requests` | array of object | Yes | UpdateSubscriptionRequest bodies (each with `subscription`, `updateMask`, and optional `regionsVersion`) |

### Example

```
batch_update_subscriptions(
    package_name="com.example.myapp",
    requests=[
        {
            "subscription": {
                "packageName": "com.example.myapp",
                "productId": "premium_monthly",
                "listings": [{"languageCode": "en-US", "title": "Premium Monthly"}],
            },
            "updateMask": "listings",
            "regionsVersion": {"version": "2022/02"},
        }
    ],
)
```

---

## Subscription Base Plans

Manage base plans within a subscription
(`monetization.subscriptions.basePlans`). All tools below are writes and are
disabled in [read-only mode](Configuration).

Activating and deactivating (including the batch state update) return the
updated Subscription product. The price-migration tools take/return raw
`MigrateBasePlanPrices` request/response bodies.

---

## activate_base_plan

Activate a subscription base plan, making it available to new subscribers.
Disabled in [read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `product_id` | string | Yes | Parent subscription product ID |
| `base_plan_id` | string | Yes | Base plan ID to activate |

### Example

```
activate_base_plan("com.example.myapp", product_id="premium", base_plan_id="monthly")
```

---

## deactivate_base_plan

Deactivate a subscription base plan, making it unavailable to new
subscribers. Existing subscribers keep their subscription. Disabled in
[read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `product_id` | string | Yes | Parent subscription product ID |
| `base_plan_id` | string | Yes | Base plan ID to deactivate |

### Example

```
deactivate_base_plan("com.example.myapp", product_id="premium", base_plan_id="monthly")
```

---

## delete_base_plan

Delete a subscription base plan. Only inactive base plans with no active
subscribers can be deleted. Disabled in [read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `product_id` | string | Yes | Parent subscription product ID |
| `base_plan_id` | string | Yes | Base plan ID to delete |

### Example

```
delete_base_plan("com.example.myapp", product_id="premium", base_plan_id="monthly")
```

---

## migrate_base_plan_prices

Migrate subscribers to the current base plan prices. Disabled in
[read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `product_id` | string | Yes | Parent subscription product ID |
| `base_plan_id` | string | Yes | Base plan ID whose prices to migrate |
| `request` | object | Yes | MigrateBasePlanPricesRequest body (`regionalPriceMigrations`, `regionsVersion`) |

### Response

Returns the raw `MigrateBasePlanPricesResponse` dict.

### Example

```
migrate_base_plan_prices(
    package_name="com.example.myapp",
    product_id="premium",
    base_plan_id="monthly",
    request={
        "regionalPriceMigrations": [
            {"regionCode": "US", "oldestAllowedPriceVersionTime": "2023-01-01T00:00:00Z"}
        ],
        "regionsVersion": {"version": "2022/02"},
    },
)
```

---

## batch_migrate_base_plan_prices

Migrate prices for multiple base plans in a single operation. Disabled in
[read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `product_id` | string | Yes | Parent subscription product ID |
| `requests` | array of object | Yes | MigrateBasePlanPricesRequest bodies |

### Response

Returns the raw `BatchMigrateBasePlanPricesResponse` dict.

### Example

```
batch_migrate_base_plan_prices(
    package_name="com.example.myapp",
    product_id="premium",
    requests=[
        {
            "basePlanId": "monthly",
            "regionalPriceMigrations": [],
            "regionsVersion": {"version": "2022/02"},
        }
    ],
)
```

---

## batch_update_base_plan_states

Activate or deactivate multiple base plans in a single operation. Disabled in
[read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `product_id` | string | Yes | Parent subscription product ID |
| `requests` | array of object | Yes | UpdateBasePlanStateRequest bodies (each with a nested `activateBasePlanRequest` or `deactivateBasePlanRequest`) |

### Response

Returns the updated subscription product, one per request.

### Example

```
batch_update_base_plan_states(
    package_name="com.example.myapp",
    product_id="premium",
    requests=[
        {"activateBasePlanRequest": {"basePlanId": "monthly"}},
        {"deactivateBasePlanRequest": {"basePlanId": "yearly"}},
    ],
)
```

---

## Subscription Offers

Manage offers within a base plan
(`monetization.subscriptions.basePlans.offers`). The read tools
(`get_subscription_offer`, `list_subscription_offers`, and
`batch_get_subscription_offers`) are available in read-only mode; all other
tools below are writes and are disabled in [read-only mode](Configuration).

The `offer` parameter is a `SubscriptionOffer` resource body — for example
`phases`, `regionalConfigs`, `offerTags`, and `targeting`. Create/patch
operations take a `regions_version` (default `"2022/02"`) identifying the
version of available regions used for regional prices.

---

## get_subscription_offer

Get details of a specific subscription offer.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `product_id` | string | Yes | Parent subscription product ID |
| `base_plan_id` | string | Yes | Parent base plan ID |
| `offer_id` | string | Yes | Subscription offer ID |

### Example

```
get_subscription_offer("com.example.myapp", product_id="premium", base_plan_id="monthly", offer_id="intro")
```

---

## list_subscription_offers

List all offers for a subscription base plan.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `product_id` | string | Yes | Parent subscription product ID |
| `base_plan_id` | string | Yes | Parent base plan ID (`-` wildcard lists offers across base plans) |

### Example

```
list_subscription_offers("com.example.myapp", product_id="premium", base_plan_id="monthly")
```

---

## create_subscription_offer

Create a new subscription offer. Disabled in [read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `package_name` | string | Yes | — | App package name |
| `product_id` | string | Yes | — | Parent subscription product ID |
| `base_plan_id` | string | Yes | — | Parent base plan ID |
| `offer_id` | string | Yes | — | Subscription offer ID |
| `offer` | object | Yes | — | SubscriptionOffer resource body |
| `regions_version` | string | No | `"2022/02"` | Version of available regions for regional prices |

### Example

```
create_subscription_offer(
    package_name="com.example.myapp",
    product_id="premium",
    base_plan_id="monthly",
    offer_id="intro",
    offer={
        "phases": [
            {
                "duration": "P1M",
                "recurrenceCount": 1,
                "regionalConfigs": [
                    {"regionCode": "US", "price": {"priceMicros": "0", "currency": "USD"}}
                ],
            }
        ],
        "offerTags": [{"tag": "intro"}],
    },
)
```

---

## patch_subscription_offer

Partially update an existing subscription offer. Disabled in
[read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `package_name` | string | Yes | — | App package name |
| `product_id` | string | Yes | — | Parent subscription product ID |
| `base_plan_id` | string | Yes | — | Parent base plan ID |
| `offer_id` | string | Yes | — | Subscription offer ID |
| `offer` | object | Yes | — | Partial SubscriptionOffer body with only the fields to change |
| `update_mask` | string | Yes | — | Comma-separated list of fields to update |
| `regions_version` | string | No | `"2022/02"` | Version of available regions for regional prices |

### Example

```
patch_subscription_offer(
    package_name="com.example.myapp",
    product_id="premium",
    base_plan_id="monthly",
    offer_id="intro",
    offer={"offerTags": [{"tag": "promo"}]},
    update_mask="offerTags",
)
```

---

## activate_subscription_offer

Activate a subscription offer, making it available to eligible subscribers.
Disabled in [read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `product_id` | string | Yes | Parent subscription product ID |
| `base_plan_id` | string | Yes | Parent base plan ID |
| `offer_id` | string | Yes | Subscription offer ID to activate |

### Example

```
activate_subscription_offer("com.example.myapp", product_id="premium", base_plan_id="monthly", offer_id="intro")
```

---

## deactivate_subscription_offer

Deactivate a subscription offer, making it unavailable to new subscribers.
Disabled in [read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `product_id` | string | Yes | Parent subscription product ID |
| `base_plan_id` | string | Yes | Parent base plan ID |
| `offer_id` | string | Yes | Subscription offer ID to deactivate |

### Example

```
deactivate_subscription_offer("com.example.myapp", product_id="premium", base_plan_id="monthly", offer_id="intro")
```

---

## delete_subscription_offer

Delete a subscription offer. Only inactive offers with no active subscribers
can be deleted. Disabled in [read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `product_id` | string | Yes | Parent subscription product ID |
| `base_plan_id` | string | Yes | Parent base plan ID |
| `offer_id` | string | Yes | Subscription offer ID to delete |

### Example

```
delete_subscription_offer("com.example.myapp", product_id="premium", base_plan_id="monthly", offer_id="intro")
```

---

## batch_get_subscription_offers

Get details for multiple subscription offers in a single operation.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `product_id` | string | Yes | Parent subscription product ID |
| `base_plan_id` | string | Yes | Parent base plan ID (`-` wildcard allowed) |
| `requests` | array of object | Yes | GetSubscriptionOfferRequest bodies |

### Example

```
batch_get_subscription_offers(
    package_name="com.example.myapp",
    product_id="premium",
    base_plan_id="monthly",
    requests=[{"offerId": "intro"}, {"offerId": "winback"}],
)
```

---

## batch_update_subscription_offers

Update multiple subscription offers in a single operation. Disabled in
[read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `product_id` | string | Yes | Parent subscription product ID |
| `base_plan_id` | string | Yes | Parent base plan ID (`-` wildcard allowed) |
| `requests` | array of object | Yes | UpdateSubscriptionOfferRequest bodies (each with `subscriptionOffer`, `updateMask`, and optional `regionsVersion`) |

### Example

```
batch_update_subscription_offers(
    package_name="com.example.myapp",
    product_id="premium",
    base_plan_id="monthly",
    requests=[
        {
            "subscriptionOffer": {
                "packageName": "com.example.myapp",
                "productId": "premium",
                "basePlanId": "monthly",
                "offerId": "intro",
                "offerTags": [{"tag": "promo"}],
            },
            "updateMask": "offerTags",
            "regionsVersion": {"version": "2022/02"},
        }
    ],
)
```

---

## batch_update_subscription_offer_states

Activate or deactivate multiple subscription offers in a single operation.
Disabled in [read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `product_id` | string | Yes | Parent subscription product ID |
| `base_plan_id` | string | Yes | Parent base plan ID (`-` wildcard allowed) |
| `requests` | array of object | Yes | UpdateSubscriptionOfferStateRequest bodies (each with a nested `activateSubscriptionOfferRequest` or `deactivateSubscriptionOfferRequest`) |

### Response

Returns the updated subscription offer, one per request.

### Example

```
batch_update_subscription_offer_states(
    package_name="com.example.myapp",
    product_id="premium",
    base_plan_id="monthly",
    requests=[
        {"activateSubscriptionOfferRequest": {"offerId": "intro"}},
        {"deactivateSubscriptionOfferRequest": {"offerId": "winback"}},
    ],
)
```

---

## In-App Product Management

Create, update, and delete in-app products (managed products) in your
catalog. All tools below except `batch_get_in_app_products` are writes and
are disabled in [read-only mode](Configuration).

The `product` parameter is an `InAppProduct` resource body — for example
`sku`, `purchaseType` (`managedProduct` or `subscription`),
`defaultLanguage`, `defaultPrice`, `prices`, `listings`, and `status`.

---

## create_in_app_product

Create a new in-app product in the catalog. Disabled in
[read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `product` | object | Yes | InAppProduct resource body |

### Example

```
create_in_app_product(
    package_name="com.example.myapp",
    product={
        "sku": "premium_upgrade",
        "purchaseType": "managedProduct",
        "defaultLanguage": "en-US",
        "status": "active",
        "defaultPrice": {"priceMicros": "990000", "currency": "USD"},
        "listings": {"en-US": {"title": "Premium Upgrade", "description": "Unlock everything"}},
    },
)
```

---

## update_in_app_product

Update (replace) an existing in-app product. Disabled in
[read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `package_name` | string | Yes | — | App package name |
| `sku` | string | Yes | — | Product SKU identifier |
| `product` | object | Yes | — | InAppProduct resource body |
| `auto_convert_missing_prices` | boolean | No | `false` | Auto-convert prices for regions without a specified price from the default price |

### Example

```
update_in_app_product(
    package_name="com.example.myapp",
    sku="premium_upgrade",
    product={"sku": "premium_upgrade", "status": "active", "defaultPrice": {"priceMicros": "1990000", "currency": "USD"}},
    auto_convert_missing_prices=True,
)
```

---

## patch_in_app_product

Partially update an existing in-app product. Disabled in
[read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `sku` | string | Yes | Product SKU identifier |
| `product` | object | Yes | Partial InAppProduct body with only the fields to change |

### Example

```
patch_in_app_product("com.example.myapp", sku="premium_upgrade", product={"status": "inactive"})
```

---

## delete_in_app_product

Delete an in-app product from the catalog. Disabled in
[read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `sku` | string | Yes | Product SKU identifier |

### Example

```
delete_in_app_product("com.example.myapp", sku="premium_upgrade")
```

---

## batch_get_in_app_products

Get details for multiple in-app products at once.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `skus` | array of string | Yes | Product SKUs to retrieve |

### Response

Returns a list of products in the same order as requested.

### Example

```
batch_get_in_app_products("com.example.myapp", skus=["premium_upgrade", "coins_100"])
```

---

## batch_delete_in_app_products

Delete multiple in-app products in a single operation (up to 100). Disabled
in [read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `skus` | array of string | Yes | Product SKUs to delete |

### Example

```
batch_delete_in_app_products("com.example.myapp", skus=["premium_upgrade", "coins_100"])
```

---

## One-Time Products

Manage one-time products (`monetization.oneTimeProducts`) in your catalog.
The read tools (`get_one_time_product`, `list_one_time_products`, and
`batch_get_one_time_products`) are available in read-only mode; all other
tools below are writes and are disabled in [read-only mode](Configuration).

The `product` parameter is a `OneTimeProduct` resource body — for example
`listings`, `purchaseOptions`, `offerTags`, and
`restrictedPaymentCountries`. Write operations take a `regions_version`
(default `"2022/02"`) identifying the version of available regions used for
regional prices.

---

## get_one_time_product

Get details of a specific one-time product.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `product_id` | string | Yes | One-time product ID |

### Example

```
get_one_time_product("com.example.myapp", product_id="coins_pack")
```

---

## list_one_time_products

List all one-time products for an app.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |

### Example

```
list_one_time_products("com.example.myapp")
```

---

## batch_get_one_time_products

Get details for multiple one-time products at once.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `product_ids` | array of string | Yes | One-time product IDs to retrieve |

### Example

```
batch_get_one_time_products("com.example.myapp", product_ids=["coins_pack", "gems_pack"])
```

---

## patch_one_time_product

Create or update a one-time product — for one-time products, patch is
create-or-update. Disabled in [read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `package_name` | string | Yes | — | App package name |
| `product_id` | string | Yes | — | One-time product ID |
| `product` | object | Yes | — | Partial OneTimeProduct body with the fields to change |
| `update_mask` | string | Yes | — | Comma-separated list of fields to update |
| `regions_version` | string | No | `"2022/02"` | Version of available regions for regional prices |

### Example

```
patch_one_time_product(
    package_name="com.example.myapp",
    product_id="coins_pack",
    product={"listings": [{"languageCode": "en-US", "title": "Coins Pack"}]},
    update_mask="listings",
)
```

---

## delete_one_time_product

Delete a one-time product from the catalog. Disabled in
[read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `product_id` | string | Yes | One-time product ID |

### Example

```
delete_one_time_product("com.example.myapp", product_id="coins_pack")
```

---

## batch_update_one_time_products

Update multiple one-time products in a single operation. Disabled in
[read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `requests` | array of object | Yes | UpdateOneTimeProductRequest bodies (each with `oneTimeProduct`, `updateMask`, and optional `regionsVersion` / `allowMissing`) |

### Example

```
batch_update_one_time_products(
    package_name="com.example.myapp",
    requests=[
        {
            "oneTimeProduct": {
                "packageName": "com.example.myapp",
                "productId": "coins_pack",
                "listings": [{"languageCode": "en-US", "title": "Coins Pack"}],
            },
            "updateMask": "listings",
            "regionsVersion": {"version": "2022/02"},
        }
    ],
)
```

---

## batch_delete_one_time_products

Delete multiple one-time products in a single operation. Disabled in
[read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `requests` | array of object | Yes | DeleteOneTimeProductRequest bodies (each with `productId` and optional `packageName` / `latencyTolerance`) |

### Example

```
batch_delete_one_time_products(
    package_name="com.example.myapp",
    requests=[{"productId": "coins_pack"}, {"productId": "gems_pack"}],
)
```

---

## One-Time Product Offers

Manage purchase options and their offers for one-time products
(`monetization.onetimeproducts.purchaseOptions` and
`monetization.onetimeproducts.purchaseOptions.offers`). The read tools
(`list_purchase_option_offers` and `batch_get_purchase_option_offers`) are
available in read-only mode; all other tools below are writes and are
disabled in [read-only mode](Configuration).

Where noted, `product_id` and `purchase_option_id` accept the `-` wildcard to
operate across products / purchase options.

---

## batch_delete_purchase_options

Delete multiple purchase options from a one-time product in a single
operation. Disabled in [read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `product_id` | string | Yes | Parent one-time product ID |
| `requests` | array of object | Yes | DeletePurchaseOptionRequest bodies (each with `purchaseOptionId` and optional `latencyTolerance`) |

### Example

```
batch_delete_purchase_options(
    package_name="com.example.myapp",
    product_id="coins_pack",
    requests=[{"purchaseOptionId": "opt1"}, {"purchaseOptionId": "opt2"}],
)
```

---

## batch_update_purchase_option_states

Activate or deactivate multiple purchase options in a single operation.
Disabled in [read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `product_id` | string | Yes | Parent one-time product ID |
| `requests` | array of object | Yes | UpdatePurchaseOptionStateRequest bodies (each with a nested `activatePurchaseOptionRequest` or `deactivatePurchaseOptionRequest`) |

### Example

```
batch_update_purchase_option_states(
    package_name="com.example.myapp",
    product_id="coins_pack",
    requests=[{"activatePurchaseOptionRequest": {"purchaseOptionId": "opt1"}}],
)
```

---

## list_purchase_option_offers

List all offers for a one-time product purchase option.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `product_id` | string | Yes | Parent one-time product ID (`-` wildcard lists across products) |
| `purchase_option_id` | string | Yes | Parent purchase option ID (`-` wildcard lists across purchase options) |

### Example

```
list_purchase_option_offers("com.example.myapp", product_id="coins_pack", purchase_option_id="opt1")
```

---

## batch_get_purchase_option_offers

Get details for multiple one-time product offers at once.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `product_id` | string | Yes | Parent one-time product ID (`-` wildcard allowed) |
| `purchase_option_id` | string | Yes | Parent purchase option ID (`-` wildcard allowed) |
| `requests` | array of object | Yes | GetOneTimeProductOfferRequest bodies (each with `offerId` and optional `purchaseOptionId` / `productId`) |

### Example

```
batch_get_purchase_option_offers(
    package_name="com.example.myapp",
    product_id="coins_pack",
    purchase_option_id="opt1",
    requests=[{"offerId": "intro"}],
)
```

---

## activate_purchase_option_offer

Activate a one-time product offer, making it available to eligible buyers.
Disabled in [read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `product_id` | string | Yes | Parent one-time product ID |
| `purchase_option_id` | string | Yes | Parent purchase option ID |
| `offer_id` | string | Yes | One-time product offer ID |

### Example

```
activate_purchase_option_offer(
    package_name="com.example.myapp",
    product_id="coins_pack",
    purchase_option_id="opt1",
    offer_id="intro",
)
```

---

## deactivate_purchase_option_offer

Deactivate a one-time product offer, making it unavailable to new buyers.
Disabled in [read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `product_id` | string | Yes | Parent one-time product ID |
| `purchase_option_id` | string | Yes | Parent purchase option ID |
| `offer_id` | string | Yes | One-time product offer ID |

### Example

```
deactivate_purchase_option_offer(
    package_name="com.example.myapp",
    product_id="coins_pack",
    purchase_option_id="opt1",
    offer_id="intro",
)
```

---

## cancel_purchase_option_offer

Cancel a one-time product offer (for example, a pre-order offer). Disabled
in [read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `product_id` | string | Yes | Parent one-time product ID |
| `purchase_option_id` | string | Yes | Parent purchase option ID |
| `offer_id` | string | Yes | One-time product offer ID |

### Example

```
cancel_purchase_option_offer(
    package_name="com.example.myapp",
    product_id="coins_pack",
    purchase_option_id="opt1",
    offer_id="preorder",
)
```

---

## batch_update_purchase_option_offers

Create or update multiple one-time product offers in a single operation.
Disabled in [read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `product_id` | string | Yes | Parent one-time product ID (`-` wildcard allowed) |
| `purchase_option_id` | string | Yes | Parent purchase option ID (`-` wildcard allowed) |
| `requests` | array of object | Yes | UpdateOneTimeProductOfferRequest bodies (each with `oneTimeProductOffer`, `updateMask`, and optional `allowMissing` / `latencyTolerance`) |

### Example

```
batch_update_purchase_option_offers(
    package_name="com.example.myapp",
    product_id="coins_pack",
    purchase_option_id="opt1",
    requests=[
        {
            "oneTimeProductOffer": {
                "packageName": "com.example.myapp",
                "productId": "coins_pack",
                "purchaseOptionId": "opt1",
                "offerId": "intro",
            },
            "updateMask": "regionalPricingAndAvailabilityConfigs",
        }
    ],
)
```

---

## batch_update_purchase_option_offer_states

Activate, deactivate, or cancel multiple one-time product offers in a
single operation. Disabled in [read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `product_id` | string | Yes | Parent one-time product ID (`-` wildcard allowed) |
| `purchase_option_id` | string | Yes | Parent purchase option ID (`-` wildcard allowed) |
| `requests` | array of object | Yes | UpdateOneTimeProductOfferStateRequest bodies (each with a nested activate / deactivate / cancel one-time product offer request) |

### Example

```
batch_update_purchase_option_offer_states(
    package_name="com.example.myapp",
    product_id="coins_pack",
    purchase_option_id="opt1",
    requests=[{"activateOneTimeProductOfferRequest": {"offerId": "intro"}}],
)
```

---

## batch_delete_purchase_option_offers

Delete multiple one-time product offers in a single operation. Disabled in
[read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `product_id` | string | Yes | Parent one-time product ID (`-` wildcard allowed) |
| `purchase_option_id` | string | Yes | Parent purchase option ID (`-` wildcard allowed) |
| `requests` | array of object | Yes | DeleteOneTimeProductOfferRequest bodies (each with `offerId` and optional `latencyTolerance`) |

### Example

```
batch_delete_purchase_option_offers(
    package_name="com.example.myapp",
    product_id="coins_pack",
    purchase_option_id="opt1",
    requests=[{"offerId": "intro"}],
)
```
