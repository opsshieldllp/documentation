---
sidebar_label: Backend API
title: cPGuard Backend API
sidebar_position: 10
---

# cPGuard API Documentation

The cPGuard API provides a direct interface to the cPGuard service running on individual client servers. It enables developers and administrators to interact programmatically with the firewall and security engine—allowing tasks such as information gathering, automation, initiating scans, managing CMS updates, and retrieving reports to be performed seamlessly.

This documentation covers everything you need to work with the API, including authentication, request/response formats, and practical usage examples.

---

## Authentication

To use the cPGuard API, you must authenticate using an API key. All requests must include the following header:

```
Authorization: Bearer <API_KEY>
```

### Generate API Key

In cPGuard 5.92.01, run key-management commands as root. `--ip` is required; `--access` defaults to `read` when omitted.

For a monitoring script on the same server:

```bash
cpgcli api --generate --ip=127.0.0.1,::1 --access=read
```

For automation that changes the server, replace the example address with the caller's actual source IP:

```bash
cpgcli api --generate --ip=203.0.113.10 --access=write
```

`--ip` accepts comma-separated IPv4/IPv6 addresses and CIDR ranges, or the literal `any`. Use the source IP seen by the agent, including any NAT address. `any` allows the key from any source IP; use an explicit list where possible.

The full key is shown **only when generated**. Save it in your integration's secret storage. The agent stores a hash, so `--list-keys` cannot display the original key.

### List and Delete API Keys

```bash
cpgcli api --list-keys
```

The output lists **ID**, **Allowed IPs**, **Access**, and **Created**. The ID is the first 12 characters of the key. Delete a key using its listed ID:

```bash
cpgcli api --delete KEY_ID
```

Replace `KEY_ID` with the ID from `--list-keys`, not the full bearer token. To change a key's IP restrictions or access level, create a replacement, update and test the integration, then delete the old key.

### Existing Keys After Upgrade

Keys migrated from versions before the new key store keep working as **write** keys with **any** source IP allowed. Review them and replace them with IP-restricted keys; use `read` for integrations that only retrieve reports. Keys already migrated by the 5.92.00 pre-release retain their stored IDs; use the ID actually listed by `--list-keys`.

### Method Permissions

| Access | Methods |
|---|---|
| `read` or `write` | `status`, `stats`, `userReport`, `jobStatus`, `cmsList`, `cmsDetails`, `checkIp` |
| `write` only | `manualScan`, `cmsRefresh`, `cmsUpdate`, `cmsAutoUpdate`, `allowIp`, `removeIp`, `ignoreIp`, `removeIgnoreIp`, `ignoreCountry`, `removeIgnoreCountry` |

Keys are server-level integration credentials. A read key can read reports across the server; it is not restricted to a single hosting account.

## Requests and Responses

Send parameters as form fields (`application/x-www-form-urlencoded` or multipart form data), not a JSON request body. Use bracket notation for arrays, such as `filter[user]=username`. The method name goes in the query string and is case-sensitive.

Every response has two top-level fields:

- `status`: whether the API handled the request successfully.
- `response`: the method's result, or an error message when `status` is `false`.

A successful API request can still report an operation outcome such as `cms-not-found` or `firewall-disabled` inside `response.status`. Check both levels. Queued operations return a `job_id`; use `jobStatus` to follow the job.

| HTTP status | Meaning |
|---|---|
| `200` | Request handled; inspect `response` for the operation result. |
| `400` | Missing or invalid input. |
| `401` | Missing/invalid key, or the caller's IP is not allowed by the key. |
| `403` | Unknown method, or insufficient key permissions. |
| `404` | Requested job was not found. |
| `500` | Request failed on the server. |

Example of a rejected request:

```json
{
    "status": false,
    "response": "Forbidden"
}
```

The 5.92.01 response wrapper does not include the old top-level `version`, `errors`, or `alerts` fields. Server alerts are returned by `status` inside `response.alerts` when present.

Examples below use the local agent endpoint. For a remote integration, use the agent's HTTPS hostname with a trusted certificate, or configure the appropriate CA certificate. The `-k` option in the localhost curl examples is only for a local agent certificate that your system does not trust.

