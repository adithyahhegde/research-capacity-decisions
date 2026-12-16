# Batch 3 — EV charging station operations and data model

**Research date:** 16 December 2026  
**Scope:** Explain the operating system behind a public charging station and map research variables to the records that create them. This is a technical/data-model review, not evidence that any Bengaluru CPO has granted access to its backend.

## 1. Executive conclusion

A public EV charging network is not just a list of map pins. It is a layered system comprising physical sites, electrical supply, charging equipment, communications, software, transactions, metering, customer/payment services and maintenance.

The key distinction for this research is:

- **OCPP** primarily connects charging stations/EVSEs to a Charging Station Management System (CSMS). It can carry transaction events, meter values, status and monitoring information.
- **OCPI** supports information exchange between Charge Point Operators (CPOs) and e-Mobility Service Providers (eMSPs), including location, EVSE/connector status, tariffs, sessions and Charge Detail Records (CDRs).
- **BEE's national database / EV Yatra** is the Indian public infrastructure discovery layer. The final Ministry of Power 2024 guidelines provide for non-confidential open API information and require CPOs to share annual energy sold per EV charger on the national database.
- These standards and regulatory provisions establish that certain records can be generated or reported. They do **not** prove that all Indian operators use every protocol feature, retain every field, expose historical records, or provide researcher access.

**Research implication:** Actual utilisation, reliability, demand peaks, queues, energy delivered and station economics can only be measured if the corresponding operator-level records or direct observations are obtained. They cannot be derived from a station inventory alone.

## 2. System architecture and operating entities

### 2.1 Physical and logical hierarchy

Use the following entities distinctly:

1. **Site / premises:** The physical address or property where charging facilities are installed. One site can contain multiple charging stations or cabinets.
2. **Charging Station (OCPP term):** The physical charging system. The OCPP 2.0.1 terminology states that a Charging Station has one or more EVSEs.
3. **EVSE:** Electric Vehicle Supply Equipment, an independently operated/managed part of a Charging Station that can deliver energy to one EV at a time (OCPP terminology).
4. **Connector:** The physical socket/cable connection point represented in the protocol's device hierarchy. A connector is not automatically an independently usable simultaneous charging channel. The device topology and vendor implementation must be checked.
5. **Charging session / transaction:** A time-bounded charging event associated with an EVSE/connector and transaction identifier. One connector can host many sessions over time.
6. **CPO / CSO:** Entity operating the station/network.
7. **CSMS / CMS:** Backend software used to monitor and manage stations, authorize charging and collect operational messages.
8. **eMSP / MSP:** Service provider whose driver/customer uses a charging network, sometimes through roaming.
9. **DISCOM / utility:** Supplies the electrical connection and may hold meter, sanctioned-load, outage and network records.
10. **Payment provider / billing platform:** Processes payment or billing; it may be separate from the CSMS and roaming platform.

Do not assume a one-to-one relationship between site, charging station, EVSE, connector, plug, meter, session or customer.

### 2.2 Simplified operational flow

1. The site has an electricity connection and upstream electrical infrastructure (service connection, protection equipment, distribution board and, where required, transformer).
2. The Charging Station/EVSE is powered and communicates with its CSMS using an implemented protocol such as OCPP.
3. The driver discovers the location and checks access, compatibility, tariff and availability through an operator app, roaming service or public directory.
4. The driver connects the vehicle and authenticates (for example, app, RFID, QR or another supported method). The operator's authorization/payment flow may involve separate systems.
5. The EVSE and vehicle negotiate charging constraints; delivered power may vary during the session.
6. The charging equipment measures energy. Depending on hardware, configuration and protocol implementation, meter values may be sent at session start, at intervals, at session end, or through other reporting mechanisms.
7. The CSMS stores transaction, meter, status and event data. A CPO/eMSP platform may produce a CDR and calculate billing.
8. The session ends because the user stops, the vehicle stops requesting energy, a limit is reached, a fault occurs, or another configured reason applies.
9. Faults and maintenance are handled through device events, diagnostics, operator tickets and field-service records. Not every maintenance event is necessarily represented in OCPP.

### 2.3 Conceptual system diagram

