# Batch 3 — Operational data field matrix

**Purpose:** A concise data-request and analysis specification derived from the operations review. This is a target schema, not a statement that each operator has every field.

## A. Minimum entity keys

| Entity | Minimum key | Parent key | Notes |
|---|---|---|---|
| Site | site_id | — | Physical premises; one site may host several charging stations |
| Charging Station | station_id | site_id | Physical system; avoid treating as a connector |
| EVSE | evse_id | station_id | Independently managed part capable of supplying one EV at a time |
| Connector | connector_id | evse_id | Physical plug/socket endpoint; protocol and topology specific |
| Session | session_id / transaction_id | connector_id / evse_id | One charging event; many sessions over time |
| Meter sample | meter_sample_id | session_id and/or equipment key | Retain measurand, unit, timestamp, location |
| Status event | event_id | connector_id / EVSE | State transition or fault notification |
| Maintenance work order | work_order_id | equipment key | Repair workflow; normally outside basic charging transaction record |
| Tariff | tariff_id | CPO / location / validity period | Preserve effective dates and pricing components |

## B. Data field request priority

| Table | Required fields | Priority | Likely system of record | Public status |
|---|---|---|---|---|
| Site/infrastructure | site_id, address, lat/lon, public_access, hours, station_id, evse_id, connector_id, type, rated kW, connector standard, active dates | P0 | Asset register, BEE/EV Yatra, CSMS | Some public listing fields required |
| Session | transaction/session ID, equipment keys, start/end timestamp, start/stop meter, energy kWh, outcome, stop reason | P0 | CSMS, OCPP, OCPI CDR | Not established as public historical data |
| Status | equipment keys, event timestamp, status, error code, source version, received timestamp | P1 | CSMS/OCPP | Real-time availability displayed; historical archive not established |
| Meter samples | timestamp, measurand, value, unit, context, measurement location, meter ID | P1 | EVSE meter / CSMS | Protocol capability; access/configuration dependent |
| Tariff | tariff ID, effective dates, energy/time/session fee, tax, idle fee, currency | P1 | CPO tariff/billing platform, OCPI | Current public tariff/fees display required |
| Maintenance | fault ID, category, detection, repair start/end, restored time, resolution, cost | P2 | CPO work-order / OEM system | Permission required |
| Grid | connection, meter, sanctioned load, transformer/feeder, interval load, outage | P2 | DISCOM / site electrical records | Permission required; possible sensitivity |
| Finance | capex, rent, electricity costs, O&M, revenue, subsidy | P3 | CPO finance / contracts | Permission required |

P0 = minimum to analyse station network and session activity. P1 = needed for stronger temporal/reliability/tariff analysis. P2 = advanced reliability/grid study. P3 = commercial viability.

## C. Metrics and minimum data

| Metric | Formula / definition | Required data | Not to infer from |
|---|---|---|---|
| Session count | Count distinct valid transaction IDs | Session table | Number of connectors |
| Session energy | Validated stop-start cumulative meter delta, or documented CDR energy | Meter / CDR | Charger rated kW |
| Sessions per connector-day | Valid sessions / active connector-days | Sessions + active asset dates | Site count |
| Occupancy | Occupied-state duration / scheduled service time | Timestamped state history + hours | Session count alone |
| Technical availability | Serviceable state duration / scheduled time, with gap rules | Status events + planned service schedule | One real-time app snapshot |
| Failure rate | Validated failures / equipment exposure time | Fault logs + active dates | Faulted status snapshots alone |
| MTTR | Restoration timestamp - agreed fault start timestamp | Fault and work-order log | Next status ping without validated restoration |
| Peak demand | kW or kWh by time interval | Meter samples or session overlap model | Monthly utility consumption |
| Queue/wait | Charging-start time - independently observed arrival/queue-entry time | Queue system or direct observation | Session start/end only |
| Revenue/kWh | Consistent billed revenue / validated billed energy | Billing + energy records | Public tariff × total station energy without discounts/fees |
| Profitability | Revenue minus all relevant operating and capital costs | Full financial records | Revenue alone |

## D. Privacy and data minimisation

Do not request raw customer identifiers, RFID/idTag, phone numbers, email addresses, vehicle registration numbers, payment tokens or account IDs. If repeat-customer analysis is justified, request an irreversible pseudonymous identifier created by the data controller and obtain institutional ethics approval where applicable.

## E. Critical interpretation rules

- OCPP capability does not prove that a particular CPO implements or retains a field.
- OCPI exchange between CPO and eMSP does not make a record publicly accessible.
- A public app's current status is a snapshot, not historical uptime.
- Annual energy sold per charger under the final Indian guidelines is not session-level data.
- A connector's occupancy is not the same as energy utilisation or financial utilisation.
- Meter location and measurand must be checked before calculating delivered energy.
- Site-level electricity consumption cannot be assigned to individual EVSEs without submetering or a defensible allocation method.
