Use a dedicated domain at its root URL. YunoHost SSO protects the dashboard by default; the initial permission defaults to all users. Limit that permission in YunoHost if only selected accounts should have access. Allowing visitors deliberately makes the dashboard public. The service listens only on loopback.

Speed tests consume internet data and depend on the external speed-test provider. A provider error is recorded as a failed measurement; retry when that service recovers. Host counters include LAN traffic and are not an ISP billing meter.

History and settings are stored in the dedicated data directory. Backups take an online SQLite snapshot and restores use that consistent snapshot. Keep YunoHost backups somewhere separate from the server.

Native installation, SSO, real automatic/manual tests, restart, backup/purge/restore, forced same-version upgrade, domain changes and isolated multiple instances were tested on amd64 YunoHost 12.1.43 with Debian 12 on 28 November 2026. See [the validation report](VALIDATION.md). Catalogue admission and official package CI remain pending; no official quality level is claimed. Other YunoHost versions and arm64 have not been runtime tested.

Prepared with AI assistance using example_ynh and verified official helpers. Maintenance repository: https://github.com/gibbo1973/gibsons_broadband_monitor_ynh
