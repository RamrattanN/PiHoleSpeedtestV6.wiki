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

- [v1.0.7](https://github.com/RamrattanN/PiHoleSpeedtestV6/releases/tag/v1.0.7)
  is the current stable release, and the install command below selects it.
  It adds sidebar-adapter recovery and Pi-hole Web v6.6.1 support (PRs #24,
  #25 and #26).  It was published on October 23, 2026 from the same release
  commit as accepted prerelease
  [v1.0.7-rc.1](https://github.com/RamrattanN/PiHoleSpeedtestV6/releases/tag/v1.0.7-rc.1),
  with byte-identical assets (bootstrap SHA-256 `6ece7587…`).
- On October 23, 2026 the rc.1 checksum-verified adapter-only repair restored
  the Speedtest sidebar on Pi-hole Web v6.6.1 and passed browser acceptance.
  The existing 1.0.6 companion, data and schedule were kept, and FTL, the
  dashboard and the timer stayed active.
- [v1.0.6](https://github.com/RamrattanN/PiHoleSpeedtestV6/releases/tag/v1.0.6)
  is the preceding stable release.  Its companion dashboard, 15-minute systemd
  timer and reversible sidebar adapter passed live install, uninstall,
  reinstall and reboot acceptance, and both Overview and Setup passed owner
  review in Chrome split view.  The September 26 evidence showed SQLite
  integrity `ok`, 98,828 measurements and unchanged settings after reinstall.
  Historical release candidates remain published as evidence.

## Sidebar repair (adapter-only)

The sidebar adapter supports exactly Pi-hole Web v6.6 and v6.6.1 with the
approved sidebar checksum.  If a Pi-hole update removes the Speedtest pages,
repair only the adapter with the checksum-pinned `v1.0.7` bootstrap's
`install-adapter`.  The install command below upgrades the companion instead;
it preserves data but is not needed for a sidebar-only repair.  The repair verifies everything before changing anything, keeps the
companion and its history, rolls back on failure, and blocks further actions
after an interruption until verified recovery runs.  The exact commands,
expected state and recovery steps are in the
[1.0.7 release notes](https://github.com/RamrattanN/PiHoleSpeedtestV6/blob/main/docs/RELEASE-NOTES-1.0.7.md)
and [adapter recovery](https://github.com/RamrattanN/PiHoleSpeedtestV6/blob/main/docs/ADAPTER-RECOVERY.md).

## Install or update

Run as a regular user with `sudo` rights on the Pi-hole host.  This installs
or upgrades to the latest stable release, currently v1.0.7:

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
