# Tools Reference

The server registers 37 read-only tools by default, defined in
`src/reportmate_mcp/server.py`. Setting `REPORTMATE_MCP_ADMIN=1` adds the 16
[admin tools](#admin-tools) from `admin.py`. Each tool calls a ReportMate API
endpoint under `/api/v1`. Nothing is cached or retried by the MCP server.

Unset, empty and `false` arguments are left out of the request. Most reports page
with `limit` (default 100) and `offset`, so narrow them with filters before
raising a limit.

The JSON below is hand-authored and trimmed to show structure. Real responses
carry many more fields.

## Summary

Parameters are shown with their defaults; one without a default is required.

### Devices

| Tool | Parameters | Endpoint |
|---|---|---|
| `search_devices` | `query=""`, `limit=0`, `offset=0`, `include_archived=False` | `GET /devices` |
| `get_device` | `serial_number` | `GET /device/{serial_number}` |
| `get_device_info` | `serial_number` | `GET /device/{serial_number}/info` |
| `get_device_module` | `serial_number`, `module` | `GET /device/{serial_number}/modules/{module}` |
| `get_device_events` | `serial_number`, `limit=50`, `type=""` | `GET /device/{serial_number}/events` |
| `get_device_log` | `serial_number`, `tool=""` | `GET /device/{serial_number}/installs/log` or `/logs/{tool}` |
| `get_device_app_usage` | `serial_number`, `days=30`, `app_name=""` | `GET /device/{serial_number}/applications/usage/history` |

### Fleet

| Tool | Parameters | Endpoint |
|---|---|---|
| `module_report` | `module`, `limit=0`, `offset=0`, `include_archived=False`, `full=False` | `GET /{module}` or `/installs/full` |
| `fleet_summary` | `events_limit=50`, `include_archived=False` | `GET /dashboard` |
| `dashboard_insights` | `card=""`, `platform="all"`, `include_archived=False` | `GET /dashboard/insights` or `/dashboard/insights/{card}` |
| `top_applications` | `days=30`, `platform="all"`, `usages=[]`, `catalogs=[]` | `GET /dashboard/insights/appUsage` |
| `inventory_states` | none | `GET /inventory-state` |
| `org_settings` | none | `GET /settings` |

### System reports

| Tool | Parameters | Endpoint |
|---|---|---|
| `services_report` | `service=""`, `application=""`, `service_names=[]`, `application_names=[]`, `versions=[]`, `states=[]`, `startups=[]`, report arguments | `GET /system/services` |
| `os_updates_report` | `updates=[]`, `cves=[]`, `states=[]`, `security_only=False`, `deferred="all"`, `reboot_required=False`, `min_age_days=None`, report arguments | `GET /system/updates` |
| `background_items_report` | `items=[]`, `enabled=[]`, `last_runs=[]`, `origins=[]`, `kinds=[]`, report arguments | `GET /system/background` |
| `binaries_report` | `items=[]`, `categories=[]`, `sources=[]`, `running=[]`, `versions=[]`, report arguments | `GET /system/binaries` |
| `extensions_report` | `items=[]`, `activations=[]`, `signatures=[]`, `managed=[]`, `team_ids=[]`, `kinds=[]`, report arguments | `GET /system/extensions` |

### Security, identity and management reports

| Tool | Parameters | Endpoint |
|---|---|---|
| `vulnerabilities_report` | `view="summary"`, `cves=[]`, `statuses=[]`, `severities=[]`, `exploited="all"`, report arguments | `GET /security/vulnerabilities` |
| `detections_report` | `days=30`, `vendors=[]`, `categories=[]`, `severities=[]`, `statuses=[]`, `scope`, `search=""`, `limit=100`, `offset=0` | `GET /security/detections` |
| `certificates_report` | `search=""`, `status="all"`, `certificate_class="actionable"`, `limit=100`, `include_archived=False` | `GET /security/certificates` |
| `identity_posture_report` | `views=[]`, report arguments | `GET /identity/posture` |
| `profiles_report` | `kind="profile"`, `identifiers=[]`, `preference_key=""`, `states=[]`, report arguments | `GET /management/profiles` |
| `management_errors` | `hours=24`, `tool=""`, `level=""`, `message=""`, `platform="all"` | `GET /management/logs/fleet` |
| `management_error_devices` | `tool`, `level="error"`, `hours=24`, `platform="all"` | `GET /dashboard/insights/managementToolLogs/devices` |
| `search_management_logs` | `tool`, `text=""`, `levels=[]`, `platform=None`, `file=""`, `summary=True`, `max_lines_per_device=20`, `limit=0`, `offset=0`, `include_archived=False` | `GET /management/logs/{tool}` |
| `report_filter_values` | `report`, `scope` | the report's `/filters` route |

### Applications

| Tool | Parameters | Endpoint |
|---|---|---|
| `installed_applications` | `application_names=[]`, `publishers=[]`, `categories=[]`, `versions=[]`, `device_names=[]`, `search=""`, `installed_from=""`, `installed_to=""`, `size_min=None`, `size_max=None`, `scope`, `limit=100`, `offset=0`, `device_limit=None`, `load_all=False` | `GET /applications` |
| `application_usage` | `days=30`, `application_names=[]`, `min_hours=None`, `min_launches=None`, `scope` | `GET /applications/usage` |
| `application_usage_by_device` | `app`, `days=30`, `usages=[]`, `catalogs=[]`, `locations=[]`, `include_archived=False` | `GET /applications/usage/by-device` |
| `application_usage_for_day` | `day` | `GET /applications/usage/aggregate` |
| `application_distribution` | `application_names`, `scope` | `GET /applications/distribution` |
| `application_collection_health` | `fresh_days=7`, `stale_days=30`, `include_archived=False` | `GET /applications/collection-health` |

### Events and health

| Tool | Parameters | Endpoint |
|---|---|---|
| `recent_events` | `limit=50`, `offset=0`, `type=""`, `start_date=""`, `end_date=""` | `GET /events` |
| `get_event_payload` | `event_id` (integer) | `GET /events/{event_id}/payload` |
| `rejected_checkins` | `hours=24`, `outcome="rejected"`, `serial=""`, `reason=""`, `limit=50`, `offset=0` | `GET /events/failures` |
| `api_health` | none | `GET /health/ready` |

## Shared report arguments

Where the tables say "report arguments", the tool also takes these:

| Parameter | Default | Meaning |
|---|---|---|
| `freshness` | `"all"` | `all`, `fresh`, `stale` or `unknown`. |
| `max_age_hours` | `None` | Age bound used with freshness. |
| `scope` | all devices | Which devices the report covers. |
| `search` | `""` | Free-text search. |
| `limit` | `100` | Rows per page. |
| `offset` | `0` | Rows to skip. |

`scope` is an object with these optional fields:

| Field | Meaning |
|---|---|
| `platform` | `windows` or `macos`. |
| `usages`, `catalogs`, `areas`, `fleets`, `locations`, `rooms` | Lists of inventory values; areas are departments. |
| `inventory_states` | `checked_out`, `storage` or `decommissioning`. |
| `include_archived` | Include archived devices. Default `false`. |

`installed_applications`, `application_usage` and `application_distribution`
take `scope` but reject `inventory_states`.

Names that may contain a comma (`service_names`, `application_names` on
`services_report`, `updates`, `cves`, `items`, `identifiers`) are matched
exactly. Path arguments such as `serial_number` and `tool` are encoded as one
path segment, and an empty value, `.` or `..` is rejected.

## search_devices

Lists the fleet, optionally narrowed by a free-text query.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `query` | string | `""` | Case-insensitive substring filter. Empty returns everything. |
| `limit` | int | `0` | Cap on results. `0` means no cap. |
| `offset` | int | `0` | Results to skip. |
| `include_archived` | bool | `false` | Include archived devices. |

With no `query`, `limit` and `offset` are sent to the API, which accepts a limit
of 1 to 1000. With a `query`, the tool fetches the whole list and applies the
filter, `offset` and `limit` itself:

```python
devices = [d for d in devices if q in str(d).lower()][offset:]
```

Because the match is against the whole device record stringified, a query hits
any field: serial, name, hostname, OS, asset tag, location. That makes it
forgiving for exploration and unsuitable for precision.

The endpoint returns an object with a `devices` array; the tool unwraps it and
returns the array, so the response's `total` and `hasMore` fields are discarded.
Archived devices are excluded unless `include_archived=true`; each entry carries
`archived` and `archivedAt`.

```json
[
  {
    "serialNumber": "WS-0001",
    "deviceId": "0d9f1c2e-6b3a-4f21-9c88-1a2b3c4d5e6f",
    "deviceName": "workstation-01",
    "hostname": "workstation-01",
    "platform": "windows",
    "osName": "Windows 11 Enterprise",
    "osVersion": "24H2",
    "status": "online",
    "lastSeen": "2026-09-03T14:22:10+00:00",
    "assetTag": "A-1042",
    "location": "Building A",
    "modules": {
      "system": { "operatingSystem": { "name": "Windows 11 Enterprise", "version": "24H2" } },
      "network": { "hostname": "workstation-01" }
    }
  }
]
```

## One device

`get_device` returns every module the device has reported, in one object. The
device object also carries `inventoryState`, or `null` when none is recorded. It
is large, so prefer `get_device_info` (identity, inventory, OS and last check-in)
or `get_device_module`. The installs run log and the per-tool log tails are not
included; `get_device_log` returns them, with an empty `tool` meaning the
managed-installs run log. An unknown serial returns 404.

```json
{
  "success": true,
  "device": {
    "serialNumber": "WS-0001",
    "deviceId": "0d9f1c2e-6b3a-4f21-9c88-1a2b3c4d5e6f",
    "name": "workstation-01",
    "platform": "windows",
    "clientVersion": "2026.08.19.1130",
    "lastSeen": "2026-09-03T14:22:10+00:00",
    "archived": false,
    "modules": {
      "system": { "operatingSystem": { "name": "Windows 11 Enterprise", "version": "24H2" } },
      "hardware": { "manufacturer": "Contoso", "model": "Widget 5000" },
      "installs": { "cimian": { "items": [] } },
      "security": { "firewall": { "isEnabled": true } },
      "inventory": { "assetTag": "A-1042", "location": "Building A" }
    }
  }
}
```

`get_device_module` returns one module document. `module` is restricted to these
ten names by the tool schema; other values are rejected locally:

```
inventory  installs  applications  system  management
identity   hardware  peripherals   security  network
```

A valid module with no data for that device returns 200 with `data` set to
`null`.

```json
{
  "success": true,
  "module": "security",
  "data": {
    "antivirus": { "name": "Microsoft Defender", "isEnabled": true, "isUpToDate": true },
    "firewall": { "isEnabled": true },
    "encryption": { "bitLocker": { "isEnabled": true } },
    "certificateSummary": { "totalCount": 47, "expiredCount": 2 },
    "pendingReboot": { "required": false }
  }
}
```

`get_device_events` returns the device's events newest first, with `type` one of
`success`, `warning`, `error` or `info`. `get_device_app_usage` returns daily
application usage history for the device.

## module_report

One module across the fleet.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `module` | string | required | One of the ten module names. |
| `limit` | int | `0` | Rows to return. `0` sends no limit. |
| `offset` | int | `0` | Rows to skip. |
| `include_archived` | bool | `false` | Include archived devices. |
| `full` | bool | `false` | `installs` only: full device records with every managed item. |

Use `full=true` for full install records and `certificates_report` for
certificates. With no limit the API returns every row, except for
`applications`, where it returns 500.

These endpoints return a bare JSON array. Each entry carries a common identity
block such as `deviceId`, `deviceName`, `serialNumber`, `assetTag` and
`lastSeen`, and then the fields particular to that module. Where an asset
inventory system has recorded a state for the device, the entry also carries
`inventoryState`; a device whose state is `storage` is expected to be silent.
`installs` returns one row per managed install item and `applications` one row
per installed application.

```json
[
  {
    "deviceId": "0d9f1c2e-6b3a-4f21-9c88-1a2b3c4d5e6f",
    "deviceName": "workstation-01",
    "serialNumber": "WS-0001",
    "assetTag": "A-1042",
    "lastSeen": "2026-09-03T14:22:10+00:00",
    "itemName": "AcmeWidgetPro",
    "currentStatus": "Installed",
    "latestVersion": "5.2.1",
    "installedVersion": "5.2.1",
    "installDate": "2026-08-14T09:03:00+00:00",
    "updateAvailable": false,
    "platform": "windows",
    "source": "cimian"
  }
]
```

## fleet_summary

The dashboard rollup: device list with status, install error and warning counts,
and a recent-events slice, in one call.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `events_limit` | int | `50` | Recent events to include, 1 to 500. |
| `include_archived` | bool | `false` | Include archived devices. |

`status` on each device is derived from `lastSeen`: online, idle after an hour,
offline after a day. `installStats` splits errors and warnings by platform and
counts both items and devices. Devices in storage stay in `devices` but are left
out of `totalDevices` and `installStats` and counted in `storageDevices`.

```json
{
  "devices": [
    {
      "serialNumber": "WS-0001",
      "name": "workstation-01",
      "platform": "windows",
      "osName": "Windows 11 Enterprise",
      "osVersion": "24H2",
      "status": "online",
      "lastSeen": "2026-09-03T14:22:10+00:00",
      "archived": false
    }
  ],
  "totalDevices": 412,
  "storageDevices": 7,
  "installStats": {
    "totalErrorItems": 37,
    "totalWarningItems": 118,
    "devicesWithErrors": 12,
    "devicesWithWarnings": 54,
    "hasInstallData": true
  },
  "events": [
    {
      "id": 48213,
      "device": "WS-0001",
      "deviceName": "workstation-01",
      "kind": "error",
      "message": "Install failed: AcmeWidgetPro",
      "ts": "2026-09-03T13:58:44+00:00"
    }
  ],
  "totalEvents": 200,
  "lastUpdated": "2026-09-03T14:25:00+00:00"
}
```

`dashboard_insights` returns all insight cards, or one by name (`osCurrency`,
`installHealth`, `managementToolLogs`, ...). `top_applications` returns the ten
most-used applications by hours. `inventory_states` lists every device's
inventory state and `org_settings` returns organization settings.

## System reports

| Tool | What it reports | Filter values |
|---|---|---|
| `services_report` | Services per device, optionally beside an installed application. `service` and `application` match substrings; the `_names` lists match exactly. | |
| `os_updates_report` | Pending operating system updates per device. `deferred` is `all`, `yes` or `no`. | |
| `background_items_report` | Scheduled tasks, launchd jobs and login items. | `items`: `task:PATH`, `launchd:LABEL`, `loginItem:NAME`. `enabled`: `enabled`, `disabled`, `unknown`. `last_runs`: `succeeded`, `failed`, `running`, `notRun`, `informational`, `unknown`, `notApplicable`. `origins`: `builtIn`, `thirdParty`, `unknown`. `kinds`: `task`, `launchd`, `loginItem`. |
| `binaries_report` | Servers, databases, runtimes and tools on each device. | `items`: `binary:NAME`. `categories`: `server`, `database`, `library`, `runtime`, `tool`. `sources`: `os`, `package`, `homebrew`, `macports`, `developerTools`, `chocolatey`, `unknown`. `running`: `yes`, `no`, `unknown`. |
| `extensions_report` | System extensions, kernel extensions and helper tools per Mac. | `items`: `systemExtension:ID`, `kernelExtension:NAME`, `helper:NAME`. `activations`: `activated`, `notActivated`, `unknown`. `signatures`: `signed`, `unsigned`, `unknown`. `managed`: `yes`, `no`, `unknown`. `kinds`: `systemExtension`, `kernelExtension`, `helper`. |

## Security, identity and management reports

`vulnerabilities_report` returns one row per CVE (`view="summary"`) or per device
and CVE (`view="devices"`); `exploited` is `all`, `yes`, `no` or `unknown`.
`detections_report` returns threat detections last seen within `days` (`0` for
all).

`certificates_report` takes `status` of `all`, `valid`, `expired` or `expiring`,
and `certificate_class` of `actionable`, `system-managed`, `trust-store`,
`hidden` or `all`.

`identity_posture_report` returns one row per device; a device must match every
quick view named in `views`. `profiles_report` returns configuration profiles
(`kind="profile"`) or managed preference domains (`kind="preference"`) per
device, and `preference_key` reports that key's values.

`management_errors` groups the management tools' errors and warnings by message
over `hours` of 24 or 168; pass a result's id as `message` to list its devices.
`management_error_devices` lists the devices behind one tool's errors or warnings
(`level` is `error` or `warning`, `hours` 1 to 168). `search_management_logs`
sweeps one tool's collected log tails across every device; `summary=true` folds
the same fault on many devices into one pattern, and `limit=0` sends no limit.

`report_filter_values` returns the values a report can be filtered by. `report`
is one of `services`, `os_updates`, `background_items`, `binaries`,
`extensions`, `vulnerabilities`, `detections`, `profiles`, `applications` or
`installs`. `os_updates`, `vulnerabilities` and `detections` accept only
`platform` and `include_archived` from `scope`; `profiles`, `applications` and
`installs` accept only `include_archived`. Anything else is rejected.

## Applications

`installed_applications` lists installed applications across the fleet; dates
are `YYYY-MM-DD` and sizes are bytes. `application_distribution` shows where the
named applications are installed, by inventory facet and version.
`application_usage_by_device` shows which devices use one application (`app`
matches a substring). `application_usage_for_day` returns usage and device
coverage for one completed day without identities.
`application_collection_health` shows how current each device's application data
is.

## application_usage

Fleet-wide application usage over a window of days.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `days` | int | `30` | Window length, 1 to 548. |
| `application_names` | list | `[]` | Only these applications. |
| `min_hours` | float | `None` | Minimum hours. |
| `min_launches` | int | `None` | Minimum launches. |
| `scope` | object | all devices | See [shared report arguments](#shared-report-arguments). |

**Which number to quote matters here**, and the field names do not make it
obvious:

| Field | What it counts |
|---|---|
| `activeHours` | Foreground time with user input. The figure to report. |
| `totalHours` | Summed process lifetime, no wall-clock ceiling. Diagnostic only. |
| `activeDeviceCount` / `activeUserCount` | Devices and users with non-zero active time. Use these for seat and licence questions. |
| `deviceCount` / `userCount` | Anything that produced a usage row at all, including pure background process time. |
| `installedDeviceCount` | In-scope devices whose applications inventory lists the app. The only install figure here. |

A background service will show a device count close to the whole fleet against
almost no active hours. Both numbers are correct; they answer different
questions.

```json
{
  "status": "ok",
  "applications": [
    {
      "name": "Acme Widget Pro",
      "activeHours": 512.4,
      "totalHours": 2140.8,
      "launchCount": 1893,
      "activeDeviceCount": 46,
      "deviceCount": 118,
      "activeUserCount": 39,
      "installedDeviceCount": 122,
      "isSingleActiveUser": false,
      "lastUsed": "2026-09-03T11:40:00+00:00"
    }
  ],
  "topUsers": [
    { "username": "user1", "totalHours": 88.5, "launchCount": 210, "appsUsed": 14 }
  ],
  "summary": {
    "totalAppsTracked": 213,
    "totalActiveHours": 9184.2,
    "totalUsageHours": 41022.7,
    "uniqueUsers": 287,
    "uniqueDevices": 396,
    "noActiveUseAppCount": 61
  },
  "lastUpdated": "2026-09-03T14:25:00+00:00"
}
```

## recent_events

The most recent fleet events, newest first. Event kinds are `success`,
`warning`, `error`, `info` and `system`.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `limit` | int | `50` | 1 to 1000. |
| `offset` | int | `0` | Events to skip. |
| `type` | string | `""` | Filter by event type. |
| `start_date` | string | `""` | Start of the date range. |
| `end_date` | string | `""` | End of the date range. |

Event payloads are not included. Pass an event's `id` to `get_event_payload` for
the full payload. `rejected_checkins` lists check-ins the API turned away and
why; `outcome` is `rejected`, `retried`, `accepted` or `all`.

```json
{
  "success": true,
  "events": [
    {
      "id": 48213,
      "device": "WS-0001",
      "deviceName": "workstation-01",
      "assetTag": "A-1042",
      "kind": "error",
      "message": "Install failed: AcmeWidgetPro",
      "ts": "2026-09-03T13:58:44+00:00",
      "platform": "windows"
    }
  ],
  "total": 18422,
  "count": 50,
  "limit": 50,
  "offset": 0
}
```

## api_health

The API's readiness probe, which includes a database-connectivity check.

No parameters. Useful as a first call when something is not working: it
distinguishes "the API cannot reach its database" from "the fleet has no data".

`/api/v1/health/ready` is an **unauthenticated** endpoint upstream, so a
successful `api_health` proves your `REPORTMATE_API_URL` is right and the API is
up. It does **not** prove your credential works. To test the credential, call
any other tool.

When the database is unreachable the API answers 503, which surfaces as a tool
error.

```json
{
  "status": "ready",
  "timestamp": "2026-09-03T14:25:00+00:00",
  "database": "connected"
}
```

## Admin tools

Registered only when `REPORTMATE_MCP_ADMIN` is `1`, `true` or `yes`. They need
an admin-scoped credential, apart from `database_diagnostics`, whose endpoint
asks only for `read`.

| Tool | Parameters | What it does | Asks first |
|---|---|---|---|
| `archive_device` | `serial_number` | Hides a device from reports, keeping its data. | no |
| `unarchive_device` | `serial_number` | Returns an archived device to reports. | no |
| `delete_device` | `serial_number` | Permanently deletes a device and all of its data. | yes |
| `set_inventory_states` | `devices`, `replace=False` | Writes inventory states; `replace` clears every device not listed. | yes |
| `list_api_keys` | none | Lists API key clients and scopes, never key values. | no |
| `database_diagnostics` | none | Duplicates, orphans, retention and bloat. | no |
| `list_orphans` | `samples=5` | Counts module rows whose device no longer exists. | no |
| `delete_orphans` | `device_ids` | Permanently deletes the rows of the named orphaned ids. | yes |
| `usage_date_anomalies` | `floor=""`, `limit=100` | Usage rows dated in the future or before `floor`. | no |
| `usage_integrity` | `days=7`, `sample=20` | Checks stored usage totals for impossible values. | no |
| `export_usage_history` | `from_date`, `to_date` | Usage history between two dates as CSV. | no |
| `reset_usage_baseline` | `before`, `serial_numbers=[]`, `reason=""`, `preview=True` | Removes usage history before a date, for the named devices or the whole fleet. | when `preview=False` |
| `cleanup_usage_history` | `months` | Permanently deletes usage history older than this. | yes |
| `clear_install_errors` | `days=10`, `item_age_days=None` | Clears stored install errors from devices silent for `days`; `0` means every device. | yes |
| `reclassify_installs` | `batch=200`, `limit=None` | Re-runs the install status classifier over stored rows. | no |
| `reclassify_certificates` | `batch=100`, `limit=None` | Re-runs the certificate classifier over stored rows. | no |

Each `devices` entry for `set_inventory_states` has `serialNumber`, `state`
(`checked_out`, `storage` or `decommissioning`) and optionally
`storageLocation`, `leaseNumber` and `assetTag`.

The approval prompt is sent through MCP elicitation and shows the request. A
client that cannot elicit cannot run these tools. One approval covers at most 20
list entries, and a value too long to show (over 500 characters as JSON) is
refused; use the ReportMate CLI for those. Leave the admin tools off for
unattended agents.

## Authentication and scope

Every tool other than `api_health` hits an authenticated endpoint. The server
sends one header, chosen by [[Configuration]]: `X-API-Key`, a bearer token or
`X-Client-Passphrase`.

A read-scoped key covers every default tool except `application_usage_for_day`,
which needs `usage_aggregate`. Admin tools need an admin-scoped credential. The
shared passphrase has no admin scope; of the admin tools it can run only
`archive_device`, `unarchive_device`, `set_inventory_states`, `usage_integrity`,
`export_usage_history` and `database_diagnostics`.

| Status | Meaning |
|---|---|
| 401 | No credential sent, or the credential is not accepted. |
| 403 | The credential lacks the scope the request needs. |
| 404 | Unknown serial number, event or card name. |
| 422 | A value outside the API's bounds. |
| 503 | The API cannot reach its database. |
