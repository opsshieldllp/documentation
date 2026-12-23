---
title: WordPress PHP Selection
sidebar_position: 3
description: How cPGuard 5.92.01 selects PHP for WordPress operations on cPanel and other panels.
---

# WordPress PHP Selection

cPGuard uses WP-CLI for WordPress checks and management tasks. In 5.92.01, it selects the WP-CLI command for each site's path, so sites on the same server can use different PHP versions.

## cPanel

On cPanel with EasyApache 4, cPGuard passes the WordPress site's path to cPanel's `ea-php-cli` wrapper using `--ea-reference-dir`. The wrapper selects the matching domain's MultiPHP version and falls back to the EasyApache default when no domain matches.

Without EasyApache 4 or an executable wrapper, cPGuard falls back to cPanel's PHP binary. This change does not configure PHP versions for your sites; manage their PHP selection in cPanel.

## Other Panels

Enhance and RunCloud continue to use their panel-provided WP-CLI commands. Do not assume that the cPanel PHP-selection behavior applies to every panel or PHP selector.

## Troubleshooting

If a WordPress check or update fails after the upgrade:

1. Confirm the WordPress path and its filesystem owner are correct. cPGuard runs WordPress tasks as that owner and refuses a root-owned WordPress directory.
2. On cPanel, verify the site's configured PHP version and the availability of the corresponding PHP installation and extensions.
3. Retry the check for that specific site and review the reported error before changing a server-wide PHP default.

The cPGuard CLI itself still requires root. It switches to the site owner for WordPress operations.
