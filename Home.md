# Pi-hole Speedtest v6

A Pi-hole v6 companion that collects official Ookla speed-test results,
preserves legacy history, and provides a local Ramrattan Network Tools dashboard.

## Screenshots

Pi-hole shows DNS activity.  The companion adds a scheduled history of download speed, upload speed, latency, and jitter, with a dashboard in the Pi-hole sidebar.  It stores measurements separately and keeps settings and history when uninstalled.

### Overview

The Overview shows recent results and zoomable connection-history charts.  Scheduled tests appear at their collection slots; actual start and completion times remain available.

![Pi-hole Speedtest Overview showing speed, latency, jitter, and connection history](https://raw.githubusercontent.com/RamrattanN/PiHoleSpeedtestV6/main/docs/images/speedtest-overview.png)

### Setup

Setup controls the collection interval and recent-results table, provides CSV export, and offers a confirmed history reset with a database backup.

![Pi-hole Speedtest Setup showing collection, display, export, and reset controls](https://raw.githubusercontent.com/RamrattanN/PiHoleSpeedtestV6/main/docs/images/speedtest-setup.png)

## Current status

- [v1.0.6](https://github.com/RamrattanN/PiHoleSpeedtestV6/releases/tag/v1.0.6)
  is the published, owner-accepted production release on the Raspberry Pi 3.
- The companion dashboard, 15-minute systemd timer, and reversible Pi-hole Web
  v6.6 sidebar adapter passed live install, uninstall, reinstall, and reboot
  acceptance.  Both Overview and Setup passed owner review in Chrome split view.
- The ordinary stable curl installer verified the production bootstrap,
  passed all seven install checks, and exited successfully on the Pi.
- The September 26 acceptance evidence showed SQLite integrity `ok`,
  98,828 measurements, and unchanged settings after reinstall.  Historical
  release candidates remain published as evidence.
- Prerelease
  [v1.0.7-rc.1](https://github.com/RamrattanN/PiHoleSpeedtestV6/releases/tag/v1.0.7-rc.1)
  adds sidebar-adapter recovery and Pi-hole Web v6.6.1 support (PRs #24, #25
  and #26).  On October 23, 2026 its checksum-verified adapter-only repair
  restored the Speedtest sidebar on Pi-hole Web v6.6.1 and passed browser
  acceptance.  The existing 1.0.6 companion, data and schedule were kept, and
  FTL, the dashboard and the timer stayed active.
- **Stable v1.0.7 is not published yet**
  ([issue #27](https://github.com/RamrattanN/PiHoleSpeedtestV6/issues/27)).
  Stable v1.0.6 remains the latest release, and the commands below install it.

## Sidebar repair (adapter-only)

The sidebar adapter supports exactly Pi-hole Web v6.6 and v6.6.1 with the
approved sidebar checksum.  If a Pi-hole update removes the Speedtest pages,
repair only the adapter with the checksum-pinned `v1.0.7-rc.1` bootstrap's
`install-adapter`.  Do not run the full installer: it would reinstall the
companion.  The repair verifies everything before changing anything, keeps the
companion and its history, rolls back on failure, and blocks further actions
after an interruption until verified recovery runs.  The exact commands,
expected state and recovery steps are in the
[1.0.7 release notes](https://github.com/RamrattanN/PiHoleSpeedtestV6/blob/main/docs/RELEASE-NOTES-1.0.7.md)
and [adapter recovery](https://github.com/RamrattanN/PiHoleSpeedtestV6/blob/main/docs/ADAPTER-RECOVERY.md).

## Install or update

Run as a regular user with `sudo` rights on the Pi-hole host:

```bash
curl -fsSL https://raw.githubusercontent.com/RamrattanN/PiHoleSpeedtestV6/main/install.sh | bash
```

To remove the companion and sidebar while preserving settings and history:

```bash
curl -fsSL https://raw.githubusercontent.com/RamrattanN/PiHoleSpeedtestV6/main/install.sh | bash -s -- uninstall
```

## Documentation

- [README](https://github.com/RamrattanN/PiHoleSpeedtestV6/blob/main/README.md)
- [Delivery Kanban](https://github.com/RamrattanN/PiHoleSpeedtestV6/blob/main/docs/KANBAN.md)
- [Roadmap](https://github.com/RamrattanN/PiHoleSpeedtestV6/blob/main/docs/ROADMAP.md)
- [Checksum-verified curl workflow](https://github.com/RamrattanN/PiHoleSpeedtestV6/blob/main/docs/CURL-INSTALLATION.md)
- [Deployment](https://github.com/RamrattanN/PiHoleSpeedtestV6/blob/main/DEPLOY.md)
- [Architecture](https://github.com/RamrattanN/PiHoleSpeedtestV6/blob/main/docs/ARCHITECTURE.md)
- [QA and Acceptance](https://github.com/RamrattanN/PiHoleSpeedtestV6/blob/main/docs/QA-AND-ACCEPTANCE.md)
- [Verified Raspberry Pi Baseline](https://github.com/RamrattanN/PiHoleSpeedtestV6/blob/main/docs/VERIFIED-PI-BASELINE.md)
- [Pi-hole v6 Sidebar Adapter](https://github.com/RamrattanN/PiHoleSpeedtestV6/blob/main/docs/PIHOLE-V6-ADAPTER.md)
- [Adapter Recovery](https://github.com/RamrattanN/PiHoleSpeedtestV6/blob/main/docs/ADAPTER-RECOVERY.md)
- [Version 1.0.7 Release Notes](https://github.com/RamrattanN/PiHoleSpeedtestV6/blob/main/docs/RELEASE-NOTES-1.0.7.md)

The version-controlled repository documentation is authoritative.  This Wiki
provides navigation and a current project-status summary.
