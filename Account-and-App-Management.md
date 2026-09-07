# Account & App Management

Tools for managing developer-account access and app-level administrative actions that don't fit elsewhere: user/grant permissions, data safety declarations, app recovery actions, and device tier configs.

Account access (users and grants) is **account-level**: addressed by developer ID and email under `developers/{developerId}`, not by app package name — a **user** is a person invited to the developer account (with account-wide `developerAccountPermissions`), and a **grant** gives that user app-level access to a single package (`appLevelPermissions`). Data safety, app recovery, and device tier configs are all **app-level**, addressed by `package_name` as usual.

---

## list_users

List users with access to a developer account. Read-only (available in read-only mode).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `developer_id` | string | Yes | Developer account ID |

### Example

```
list_users("1234567890")
```

---

## create_user

Grant a user access to a developer account. **Write.** Disabled in [read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `developer_id` | string | Yes | Developer account ID |
| `user` | object | Yes | User resource body (`email`, `developerAccountPermissions`, `expirationTime`, `grants`) |

### Example

```
create_user(
    developer_id="1234567890",
    user={
        "email": "teammate@example.com",
        "developerAccountPermissions": ["CAN_VIEW_FINANCIAL_DATA_GLOBAL"],
    },
)
```

---

## update_user

Update a user's account access. **Write.** Disabled in [read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `developer_id` | string | Yes | Developer account ID |
| `email` | string | Yes | Email of the user to update |
| `user` | object | Yes | User resource body with the fields to update |
| `update_mask` | string | Yes | Comma-separated list of fields to update (e.g. `developerAccountPermissions,expirationTime`) |

### Example

```
update_user(
    developer_id="1234567890",
    email="teammate@example.com",
    user={"developerAccountPermissions": ["CAN_MANAGE_ORDERS_GLOBAL"]},
    update_mask="developerAccountPermissions",
)
```

---

## delete_user

Remove a user's access to a developer account. **Write.** Disabled in [read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `developer_id` | string | Yes | Developer account ID |
| `email` | string | Yes | Email of the user to remove |

### Example

```
delete_user(developer_id="1234567890", email="teammate@example.com")
```

---

## create_grant

Grant a user app-level access. **Write.** Disabled in [read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `developer_id` | string | Yes | Developer account ID |
| `email` | string | Yes | Email of the user to grant access to |
| `grant` | object | Yes | Grant resource body (`packageName`, `appLevelPermissions`) |

### Example

```
create_grant(
    developer_id="1234567890",
    email="teammate@example.com",
    grant={
        "packageName": "com.example.myapp",
        "appLevelPermissions": ["CAN_MANAGE_PUBLIC_APKS_GLOBAL"],
    },
)
```

---

## update_grant

Update a user's app-level access. **Write.** Disabled in [read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `developer_id` | string | Yes | Developer account ID |
| `email` | string | Yes | Email of the user the grant belongs to |
| `package_name` | string | Yes | App package name the grant applies to |
| `grant` | object | Yes | Grant resource body with the fields to update |
| `update_mask` | string | Yes | Comma-separated list of fields to update (e.g. `appLevelPermissions`) |

### Example

```
update_grant(
    developer_id="1234567890",
    email="teammate@example.com",
    package_name="com.example.myapp",
    grant={"appLevelPermissions": ["CAN_VIEW_APP_QUALITY_GLOBAL"]},
    update_mask="appLevelPermissions",
)
```

---

## delete_grant

Remove a user's app-level access. **Write.** Disabled in [read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `developer_id` | string | Yes | Developer account ID |
| `email` | string | Yes | Email of the user the grant belongs to |
| `package_name` | string | Yes | App package name the grant applies to |

### Example

```
delete_grant(
    developer_id="1234567890",
    email="teammate@example.com",
    package_name="com.example.myapp",
)
```

---

## set_data_safety

Write the data safety labels declaration of an app. **Write.** Disabled in [read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `safety_labels` | object | Yes | `SafetyLabelsUpdateRequest` body containing a `safetyLabels` string with the contents of the Data Safety CSV file |

### Example

```
set_data_safety(
    package_name="com.example.myapp",
    safety_labels={"safetyLabels": "<contents of Data Safety CSV>"},
)
```

---

## list_app_recoveries

List all app recovery actions for an app version. Read-only (available in read-only mode).

An app recovery action lets you push a Remote In-App Update to devices already running a released version, so you can recover from a bad rollout without shipping a new release.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `version_code` | int | Yes | App version code the recovery actions target |

### Response

Returns a list of app recovery actions with ID, status, targeting, and create time.

### Example

```
list_app_recoveries("com.example.myapp", version_code=42)
```

---

## create_app_recovery

Create a draft app recovery action. **Write.** Disabled in [read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `recovery` | object | Yes | `CreateDraftAppRecoveryRequest` body (e.g. `remoteInAppUpdate` plus `targeting`) |

### Example

```
create_app_recovery(
    package_name="com.example.myapp",
    recovery={
        "remoteInAppUpdate": {"isRemoteInAppUpdateRequested": True},
        "targeting": {"allUsers": {}},
    },
)
```

---

## deploy_app_recovery

Deploy an app recovery action to users. **Write.** Disabled in [read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `app_recovery_id` | string | Yes | App recovery action ID |

### Example

```
deploy_app_recovery(package_name="com.example.myapp", app_recovery_id="123")
```

---

## cancel_app_recovery

Cancel an app recovery action. **Write.** Disabled in [read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `app_recovery_id` | string | Yes | App recovery action ID |

### Example

```
cancel_app_recovery(package_name="com.example.myapp", app_recovery_id="123")
```

---

## add_app_recovery_targeting

Add targeting to an app recovery action. **Write.** Disabled in [read-only mode](Configuration).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `app_recovery_id` | string | Yes | App recovery action ID |
| `targeting` | object | Yes | `AddTargetingRequest` body (e.g. a `targetingUpdate` object) |

### Example

```
add_app_recovery_targeting(
    package_name="com.example.myapp",
    app_recovery_id="123",
    targeting={"targetingUpdate": {"allUsers": {}}},
)
```

---

## get_device_tier_config

Get a device tier config. Read-only (available in read-only mode).

A device tier config groups devices (by RAM, system features, etc.) and assigns them to tiers so you can ship device-targeted content.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `device_tier_config_id` | string | Yes | Device tier config ID |

### Example

```
get_device_tier_config("com.example.myapp", device_tier_config_id="12345")
```

---

## list_device_tier_configs

List all device tier configs for an app. Read-only (available in read-only mode).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |

### Example

```
list_device_tier_configs("com.example.myapp")
```

---

## create_device_tier_config

Create a device tier config. **Write.** Disabled in [read-only mode](Configuration).

Device tier configs are immutable and cannot be updated or deleted once created — create a new one to make changes.

### Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `package_name` | string | Yes | — | App package name |
| `config` | object | Yes | — | DeviceTierConfig resource body (`deviceGroups`, `deviceTierSet`, `userCountrySets`) |
| `allow_unknown_devices` | boolean | No | `false` | Accept device IDs unknown to Play's catalog rather than rejecting them |

### Example

```
create_device_tier_config(
    package_name="com.example.myapp",
    config={
        "deviceGroups": [
            {
                "name": "high_ram",
                "deviceSelectors": [{"deviceRam": {"minBytes": "6000000000"}}],
            }
        ],
        "deviceTierSet": {
            "deviceTiers": [{"level": 1, "deviceGroupNames": ["high_ram"]}]
        },
    },
    allow_unknown_devices=False,
)
```
