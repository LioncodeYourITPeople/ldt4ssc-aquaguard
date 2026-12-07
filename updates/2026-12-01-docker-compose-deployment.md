---
schema_version: 1
type: milestone
date: 2026-12-01
title: "Full stack runs from Docker Compose"
tags:
  - local-digital-twin
  - water-management
work_strand: WS2
authors:
  - name: "Konstantinos Despoinidis"
    organisation: "LIONCODE PC"
related_assets:
  - "https://github.com/LioncodeYourITPeople/aqua-guard/blob/main/docker-compose.yml"
  - "https://github.com/LioncodeYourITPeople/aqua-guard/blob/main/README.md"
---

A single `docker compose up` command now brings up the pilot stack for reviewers and staging.

Postgres, Garage, Scorpio, Keycloak, the API, the dashboard, the jobs worker, and the ingestion cron share one compose file. A bootstrap service applies migrations and Keycloak client setup on first boot. Pre-built images can be pulled from the registry profile documented in the code repository for shared hosting.

Host-based `./setup` development remains supported for day-to-day work with auto-reload.