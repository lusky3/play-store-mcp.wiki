# Android Vitals

Tools for monitoring app health metrics — crashes, ANRs, and other performance indicators.

> **Note:** Full Vitals API access may require additional Google Play Developer Reporting API setup beyond the standard Play Developer API.

---

## get_vitals_overview

Get an overview of Android Vitals for an app.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |

### Response

Returns:
- `crash_rate` — User-perceived crash rate
- `anr_rate` — User-perceived ANR (Application Not Responding) rate
- `excessive_wakeups` — Excessive wakeups rate
- `stuck_wake_locks` — Stuck wake locks rate
- `freshness_info` — Data freshness information

### Example

```
get_vitals_overview("com.example.myapp")
```

---

## get_vitals_metrics

Get specific Android Vitals metrics with more detail.

### Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `package_name` | string | Yes | — | App package name |
| `metric_type` | string | No | `crashRate` | Metric type: `crashRate`, `anrRate`, etc. |

### Response

Returns a list of metrics, each with:
- `metric_type` — Type of metric
- `value` — Current metric value
- `benchmark` — Benchmark threshold
- `is_below_threshold` — Whether the value is below the "bad behavior" threshold
- `dimension` / `dimension_value` — Breakdown dimension (e.g., device, version)

### Example

```
# Get crash rate metrics
get_vitals_metrics("com.example.myapp", metric_type="crashRate")

# Get ANR metrics
get_vitals_metrics("com.example.myapp", metric_type="anrRate")
```

### Metric Types

| Metric | Description |
|---|---|
| `crashRate` | User-perceived crash rate |
| `anrRate` | User-perceived ANR rate |

### Required Permissions

The service account needs "View app information and download bulk reports" permission in Play Console to access Vitals data.