---

## API Endpoints

All firewall methods return `{"status":true,"response":{"status":"firewall-disabled"}}` when the firewall is disabled.

### Status

Retrieve the current server status, including license information, portal connection, and security alerts.

```
POST https://localhost:9098/api/api.php?method=status
```

**Curl example:**

```bash
curl -k -s -X POST "https://localhost:9098/api/api.php?method=status" \
     -H "Authorization: Bearer 3cf8f5xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx3cd4d71f8df795285b"
```

**PHP Implementation:**

```php
<?php
$apiKey = '3cf8f5xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx3cd4d71f8df795285b';
$url = "https://localhost:9098/api/api.php?method=status";
$ch = curl_init();
curl_setopt($ch, CURLOPT_URL, $url);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
curl_setopt($ch, CURLOPT_POST, true);
curl_setopt($ch, CURLOPT_HTTPHEADER, [
    "Authorization: Bearer $apiKey",
]);
$response = curl_exec($ch);
$httpCode = curl_getinfo($ch, CURLINFO_HTTP_CODE);
curl_close($ch);
if ($httpCode == 200) {
    echo $response;
} else {
    echo "Failed to fetch status! http_code: $httpCode";
}
```

**Sample Response:**

```json
{
    "status": true,
    "response": {
        "server_id": 22,
        "license_status": "active",
        "portal_connection": "active",
        "alerts": [
            "daily scan is off",
            "Rootkit is off",
            "Scanner is off"
        ]
    }
}
```

---
### Statistics

Retrieve consolidated protection statistics for the server such as quarantined items, WAF blocks, IP reputation blocks, and CMS threats, over a chosen time period.

```
POST https://localhost:9098/api/api.php?method=stats
```

**Curl example:**

```bash
curl -k -s -X POST "https://localhost:9098/api/api.php?method=stats" \
     -H "Authorization: Bearer 3cf8f5xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx3cd4d71f8df795285b" -d "duration=10"
```

**Payload:**

| Field | Type | Description |
|-------|------|-------------|
| `duration`(optional) | integer | Number of days to include in the stats: 1–365. Default: `30`. |

**Response Format:**

```json
{
    "status": true,
    "response": {
        "quarantine_count": 2,
        "cms_threats": 2,
        "cms_outdated": 2,
        "blacklisted_ips": 0,
        "blacklisted_domains": 0,
        "db_threats": 0,
        "report": [
            {
                "day": "2026-07-23",
                "virus": 0,
                "symbolic": 0,
                "binary": 0,
                "suspicious": 0,
                "waf": 0,
                "ipdb": 0,
                "brute_force": 0
            },
            {
                "day": "2026-07-24",
                "virus": 0,
                "symbolic": 0,
                "binary": 0,
                "suspicious": 0,
                "brute_force": 0,
                "waf": 26,
                "ipdb": 1151
            },
            {
                "day": "2026-07-25",
                "virus": 0,
                "symbolic": 0,
                "binary": 0,
                "suspicious": 0,
                "brute_force": 0,
                "waf": 14,
                "ipdb": 469
            }
        ],
        "previous": {
            "virus": 3,
            "symbolic": 0,
            "binary": 0,
            "suspicious": 0,
            "brute_force": 0,
            "waf": 175,
            "ipdb": 5415
        },
        "overall": {
            "scanner": 5797,
            "brute_force": 23,
            "waf": 5098,
            "ipdb": 1025275
        },
        "hostname": "server.example.com",
        "stats": {
            "cpu_usage": 27,
            "memory_usage": 35,
            "disk_usage": 68,
            "load_average": 33.5
        }
    }
}
```
The response contains two types of statistics:

- **Current Server Status** – These values represent the server's current security and health status and are **not affected** by the `duration` parameter.
- **Duration-based Statistics** – These values are generated for the requested time period. If `duration` is not specified, statistics for the last **30 days** are returned by default.

#### Current Server Status

The following fields represent the server's current status and are **not affected** by the `duration` parameter.

