# Pi-hole Speedtest v6

A Pi-hole v6 companion that collects official Ookla speed-test results,
preserves legacy history, and provides a local Ramrattan Network Tools dashboard.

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

The version-controlled repository documentation is authoritative.  This Wiki
provides navigation and a current project-status summary.