```mermaid
flowchart TD
  GRID[DISCOM grid supply] --> SITE[Site electrical infrastructure]
  SITE --> CS[Charging Station]
  CS --> EVSE[EVSE]
  EVSE --> CON[Connector / cable]
  CON --> VEH[Electric vehicle]
  CS <-->|OCPP: transactions, meter values, status, monitoring| CSMS[CSMS / CMS]
  CSMS <--> CPO[CPO operations and billing]
  CPO <-->|OCPI: locations, status, tariffs, sessions, CDRs| EMSP[eMSP / roaming provider]
  EMSP <--> DRIVER[Driver app / account]
  CPO --> PUBLIC[BEE / EV Yatra public discovery layer]
  SITE --> METER[Utility / site meter]
  METER --> DISCOM[DISCOM billing and network records]
  CSMS --> TICKET[Fault / maintenance workflow]
```

This is a conceptual architecture. Actual implementations may combine roles, omit roaming, use proprietary integrations, use separate payment terminals, or store records in different systems.

## 3. What the standards tell us

### 3.1 OCPP

The Open Charge Point Protocol is the communication protocol between a Charging Station and its CSMS. The OCPP specification describes it as an open, industry-supported de facto standard. OCPP 2.0.1 replaces OCPP 2.0; the OCPP specification site advises implementers not to implement 2.0 itself.

Important operational message families:

| Operational purpose | OCPP 1.6 examples | OCPP 2.0.1 examples | Potential research value |
|---|---|---|---|
| Station boot / identity | BootNotification | BootNotification | Equipment model, vendor, firmware, registration/connection event |
| Authorization | Authorize | Authorize | Authorization outcome, but token should be pseudonymised |
| Session start | StartTransaction | TransactionEvent (Started) | Start timestamp, transaction identifier, meter start |
| Meter sampling | MeterValues | TransactionEvent (Updated) | Energy/power observations and timestamps |
| Session end | StopTransaction | TransactionEvent (Ended) | End timestamp, meter stop, stop reason |
| Availability/fault status | StatusNotification | StatusNotification | State transitions, error code, connector/EVSE state |
| Monitoring events | Vendor / diagnostics messages | NotifyEvent and monitoring events | Equipment fault and operational state evidence |
| Remote operations | RemoteStart/StopTransaction | RequestStart/StopTransaction | Operator actions, not proof of customer demand |
| Smart charging | Charging profiles | Charging profiles / smart charging use cases | Power limits, scheduled load and control settings |
| Diagnostics/firmware | GetDiagnostics, DiagnosticsStatusNotification, FirmwareStatusNotification | Diagnostics / firmware management messages | Maintenance clues, firmware state, not a full repair log |

Important cautions:
- OCPP 1.6 and OCPP 2.0.1 message names and data models differ. A common canonical research schema should normalize both while retaining original protocol/version and raw field names.
- OCPP is a communication capability, not a guarantee that the CPO exports or retains all messages.
- MeterValues sampling intervals and measurands are configurable. A missing intermediate meter sample does not necessarily mean no energy was delivered.
- A protocol status such as Available or Faulted is an equipment status at a point in time, not automatically an audited uptime measure.
- The station may be offline or communication may fail; CSMS event logs can therefore be incomplete.
- Vendor-specific extensions and local implementation choices must be recorded.

Official references:
- OCPP 2.0.1 introduction and terminology: https://ocpp-spec.org/docs/ocpp_2_0/introduction/intro/
- OCPP 2.0 basic implementation message mapping: https://ocpp-spec.org/docs/ocpp_2_0/introduction/basic-implementation/
- OCPP 2.0.1 architecture/device hierarchy: https://ocpp-spec.org/docs/category/architecture-and-topology/
- OCPP 1.6 JSON schemas (examples of StartTransaction, MeterValues, StatusNotification): https://ocpp-spec.org/schemas/v1.6/
- Open Charge Alliance signed meter values application note, v1.0, 10 February 2025: https://openchargealliance.org/wp-content/uploads/2025/02/signed_meter_values-v10.pdf

### 3.2 Metering and energy values

A session's energy can be calculated from cumulative meter readings only if:
- start and stop readings refer to the same meter/measurand and compatible units;
- meter location and direction are understood (for example, energy imported at EVSE versus another site meter);
- readings are valid and chronologically consistent;
- resets, rollovers, missing samples and clock errors are handled;
- meter calibration/accuracy requirements are understood.

A basic session energy calculation is:

`SessionEnergy_kWh = (MeterStop_Wh - MeterStart_Wh) / 1000`

