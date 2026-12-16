# Batch 1 — Core dataset dictionary

This dictionary records observed catalogue schema and the variables required for later inspection. “Observed” means visible in source metadata/preview; it does not imply raw-file validation.

## Karnataka VAHAN-derived registrations (Dataful dataset 20379)

| Field | Type | Meaning | Use / caution |
|---|---|---|---|
| year | integer | Registration calendar year | Historical years reported as at 31 Dec; current year as-of-date |
| month | string | Registration month | Normalize to month number/date |
| state | string | State | Karnataka |
| rto | string | RTO name | Labels can vary |
| rto_code | string | RTO code | Best geography key, subject to historical changes |
| maker | string | Manufacturer | High cardinality; standardize carefully |
| fuel | string | Fuel/propulsion label | Explicitly select BEV category; inspect hybrids |
| value | integer | Registration count | Check TOTAL rows before aggregation |
| unit | string | Unit label | Absolute number in catalogue |
| note | string | Additional note | Catalogue metadata says zero non-null values in field |

Catalogue-reported shape: 1,094,886 rows × 10 columns; 2014–2026; 67 RTOs; 2,037 makers; 30 fuel labels. Raw CSV duplicate/null statistics not independently inspected.

## BEE charging inventory

Official BEE page currently exposes a PDF listing dated 26 October 2025 (7.4 MB). Exact column names must be extracted from the file before final dictionary is frozen. Potential fields in third-party structured catalogue descriptions include operator, ownership, state, district, city/village, location name, coordinates, charger type/rating and connector information. Treat these as candidate fields only.

## CEA monthly public charging consumption

Exact monthly report columns must be transcribed from downloaded report files. At minimum capture:
- report_month
- DISCOM/utility name
- reporting geography/state if shown
- electricity consumption value
- unit
- whether submission is missing, revised or provisional
- report publication/revision date

Do not assume the annual-report aggregate is a station-level observation.

## BESCOM historical EV consumption

Exact CSV headers remain unverified. Candidate concepts in catalogue description:
- financial_year
- number_of_chargers
- electricity_units/consumption
- unit definition
- geographic scope / BESCOM jurisdiction

Do not rename fields until raw CSV is inspected.
