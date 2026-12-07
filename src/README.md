# Source code

AquaGuard’s implementation is maintained in the [code repository](https://github.com/LioncodeYourITPeople/aqua-guard). This folder points there. The platform is licensed under the Apache License 2.0.

| Area | Role |
| --- | --- |
| `dashboard` | Web UI for staff and citizens (EN, EL, RO); jobs, MLOps, audit, toolbox pages |
| `rest` | HTTP API, including alerts, proposals, and citizen contacts |
| `ml` | Soil-saturation CNN, LightGBM flood-risk classifier, what-if, fairness, sensitivity |
| `kserve` | KServe containers and manifests for Marketplace publication |
| `storage` | Postgres, Garage, NGSI-LD broker schemas, and ingestion pipelines |
| `sources` | External data access used by the pipelines |
| `adapter` | Twin-manager v2 contract |
| `jobs` / `tasks` | Procrastinate worker and task blueprints |
| `cron` | Scheduled ingestion (`python -m cron`) |
| `emails` | Operator notifications wired to Keycloak and proposals |
| `vendor` | Portable jobs, cron, and messaging kits (`REPO_ROOT` conventions) |
| `auth` | Keycloak realms, roles, and optional admin MFA |
| `catalog` | DCAT-AP catalogue metadata |
| `docker` | Compose images for API, dashboard, and optional toolbox sidecars |

**Run the stack:** `docker compose up -d --build` (see the code repository README). **Host dev:** `./setup up`.

Ports and Make targets are documented in [Services](https://github.com/LioncodeYourITPeople/aqua-guard/blob/main/docs/platform/Services.md).