| Field | Description |
|------|-------------|
| `response` | Contains the current server status, protection statistics, and server resource usage. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`quarantine_count` | Current number of files in quarantine. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cms_threats` | Current number of CMS installations with detected issues. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cms_outdated` | Current number of outdated CMS installations. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`blacklisted_ips` | Current number of server IPs with a poor reputation. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`blacklisted_domains` | Current number of hosted domains with a poor reputation. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`db_threats` | Current number of threats detected in databases. |
| `overall` | Lifetime protection statistics since cPGuard was installed. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`scanner` | Total malware detections. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`brute_force` | Total brute-force attacks blocked. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`waf` | Total requests blocked by the Web Application Firewall. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ipdb` | Total requests blocked based on IP reputation. |
| `stats` | Current server resource usage. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cpu_usage` | Current CPU usage (%). |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`memory_usage` | Current memory usage (%). |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`disk_usage` | Current disk usage (%). |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`load_average` | Current server load average. |
| `hostname` | Server hostname. |

#### Duration-based Statistics

The following fields are generated for the requested `duration`. If `duration` is not specified, statistics for the last **30 days** are returned by default.

| Field | Description |
|------|-------------|
| `report` | Daily protection statistics for the selected duration. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`day` | Date of the statistics. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`virus` | Malware files detected. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`symbolic` | Malicious symbolic links detected. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`binary` | Malicious binary files detected. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`suspicious` | Suspicious files detected. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`waf` | Requests blocked by the Web Application Firewall. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ipdb` | Requests blocked based on IP reputation. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`brute_force` | Brute-force attacks blocked. |
| `previous` | Summary of the previous period for comparison. Contains the same fields as `report`. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`virus` | Total malware files detected during the previous period. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`symbolic` | Total malicious symbolic links detected during the previous period. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`binary` | Total malicious binary files detected during the previous period. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`suspicious` | Total suspicious files detected during the previous period. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`waf` | Total requests blocked by the Web Application Firewall during the previous period. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ipdb` | Total requests blocked based on IP reputation during the previous period. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`brute_force` | Total brute-force attacks blocked during the previous period. |
---

### User Report

Retrieve detailed reports for a specific user.

```
POST https://localhost:9098/api/api.php?method=userReport
```

**Payload:**

| Field | Type | Description |
|-------|------|-------------|
| `user`(required) | String  | The username for fetching reports. |

**Response Sample:**

```json
{
    "status": true,
    "response": {
        "blacklisted_domains": [],
        "cms": [
            {
                "id": 41,
                "type": "wordpress",
                "domain": "dev1.hosting.com",
                "version": "6.7.1 (1)",
                "path": "/home/dev1/public_html/wordpress/mindart/wordpress",
                "status": "Working",
                "plugins": "up to date",
                "themes": "up to date"
            },
            {
                "id": 42,
                "type": "joomla",
                "domain": "dev1.hosting.com",
                "version": "4.0.0 (0)",
                "path": "/home/dev1/public_html/data_joomla",
                "status": "Working",
                "plugins": "up to date",
                "themes": "up to date"
            }
        ]
    }
}
```

---

### Job Status

Retrieve the status of a specific job using its job ID.

```
POST https://localhost:9098/api/api.php?method=jobStatus
```

**Payload:**

| Field | Type | Description |
|-------|------|-------------|
| `id`(required) | integer  | ID of the Job. |

The result is a single job record under `response`, containing `id`, `status`, and `events`. A missing job returns HTTP `404` with `{"status":false,"response":"Not found"}`.

---

### Manual Scans

Initiate a manual malware scan for a specified target.

```
POST https://localhost:9098/api/api.php?method=manualScan
```

**Payload:**

