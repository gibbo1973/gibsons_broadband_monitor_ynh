# Native runtime validation

Tested 28 November 2026: YunoHost 12.1.43 stable, Debian 12.15, amd64, full disposable KVM guest with 2 vCPU and 4 GiB RAM. Package version 0.4.1~ynh1, runtime scripts at commit `6c5da14852414dd9ff72af351b3b6fd0a7eecea6`. Application source and both architecture-specific speedtest-go downloads are checksum-pinned.

## Completed checks

- Fresh native installation through `yunohost app install`; service starts as its dedicated user and binds only to `127.0.0.1`.
- HTTPS requests with certificate and hostname verification enabled against the disposable system's own CA. Real YunoHost portal sign-in grants access to the dashboard and APIs. Anonymous access and spoofed identity headers are rejected. Restricting the YunoHost permission blocks an unlisted user while retaining the permitted user's access; default all-users permission is restored afterwards.
- Real automatic startup and manually triggered download/upload/latency tests, connectivity probes, host interface samples and non-zero traffic counters. Saved interval and warning threshold, history retrieval and CSV export work.
- Service restart preserves actual speed history, settings and the stored session secret. SQLite integrity checks pass.
- Native online backup creates a roughly 52 MB archive containing a consistent SQLite snapshot. Purged the app and its data, then restored with `yunohost backup restore`. Compared original measurement rows, saved settings and session secret; all were preserved. HTTPS/SSO access works after restore.
- Forced same-version upgrade through `yunohost app upgrade`, including its automatic safety backup. Original measurements, settings and secret remain intact, and HTTPS/SSO access works afterwards. There is no earlier published package release from which to test a historical migration.
- Native domain change: app works at the new root URL, the old nginx route is removed, and history/settings/secret remain intact.
- Second native instance installs with a separate port, data directory, system user and random secret. Its default settings remain separate from the first instance's changed settings. An explicitly public second instance is accessible as configured while the first instance remains protected.

- Final native purge of both instances removes their systemd services, nginx routes, app settings, install directories and dedicated data. nginx configuration remains valid.

One second-instance speed-test attempt received HTML instead of JSON from the external provider and was correctly recorded as failed. A later manual retry completed successfully. This did not require a packaging change.

## Limits and review status

These are manual native lifecycle and HTTPS/SSO protocol checks, not a claimed run of the official package CI or browser automation. Runtime coverage is amd64 on YunoHost 12.1.43; arm64 and other YunoHost versions remain untested.

The official package linter reports only catalogue-admission flags (not yet listed, no working state/category available from the official catalogue), plus an informational note about repository ownership outside YunoHost-Apps. It reports no manifest, script, helper or configuration errors. Official catalogue CI still requires maintainer approval, and no quality level has been assigned manually.

No runtime package defects were found. Outdated documentation was corrected and the README regenerated.
