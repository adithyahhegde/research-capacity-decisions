# Batch 1 — Core datasets: source verification and feasibility audit

**Research run date:** 16 December 2026  
**Workspace branch:** `ev-charging-bengaluru-research`  
**Batch status:** Completed with acquisition blockers documented. Catalogue/official portal metadata was verified; full raw-file inspection could not be completed in this execution environment. No row-level quality statistics are claimed unless explicitly stated below.

## Executive findings

1. **Charging inventory:** BEE's official E-Mobility page lists a public charging-station inventory dated **26 October 2025**, published as a **7.4 MB PDF**, not as a clearly exposed machine-readable CSV on the official page. A Dataful catalogue lead previously described a 39,641-record, 15-column structured dataset, but that is a third-party catalogue claim and must not be treated as verified raw-file contents until the file is acquired and inspected.
2. **EV registrations:** A materially stronger Karnataka dataset is available through Dataful, sourced from VAHAN/MoRTH. Its page states **1,094,886 rows, 10 columns**, 2014–2026, monthly refresh, last updated **2 December 2026**, and granularity Year × Month × State × RTO. It exposes the schema and sample rows. It is not ward-level. The current-year values are as-of-date, while previous years are as of 31 December. It includes multiple fuel categories; filtering must explicitly define Battery Operated Electric Vehicle and decide how to handle Strong Hybrid EV rather than treating every hybrid as a BEV.
3. **CEA electricity consumption:** CEA has an official monthly EV charging electricity report archive. The archive lists reports from 2022/2023 through 2026, including monthly reports for 2024–2026. CEA's Annual Report 2025–26 states that data were received from 53 major DISCOMs and that reported public charging station consumption for 1 April–31 December 2025 was 1,111.08 MU, with some utility submissions outstanding. This is aggregate DISCOM/utility reporting, not charger-session data.
4. **BESCOM:** OpenCity's BESCOM dataset catalogue describes a CSV for number of chargers and total units for FY2020–21 to FY2022–23. It explicitly warns BESCOM's jurisdiction also includes areas surrounding Bengaluru. The catalogue page was reachable in search, but its dataset page/resource did not load through the research browser, and the runtime could not access external network downloads. Treat as an identified historical lead, not a file inspected.
5. **Raw-file inspection blocker:** The web search/browser exposed authoritative metadata and sample schema, but download controls did not expose stable direct resource URLs in the accessible page text. A direct runtime HTTP attempt failed DNS resolution. Therefore, actual file-level counts of missing values, duplicates, coordinate validity and record-level Bengaluru coverage remain **unknown**, not zero.

## Dataset audit

### 1. BEE / Ministry of Power public charging station inventory

- **Owner:** Bureau of Energy Efficiency (BEE), Ministry of Power, Government of India.
- **Official page:** https://www.beeindia.gov.in/show_content.php?lang=1&level=2&lid=67&ls_id=345
- **Official listing:** “EV Public Charging Stations Data till 26th October 2025”; page lists PDF, 7.4 MB.
- **Reference date:** 26 October 2025.
- **Format exposed by official page:** PDF.
- **Potential analytical fields:** station/location name, operator, address/geography, charger/connector information (exact columns require extraction from PDF or associated structured source).
- **Data status:** official source and dated inventory verified; PDF not downloaded/parsed in this run.
- **Quality metrics:** row count, column count, missingness, duplicate site rate, valid coordinate rate and Greater Bengaluru subset **not inspected**. Do not repeat third-party catalogue counts as official verified counts.
- **Join keys:** coordinates and normalized location/address; possibly operator and station name. No reliable common station ID confirmed.
- **Licence:** no machine-readable dataset licence confirmed from the page. Check PDF terms and BEE response before redistribution.
- **Key caveat:** a listed public charging station is not proof of operational availability at the time of study. A site, EVSE and connector must be counted separately.

### 2. Karnataka VAHAN-derived registration dataset