| Field | Type | Description |
|-------|------|-------------|
| `target`(required) | string  | An absolute path, or `all`. With `user=root` (the default), `all` scans the server; with a non-root `user`, it scans that user's home. |
| `user`(optional) | string  | Existing system username for the scan. Default: `root`. |
| `suspicious_action`(optional) | string  | Action for suspicious detection: `email`, `disable`, `quarantine`. |
| `binary_action`(optional) | string  | Action for binary detection: `email`, `disable`, `quarantine`. |
| `virus_action`(optional) | string  | Action for virus detection: `email`, `disable`, `quarantine`. |
| `whitelist`(optional) | string | Whitelist content, up to 4 MiB. |
| `blacklist`(optional) | string | Blacklist content, up to 4 MiB. |
| `whitelist_file`(optional) | string | Server-side whitelist file readable by the cPGuard service account; maximum 4 MiB. |
| `blacklist_file`(optional) | string | Server-side blacklist file readable by the cPGuard service account; maximum 4 MiB. |

When both content and a file path are supplied for the same list, non-empty content takes precedence. List files are read as the service account, not as root. Null bytes are rejected. The scan is passed the list content, not a privileged file path.

The scan-creation result is returned under `response`. Check that result before treating the scan as started; valid authentication alone does not guarantee that a scan can be created.

---

### CMS List

Retrieve a list of CMS installations on the server.

```
POST https://localhost:9098/api/api.php?method=cmsList
```

**Payload:**

| Field | Type | Description |
|-------|------|-------------|
| `page`(optional) | integer | Positive page number. Default: `1`. |
| `length`(optional) | integer | Items per page: 1–500. Default: `10`. |
| `order`(optional) | array | Map a supported column to `ASC` or `DESC`, e.g. `order[id]=DESC`. |
| `filter`(optional) | array  | Filter conditions. |


**Filter use Case**

Supported filter keys are `path`, `user`, `domain`, `type`, `version_status`, `version`, `threat_rating`, and `query`. Values must be strings of at most 255 bytes and cannot contain a single quote or backslash. Unknown filters and invalid sort specifications are rejected.

#### Filter Usage Example

You can use the `filter` parameter to narrow down CMS listing results based on different keys such as `user`, `path`, or `domain`etc.

##### Filter by User

```bash
curl -k -s -X POST "https://localhost:9098/api/api.php?method=cmsList" \
  -H "Authorization: Bearer xxxxxxxxxxxxxxxxxxxxx" \
  --data-urlencode "filter[user]=username"
```

**Response Format:**

```json
{
    "status": true,
    "response": {
        "meta": {
            "page": 1,
            "per_page": 10,
            "total": 18,
            "total_pages": 2
        },
        "records": [
            {
                "id": 50,
                "domain": "domain.in",
                "user": "domain",
                "url": null,
                "path": "/home/domain/public_html",
                "type": "wordpress",
                "version": "6.6.2",
                "latest_version": "6.7.1",
                "version_status": "outdated",
                "threat_rating": "safe",
                "threat_score": null,
                "status": 0,
                "issues_count": 0,
                "plugin_count": 2,
                "theme_count": 6,
                "plugin_outdated_count": 0,
                "theme_outdated_count": 0
            },
            {
                "id": 35,
                "domain": "wordpress.domain.in",
                "user": "domain",
                "url": null,
                "path": "/home/wordpress/public_html/wordpress_vfx",
                "type": "wordpress",
                "version": "6.6.2",
                "latest_version": "6.7.1",
                "version_status": "outdated",
                "threat_rating": "safe",
                "threat_score": null,
                "status": 0,
                "issues_count": 0,
                "plugin_count": 2,
                "theme_count": 6,
                "plugin_outdated_count": 0,
                "theme_outdated_count": 0
            }
        ]
    }
}
```

---

### CMS Details

Retrieve details of specific CMS installations on the server.

```
POST https://localhost:9098/api/api.php?method=cmsDetails
```

**Payload:**

| Field | Type | Description |
|-------|------|-------------|
| `id`(required) | positive integer | ID of the CMS to retrieve data. |

**Response Format:**