This formula is valid only when both readings are cumulative Wh readings for the same measurement point and no reset/rollover or other discontinuity has occurred. Prefer a validated CDR/transaction energy field if its definition and source meter are documented; retain start/stop meter values for audit.

OCPP's signed-meter-values note explains that signed start/end and intermediate meter values can be carried to the CSMS, but support and configuration vary. It also distinguishes the meter itself from the communications path and notes that local legal requirements govern measurement certification. Do not import German calibration-law rules into the Indian study.

### 3.3 OCPI

OCPI is an interface between CPOs and eMSPs/roaming partners. The EVRoaming Foundation describes modules/functionality for:
- Locations (site, EVSE and connector information);
- real-time status;
- Tariffs;
- Tokens/authorization;
- Sessions;
- CDRs (Charge Detail Records);
- Commands such as remote start/stop;
- Smart-charging profiles.

OCPI supports roaming and exchange of information between different market participants. It is not the same as OCPP and does not directly replace the station-to-CSMS protocol.

Version note as of 16 December 2026:
- The EVRoaming Foundation's page identifies OCPI 2.3.0 as its current version.
- Its downloads page also documents OCPI 2.2.1 as a released specification with locations, tariffs, CDR, token exchange, sessions and remote tools.
- The same page says OCPI 3.0 is in draft / pending formal review, with an expected future release; do not treat it as a released production standard.
- The version actually used by each Indian CPO is unknown until checked.

References:
- OCPI overview and modules: https://evroaming.org/ocpi/
- OCPI downloads/version status: https://evroaming.org/ocpi-downloads/

### 3.4 Indian regulatory position — final 2024 guidelines

The final Ministry of Power document is titled “Guidelines for Installation and Operation of Electric Vehicle Charging Infrastructure-2024”, issued 17 September 2024. It supersedes previous Ministry of Power guideline versions.

Relevant points in the final document:
- Defines CPO, CMS, EVSE, Charging Station, EVCI, OCPP and OCPI.
- Defines a public charging station as one where any EV can recharge without access restriction.
- Defines EVCI as including EVSEs, DISCOM supply connection and meter, energy/power management, communications, connectors, software, protection equipment and related infrastructure.
- Says BEE acts as Central Nodal Agency / Authority for monitoring implementation.
- Says each state designates a State Nodal Agency; state DISCOMs are the default unless another agency is designated.
- Says public CPOs may adopt open protocols such as UEI, OCPP, OCPI or OpenADR. This is a recommendation/permission in the guidelines, not evidence that every CPO implements all protocols.
- Requires public stations to display location, charger type and kW capacity, number of available EV chargers, charging rates and additional fees.
- Provides for BEE to maintain a national database with State Nodal Agency collaboration and open APIs for non-confidential information.
- States that public CPOs will share annual data on energy sold per EV charger on the national database.
- States that State Nodal Agencies and Municipal Commissioners conduct yearly assessments of potential charging demand and the SNA publishes this data for CPOs.

Canonical final document:
https://powermin.gov.in/static/uploads/2025/08/5804f7f17e764f9ba1951183379b8e31.pdf

Relevant clauses in the searchable official document:
- Definitions and roles: clauses 4 (CPO, CMS, EVCI, EVSE, OCPP, OCPI, PCS).
- Demand assessment: clause 5(4).
- Public station user information and protocol options: clause 12.
- National database, non-confidential APIs and annual energy sold per EV charger: clause 13.
- Implementation / BEE role: clause 20.

**Do not confuse the final 17 September 2024 guidelines with earlier drafts or amendments.** The final clause 13(2)(iii) states annual energy sold per EV charger. It does not, by itself, establish that raw session logs, hourly meter readings, downtime histories, queue data or station profitability are publicly downloadable.

## 4. Research data model: minimum fields to request

The following is a research-oriented normalized schema, not a claim that every field is mandatory in OCPP/OCPI or retained by each CPO. Ask for anonymised records and stable pseudonymous IDs.

### 4.1 Site and infrastructure master

