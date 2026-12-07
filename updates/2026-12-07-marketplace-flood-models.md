---
schema_version: 1
type: asset
date: 2026-12-07
title: "Flood and soil models packaged for the EU LDT Marketplace"
tags:
  - machine-learning
  - interoperability
  - flood-resilience
work_strand: WS2
authors:
  - name: "Konstantinos Despoinidis"
    organisation: "LIONCODE PC"
related_assets:
  - "https://github.com/LioncodeYourITPeople/aqua-guard/blob/main/docs/marketplace/Listing.md"
  - "https://github.com/LioncodeYourITPeople/aqua-guard/tree/main/kserve"
---

The three flood models trained in AquaGuard are packaged as KServe custom containers for the EU LDT Toolbox Marketplace.

Random Forest risk, LightGBM risk, and the soil-saturation CNN each expose a V2 inference route, a deployment manifest, and a model card. They are distinct from the earlier GeoTwin air-quality artefacts. The listing page describes the use case for Pangaion and Limanu and how another municipality can reuse the images without taking our databases. Platform code and algorithms remain on the main repository under Apache-2.0; publication to the Marketplace uses the Toolbox registry workflow documented there.