```json
{
    "status": true,
    "response": {
        "status": {
            "info": {
                "id": 50,
                "domain": "mercury.domain.com",
                "user": "mercury",
                "path": "/home/mercury/public_html",
                "type": "wordpress",
                "url": null,
                "threat_rating": "Medium",
                "latest_version": "6.7.1",
                "version": "6.1.1",
                "version_status": "insecure",
                "threat_score": "6.6",
                "status": 1,
                "errors": [],
                "wp_cron": null,
                "issues_count": 12,
                "plugin_count": 9,
                "theme_count": 6,
                "plugin_outdated_count": 0,
                "theme_outdated_count": 0
            },
            "core_vulernabilities": {
                "vulnerabilities": [
                    {
                        "title": "WordPress Core <= 6.4.3 - Sensitive Information Exposure via redirect_guess_404_permalink",
                        "description": "WordPress Core is vulnerable to Sensitive Information Exposure in versions up to, and including, 6.4.3 via the redirect_guess_404_permalink function. This can allow unauthenticated attackers to expose the slug of a custom post whose 'publicly_queryable' post status has been set to 'false'.",
                        "patched_versions": "6.5",
                        "remediation": "Update to version 6.5, or a newer patched version",
                        "cvss_rating": "Medium",
                        "cvss_score": 5.3,
                        "published": "2024-04-04 00:00:00",
                        "time": "2024-12-16 06:25:40"
                    }
                ],
                "cvss_rating": "Medium",
                "cvss_score": "5.3",
                "published": "2024-04-04 00:00:00"
            },
            "plugin": [
                {
                    "id": 320,
                    "name": "Akismet Anti-spam: Spam Protection",
                    "identifier": "akismet",
                    "type": "plugin",
                    "version": "5.3.5",
                    "latest_version": "5.3.5",
                    "update_available": "0",
                    "auto_update": 1,
                    "status": 0,
                    "vulnerabilities": [],
                    "cvss_rating": "safe",
                    "cvss_score": 0,
                    "published": 0
                }
            ],
            "theme": [
                {
                    "id": 281,
                    "name": "Twenty Nineteen",
                    "identifier": "twentynineteen",
                    "type": "theme",
                    "version": "3.0",
                    "latest_version": 3,
                    "update_available": "0",
                    "auto_update": 1,
                    "status": 0,
                    "vulnerabilities": [],
                    "cvss_rating": "safe",
                    "cvss_score": 0,
                    "published": 0
                },
                {
                    "id": 286,
                    "name": "Twenty Twenty-Two",
                    "identifier": "twentytwentytwo",
                    "type": "theme",
                    "version": "1.9",
                    "latest_version": 1.9,
                    "update_available": "0",
                    "auto_update": 0,
                    "status": 0,
                    "vulnerabilities": [],
                    "cvss_rating": "safe",
                    "cvss_score": 0,
                    "published": 0
                }
            ],
            "threat": []
        }
    }
}
```

---

### Refresh CMS Threats

Refresh the security threat data for a CMS installation.

```
POST https://localhost:9098/api/api.php?method=cmsRefresh
```

**Payload:**

| Field | Type | Description |
|-------|------|-------------|
| `id`(required) | positive integer | ID of the CMS to refresh. |

**Response Format:**

```json
{
    "status": true,
    "response": {
        "status": "queued",
        "job_id": 42030
    }
}
```

---

### Update Plugin, Theme and Core of CMS

Update core, plugins, or themes of a CMS installation.

```
POST https://localhost:9098/api/api.php?method=cmsUpdate
```

**Payload:**

| Field | Type | Description |
|-------|------|-------------|
| `id`(required) | positive integer | ID of the CMS or CMS component to update. |
| `type`(optional) | string | `core`, `theme`, or `plugin`. With `type`, `id` is a CMS installation ID. Omit `type` to update one plugin/theme by its component ID. `all` is not accepted. |

**Response Format:**

```json
{
    "status": true,
    "response": {
        "status": "queued",
        "job_id": 41980
    }
}
```

---

### Enable or Disable Auto Update for CMS Types

Enable or disable auto-updates for CMS components.

```
POST https://localhost:9098/api/api.php?method=cmsAutoUpdate
```

**Payload:**

| Field | Type | Description |
|-------|------|-------------|
| `id`(required) | positive integer | ID of the CMS or CMS component to update. |
| `type`(optional) | string | `theme` or `plugin`. With `type`, `id` is a CMS installation ID. Omit `type` to change one component by its component ID. `core` and `all` are not accepted. |
| `action`(required) | string  | Acceptable values: `enable`, `disable`. |

