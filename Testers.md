# Testers

Tools for managing tester access on testing tracks.

Testers are managed by Google Group only — the Play Developer API's testers resource accepts Google Group emails, not individual tester email addresses. They apply to the `internal`, `alpha`, and `beta` tracks.

---

## get_testers

Get the current list of testers for a specific testing track.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `track` | string | Yes | Track name: `internal`, `alpha`, or `beta` |

### Response

Returns:
- `track` — Track name
- `google_groups` — List of Google Group email addresses

### Example

```
get_testers("com.example.myapp", track="alpha")
```

---

## update_testers

Update the tester list for a testing track. This replaces the existing tester list.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `package_name` | string | Yes | App package name |
| `track` | string | Yes | Track name: `internal`, `alpha`, or `beta` |
| `google_groups` | list[string] | Yes | Google Group email addresses |

### Example

```
update_testers(
    package_name="com.example.myapp",
    track="beta",
    google_groups=[
        "beta-testers@googlegroups.com",
        "qa-team@googlegroups.com"
    ]
)
```

### Notes

- This replaces the entire tester list — include all groups you want to keep
- Each Google Group email gives access to all members of that group
- Testers receive an email invitation to join the testing program