- **Catalogue:** https://dataful.in/datasets/20379/
- **Upstream source:** VAHAN / Parivahan Sewa, Ministry of Road Transport and Highways.
- **Catalogue metadata last updated:** 2 December 2026.
- **Time coverage:** 2014–2026; current 2026 data as-of-date, previous years as of 31 December.
- **Declared dimensions:** 1,094,886 rows; 10 columns; 67 RTOs; 2,037 makers; 30 fuel labels; 12 month labels.
- **Schema observed on page:** `year`, `month`, `state`, `rto`, `rto_code`, `maker`, `fuel`, `value`, `unit`, `note`.
- **Preview observed:** records include RTO code (e.g. KA67, KA54), manufacturer, fuel label and registration count. The page explicitly says source data are refreshed monthly and discrepancies can occur due to frequent VAHAN dashboard updates.
- **Granularity:** state and RTO, not ward/neighbourhood. This is suitable for Karnataka and selected RTO trend analysis only.
- **Quality metrics:** catalogue metadata and sample inspected; raw CSV not downloaded. Row-level duplicates, missingness and fuel-label consistency not independently checked.
- **Join keys:** `year + month + rto_code + fuel + maker` for grouped analysis, subject to testing uniqueness and handling TOTAL rows. Do not sum TOTAL and maker-level rows together. RTO boundary/coverage changes need investigation.
- **Licence:** catalogue page does not establish a clear open licence in the extracted metadata; review Dataful terms and upstream VAHAN reuse terms before redistribution.
- **Critical caveat:** RTO assignment is not geocoded residence or ward-level vehicle ownership. Do not allocate RTO registrations to GBA wards as observed data.

### 3. CEA EV charging electricity consumption

- **Official archive:** https://www.cea.nic.in/reports/dashboardView?headingId=107&lang=en&source=archive&subHeadingId=1003&subSubHeadingId=10015&title=Electric+Vehicle+Charging+Station+%2F+Power+Consumption
- **Official current report page:** https://cea.nic.in/reports/dashboardView?headingId=107&lang=en&subHeadingId=1003&subSubHeadingId=10104&title=EV+Power+Consumption+Report
- **Publisher:** Central Electricity Authority, Ministry of Power.
- **Coverage visible in archive:** monthly reports from 2022/2023 through 2026, with visible monthly listings for Jan–Mar 2026 and Jan 2024 onward; exact completeness must be tabulated after downloads.
- **CEA Annual Report 2025–26:** https://www.cea.nic.in/api/dashboardReports/download-pdf/en/f9a0e60c-b7b8-4f0b-97a2-cea144f3a4e9
- **Annual report statement:** CEA reports collecting monthly public charging station consumption from DISCOMs; it states 53 major DISCOMs had supplied data and reports 1,111.08 MU for 1 Apr–31 Dec 2025, while noting missing utility submissions mean actual consumption is higher.
- **Granularity:** monthly utility/DISCOM reporting in the reports; the exact available table columns and Karnataka/BESCOM rows must be extracted from individual report files.
- **Quality metrics:** archive existence and annual-report aggregate statement verified; individual monthly file schemas, missing utility rows and consistency not inspected.
- **Join keys:** reporting month and DISCOM/utility name, if exposed. Utility geography must not be equated to Greater Bengaluru municipal boundary.
- **Licence:** no explicit open data licence verified; cite and link reports rather than republishing report tables without checking terms.
- **Critical caveat:** CEA consumption is not session-level or connector-level electricity. It cannot by itself measure individual station utilisation, occupancy, uptime or revenue.

### 4. BESCOM EV consumption dataset

- **Catalogue page:** https://www.data.opencity.in/dataset/bescom-ev-consumption-data
- **Catalogue search record:** https://data.opencity.in/dataset/?_organization_limit=0&organization=bangalore-electricity-supply-company-limited&res_format=CSV&tags=Mobility
- **Upstream organisation:** Bangalore Electricity Supply Company Limited.
- **Time coverage:** FY2020–21 to FY2022–23.
- **Format:** CSV listed.
- **Described fields:** number of EV chargers and total electricity units/consumption over years. Exact headers and units remain unverified.
- **Geography:** BESCOM jurisdiction includes areas surrounding Bengaluru; it is not identical to Greater Bengaluru.
- **Quality metrics:** no raw CSV inspected; missingness, duplicates, exact rows and definitions unknown.
- **Join keys:** financial year and BESCOM service area/aggregate only unless the file proves finer geography.
- **Licence:** OpenCity catalogue labels it “Other (Public Domain)”; verify the resource's upstream terms and attribution.
- **Critical caveat:** historic aggregate counts/units are not station-level utilisation. Period ends FY2022–23, so do not use it as current network status.

## Data dictionary and analytical suitability

