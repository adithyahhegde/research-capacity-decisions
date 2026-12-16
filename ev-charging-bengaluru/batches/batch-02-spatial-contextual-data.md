# Batch 2 — Spatial and contextual data feasibility
Prepared: 16 December 2026

## Executive finding
A workable spatial stack is identifiable: GBA final 369-ward KML; WorldPop 2025 constrained population grid at approximately 100 m; OpenStreetMap roads and POIs; and BDA Revised Master Plan 2031 land-use PDFs. This completes source discovery and method feasibility, not raw GIS validation. No KML, GeoTIFF, PBF or land-use PDF was downloaded or parsed in this run.

## 1. GBA administrative geography
Dataset: https://data.opencity.in/dataset/gba-wards-delimitation-2025
Specific 369-ward KML resource metadata: https://data.opencity.in/dataset/863209cb-4ced-4f51-b5c5-156939c50922/resource/dbe57ae6-a72f-426e-917b-e55b3b22a87b
Government notification: https://data.opencity.in/dataset/0e306495-0031-43b9-b7cb-e30ba37ce595/resource/c1417295-c4ba-480b-9d2c-d9ea02e30a60/download/bcc-central-udd-289-bbs-2025-dated-19-11-2025.pdf

The catalogue lists a final 369-ward map notified on 19 November 2025, across five city corporations. Resource metadata identifies KML format, 3.5 MiB size, metadata update 25 November 2025, GBA as source and Public Domain catalogue licence. A separate December 2025 KML includes ward-name changes effective 1 December 2025. Draft 368-ward maps and draft population CSV must not be used as the final geography.

Government notification No. UDD 289 BBS 2025 dated 19 November 2025 describes the five corporations and says delimitation was based on Census 2011. Any population attached to the delimitation must therefore be treated as historical Census-basis information, not a 2025/26 population census.

Recommendation: retain the 19 November notified 369-ward KML as the legal boundary reference and use the December 2025 name-change KML as the working layer only after comparing geometry. Download both; verify polygon count, IDs, corporation membership, geometry validity, gaps/overlaps, CRS and attribute changes. Use stable ward IDs and an explicit name-change crosswalk. KML is commonly WGS84 longitude/latitude, but inspect actual metadata. Reproject to a local metric CRS for distances and areas; EPSG:32643 is a candidate only after coordinate validation.

Unresolved: the KML files were not downloaded or parsed. Polygon count, geometry validity, exact CRS and attribute names remain unverified.

## 2. Population data
WorldPop India 2025: https://hub.worldpop.org/geodata/summary?id=73803
API documentation: https://api.worldpop.org/v3/documentation
Licence: https://www.worldpop.org/faq/
DOI: https://doi.org/10.5258/SOTON/WP00839

WorldPop documents a constrained 2025 population surface at approximately 100 m resolution. Its API documents GeoTIFF output, Float32, EPSG:4326, people per cell, and NoData -99999. It supports polygon-clipped raster requests at 100 m or 1 km. WorldPop FAQ states CC BY 4.0 with attribution.

Interpretation: this is a modelled redistribution of population, not a direct count in every 100 m cell and not EV ownership. Use as a population exposure/context proxy. For ward aggregation, declare whether cell-centre inclusion or fractional-area weighting is used; edge cells can change totals. Compare with 2011 Census-basis ward population only as a historical sensitivity check.

Unresolved: no raster was downloaded, so dimensions, nodata fraction, checksum and ward totals are not reported.

## 3. Roads and points of interest
Geofabrik India: https://download.geofabrik.de/asia/india/index.html
OSM India guidance: https://www.openstreetmap.in/neighbourhood-mapping/
OSM copyright/licence: https://www.openstreetmap.org/copyright

Geofabrik confirms daily updated OSM extracts and an India PBF of approximately 1.6 GB; regional extracts are available. OSM India identifies Overpass, HOTOSM custom extracts and Geofabrik downloads. OSM is under ODbL, requiring attribution and attention to share-alike obligations for derivative databases.