| Field | Meaning | Origin | Need |
|---|---|---|---|
| site_id | Stable site identifier | CPO asset register | Essential join key |
| site_name / address | Public location | CPO / public listing | Geography |
| latitude / longitude | Site coordinates | CPO / survey | Spatial join; validate |
| public_access_flag | Public vs restricted | CPO / site policy | Study eligibility |
| access_hours | Service hours | CPO / site policy | Uptime denominator |
| operator_id | CPO identity | CPO / registry | Operator comparisons |
| station_id | Charging station asset ID | CSMS / asset register | Equipment join |
| evse_id | EVSE identity | CSMS / OCPP / OCPI | Unit of operation |
| connector_id | Connector identity | CSMS / OCPP / OCPI | Availability / sessions |
| charger_type | AC/DC and technology | Asset register | Segmentation |
| rated_power_kw | Nameplate power | OEM / asset register | Capacity baseline |
| connector_standard | Connector type | Asset register | Compatibility |
| commissioning_date | Date available for service | CPO asset register | Exposure period |
| decommission_date | Retirement date | CPO asset register | Active network history |

### 4.2 Session / transaction table

| Field | Meaning | Origin | Need |
|---|---|---|---|
| session_id / transaction_id | Unique transaction key | CSMS / OCPI CDR | Essential |
| site_id, station_id, evse_id, connector_id | Equipment foreign keys | CSMS | Essential |
| start_timestamp | Session start | OCPP / CSMS | Essential |
| end_timestamp | Session end | OCPP / CSMS | Essential |
| start_meter_value | Cumulative meter at start | OCPP / meter | Strongly preferred |
| end_meter_value | Cumulative meter at end | OCPP / meter | Strongly preferred |
| energy_kwh | Energy attributed to session | CDR / validated meter | Essential outcome |
| max_power_kw / power_samples | Power observations | Meter / CSMS | Optional analytical depth |
| stop_reason | User/vehicle/fault/other termination reason | OCPP / CSMS | Useful |
| session_status | Completed, failed, interrupted, etc. | CSMS / billing | Define carefully |
| authorization_result | Accepted/rejected | OCPP / authorization service | Useful |
| vehicle_category | 2W/3W/4W/bus etc. | Optional vehicle/transaction data | Optional; may be unknown |
| tariff_id | Applied tariff | Billing/OCPI | Essential for price study |
| gross_amount / net_amount | Charged amount | Billing/CDR | Only if revenue analysis is approved |
| currency / tax / fee components | Billing breakdown | Billing platform | Required for economic analysis |

Privacy: avoid raw RFID/idTag, phone number, email, vehicle registration, payment token, precise driver identity or account IDs. If a repeat-user identifier is necessary, request a one-way salted/pseudonymous key generated by the data controller, and only if ethics approval and data minimisation permit it.

### 4.3 Meter readings table

| Field | Meaning |
|---|---|
| meter_id | Meter identity / source |
| site_id, station_id, evse_id, connector_id | Measurement association |
| timestamp_utc | Timestamp and timezone |
| measurand | For example, active import energy or power |
| value | Numeric meter sample |
| unit | Wh, kWh, W, kW, A, V etc. |
| context | Transaction begin/end, interval, sample, clock-aligned etc. |
| location | Inlet, outlet, cable or meter-specific location |
| phase | If applicable |
| format | Raw or signed |
| signed_meter_payload / signature reference | If implemented and releasable |
| meter_accuracy / calibration reference | If available |

Keep the original unit and measurand. Do not add unlike energy measurements or mix site-level input energy with EVSE-delivered energy without an explicit loss/measurement model.

### 4.4 Status and availability event table

| Field | Meaning |
|---|---|
| event_id | Event key |
| site_id, station_id, evse_id, connector_id | Equipment association |
| event_timestamp | Event time |
| status | Available, Preparing, Charging/Occupied, Suspended, Finishing, Reserved, Unavailable, Faulted, etc. depending on protocol/version |
| error_code | Standard/vendor error code |
| vendor_error_code / info | Diagnostic context |
| source_protocol / version | OCPP version or other source |
| received_timestamp | When CSMS received event |
| communication_state | Connected/disconnected/unknown |
| scheduled_service_state | Whether scheduled service/maintenance |

Do not assume every status enumeration is identical between OCPP versions or vendor systems. Preserve source status and create a documented crosswalk.

### 4.5 Fault and maintenance table

