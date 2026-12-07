---
schema_version: 1
type: milestone
date: 2026-11-19
title: "Staff dashboard for jobs, MLOps, audit, and operator email"
tags:
  - local-digital-twin
  - early-warning
work_strand: WS2
authors:
  - name: "Konstantinos Despoinidis"
    organisation: "LIONCODE PC"
related_assets:
  - "https://github.com/LioncodeYourITPeople/aqua-guard/tree/main/vendor"
  - "https://github.com/LioncodeYourITPeople/aqua-guard/tree/main/emails"
---

Municipal operators can run more of the twin from the dashboard without dropping to the shell.

The home view, job monitor, MLOps runs, catalog usage, backup and restore, and ingestion pipeline tools were brought in line with our other local digital twins. An audit view reads API access patterns for review. Portable `vendor` kits now handle background jobs, scheduled ingestion, and SMTP messaging, wired to AquaGuard’s alert and proposal flows.

The documentation site was refreshed to match the source tree and the devdocs conventions in `docs/AGENTS.md`.