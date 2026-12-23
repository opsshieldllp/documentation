---
title: Upgrading to cPGuard 5.92.01
sidebar_label: Upgrade to 5.92.01
sidebar_position: 5
description: API key migration, WAF temporary-ban commands, and other administrator-facing changes in cPGuard 5.92.01.
---

# Upgrading to cPGuard 5.92.01

cPGuard 5.92.01 includes the changes developed under the 5.91.25 and 5.92.00 pre-release versions. This guide covers changes administrators and integration developers should review when upgrading from 5.91.24.

## API Keys and Integrations

New API keys require an allowed source-IP list and support `read` or `write` access. The default is `read`. A write key also has read access.

```bash
cpgcli api --generate --ip=127.0.0.1,::1 --access=read
cpgcli api --list-keys
```

- Save a newly generated key immediately; it is shown only once.
- `--list-keys` shows IDs and permissions instead of the full keys. Delete using `cpgcli api --delete KEY_ID`.
- Keys migrated from older releases continue working as write keys from any IP. Review and replace them with IP-restricted keys where possible.
- Scripts that call `cpgcli api --generate` without `--ip` must be updated.
- Use a write key for scans, CMS changes, and firewall changes. Read keys are for reports and lookups across the server, not for individual hosting accounts.
- API responses use the top-level `status` and `response` fields. Update clients that expect the former top-level `version`, `errors`, or `alerts` fields.
- Send form-encoded parameters. CMS updates no longer accept `type=all`; CMS auto-updates accept `theme` or `plugin`, or an individual component ID without `type`.
- Manual scans accept whitelist/blacklist content. If you supply list file paths instead, those files must be readable by the cPGuard service account and no larger than 4 MiB each.

See [Backend API](../api-and-hooks/backend-api.md) for the full method permissions, validation rules, and examples.

## WAF Temporary Bans

WAF-triggered IP bans now belong to WAF settings. Replace `cpgcli fw --waf-ban` with:

```bash
cpgcli waf --temp-ban status
cpgcli waf --temp-ban enable
cpgcli waf --temp-ban-threshold 10
cpgcli waf --temp-ban-duration 24
```

The threshold defaults to 10 hits and the duration to 24 hours. A ban is triggered by **more than** the threshold number of hits in one log check (about a minute). The firewall must be enabled to enforce it.

The upgrade carries the old enabled/disabled value into `waf_temp_ban_switch`. Older configuration exports using `fw_waf_temp_ban_switch` can still be imported. Manual temporary IP bans remain under `cpgcli ip --temp-ban`.

See [WAF CLI](../cpgcli/waf.md#temporary-bans-for-repeated-waf-hits) for accepted ranges and status commands.

## Root Access for Server Commands

All CLI entry points, cron scripts, and setup scripts require root and reject web execution. Update scheduled tasks or automation that previously invoked them as another user. WordPress operations still run as the site's filesystem owner.

## WordPress and User Panel

- On cPanel with EasyApache 4, WordPress operations use the site's PHP selection through cPanel's PHP wrapper. This helps sites using a different PHP version from the server default. See [WordPress PHP selection](../cms/wordpress-php-version.md).
- CMS lists and counts in the user panel are limited to the user's home directory using whole-folder matching. Server-wide daily and weekly scan counts still cover the server.
- Requests for results of missing manual scans are refused, rather than producing a PHP warning.
- Scanner-log CSV exports from the user panel now match their seven column headings and include a text file status.

## Resource Updates and Notifications

- Repository downloads replace existing files only after a complete successful response. A failed download leaves the working file in place.
- GeoIP, IP reputation, malware signatures, and CVE data are updated independently, so one failed resource does not prevent the others from updating. CVE data is checked daily.
- The GeoIP database moves to `resources/geo.dat` during the upgrade. Country lists reload when updated zone files are installed.
- AI and Meta bot blocklists now use the maintained distribution feeds.
- Slack and Telegram messages use JSON notification templates and include the fields defined by their templates. The old dump option is removed. Email branding continues to use the separate [email templates](../api-and-hooks/email-template.md).

## After Updating

1. Review API keys with `cpgcli api --list-keys` and test each integration with its intended permissions and source IP.
2. Check `cpgcli waf --temp-ban status` and confirm the threshold, duration, and firewall state.
3. Run a manual scan and verify the account's results and CSV export.
4. Check a WordPress site with a non-default PHP version on cPanel.
5. Confirm resource updates and configured notifications continue to work.