| Field | Meaning |
|---|---|
| fault_id / work_order_id | Fault / service ticket |
| equipment_id | Affected station/EVSE/connector |
| fault_detected_at | First detection time |
| fault_category | Electrical, connector, communication, payment, vandalism, software, other |
| diagnostic_code | OCPP / OEM code |
| fault_confirmed_at | Technician confirmation |
| repair_start_at / repair_end_at | Work interval |
| restored_at | Service restored |
| cause / resolution | Structured or coded outcome |
| parts_replaced | Maintenance detail |
| repair_cost | If commercial data is available |
| responsible_party | CPO, OEM, DISCOM, site host, network provider |

OCPP diagnostics/events can help identify faults, but the maintenance work-order system is normally needed for technician arrival, repair duration, cause and cost. Do not infer repair time from two status pings unless that method is validated.

### 4.6 Tariff and billing table

Request:
- tariff_id, effective_from/effective_to, currency;
- per-kWh component;
- per-minute or time component;
- session/start fee;
- idle/parking fee;
- taxes and service charges;
- ad-hoc versus membership/contract tariff;
- time-of-day or promotional conditions;
- roaming/MSP settlement versus retail tariff, if relevant.

A displayed public tariff may differ from the amount paid under a subscription, promotion, fleet contract or roaming arrangement. For financial research, use actual billed amount and the applicable tariff version, not only an app screenshot.

### 4.7 Grid and site electrical table

Request from CPO/site host/DISCOM where possible:
- connection_id and meter_id;
- sanctioned load / contract demand (kW or kVA);
- supply voltage and phase;
- transformer_id and feeder_id, if disclosure permitted;
- transformer rated capacity and timestamped loading;
- feeder/transformer interval load and peak;
- outage start/end and cause;
- connection application/energisation date;
- EVSE-level power limits and site-level power sharing;
- solar PV/storage capacity and interval output, if installed.

These are not ordinarily exposed through OCPP session records. They require DISCOM or site electrical records and may be confidential/security-sensitive.

### 4.8 Financial and investment table

For a commercial viability study, request:
- charger and installation capital expenditure;
- civil/electrical connection and transformer costs;
- land lease/rent or revenue share;
- electricity tariff, demand charges and power factor penalties if applicable;
- maintenance, software, network, payment and staffing costs;
- energy sold and billed revenue;
- subsidies/grants and commissioning dates.

Without these, only a scenario model or break-even sensitivity analysis is possible. Do not report actual station profitability.

## 5. Data availability classification

The classification below is about the Indian research context and current public evidence. It does not establish access for any named Bengaluru operator.

Legend:
- **Public requirement / public information:** specified for public display or national database/API, but historical download access must still be tested.
- **Regulatory reporting:** final guidelines specify submission, but public researcher access to the underlying record is not guaranteed.
- **Protocol capability:** standard supports the message/field, but implementation and retention vary.
- **Permission required:** likely held by CPO, CSMS, site host, payment provider or DISCOM; request access.
- **Not established:** no verified Bengaluru source/access identified in this batch.

| Data item | How generated / held | Current access classification | Can research measure it now from identified public datasets? |
|---|---|---|---|
| Public station location/address | CPO registry / BEE database / EV Yatra | Public database and display requirement; API access must be tested | Potentially, after raw inventory/API validation |
| Charger type and kW rating | Asset registry / OEM | Public display requirement | Potentially, but validate registry fields |
| Number of available EV chargers | Real-time station/CSMS status translated to public listing | Public display requirement; historical archive not established | No historical time series identified |
| Public tariff and additional fees | CPO tariff/billing platform | Public display requirement | Snapshot may be observable; history and applied price unknown |
| Annual energy sold per EV charger | CPO annual report to BEE national database | Regulatory reporting requirement in final 2024 guidelines | Not yet verified as public downloadable historical data |
| Session-level timestamps and kWh | CSMS transaction and meter records / CDR | Protocol capability; permission required unless CPO publishes | No |
| Interval meter values | Meter and CSMS configuration | Protocol capability; implementation/configuration dependent | No |
| Historical connector status transitions | OCPP/CSMS event store | Protocol capability; permission required | No |
| Uptime/downtime history | Derived from event history plus service calendar and outage/maintenance classification | Permission required; no public history verified | No |
| Fault codes / diagnostics | OCPP status/events and OEM tools | Protocol capability; vendor-specific and permission required | No |
| Repair time and maintenance cost | CPO work-order / ERP system | Permission required | No |
| Actual queue / waiting time | Queue/reservation data or direct observation | No universal standard record; permission/survey required | No |
| Station-level revenue | Billing/CDR/finance system | Permission required | No |
| Station profitability / capex / opex | CPO finance and asset records | Permission required | No |
| Site meter energy | Utility meter / site EMS | Permission required unless published by site | No |
| Feeder/transformer loading | DISCOM SCADA/AMI/network planning | Permission required; potentially sensitive | No |
| Customer preferences | Survey / user research | Must collect primary data | No, not from infrastructure inventory |

