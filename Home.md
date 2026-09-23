# PiHoleSpeedtestV6

A Pi-hole v6 companion that collects official Ookla speed-test results, preserves legacy history, and provides a local Ramrattan Network Tools dashboard.

## Current status

- Companion dashboard and 15-minute systemd collection are running on the verified Raspberry Pi 3 baseline.
- The approved dashboard includes manual testing, CSV export, line and bar modes, fixed-scale zoom and pan, chart mouseover details, and protected reset.
- 98,627 valid legacy measurements were preserved, and the live database now contains 98,635 measurements.
- The Linux interface-name fallback is deployed and verified. Manual measurement 98635 recorded eth0.
- The optional Pi-hole sidebar adapter remains approval-gated.

## Documentation

- [Delivery Kanban](https://github.com/RamrattanN/PiHoleSpeedtestV6/blob/feat/v6-companion-foundation/docs/KANBAN.md)
- [Roadmap](https://github.com/RamrattanN/PiHoleSpeedtestV6/blob/feat/v6-companion-foundation/docs/ROADMAP.md)
- [Deployment](https://github.com/RamrattanN/PiHoleSpeedtestV6/blob/feat/v6-companion-foundation/DEPLOY.md)
- [Architecture](https://github.com/RamrattanN/PiHoleSpeedtestV6/blob/feat/v6-companion-foundation/docs/ARCHITECTURE.md)
- [QA and Acceptance](https://github.com/RamrattanN/PiHoleSpeedtestV6/blob/feat/v6-companion-foundation/docs/QA-AND-ACCEPTANCE.md)
- [Verified Raspberry Pi Baseline](https://github.com/RamrattanN/PiHoleSpeedtestV6/blob/feat/v6-companion-foundation/docs/VERIFIED-PI-BASELINE.md)
- [Pi-hole v6 Sidebar Adapter](https://github.com/RamrattanN/PiHoleSpeedtestV6/blob/feat/v6-companion-foundation/docs/PIHOLE-V6-ADAPTER.md)

## Active work

- [Issue #2 - Complete approval-gated Pi-hole sidebar integration](https://github.com/RamrattanN/PiHoleSpeedtestV6/issues/2)
- [Issue #3 - Engineer supported curl install and uninstall workflow](https://github.com/RamrattanN/PiHoleSpeedtestV6/issues/3)

The version-controlled repository documentation is authoritative.  This Wiki is its maintained navigation and project-status surface.
