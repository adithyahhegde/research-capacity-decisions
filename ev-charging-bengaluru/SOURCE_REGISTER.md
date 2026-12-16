# Source register — updated after Batch 1 (16 December 2026)

Status labels distinguish portal/catalogue verification from raw-file inspection.

| Source | Purpose | Canonical URL | Verified facts | Status / unresolved |
|---|---|---|---|---|
| BEE / Ministry of Power public charging inventory | Public charging infrastructure snapshot | https://www.beeindia.gov.in/show_content.php?lang=1&level=2&lid=67&ls_id=345 | Official page lists “EV Public Charging Stations Data till 26th October 2025”, PDF 7.4 MB. BEE page identifies BEE as Central Nodal Agency. | Official listing verified; PDF not downloaded/parsed. Row count, fields, coordinate quality, duplicates, GBA subset and licence need raw inspection. |
| Dataful Karnataka VAHAN-derived registrations | EV adoption by RTO/month | https://dataful.in/datasets/20379/ | Catalogue: 1,094,886 rows, 10 columns, 2014–2026; monthly refresh, updated 2 Dec 2026; granularity year/month/state/RTO; 67 RTOs, 2,037 makers, 30 fuel labels. Schema and sample visible. | Catalogue metadata/sample verified; raw CSV not downloaded. RTO-level only, not ward-level. |
| VAHAN public dashboard | Official cross-check | https://www.analytics.parivahan.gov.in/analytics/publicdashboard/vahan?lang=en | Public dashboard exposes registration period, state, RTO, fuel/emission, maker and vehicle category filters. | Exact reproducible extraction and data download workflow needs testing. |
| CEA EV charging consumption archive | Monthly public charging electricity by utility/DISCOM | https://www.cea.nic.in/reports/dashboardView?headingId=107&lang=en&source=archive&subHeadingId=1003&subSubHeadingId=10015&title=Electric+Vehicle+Charging+Station+%2F+Power+Consumption | Archive lists reports across 2022/23–2026, including monthly 2024–26 reports. | Official archive verified; individual report files not downloaded/parsed. Exact row schema and Karnataka/BESCOM coverage need extraction. |
| CEA Annual Report 2025–26 | Context for reporting completeness | https://www.cea.nic.in/api/dashboardReports/download-pdf/en/f9a0e60c-b7b8-4f0b-97a2-cea144f3a4e9 | Report states data received from 53 major DISCOMs; 1,111.08 MU reported for 1 Apr–31 Dec 2025 and missing utility submissions mean actual total is higher. | Official report statement verified; not station-level data. |
| BESCOM EV consumption | Historical utility-level charging data | https://www.data.opencity.in/dataset/bescom-ev-consumption-data | OpenCity catalogue describes CSV, number of chargers and total units FY2020–21 to FY2022–23; BESCOM jurisdiction includes surrounding areas. Catalogue marks Other (Public Domain). | Dataset page/resource could not be opened; CSV not inspected. Exact geography, schema, units and licence need checking. |
| Karnataka Open Data portal | Additional registration/context datasets | https://data.karnataka.gov.in/ | Portal identified. | Exact matching EV dataset not verified in Batch 1. |

## Access date
All source-page checks above: 16 December 2026.

## Acquisition limitations
The web research interface exposed official pages and Dataful metadata but not stable direct resource URLs for the BEE PDF, Dataful CSV, CEA monthly reports or BESCOM CSV. A direct HTTP download attempt from the execution runtime failed DNS resolution. No raw files were therefore represented as downloaded or inspected.

## Required follow-up
Obtain the actual BEE PDF, VAHAN-derived CSV/Parquet, selected CEA monthly report files and BESCOM CSV in an environment with working download access. Record checksums and run row-level quality checks before using them in analysis.

## Interpretation safeguards
- A listed station is not necessarily commissioned, public-accessible or currently operational.
- A connector is not necessarily a separate site or EVSE.
- Nameplate power is not actual delivered power.
- RTO registrations are not ward-level ownership.
- CEA/DISCOM or BESCOM aggregate electricity is not station-level utilisation.
- Charger inventory divided by registered EVs is not proof of underutilisation or unmet demand.


## Batch 2 spatial/contextual sources (16 December 2026)