| Dataset | Unit of observation | Time resolution | Spatial resolution | Defensible uses | Cannot support alone |
|---|---|---|---|---|---|
| BEE inventory | Listed charging record (site/charger definition must be checked) | Snapshot 26 Oct 2025 | Address/coordinates if present | Spatial supply distribution, technical mix | Actual operational availability, utilisation |
| VAHAN-derived Karnataka data | Registration aggregate by RTO × month × maker × fuel | Monthly | RTO | EV adoption trend by RTO, vehicle/fuel mix | Ward-level EV ownership, charging sessions |
| CEA EV consumption | Utility/DISCOM monthly consumption report | Monthly | Utility/DISCOM | Broad electricity consumption trend | Station-level demand or utilisation |
| BESCOM historical EV consumption | Aggregate annual/FY observation (exact row unit to inspect) | Financial year | BESCOM service territory | Historical utility-level trend | Current station performance, GBA-only consumption |

## Recommended join strategy

1. **Station inventory ↔ spatial context:** use coordinates after validating them and clipping to a clearly defined study boundary. Retain source record ID and provenance; deduplicate with spatial distance + normalized name/operator, then manually review ambiguous pairs.
2. **VAHAN ↔ charging inventory:** do not perform a false ward join. Use RTO-level adoption analysis separately or obtain an official RTO-to-area crosswalk and aggregate stations to compatible RTO geography only after verifying boundary coverage.
3. **CEA/BESCOM ↔ time series:** join on month/FY and utility name only where reporting periods and utility boundaries match. Do not infer local station-level usage.
4. **Do not combine snapshot inventory (Oct 2025) with 2026 registrations as if both describe the same date.** Select a common observation window or explicitly model the temporal mismatch.

## Acquisition and inspection instructions for the next data-engineering pass

- BEE: open official BEE E-Mobility page → download “EV Public Charging Stations Data till 26th October 2025” PDF → extract tables with tabula/camelot/pdfplumber; verify against EV Yatra or official structured feed if available. Keep original PDF metadata and SHA-256.
- VAHAN: download CSV/XLSX/Parquet from Dataful dataset page if permitted, or reproduce filters in VAHAN public dashboard. Keep only Karnataka; explicitly filter `fuel` labels. Inspect whether `TOTAL` rows coexist with maker rows before aggregating.
- CEA: download each monthly PDF/Excel from official archive. Create a month-by-month coverage index, extract DISCOM rows, preserve blanks and notes indicating missing utility submissions. Compare the same reporting month across revised publications if revisions occur.
- BESCOM: use OpenCity CKAN API/resource page to retrieve exact CSV URL; inspect headers and original source attribution. If unavailable, request source file from BESCOM/OpenCity later (draft only; no request sent).
- For every acquired file, record SHA-256, extraction date, source URL, file size, row count, column count, null percentages, duplicate key counts and all transformation steps. Keep raw source files outside Git if redistribution rights are unclear.

## Batch 1 conclusion

The public-data foundation is **credible for a spatial supply and adoption analysis**, but the four core sources do not yet constitute a fully integrated station-level panel. VAHAN is RTO-level, CEA and BESCOM are aggregate electricity sources, and the BEE official station inventory is a dated PDF snapshot. The next batch can proceed with spatial/contextual source feasibility, but the final research design must not promise station utilisation or operational reliability unless separate CPO/BEE records are secured.

## Sources consulted (accessed 16 December 2026)

- BEE, E-Mobility / EV Public Charging Stations listing: https://www.beeindia.gov.in/show_content.php?lang=1&level=2&lid=67&ls_id=345
- Dataful, Karnataka RTO/maker/fuel registration dataset: https://dataful.in/datasets/20379/
- VAHAN public dashboard: https://www.analytics.parivahan.gov.in/analytics/publicdashboard/vahan?lang=en
- CEA, EV Charging Station / Power Consumption archive: https://www.cea.nic.in/reports/dashboardView?headingId=107&lang=en&source=archive&subHeadingId=1003&subSubHeadingId=10015&title=Electric+Vehicle+Charging+Station+%2F+Power+Consumption
- CEA, EV Power Consumption Report: https://cea.nic.in/reports/dashboardView?headingId=107&lang=en&subHeadingId=1003&subSubHeadingId=10104&title=EV+Power+Consumption+Report
- CEA, Annual Report 2025–26: https://www.cea.nic.in/api/dashboardReports/download-pdf/en/f9a0e60c-b7b8-4f0b-97a2-cea144f3a4e9
- OpenCity, BESCOM EV Consumption Data: https://www.data.opencity.in/dataset/bescom-ev-consumption-data
