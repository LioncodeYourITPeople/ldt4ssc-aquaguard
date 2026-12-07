# AquaGuard platform

Sensor-free local digital twin for flood resilience in Pangaion (Greece) and Limanu (Romania).

## Purpose

Give a small or medium municipality early flood-risk information and a way to test retention or drainage changes, using Copernicus Sentinel imagery, ECMWF forecasts, and open geospatial layers.

## What it contains

Ingestion pipelines, NGSI-LD publishing, a soil-saturation CNN, a LightGBM flood-risk classifier, what-if scenarios, a staff dashboard (jobs, MLOps, audit, toolbox sidecars), and citizen alerts that a person approves before they are sent. The stack runs with `docker compose up` or the host `./setup` workflow. The main code areas are listed in [`src/README.md`](../src/README.md).

## Licence

Apache License 2.0. See the `LICENSE` file in the code repository.

## Location

[https://github.com/LioncodeYourITPeople/aqua-guard](https://github.com/LioncodeYourITPeople/aqua-guard)

## Status

In active development for Pangaion and Limanu. Docker Compose deployment and EU LDT Toolbox sidecars are documented in the code repository. Ready for the LDT4SSC Assets and Services Repository when submissions open; flood KServe images are also described for the EU LDT Marketplace ([marketplace-models.md](marketplace-models.md)).
