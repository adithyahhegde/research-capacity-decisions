# Batch 1 — Reproducible acquisition and validation checklist

This is a local execution recipe. It does not claim the source files were downloaded during this research run.

## Suggested local environment

```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install pandas pyarrow openpyxl requests beautifulsoup4 pdfplumber tabula-py geopandas shapely pyproj
```

Java may be required for tabula-py. If PDF tables are poorly structured, test Camelot or use pdfplumber plus manual verification.

## Download/record

For each source, create a manifest with:
- source_url
- retrieval_timestamp_utc
- publisher
- title
- publication_or_reference_date
- local_filename
- file_size_bytes
- sha256
- licence/terms
- format
- notes

Do not commit source files until licence/redistribution permission is clear.

## VAHAN-derived Karnataka CSV checks

1. Download the CSV from https://dataful.in/datasets/20379/ or reproduce a VAHAN public dashboard extract.
2. Confirm the file has the ten catalogue fields: year, month, state, rto, rto_code, maker, fuel, value, unit, note.
3. Confirm observed row count against catalogue's 1,094,886, allowing for refresh/version differences.
4. Check nulls, negative values, duplicate rows and duplicate keys.
5. Inspect fuel labels; separately report BEV and strong hybrid EV. Do not combine without justification.
6. Identify TOTAL rows and ensure aggregation does not double count maker-level records.
7. Validate annual totals against VAHAN dashboard for selected years and RTOs.
8. Keep current-year partial period separate from complete historical years.

## BEE inventory checks

1. Download official PDF from BEE E-Mobility page: https://www.beeindia.gov.in/show_content.php?lang=1&level=2&lid=67&ls_id=345
2. Save original PDF and SHA-256.
3. Extract all tables; manually reconcile page breaks and repeated headers.
4. Confirm what one row represents (site, EVSE or connector).
5. Normalize state/district/operator names.
6. Check coordinate presence, numeric ranges, swapped latitude/longitude, duplicates and points outside India.
7. Geocode only as a separate derived field; never overwrite published coordinates.
8. Filter Greater Bengaluru only after study boundary is fixed.

## CEA monthly reports

1. Use official archive: https://www.cea.nic.in/reports/dashboardView?headingId=107&lang=en&source=archive&subHeadingId=1003&subSubHeadingId=10015&title=Electric+Vehicle+Charging+Station+%2F+Power+Consumption
2. Download available PDF/Excel files for the intended period.
3. Make a month-coverage table and flag missing months.
4. Preserve DISCOM names and original units; create a normalized copy separately.
5. Record whether data are actual, provisional, revised or incomplete.
6. Cross-check annual aggregates against CEA Annual Report 2025–26.

## BESCOM CSV

1. Open https://www.data.opencity.in/dataset/bescom-ev-consumption-data
2. Retrieve the CSV resource URL through the CKAN resource listing/API.
3. Confirm upstream attribution and licence.
4. Inspect whether observations are annual, financial-year, station-level or aggregate.
5. Document that BESCOM territory includes areas outside Greater Bengaluru.

## Common validation code (after files are acquired)

```python
import hashlib
from pathlib import Path
import pandas as pd

def sha256(path):
    h = hashlib.sha256()
    with open(path, "rb") as f:
        for chunk in iter(lambda: f.read(1024 * 1024), b""):
            h.update(chunk)
    return h.hexdigest()

def inspect_csv(path, key_columns=None):
    df = pd.read_csv(path)
    print("file:", path)
    print("sha256:", sha256(path))
    print("shape:", df.shape)
    print("columns:", list(df.columns))
    print("null_pct:")
    print((df.isna().mean() * 100).round(2).to_string())
    if key_columns:
        print("duplicate_key_rows:", int(df.duplicated(key_columns).sum()))
    print("exact_duplicate_rows:", int(df.duplicated().sum()))
    return df

# Example:
# registrations = inspect_csv("karnataka_vahan.csv",
#     ["year", "month", "rto_code", "maker", "fuel"])
```

This code is a starting validation utility, not a substitute for checking TOTAL rows, source-specific definitions or temporal revisions.
