# Uploads and Downloads

Tools for uploading build artifacts (APKs, app bundles, deobfuscation files,
expansion files) and for reading/downloading the APKs Google Play generates
from them. Covers four groups:

- **Edit Uploads** — list and upload APKs, bundles, deobfuscation files, and
  expansion files through the edit-transaction lifecycle. The `list_*` and
  `get_expansion_file` tools open a temporary edit, read, and abandon it (no
  changes are published); the client manages this internally, so you never
  need to supply an `edit_id`. The `upload_*` tools open an edit, upload the
  artifact, and **commit** it.
- **Generated APKs** — read the split/standalone/universal/asset-pack-slice/
  recovery APKs Google Play generates from an uploaded app bundle, and
  download them to a local file.
- **System APK Variants** — create, list, get, and download the APK variants
  Google Play generates from a bundle for inclusion in a system image.
- **Internal App Sharing** — upload an APK or bundle to get back a shareable
  test-download URL.

Upload tools are **writes** and disabled in [read-only mode](Configuration).
`list_*`, `get_*`, and `download_*` tools are read-only and available in
read-only mode — the `download_*` tools only write a file to your local
machine, they don't change any Play state.

---

## list_apks

List the APKs currently uploaded for an app.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |

### Response

Each APK includes: `package_name`, `version_code`, `sha1`, `sha256` (the last
two come from the APK binary hash).

### Example

```
list_apks(package_name="com.example.myapp")
```

---

## list_bundles

List the Android App Bundles currently uploaded for an app.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |

### Response

Each bundle includes: `package_name`, `version_code`, `sha1`, `sha256`.

### Example

```
list_bundles(package_name="com.example.myapp")
```

---

## upload_apk

Upload an APK to a new edit and commit it. **Write.**

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `apk_path` | string | Yes | Local path to the APK file |

### Response

Returns the uploaded APK with its `version_code` and binary `sha1`/`sha256`.

### Example

```
upload_apk(
    package_name="com.example.myapp",
    apk_path="/path/to/app.apk",
)
```

---

## upload_bundle

Upload an Android App Bundle (`.aab`) to a new edit and commit it. **Write.**

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `bundle_path` | string | Yes | Local path to the app bundle (`.aab`) file |

### Response

Returns the uploaded bundle with its `version_code` and `sha1`/`sha256`.

### Example

```
upload_bundle(
    package_name="com.example.myapp",
    bundle_path="/path/to/app.aab",
)
```

---

## upload_deobfuscation_file

Upload a deobfuscation file (ProGuard mapping or native debug symbols) for an
APK version, then commit the edit. **Write.**

### Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `package_name` | string | Yes | — | App package name |
| `version_code` | int | Yes | — | APK version code the file applies to |
| `file_path` | string | Yes | — | Local path to the deobfuscation file |
| `deobfuscation_file_type` | string | No | `proguard` | Type: `proguard` or `nativeCode` |

### Response

Returns the uploaded configuration with its `symbol_type`.

### Example

```
upload_deobfuscation_file(
    package_name="com.example.myapp",
    version_code=42,
    file_path="/path/to/mapping.txt",
    deobfuscation_file_type="proguard",
)
```

---

## upload_expansion_file

Upload an APK expansion file (OBB) for an APK version, then commit the edit.
**Write.**

### Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `package_name` | string | Yes | — | App package name |
| `version_code` | int | Yes | — | APK version code the file applies to |
| `file_path` | string | Yes | — | Local path to the expansion file |
| `expansion_file_type` | string | No | `main` | Type: `main` or `patch` |

### Response

Returns the expansion file info including `file_size` and `references_version`.

### Example

```
upload_expansion_file(
    package_name="com.example.myapp",
    version_code=42,
    file_path="/path/to/main.obb",
    expansion_file_type="main",
)
```

---

## get_expansion_file

Get information about APK expansion files (main or patch) for a specific APK
version. Read-only (available in read-only mode).

### Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `package_name` | string | Yes | — | App package name |
| `version_code` | int | Yes | — | The APK version code |
| `expansion_file_type` | string | No | `main` | Type: `main` or `patch` |

> **Note:** The client manages edit sessions internally — you do not need to
> supply an `edit_id`.

### Example

```
get_expansion_file(
    package_name="com.example.myapp",
    version_code=42,
    expansion_file_type="main",
)
```

---

## list_generated_apks

List the downloadable APKs generated from an app bundle version. Google Play
produces split, standalone, universal, asset-pack-slice, and recovery APKs;
this flattens the per-signing-key response into one entry per downloadable
APK, each with a `download_id` and an `apk_type` (`split`, `standalone`,
`universal`, `asset_pack_slice`, or `recovery`). Read-only (available in
read-only mode).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `version_code` | int | Yes | Version code of the app bundle |

### Example

```
list_generated_apks("com.example.myapp", version_code=42)
```

---

## download_generated_apk

Download a single generated APK to a local file, streaming the bytes to disk.
Pass a `download_id` obtained from `list_generated_apks`. Read-only with
respect to Play (available in read-only mode); it writes to the local
`destination_path`.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `version_code` | int | Yes | Version code of the app bundle |
| `download_id` | string | Yes | Download ID of the generated APK (from `list_generated_apks`) |
| `destination_path` | string | Yes | Local path to write the APK bytes to |

### Example