Recommended: avoid downloading the whole India PBF. Obtain a GBA clip through HOTOSM or clip a suitable regional extract, or use targeted Overpass queries for limited POI classes. Extract road classes, one-way/access tags, parking, malls/retail, offices, hospitals, education, transit and fuel stations. Preserve OSM object IDs and extraction date.

Limitations: volunteered coverage varies; absent POI tags do not prove absence. Road geometry is not traffic speed or congestion. Modelled travel time needs explicit speed assumptions and must not be presented as observed travel time.

Unresolved: no Bengaluru OSM extract was downloaded or parsed; no POI counts or network metrics are claimed.

## 4. Land use
BDA Revised Master Plan 2031 catalogue: https://data.opencity.in/dataset/bda-revised-master-plan-2031

The catalogue lists vision/master-plan documents, planning-district reports, existing and proposed land-use maps, zoning regulations and planning-district map PDFs. Catalogue metadata updated 27 November 2025. Licence is unspecified.

Potential classes include residential, commercial/business, industrial, public/semi-public, transport/utility and open space. However, PDFs are not a ready-to-use current GIS polygon layer. BDA planning geography is not assumed to match GBA wards. Proposed land use is not current realised land use. Georeferencing scans introduces positional error which must be measured. Clarify reproduction permission before reproducing map extracts.

Unresolved: no maps were downloaded or georeferenced; licence and GIS readiness remain unresolved.

## 5. Boundary reconciliation and spatial join protocol
| Dataset | Native geography | Safe use |
|---|---|---|
| GBA KML | 369 wards / five corporations | Target geography after validation |
| WorldPop | 100 m raster cells | Zonal population exposure estimate |
| OSM | Nodes, ways and relations | Road network and POIs after clip/QA |
| BDA RMP 2031 | Planning districts/maps | Land-use context after georeferencing |
| Census 2011 | Historical census units | Historical baseline only; crosswalk required |
| VAHAN | State/RTO | RTO-level EV adoption context only |
| Charging inventory | Station point coordinates | Assign points to wards after coordinate QA |

Protocol: freeze boundary version; verify coordinate order; reproject vectors to a metric CRS; assign station/POI points to wards and manually inspect edge points; retain a citywide road graph for cross-ward routing; aggregate WorldPop with a declared zonal rule; keep RTO registrations separate. Never allocate RTO totals to wards and label the result observed ownership.

## 6. Analyses supported by this stack
- Listed station and connector distribution by ward/corporation, subject to inventory definition and validation.
- Population within network-distance or explicitly modelled travel-time catchments of compatible chargers.
- Nearest-charger distance, service-area coverage and spatial inequality in access.
- Proximity of chargers to residential, commercial and transport POIs.
- Screening of candidate areas for infrastructure expansion using explicit demand proxies.

Not supported by these layers alone: actual ward EV ownership, actual charging demand, utilisation, downtime, waiting time, revenue, profitability, observed traffic congestion, feeder capacity or transformer loading.

## 7. Acquisition checklist before empirical analysis
- [ ] Download both November 369-ward and December name-change KML; compare geometry and names.
- [ ] Validate polygon count, IDs, corporation assignments, CRS, geometry and overlaps.
- [ ] Obtain WorldPop 2025 100 m raster; record DOI, licence, dimensions, nodata and checksum.
- [ ] Extract GBA roads and POIs from OSM; record snapshot time, object counts and ODbL attribution.
- [ ] Obtain BDA existing land-use maps; verify licence, scale, projection and georeferencing error or find a vector alternative.
- [ ] Build stable ward ID/name crosswalk and map charging inventory points against the ward boundary.

## Sources checked
All searches conducted 16 December 2026. GBA catalogue/resource and notification; WorldPop dataset/API/licence; Geofabrik/OSM; BDA RMP catalogue. Full URLs are listed above.

## Conclusion
Batch 2 source discovery and spatial-method feasibility are complete. The strongest stack is GBA 369-ward KML + WorldPop 2025 population + OSM roads/POIs, with BDA RMP 2031 as secondary context. Raw-file GIS validation remains a prerequisite and has not been claimed. Next: define the charging-system operational data model and identify which utilisation/reliability variables can be observed from CPO systems or public feeds.