| Source | Canonical URL | Verified metadata | Status / unresolved |
|---|---|---|---|
| GBA 369-ward KML | https://data.opencity.in/dataset/gba-wards-delimitation-2025 | Final 369-ward map notified 19 Nov 2025; Dec 2025 KML includes ward-name changes effective 1 Dec 2025. | Catalogue verified; KML not parsed; geometry/CRS/attributes unverified. |
| GBA KML resource | https://data.opencity.in/dataset/863209cb-4ced-4f51-b5c5-156939c50922/resource/dbe57ae6-a72f-426e-917b-e55b3b22a87b | KML, 3.5 MiB, metadata updated 25 Nov 2025, source GBA, Public Domain catalogue licence. | Resource metadata verified; raw file not inspected. |
| GBA notification | https://data.opencity.in/dataset/0e306495-0031-43b9-b7cb-e30ba37ce595/resource/c1417295-c4ba-480b-9d2c-d9ea02e30a60/download/bcc-central-udd-289-bbs-2025-dated-19-11-2025.pdf | Notification UDD 289 BBS 2025 dated 19 Nov 2025; five corporations; delimitation based on 2011 Census. | Search-indexed text verified; local PDF inspection not done. |
| WorldPop India 2025 | https://hub.worldpop.org/geodata/summary?id=73803 | 2025 constrained population, approx 100m GeoTIFF; DOI 10.5258/SOTON/WP00839. | Metadata verified; raster not downloaded. |
| WorldPop API | https://api.worldpop.org/v3/documentation | Polygon-clipped GeoTIFF; 100m/1km; Float32 EPSG:4326; nodata -99999; people per cell. | Docs verified; no API request made. CC BY 4.0: https://www.worldpop.org/faq/. |
| OSM / Geofabrik | https://download.geofabrik.de/asia/india/index.html | Daily India PBF about 1.6 GB; regional extracts available. ODbL. | Download route verified; no extract parsed. Licence: https://www.openstreetmap.org/copyright. |
| BDA RMP 2031 | https://data.opencity.in/dataset/bda-revised-master-plan-2031 | Existing/proposed land-use planning-district PDFs and zoning resources; catalogue updated 27 Nov 2025. | Catalogue verified; maps not georeferenced; licence unspecified. |

All source checks: 16 Dec 2026. See batches/batch-02-spatial-contextual-data.md for limitations and validation protocol.


## Batch 3 standards and operational data sources (16 December 2026)

| Source | Canonical URL | Verified content | Research interpretation / limitation |
|---|---|---|---|
| Ministry of Power final EVCI Guidelines 2024 | https://powermin.gov.in/static/uploads/2025/08/5804f7f17e764f9ba1951183379b8e31.pdf | Issued 17 Sep 2024; defines CPO, CMS, EVCI, EVSE, PCS, OCPP and OCPI; BEE as CNA; SNA role; public display requirements; non-confidential open APIs; annual energy sold per EV charger to national database. | Annual energy reporting does not imply public historical session logs, status histories, fault logs or financial data. |
| OCPP 2.0.1 specification introduction | https://ocpp-spec.org/docs/ocpp_2_0/introduction/intro/ | Defines Charging Station, EVSE, CSMS and open station-to-CSMS protocol; OCPP 2.0.1 supersedes 2.0. | Protocol capability only; CPO implementation/version not established. |
| OCPP 2.0 basic implementation | https://ocpp-spec.org/docs/ocpp_2_0/introduction/basic-implementation/ | Maps basic transaction mechanism to TransactionEvent, availability to StatusNotification and transaction meter values to TransactionEvent. | Informative guide, not evidence every operator uses all messages. |
| OCPP 2.0.1 architecture/device model | https://ocpp-spec.org/docs/category/architecture-and-topology/ | Device model describes Charging Station–EVSE–Connector hierarchy. | Vendor topology and physical connector arrangement must be validated. |
| OCPP 1.6 JSON schemas | https://ocpp-spec.org/schemas/v1.6/ | Schema examples expose StartTransaction, MeterValues, StatusNotification, StopTransaction, timestamps, meter values and status/error fields. | OCPP 1.6 differs from 2.0.1; retain source version and normalize carefully. |
| Open Charge Alliance signed meter values application note | https://openchargealliance.org/wp-content/uploads/2025/02/signed_meter_values-v10.pdf | Version 1.0 dated 10 Feb 2025; describes signed meter values in OCPP 1.6, 2.0.1 and 2.1; explains start/end and intermediate meter value configuration. | Meter sampling/signing depends on hardware/configuration; this is not proof of Indian CPO implementation or Indian legal requirements. |
| EVRoaming Foundation OCPI overview | https://evroaming.org/ocpi/ | Describes CPO–eMSP exchange; location, status, tariff, session, CDR, token, remote command and smart-charging functionality; page lists OCPI 2.3.0 current. | OCPI is not OCPP; actual Indian operator version and public endpoint unknown. |
| EVRoaming Foundation OCPI downloads | https://evroaming.org/ocpi-downloads/ | Lists OCPI 2.2.1 released specification and 2.3.0 resources; OCPI 3.0 described as draft/pending review. | Version status can evolve; confirm the version used by each operator before requesting exports. |

## Batch 3 access date and status
- Source checks: 16 December 2026.
- Technical/data-model review completed.
- No Bengaluru CPO-specific protocol version, CSMS retention policy, API credentials, historical operational feed or data-sharing permission has been verified.
- Detailed system entities, field-level schema, metrics, availability classifications and research implications are documented in batches/batch-03-charging-operations-data-model.md and data_dictionary/batch-03-operational-data-field-matrix.md.
