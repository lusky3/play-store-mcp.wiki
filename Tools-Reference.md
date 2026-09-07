# Tools Reference

Complete reference for all 117 MCP tools provided by the Play Store MCP server. Each tool is grouped by category and links to its full documentation.

## Publishing & Deployment Tools

| Tool | Description |
|---|---|
| [`deploy_app`](Publishing-and-Deployment#deploy_app) | Deploy an APK or AAB file to a Play Store track |
| [`deploy_app_multilang`](Publishing-and-Deployment#deploy_app_multilang) | Deploy an APK or AAB file with multi-language release notes |
| [`promote_release`](Publishing-and-Deployment#promote_release) | Promote a release from one track to another |
| [`get_releases`](Publishing-and-Deployment#get_releases) | Get release status for all tracks of an app |
| [`halt_release`](Publishing-and-Deployment#halt_release) | Halt a staged rollout |
| [`update_rollout`](Publishing-and-Deployment#update_rollout) | Update the rollout percentage for a staged release |
| [`get_app_details`](Publishing-and-Deployment#get_app_details) | Get app details including title, description, and developer info |

## Store Listings Tools

| Tool | Description |
|---|---|
| [`get_listing`](Store-Listings#get_listing) | Get store listing for a specific language |
| [`update_listing`](Store-Listings#update_listing) | Update store listing for a specific language |
| [`list_all_listings`](Store-Listings#list_all_listings) | List all store listings for all languages |

## Review Tools

| Tool | Description |
|---|---|
| [`get_reviews`](Reviews#get_reviews) | Get recent reviews for an app |
| [`reply_to_review`](Reviews#reply_to_review) | Reply to a user review |
| [`get_review`](Reviews#get_review) | Get a single user review by its ID |

## Subscriptions & In-App Products Tools

| Tool | Description |
|---|---|
| [`list_subscriptions`](Subscriptions-and-In-App-Products#list_subscriptions) | List all subscription products for an app |
| [`get_subscription_status`](Subscriptions-and-In-App-Products#get_subscription_status) | Get the status of a subscription purchase |
| [`list_voided_purchases`](Subscriptions-and-In-App-Products#list_voided_purchases) | List voided purchases (refunds, chargebacks) |
| [`list_in_app_products`](Subscriptions-and-In-App-Products#list_in_app_products) | List all in-app products for an app |
| [`get_in_app_product`](Subscriptions-and-In-App-Products#get_in_app_product) | Get details of a specific in-app product |
| [`create_in_app_product`](Subscriptions-and-In-App-Products#create_in_app_product) | Create a new in-app product in the catalog |
| [`update_in_app_product`](Subscriptions-and-In-App-Products#update_in_app_product) | Update (replace) an existing in-app product |
| [`patch_in_app_product`](Subscriptions-and-In-App-Products#patch_in_app_product) | Partially update an existing in-app product |
| [`delete_in_app_product`](Subscriptions-and-In-App-Products#delete_in_app_product) | Delete an in-app product from the catalog |
| [`batch_get_in_app_products`](Subscriptions-and-In-App-Products#batch_get_in_app_products) | Get details for multiple in-app products at once |
| [`batch_delete_in_app_products`](Subscriptions-and-In-App-Products#batch_delete_in_app_products) | Delete multiple in-app products in a single operation |
| [`get_one_time_product`](Subscriptions-and-In-App-Products#get_one_time_product) | Get details of a specific one-time product |
| [`list_one_time_products`](Subscriptions-and-In-App-Products#list_one_time_products) | List all one-time products for an app |
| [`batch_get_one_time_products`](Subscriptions-and-In-App-Products#batch_get_one_time_products) | Get details for multiple one-time products at once |
| [`patch_one_time_product`](Subscriptions-and-In-App-Products#patch_one_time_product) | Create or update a one-time product (patch is create-or-update) |
| [`delete_one_time_product`](Subscriptions-and-In-App-Products#delete_one_time_product) | Delete a one-time product from the catalog |
| [`batch_update_one_time_products`](Subscriptions-and-In-App-Products#batch_update_one_time_products) | Update multiple one-time products in a single operation |
| [`batch_delete_one_time_products`](Subscriptions-and-In-App-Products#batch_delete_one_time_products) | Delete multiple one-time products in a single operation |
| [`batch_delete_purchase_options`](Subscriptions-and-In-App-Products#batch_delete_purchase_options) | Delete multiple purchase options from a one-time product in a single operation |
| [`batch_update_purchase_option_states`](Subscriptions-and-In-App-Products#batch_update_purchase_option_states) | Activate or deactivate multiple purchase options in a single operation |
| [`list_purchase_option_offers`](Subscriptions-and-In-App-Products#list_purchase_option_offers) | List all offers for a one-time product purchase option |
| [`batch_get_purchase_option_offers`](Subscriptions-and-In-App-Products#batch_get_purchase_option_offers) | Get details for multiple one-time product offers at once |
| [`activate_purchase_option_offer`](Subscriptions-and-In-App-Products#activate_purchase_option_offer) | Activate a one-time product offer, making it available to eligible buyers |
| [`deactivate_purchase_option_offer`](Subscriptions-and-In-App-Products#deactivate_purchase_option_offer) | Deactivate a one-time product offer, making it unavailable to new buyers |
| [`cancel_purchase_option_offer`](Subscriptions-and-In-App-Products#cancel_purchase_option_offer) | Cancel a one-time product offer (e.g. a pre-order offer) |
| [`batch_update_purchase_option_offers`](Subscriptions-and-In-App-Products#batch_update_purchase_option_offers) | Create or update multiple one-time product offers in a single operation |
| [`batch_update_purchase_option_offer_states`](Subscriptions-and-In-App-Products#batch_update_purchase_option_offer_states) | Activate, deactivate or cancel multiple one-time product offers in a single operation |
| [`batch_delete_purchase_option_offers`](Subscriptions-and-In-App-Products#batch_delete_purchase_option_offers) | Delete multiple one-time product offers in a single operation |
| [`get_subscription`](Subscriptions-and-In-App-Products#get_subscription) | Get details of a specific subscription product |
| [`create_subscription`](Subscriptions-and-In-App-Products#create_subscription) | Create a new subscription product in the catalog |
| [`patch_subscription`](Subscriptions-and-In-App-Products#patch_subscription) | Partially update an existing subscription product |
| [`delete_subscription`](Subscriptions-and-In-App-Products#delete_subscription) | Delete a subscription product from the catalog |
| [`batch_get_subscriptions`](Subscriptions-and-In-App-Products#batch_get_subscriptions) | Get details for multiple subscription products at once |
| [`batch_update_subscriptions`](Subscriptions-and-In-App-Products#batch_update_subscriptions) | Update multiple subscription products in a single operation |
| [`activate_base_plan`](Subscriptions-and-In-App-Products#activate_base_plan) | Activate a subscription base plan, making it available to new subscribers |
| [`deactivate_base_plan`](Subscriptions-and-In-App-Products#deactivate_base_plan) | Deactivate a subscription base plan, making it unavailable to new subscribers |
| [`delete_base_plan`](Subscriptions-and-In-App-Products#delete_base_plan) | Delete a subscription base plan |
| [`migrate_base_plan_prices`](Subscriptions-and-In-App-Products#migrate_base_plan_prices) | Migrate subscribers to the current base plan prices |
| [`batch_migrate_base_plan_prices`](Subscriptions-and-In-App-Products#batch_migrate_base_plan_prices) | Migrate prices for multiple base plans in a single operation |
| [`batch_update_base_plan_states`](Subscriptions-and-In-App-Products#batch_update_base_plan_states) | Activate or deactivate multiple base plans in a single operation |
| [`get_subscription_offer`](Subscriptions-and-In-App-Products#get_subscription_offer) | Get details of a specific subscription offer |
| [`list_subscription_offers`](Subscriptions-and-In-App-Products#list_subscription_offers) | List all offers for a subscription base plan |
| [`create_subscription_offer`](Subscriptions-and-In-App-Products#create_subscription_offer) | Create a new subscription offer |
| [`patch_subscription_offer`](Subscriptions-and-In-App-Products#patch_subscription_offer) | Partially update an existing subscription offer |
| [`activate_subscription_offer`](Subscriptions-and-In-App-Products#activate_subscription_offer) | Activate a subscription offer, making it available to eligible subscribers |
| [`deactivate_subscription_offer`](Subscriptions-and-In-App-Products#deactivate_subscription_offer) | Deactivate a subscription offer, making it unavailable to new subscribers |
| [`delete_subscription_offer`](Subscriptions-and-In-App-Products#delete_subscription_offer) | Delete a subscription offer |
| [`batch_get_subscription_offers`](Subscriptions-and-In-App-Products#batch_get_subscription_offers) | Get details for multiple subscription offers in a single operation |
| [`batch_update_subscription_offers`](Subscriptions-and-In-App-Products#batch_update_subscription_offers) | Update multiple subscription offers in a single operation |
| [`batch_update_subscription_offer_states`](Subscriptions-and-In-App-Products#batch_update_subscription_offer_states) | Activate or deactivate multiple subscription offers in a single operation |

## Orders & Purchases Tools

| Tool | Description |
|---|---|
| [`get_order`](Orders-and-Purchases#get_order) | Get detailed order/transaction information |
| [`batch_get_orders`](Orders-and-Purchases#batch_get_orders) | Get detailed information for multiple orders at once |
| [`get_product_purchase`](Orders-and-Purchases#get_product_purchase) | Get the status of an in-app product purchase |
| [`acknowledge_product_purchase`](Orders-and-Purchases#acknowledge_product_purchase) | Acknowledge an in-app product purchase |
| [`consume_product_purchase`](Orders-and-Purchases#consume_product_purchase) | Consume an in-app product purchase (for consumable products) |
| [`get_product_purchase_v2`](Orders-and-Purchases#get_product_purchase_v2) | Get the status of an in-app product purchase using the v2 API |
| [`refund_order`](Orders-and-Purchases#refund_order) | Refund an order, optionally revoking the user's entitlement |
| [`cancel_subscription_purchase`](Orders-and-Purchases#cancel_subscription_purchase) | Cancel a subscription purchase |
| [`defer_subscription_purchase`](Orders-and-Purchases#defer_subscription_purchase) | Defer a subscription purchase's next renewal |
| [`revoke_subscription_purchase`](Orders-and-Purchases#revoke_subscription_purchase) | Revoke (refund) a subscription purchase |
| [`get_external_transaction`](Orders-and-Purchases#get_external_transaction) | Get an external (alternative billing) transaction |
| [`create_external_transaction`](Orders-and-Purchases#create_external_transaction) | Create an external (alternative billing) transaction |
| [`refund_external_transaction`](Orders-and-Purchases#refund_external_transaction) | Refund an external (alternative billing) transaction |

## Testers Tools

| Tool | Description |
|---|---|
| [`get_testers`](Testers#get_testers) | Get testers for a specific testing track |
| [`update_testers`](Testers#update_testers) | Update testers for a specific testing track |

## Account & App Management Tools

| Tool | Description |
|---|---|
| [`list_users`](Account-and-App-Management#list_users) | List users with access to a developer account |
| [`create_user`](Account-and-App-Management#create_user) | Grant a user access to a developer account |
| [`update_user`](Account-and-App-Management#update_user) | Update a user's account access |
| [`delete_user`](Account-and-App-Management#delete_user) | Remove a user's access to a developer account |
| [`create_grant`](Account-and-App-Management#create_grant) | Grant a user app-level access |
| [`update_grant`](Account-and-App-Management#update_grant) | Update a user's app-level access |
| [`delete_grant`](Account-and-App-Management#delete_grant) | Remove a user's app-level access |
| [`set_data_safety`](Account-and-App-Management#set_data_safety) | Write the data safety labels declaration of an app |
| [`list_app_recoveries`](Account-and-App-Management#list_app_recoveries) | List all app recovery actions for an app version |
| [`create_app_recovery`](Account-and-App-Management#create_app_recovery) | Create a draft app recovery action |
| [`deploy_app_recovery`](Account-and-App-Management#deploy_app_recovery) | Deploy an app recovery action to users |
| [`cancel_app_recovery`](Account-and-App-Management#cancel_app_recovery) | Cancel an app recovery action |
| [`add_app_recovery_targeting`](Account-and-App-Management#add_app_recovery_targeting) | Add targeting to an app recovery action |
| [`get_device_tier_config`](Account-and-App-Management#get_device_tier_config) | Get a device tier config |
| [`list_device_tier_configs`](Account-and-App-Management#list_device_tier_configs) | List all device tier configs for an app |
| [`create_device_tier_config`](Account-and-App-Management#create_device_tier_config) | Create a new device tier config |

## Uploads & Downloads Tools

| Tool | Description |
|---|---|
| [`list_apks`](Uploads-and-Downloads#list_apks) | List the APKs currently uploaded for an app |
| [`list_bundles`](Uploads-and-Downloads#list_bundles) | List the Android App Bundles currently uploaded for an app |
| [`upload_apk`](Uploads-and-Downloads#upload_apk) | Upload an APK to a new edit and commit it |
| [`upload_bundle`](Uploads-and-Downloads#upload_bundle) | Upload an Android App Bundle (.aab) to a new edit and commit it |
| [`upload_deobfuscation_file`](Uploads-and-Downloads#upload_deobfuscation_file) | Upload a deobfuscation (ProGuard mapping or native symbols) file |
| [`upload_expansion_file`](Uploads-and-Downloads#upload_expansion_file) | Upload an APK expansion file (OBB) to a new edit and commit it |
| [`get_expansion_file`](Uploads-and-Downloads#get_expansion_file) | Get APK expansion file information |
| [`list_generated_apks`](Uploads-and-Downloads#list_generated_apks) | List the APKs Google Play generated from an app bundle version |
| [`download_generated_apk`](Uploads-and-Downloads#download_generated_apk) | Download a single generated APK to a local file |
| [`get_system_apk_variant`](Uploads-and-Downloads#get_system_apk_variant) | Get a previously created system APK variant |
| [`list_system_apk_variants`](Uploads-and-Downloads#list_system_apk_variants) | List previously created system APK variants for an app bundle version |
| [`create_system_apk_variant`](Uploads-and-Downloads#create_system_apk_variant) | Create a system APK variant from an uploaded app bundle |
| [`download_system_apk_variant`](Uploads-and-Downloads#download_system_apk_variant) | Download a previously created system APK variant to a local file |
| [`upload_internal_app_sharing_apk`](Uploads-and-Downloads#upload_internal_app_sharing_apk) | Upload an APK to internal app sharing |
| [`upload_internal_app_sharing_bundle`](Uploads-and-Downloads#upload_internal_app_sharing_bundle) | Upload an app bundle (.aab) to internal app sharing |
| [`list_images`](Uploads-and-Downloads#list_images) | List the store-listing images for a language and image type |
| [`upload_image`](Uploads-and-Downloads#upload_image) | Upload a store-listing image (PNG or JPEG) to a new edit and commit it |
| [`delete_image`](Uploads-and-Downloads#delete_image) | Delete a single store-listing image by ID and commit the edit |
| [`delete_all_images`](Uploads-and-Downloads#delete_all_images) | Delete all store-listing images for a language and image type; commit the edit |

## Validation Tools

| Tool | Description |
|---|---|
| [`validate_package_name`](Validation#validate_package_name) | Validate package name format before using it in other operations |
| [`validate_track`](Validation#validate_track) | Validate track name before using it in deployment operations |
| [`validate_listing_text`](Validation#validate_listing_text) | Validate store listing text lengths before updating |

## Batch Operations Tools

| Tool | Description |
|---|---|
| [`batch_deploy`](Batch-Operations#batch_deploy) | Deploy an app to multiple tracks in a single operation |
