---
schema_version: 1
type: milestone
date: 2026-12-07
title: "EU LDT Toolbox sidecars and a performance audit path"
tags:
  - interoperability
  - local-digital-twin
work_strand: WS2
authors:
  - name: "Konstantinos Despoinidis"
    organisation: "LIONCODE PC"
related_assets:
  - "https://github.com/LioncodeYourITPeople/aqua-guard/blob/main/docs/platform/Validation.md"
  - "https://github.com/LioncodeYourITPeople/aqua-guard/blob/main/Makefile"
---

AquaGuard aligns with the EU Local Digital Twin Toolbox without duplicating what the Marketplace already ships.

Optional Compose profiles add the Data Modeller, Participate, and VuLens sidecars, retargeted to AquaGuard realms, ports, and flood map layers. The dashboard probes each sidecar and only surfaces navigation when the service answers. A concurrent performance audit (`make perf.audit`) samples idle and light read load across the stack and writes JSON and Markdown reports for staging checks.

Keycloak login treats `127.0.0.1` and `localhost` as the same origin so local Docker and browser URLs stay consistent.