```
download_generated_apk(
    package_name="com.example.myapp",
    version_code=42,
    download_id="split-1",
    destination_path="/path/to/base-master.apk",
)
```

---

## get_system_apk_variant

Get a previously created system APK variant, including its `device_spec` and
`options`. Read-only (available in read-only mode).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `version_code` | int | Yes | Version code of the app bundle |
| `variant_id` | int | Yes | ID of the system APK variant |

### Example

```
get_system_apk_variant("com.example.myapp", version_code=42, variant_id=1)
```

---

## list_system_apk_variants

List previously created system APK variants for an app bundle version, each
with its `variant_id`, `device_spec`, and `options`. Read-only (available in
read-only mode).

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `version_code` | int | Yes | Version code of the app bundle |

### Example

```
list_system_apk_variants("com.example.myapp", version_code=42)
```

---

## create_system_apk_variant

Create a system APK variant from an already uploaded app bundle. **Write.**

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `version_code` | int | Yes | Version code of the app bundle |
| `variant` | object | Yes | Variant resource body (e.g. `deviceSpec` and `options`) |

### Example

```
create_system_apk_variant(
    package_name="com.example.myapp",
    version_code=42,
    variant={
        "deviceSpec": {
            "supportedAbis": ["arm64-v8a"],
            "supportedLocales": ["en-US"],
            "screenDensity": 480,
        },
        "options": {"uncompressedNativeLibraries": True},
    },
)
```

---

## download_system_apk_variant

Download a previously created system APK variant to a local file, streaming
the bytes to disk. Pass a `variant_id` obtained from
`list_system_apk_variants`. Read-only with respect to Play (available in
read-only mode); it writes to the local `destination_path`.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `version_code` | int | Yes | Version code of the app bundle |
| `variant_id` | int | Yes | ID of the system APK variant (from `list_system_apk_variants`) |
| `destination_path` | string | Yes | Local path to write the APK bytes to |

### Example

```
download_system_apk_variant(
    package_name="com.example.myapp",
    version_code=42,
    variant_id=1,
    destination_path="/path/to/system.apk",
)
```

---

## upload_internal_app_sharing_apk

Upload an APK to [internal app sharing](https://developers.google.com/android-publisher/api-ref/rest/v3/internalappsharingartifacts),
which returns a shareable download URL for testing. **Write.**

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `apk_path` | string | Yes | Local path to the APK file |

### Response

Returns an artifact with `download_url`, `certificate_fingerprint`, and
`sha256`.

### Example

```
upload_internal_app_sharing_apk(
    package_name="com.example.myapp",
    apk_path="/path/to/app.apk",
)
```

---

## upload_internal_app_sharing_bundle

Upload an app bundle (`.aab`) to internal app sharing. **Write.**

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `bundle_path` | string | Yes | Local path to the app bundle (`.aab`) file |

### Response

Returns an artifact with `download_url`, `certificate_fingerprint`, and
`sha256`.

### Example

```
upload_internal_app_sharing_bundle(
    package_name="com.example.myapp",
    bundle_path="/path/to/app.aab",
)
```

## Store Listing Images

Manage screenshots, icons, and feature graphics attached to a store listing. Image type is one of: `phoneScreenshots`, `sevenInchScreenshots`, `tenInchScreenshots`, `tvScreenshots`, `wearScreenshots`, `icon`, `featureGraphic`, `tvBanner`. `list_images` is read-only; the other three are writes and are disabled in [read-only mode](Configuration#read-only-mode).

---

## list_images

List the store-listing images for a language and image type.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `language` | string | Yes | Language localization code (BCP-47 tag, e.g. `en-US`) |
| `image_type` | string | Yes | Image type (see list above) |

### Response

Returns a list of images, each with its ID, serving URL, and sha1/sha256 hashes.

### Example

```
list_images("com.example.myapp", language="en-US", image_type="phoneScreenshots")
```

---

## upload_image

Upload a store-listing image (PNG or JPEG) to a new edit and commit it.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `language` | string | Yes | Language localization code (BCP-47 tag, e.g. `en-US`) |
| `image_type` | string | Yes | Image type (see list above) |
| `image_path` | string | Yes | Local path to the image file (PNG or JPEG) |

### Response

Returns the uploaded image with its ID, serving URL, and sha1/sha256 hashes.

### Example

```
upload_image(
    package_name="com.example.myapp",
    language="en-US",
    image_type="phoneScreenshots",
    image_path="/path/to/screenshot1.png",
)
```

---

## delete_image

Delete a single store-listing image by ID and commit the edit.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `language` | string | Yes | Language localization code (BCP-47 tag, e.g. `en-US`) |
| `image_type` | string | Yes | Image type (see list above) |
| `image_id` | string | Yes | Unique identifier of the image to delete |

### Example

```
delete_image(
    package_name="com.example.myapp",
    language="en-US",
    image_type="phoneScreenshots",
    image_id="abc123",
)
```

---

## delete_all_images

Delete all store-listing images for a language and image type; commit the edit.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `language` | string | Yes | Language localization code (BCP-47 tag, e.g. `en-US`) |
| `image_type` | string | Yes | Image type to clear all images for (see list above) |

### Response

Returns a delete result with success status and the number of images deleted.

### Example

```
delete_all_images("com.example.myapp", language="en-US", image_type="phoneScreenshots")
```