> **Note:** In CMS auto-update, if the type is passed along with the ID and action, the ID will be treated as the CMS ID. If the type is not specified, the ID will be considered as the CMS component ID.

**Response Format:**

```json
{
    "status": true,
    "response": {
        "status": "queued",
        "job_id": 41980
    }
}
```

---

### Whitelist IP on Server

Add given IP to whitelist.

```
POST https://localhost:9098/api/api.php?method=allowIp
```

**Payload:**

| Field | Type | Description |
|-------|------|-------------|
| `ip`(required) | string  | IP to whitelist on server. |
| `reason` | string | Reason for whitelisting IP. |

**Response Format:**

```json
{
    "status": true,
    "response": {
        "status": "added"
    }
}
```

---

### Check IP

Checking whether an IP address is present in any whitelist or blacklist on the server.

```
POST https://localhost:9098/api/api.php?method=checkIp
```

**Payload:**

| Field | Type | Description |
|-------|------|-------------|
| `ip`(required) | string  | IP address to check. |

**Response Format:**

```json
{
    "status": true,
    "response": [
        {
            "in": "whitelist-user",
            "match": "30.30.30.123",
            "reason": "Manually added - United States (US), Columbus, Ohio - ASN 749 DoD Network Information Center - at 2025-09-26 08:55 UTC"
        }
    ]
}
```

---

### Remove IP

Removing IPs from the blacklist or temporary block list, excluding IPDB and extra blocks.

```
POST https://localhost:9098/api/api.php?method=removeIp
```

**Payload:**

| Field | Type | Description |
|-------|------|-------------|
| `ip`(required) | string  | IP address to remove from blacklists. |

**Response Format:**

```json
{
    "status": true,
    "response": {
        "removed": true,
        "status": false,
        "exists": "ipdb"
    }
}
```

> **Note:** An IP in the blacklist or temporary block list is removed. If the IP is also present in another list, the response will show the list name in `"exists"`.

---


### Ignore IP

Adding IPs to ignore IP list, allows you to exclude specific IP addresses from firewall processing.
```
POST https://localhost:9098/api/api.php?method=ignoreIp
```
**Payload:**
| Field | Type | Description |
|-------|------|-------------|
| `ip`(required) | string  | IP address to add to the ignore list. |

**Response Format:**
```json
{
    "status": true,
    "response": {
        "status": "updated"
    }
}
```

---

### Remove Ignore IP

Remove an IP address from the ignore list.
```
POST https://localhost:9098/api/api.php?method=removeIgnoreIp
```
**Payload:**

| Field | Type | Description |
|-------|------|-------------|
| `ip`(required) | string  | IP address to remove from the ignore list. |

**Response Format:**
```json
{
    "status": true,
    "response": {
        "status": "updated"
    }
}
```

---

### Ignore Country

Add a country to the ignore list, preventing it from being blocked or flagged.
```
POST https://localhost:9098/api/api.php?method=ignoreCountry
```
**Payload:**
| Field | Type | Description |
|-------|------|-------------|
| `country`(required) | string  | Two-letter country code (ISO 3166-1 alpha-2) to add to the ignore list. |

**Response Format:**
```json
{
    "status": true,
    "response": {
        "status": "updated"
    }
}
```

---

### Remove Ignore Country

Remove a country from the ignore list.
```
POST https://localhost:9098/api/api.php?method=removeIgnoreCountry
```
**Payload:**
| Field | Type | Description |
|-------|------|-------------|
| `country`(required) | string  | Two-letter country code (ISO 3166-1 alpha-2) to remove from the ignore list. |

**Response Format:**
```json
{
    "status": true,
    "response": {
        "status": "updated"
    }
}
```

## Conclusion

This documentation provides a structured guide to using cPGuard's APIs for managing security, monitoring threats, and automating protection measures. Ensure that API keys are handled securely, and use authentication headers appropriately when making API requests.

For additional support, contact cPGuard's technical team.