## 6. Metrics and their exact data requirements

| Metric | Operational definition | Minimum data required | Main caveat |
|---|---|---|---|
| Sessions per connector-day | Count of valid sessions divided by active connector-days | Session records + active asset history | Must include inactive/decommissioned periods correctly |
| Energy delivered (kWh) | Validated sum of transaction energy | CDR or validated meter start/end / interval records | Measurement point and unit must be consistent |
| Connector occupancy | Time in defined occupied/charging-related states divided by scheduled service time | Timestamped status intervals + service calendar | Occupied can include plugged-in but not drawing power; define states |
| Energy-capacity utilisation | Delivered kWh divided by a defined theoretical/available kWh denominator | Delivered energy + rated/derated power + scheduled hours | Not equivalent to connector occupancy; nameplate rating can overstate feasible power |
| Availability / uptime | Time in serviceable state divided by scheduled service time | Complete status history + maintenance calendar + communications coverage | Status gaps cannot be silently treated as Available |
| Mean time to repair (MTTR) | Mean elapsed time from validated fault/service interruption to restoration | Fault and work-order timestamps | Define whether clock starts at failure, detection or ticket opening |
| Failure rate | Count of defined failures per equipment exposure period | Fault logs + equipment-days/hours | Needs consistent fault taxonomy and duplicate suppression |
| Peak-hour demand | Energy or active charging power by time interval | Meter samples or timestamped sessions | Session overlap and interval resolution matter |
| Waiting time | Time from arrival/queue entry to charging start | Queue/arrival observation or reservation/queue system | Session start alone does not reveal when the vehicle arrived |
| Revenue per kWh | Billed charging revenue divided by billed kWh | Billing records + validated energy | Include/exclude taxes, refunds, discounts consistently |
| Contribution margin | Revenue less defined variable costs | Billing + electricity procurement + variable fees | Not net profit |
| Break-even throughput | Fixed cost divided by contribution per kWh | Fixed/variable cost structure | Scenario model if costs are estimated |

### Uptime definition proposal

Do not use a single naive formula until the event history is validated. A defensible definition could be:

`Uptime% = (Scheduled service time - Validated unavailable time) / Scheduled service time × 100`

State whether planned maintenance is excluded, how communication gaps are treated, and whether a connector is considered available if the app says available but the physical unit is inaccessible or broken. Report both **technical availability** (equipment state) and **user-facing availability** (compatible, accessible, usable) if evidence allows.

### Utilisation definitions must stay separate

1. **Occupancy utilisation:** proportion of scheduled time a connector is occupied by a session.
2. **Energy utilisation:** delivered energy relative to a clearly specified maximum/available energy denominator.
3. **Commercial utilisation:** energy sales or revenue relative to investment/cost thresholds.

These are not interchangeable. A connector can have low occupancy but high energy throughput if charging power is high; it can have high occupancy but low energy throughput if vehicles remain plugged in after charging.

## 7. Researcher data request specification (not sent)

For Batch 4, prioritise a feasible minimum data package rather than asking operators for their entire database.

### Tier 1 — Minimum useful operational sample
- One stable pseudonymous site ID and equipment IDs.
- Site coordinates and public-access hours.
- EVSE/connector rated power and connector type.
- At least 6–12 months of session start/end timestamps and energy kWh.
- Session outcome/stop reason, if retained.
- Annual energy sold per EV charger, if reported to BEE.
- Timestamped availability/fault status events for the same period, if retained.

Request daily or session-level exports in CSV/Parquet with a data dictionary, timezone, unit definitions, source system, and completeness notes. Remove direct customer identifiers.

### Tier 2 — Reliability extension
- Fault/error events and restoration timestamps.
- Maintenance work orders with fault category and repair interval.
- Scheduled service hours and planned maintenance periods.
- Communications outage intervals and data-gap flags.

