# Source register — initial leads

This is a lead register, not a declaration that all files have been downloaded or validated. The agent must verify each source and update the status with exact retrieval date, actual file/schema inspection and limitations.

| Source | Purpose | Initial lead / location | Initial status | Verification still required |
|---|---|---|---|---|
| Bureau of Energy Efficiency (BEE) / Ministry of Power public EV charging inventory | Charging site, operator, location, charger/connector ratings | Dataful catalogue: https://dataful.in/ (search exact title “EV Public Charging Stations”; catalogue describes 39,641 records, 15 columns, snapshot 26 Oct 2025) | Catalogue lead identified | Find official upstream file/API, download file, inspect records, coordinates, duplicates, Bengaluru coverage, licence and temporal fields |
| VAHAN / MoRTH | EV registrations | https://vahan.parivahan.gov.in/vahan4dashboard/ | Official portal identified | Verify public report filters, Karnataka/RTO/month granularity, downloadable options, EV category definitions, date-range limits |
| Karnataka vehicle registration statistics | Cross-check EV registrations and RTO coverage | Karnataka Open Government Data portal: https://data.karnataka.gov.in/ | Portal lead identified | Locate exact EV registration files and compare with VAHAN |
| Central Electricity Authority (CEA) | EV charging electricity consumption | https://cea.nic.in/ | Official report archive lead identified | Retrieve exact monthly reports/Excel, variables, utility/state coverage, periods and gaps |
| BESCOM | Bengaluru-area EV charger count and electricity use | BESCOM / Karnataka data portal | Historical FY2020-21 to FY2022-23 catalogue lead identified | Locate exact source URL and CSV, inspect geography/definitions and confirm whether observations relate to public chargers only |
| Greater Bengaluru Authority (GBA) | Current ward and corporation boundaries | https://gba.karnataka.gov.in/ | Current 369-ward mapping lead identified | Obtain official KML/shapefile/geojson and publication date; reconcile with previous BBMP boundaries |
| Census of India | Population and household context | https://censusindia.gov.in/ | Official source identified | Select appropriate Bengaluru geography and document 2011 vintage |
| WorldPop | Gridded population estimates | https://www.worldpop.org/ | India 2025 ~100m grid lead identified | Download exact raster, inspect metadata/resolution/CRS/licence and compare to census |
| OpenStreetMap / Geofabrik | Road networks, POIs, parking, services | https://download.geofabrik.de/asia/india.html | Open data source identified | Extract Greater Bengaluru, document ODbL attribution and completeness limitations |
| Bangalore Development Authority | Land use and planning context | https://www.bdabangalore.org/ | Revised Master Plan 2031 lead identified | Find downloadable maps, georeference feasibility and applicability after GBA changes |
| KERC | EV charging tariff and electricity tariff | https://kerc.karnataka.gov.in/ | Official regulator identified | Retrieve current tariff order and applicable EV charging tariff category/demand charges |
| Ministry of Power charging guidelines | Policy targets, data obligations, station definitions | https://powermin.gov.in/ | Final guidelines dated 17 Sep 2024 identified | Obtain final signed PDF, distinguish final text from earlier draft and quote exact reporting obligations |
| OCPP | Charger-to-CSMS data model and telemetry | https://www.openchargealliance.org/ | Standards body identified | Verify current OCPP version and relevant transaction, meter, status and diagnostics fields |
| OCPI | Roaming/location/session/tariff information exchange | https://evroaming.org/ | Standards body identified | Verify current version, module definitions and what is typically public vs partner-only |
| Charging point operators (CPOs) | Session records, energy, availability, faults, price and economics | Identify Bengaluru operators from official inventories | Access not established | Find operator data-sharing contacts and public APIs; do not claim access until tested |

## Required fields for every source
- Canonical source URL and upstream data owner.
- Catalogue/portal URL if different from upstream.
- File/API name, format, version and retrieval date.
- Publication date, reference date and time coverage.
- Geographic coverage and lowest reliable spatial unit.
- Row count, column count, unique IDs and duplicate rate.
- Missingness and coordinate validity.
- Licence, terms of use and attribution.
- Join keys and compatible datasets.
- Data limitations and permitted research uses.
- Download script or reproducible manual steps, where permitted.

## Interpretation safeguards
- A listed station is not necessarily commissioned, public-accessible or currently operational.
- A connector is not necessarily a separate charging site or EVSE.
- Nameplate power is not actual power delivered.
- EV registrations by RTO are not ward-level EV ownership.
- Electricity consumption aggregated by DISCOM is not station-level charging utilisation.
- Availability status is not historical uptime.
- Charger inventory divided by registered EVs is not proof of underutilisation or unmet demand.
