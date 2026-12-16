# Workplan: Complete research batches

The hourly research agent must complete exactly one substantial, self-contained batch per run. Do not send incremental status-only updates. Do not repeat completed work. Each run must inspect this file and the batch log, select the earliest incomplete batch, complete its acceptance criteria end-to-end, save the results in this workspace and commit the batch. If a source is inaccessible, record the attempted route and evidence, classify the gap, then complete the rest of the batch using alternative verifiable sources. Never invent access or data.

## Batch 1 — Core dataset acquisition and inspection
- Verify official/public EV charging station inventory sources.
- Verify EV registration sources for Karnataka/Bengaluru and the geographic granularity actually exposed.
- Verify CEA and BESCOM EV electricity-consumption sources.
- Download accessible files where permitted; inspect actual file contents, schema, row counts, date coverage, geography, missingness, duplicates and coordinate quality.
- Produce a source register, reproducible download notes, data dictionary and data-quality report.
- Do not rely on dataset catalogue descriptions alone.

## Batch 2 — Spatial and contextual datasets
- Obtain Greater Bengaluru Authority's current administrative boundary/ward files, road network, population grid/census data and relevant land-use/POI data.
- Establish boundary vintage, coordinate reference systems, licensing/attribution conditions and join feasibility.
- Compare GBA 369-ward geography with older BBMP/BDA/VAHAN geographies.
- Produce a spatial data inventory, reproducible acquisition instructions and a boundary-crosswalk risk assessment.

## Batch 3 — EV charging system operations and data model
- Research how public charging sites, EVSEs, connectors, charging sessions, CPOs, CSMS, electricity meters, tariffs, payments and maintenance work.
- Use authoritative OCPP/OCPI standards and Indian regulatory documents.
- Map each research variable to the system or record that generates it.
- Specify required fields for sessions, meter readings, charger status, fault/maintenance events, site connection/contract demand and tariffs.
- Clearly separate data technically generated, legally reported, publicly exposed and accessible only with permission.

## Batch 4 — Operational data-access feasibility
- Identify formal data-access routes to BEE/Central Nodal Agency, Karnataka State Nodal Agency, BESCOM and relevant CPOs.
- Verify current rules and distinguish final rules from drafts.
- Prepare draft research data-request emails/letters and precise field-level requests; do not send them.
- Identify public APIs, terms of use, privacy constraints and alternative observation/survey methods.
- Produce a data-access matrix and fallback design.

## Batch 5 — Academic literature and research-gap audit
- Search peer-reviewed, high-quality literature on EV charging spatial planning, infrastructure accessibility/equity, demand estimation, station utilisation, reliability, queueing, grid integration and location-allocation optimisation, with Indian and Bengaluru studies prioritised.
- Compare methods, geographies, periods, datasets, findings and limitations.
- Identify gaps supported by literature, not merely claimed.
- Produce an annotated bibliography with DOI/publisher links and a synthesis matrix.
- Do not claim novelty until the literature search supports it.

## Batch 6 — Analytical design and feasibility
- Build a question-to-data-to-method matrix.
- Define outcomes, explanatory variables, unit of analysis, spatial/temporal resolution, inclusion criteria and study period.
- Specify descriptive, GIS/network-accessibility, spatial disparity, statistical, forecasting, reliability, queueing, economic and/or location-allocation analyses only where the required data exist.
- Define proxy measures transparently and sensitivity tests.
- Recommend a core design and a conditional extension requiring CPO/BESCOM data.
- Identify risks of ecological fallacy, spatial mismatch, boundary changes, selection bias and missing operational records.

## Batch 7 — Problem statement, objectives and hypotheses
- Develop a narrow, evidence-backed problem statement.
- Write aligned, measurable research objectives and research questions.
- Draft hypotheses only where supported by the chosen design.
- Explain academic and managerial significance and delimitations.
- Provide alternatives if the evidence rules out the provisional topic.
- Align explicitly to the course viva rubric: problem statement, objectives, literature gap, methodology/data/techniques.

## Batch 8 — Viva-ready research design package
- Assemble a coherent proposal package with title options, final problem statement, objectives, literature gap, conceptual framework, methodology, datasets, analytical techniques, limitations, expected contribution and references.
- Produce a concise slide-by-slide viva presentation outline.
- Add a faculty challenge sheet with likely cross-questions and evidence-based answers.
- Run a consistency audit: every objective must map to data, method and output; every claimed result must be supported; no inaccessible data may be presented as available.

## Completion log
- [ ] Batch 1 — Core datasets
- [ ] Batch 2 — Spatial/contextual data
- [ ] Batch 3 — Charging operations data model
- [ ] Batch 4 — Data access feasibility
- [ ] Batch 5 — Literature and gap
- [ ] Batch 6 — Analytical design
- [ ] Batch 7 — Problem and objectives
- [ ] Batch 8 — Viva-ready package

## Rules for every batch
- Use current web research when facts, laws, datasets or versions may have changed.
- Cite sources with working direct URLs, source/publisher names, publication/update dates and access dates.
- Prefer official portals, technical standards and peer-reviewed publications.
- Validate dates and event dates separately where relevant.
- Keep raw data out of GitHub if files are large, restricted or licensed against redistribution. Store scripts, metadata, checksums and acquisition instructions instead.
- Do not commit unverified or sensitive information.
- Commit changes only to branch `ev-charging-bengaluru-research`, never to `main`.
- Use clear filenames and include a short batch completion report.
- Do not open PRs, contact organisations, submit forms, or incur costs without the user's explicit instruction.
- If all batches are complete, report completion rather than inventing additional work.
