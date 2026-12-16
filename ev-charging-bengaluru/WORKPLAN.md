# Workplan: Complete research batches

The hourly research agent must complete exactly one substantial, self-contained batch per run. Do not split completed work into tiny updates or repeat a completed batch. Read this file and the batch log first. Select the earliest unchecked batch, complete its acceptance criteria, save results and commit. If a source is inaccessible, record the attempt and blocker, classify the gap, and finish using verifiable alternatives. Never invent access or data.

## Batch 1 — Core dataset acquisition and inspection
- [x] Verify official/public charging inventory source and date/format.
- [x] Verify Karnataka EV registration source and actual geographic granularity.
- [x] Verify CEA and BESCOM EV electricity-consumption sources.
- [x] Inspect available source-page metadata/schema and document download blockers.
- [x] Produce data dictionary, quality/feasibility report and reproducible acquisition instructions.
- [ ] Full raw-file inspection (row-level missingness, duplicates, coordinates and exact Bengaluru subset) — deferred because stable resource URLs/files were not exposed through the accessible research interface; do not treat catalogue metadata as raw-file validation.
- Deliverables: `batches/batch-01-core-datasets-audit.md`, `batches/batch-01-acquisition-validation.md`, `data_dictionary/batch-01-core-dataset-dictionary.md`.

## Batch 2 — Spatial and contextual datasets
- [x] Identify final GBA 369-ward KML and later name-change version; record official notification and resource metadata.
- [x] Identify WorldPop 2025 100m raster, CRS, cell semantics and CC BY 4.0 terms.
- [x] Identify OSM/Geofabrik road and POI acquisition routes and ODbL obligations.
- [x] Identify BDA RMP 2031 planning-district land-use resources and licence limitation.
- [x] Produce boundary reconciliation, join protocol, analysis feasibility and acquisition checklist.
- [ ] Raw KML/GeoTIFF/PBF/PDF downloads and geometry/raster/network validation remain prerequisites before empirical analysis.
- Deliverable: batches/batch-02-spatial-contextual-data.md.

## Batch 3 — EV charging system operations and data model
- [x] Explain site/station/EVSE/connector/session/CPO/CSMS/eMSP/utility entities and operational flow.
- [x] Review OCPP 1.6 and 2.0.1 transaction, meter, status, monitoring and device-model capabilities.
- [x] Review OCPI modules and current version status; distinguish CPO–CSMS from CPO–eMSP exchanges.
- [x] Verify relevant clauses in the final Ministry of Power 17 Sep 2024 guidelines, including BEE/CNA, public information, APIs and annual energy sold per EV charger.
- [x] Map session, meter, status, fault/maintenance, tariff, grid and financial fields to likely system of record.
- [x] Define metrics and minimum fields, privacy controls and public-data vs permission-only classification.
- Deliverables: batches/batch-03-charging-operations-data-model.md, data_dictionary/batch-03-operational-data-field-matrix.md.

## Batch 4 — Operational data-access feasibility
- Identify formal data-access routes to BEE/Central Nodal Agency, Karnataka State Nodal Agency, BESCOM and relevant CPOs.
- Verify current rules and distinguish final rules from drafts.
- Prepare draft but unsent data requests; identify APIs, privacy constraints and fallback observations.

## Batch 5 — Academic literature and research-gap audit
- Review peer-reviewed work on EV charging spatial planning, accessibility/equity, demand, utilisation, reliability, queues, grid integration and location-allocation, prioritising India/Bengaluru.
- Compare methods, geography, periods, datasets, findings and limitations.
- Produce annotated bibliography and evidence-backed gap assessment; do not claim novelty without evidence.

## Batch 6 — Analytical design and feasibility
- Map research questions to data, units, methods and outputs.
- Define variables, geography, study period, operational definitions and sensitivity tests.
- Recommend core public-data design and conditional operator-data extension.
- Identify ecological fallacy, spatial mismatch, boundary changes, selection bias and missing operational data risks.

## Batch 7 — Problem statement, objectives and hypotheses
- Develop evidence-backed problem statement, measurable objectives and defensible hypotheses.
- Explain significance and delimitations.
- Align to the viva rubric.

## Batch 8 — Viva-ready research design package
- Assemble title, problem statement, objectives, gap, conceptual framework, methodology, datasets, analyses, limitations, contribution and references.
- Produce slide outline and likely faculty cross-questions.
- Audit every objective against data, method and output.

## Completion log
- [x] Batch 1 — Core datasets (catalogue/portal audit completed; raw-file inspection explicitly deferred)
- [x] Batch 2 — Spatial/contextual data (source and metadata feasibility completed; raw GIS validation outstanding)
- [x] Batch 3 — Charging operations data model
- [ ] Batch 4 — Data access feasibility
- [ ] Batch 5 — Literature and gap
- [ ] Batch 6 — Analytical design
- [ ] Batch 7 — Problem and objectives
- [ ] Batch 8 — Viva-ready package

## Rules
- Use current web research for changing facts; cite canonical URLs, publisher, dates and access dates.
- Prefer official portals, standards and peer-reviewed literature.
- Do not commit large raw files, restricted data, PII, credentials or secrets.
- Never claim station utilisation, uptime, queues, revenue, profitability, feeder capacity or transformer loading without corresponding records.
- Treat RTO registrations as RTO-level, not ward-level.
- Do not open PRs, contact organisations, submit forms or incur costs.
- Commit only to `ev-charging-bengaluru-research`, never `main`.