### Tier 3 — Grid and financial extension
- Site meter interval consumption and sanctioned load.
- Feeder/transformer metadata and interval loading, where disclosure is allowed.
- Tariff and actual billed amount.
- Installation capex, rent, O&M and energy procurement costs.

### Draft data-handling safeguards
- Research-only use; no publication of exact customer-level records.
- Pseudonymise all customer and payment identifiers before transfer.
- Aggregate public outputs to an appropriate spatial/time resolution.
- Do not publish commercially sensitive station revenue or network security details.
- Record data-controller permission, retention period and allowed uses before accepting non-public data.
- Use institutionally approved ethics/consent procedures for surveys or any personal data.

## 8. What we can realistically study with each data tier

### Public-data-only design
Can support:
- Site distribution and charger type/capacity profile.
- Published tariff comparison at the observation date.
- Spatial accessibility and infrastructure coverage (subject to validated station and road data).
- Annual charger energy only if BEE exposes downloadable records or a CPO voluntarily publishes them.
Cannot support:
- Session-level utilisation, actual uptime, queues, repairs, station revenue or profitability.

### Public data + primary field audit/survey
Can additionally support:
- Point-in-time physical verification of station access, visible equipment and observed availability.
- User-reported waiting, failed attempts, charging preference and access barriers.
- Repeated observation of public-facing availability at selected times.
Cannot by itself establish:
- Historical session utilisation, continuous uptime, fault frequency, or actual operator economics.

### Public data + CPO/CSMS operational records
Can support:
- Session-based utilisation and energy throughput.
- Temporal demand patterns.
- Reliability and fault analysis if event/maintenance records are complete.
- Queue analysis only if arrival/queue/wait data are captured.
- Revenue analysis only if billing records are included.

### Public data + CPO + DISCOM + financial records
Can support:
- Grid-aware siting and load management.
- Actual station-level economic feasibility.
- Investment prioritisation using actual costs and revenues.
This is the ambitious design and is not presently confirmed as accessible.

## 9. Batch 3 decision

**Verified:** The operating architecture and the types of data the protocols can exchange; final Indian guidelines define the system roles and require annual energy sold per EV charger to be shared on the national database.

**Not verified:** Which Bengaluru operators use which OCPP/OCPI versions, whether their CSMS retain all fields, whether BEE's historical annual energy records are publicly queryable, and whether any CPO will grant session/status/maintenance/financial access.

**Recommended next batch:** Batch 4 should investigate BEE/EV Yatra APIs and actual public fields, the designated Karnataka State Nodal Agency, BESCOM data routes and Bengaluru CPO feeds. Prepare precise draft requests but do not send them. If no operator records can be secured, preserve a defensible public-data + repeated field audit + owner survey fallback.

## 10. References and access date

All web sources checked 16 December 2026.

1. Ministry of Power, Government of India. (17 September 2024). *Guidelines for Installation and Operation of Electric Vehicle Charging Infrastructure-2024*. https://powermin.gov.in/static/uploads/2025/08/5804f7f17e764f9ba1951183379b8e31.pdf
2. Open Charge Alliance. *OCPP 2.0.1 specification — Introduction and terminology*. https://ocpp-spec.org/docs/ocpp_2_0/introduction/intro/
3. Open Charge Alliance. *OCPP 2.0 basic implementation*. https://ocpp-spec.org/docs/ocpp_2_0/introduction/basic-implementation/
4. Open Charge Alliance. *OCPP 2.0.1 architecture and topology*. https://ocpp-spec.org/docs/category/architecture-and-topology/
5. Open Charge Alliance. *OCPP 1.6 JSON schemas*. https://ocpp-spec.org/schemas/v1.6/
6. Open Charge Alliance. (10 February 2025). *Signed Meter Values in OCPP*, Application Note v1.0. https://openchargealliance.org/wp-content/uploads/2025/02/signed_meter_values-v10.pdf
7. EVRoaming Foundation. *OCPI overview*. https://evroaming.org/ocpi/
8. EVRoaming Foundation. *OCPI downloads and version information*. https://evroaming.org/ocpi-downloads/
9. Bureau of Energy Efficiency. *E-Mobility: regulations, guidelines and public charging station data*. https://www.beeindia.gov.in/show_content.php?lang=1&level=2&lid=67&ls_id=345

---
**Batch status:** Technical/data-model review complete. This batch does not include operator-specific implementation verification or actual access to CSMS/OCPI data; those are Batch 4 tasks.
