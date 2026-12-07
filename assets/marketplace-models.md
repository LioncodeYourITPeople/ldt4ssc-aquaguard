# KServe flood and soil models (EU LDT Marketplace)

Containerised inference services for soil saturation and flood-risk classification.

## Purpose

Let another EU municipality deploy AquaGuard’s trained models through the EU LDT AI Notebook and KServe without retraining on Pangaion or Limanu data.

## What it contains

| Package | Role |
| --- | --- |
| `soil-cnn` | Two-channel SAR-like patch → soil saturation |
| `lightgbm-risk` | Primary low / moderate / high flood-risk classifier |
| `random-forest-risk` | Tabular fallback on the same features |

Each directory under `kserve/` includes a Dockerfile, V2 inference entrypoint, `model_deploy.yml`, and README. The catalogue narrative is in `docs/marketplace/Listing.md`.

## Licence

Apache License 2.0.

## Location

[docs/marketplace/Listing.md](https://github.com/LioncodeYourITPeople/aqua-guard/blob/main/docs/marketplace/Listing.md)

## Status

Packaged December 2026. Image push and **Publish to Marketplace** in the AI Notebook depend on Toolbox registry credentials in the deployment environment.