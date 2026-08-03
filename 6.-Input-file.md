## What is the input file?

The main input CSV contains the CRNS instrument time series and local meteorological observations. A standard site folder should contain only one ordinary main CSV so Petrichor can discover it unambiguously.

Example filename:

```text
USA011.csv
```

Example header:

```csv
TIMESTAMP,N,PA_1,TA_1,RH_1,PREC,BATT
2010-06-02 17:12:00,2502,899.0,-999,-999,-999,13.8
```

## Input columns

Required columns are listed first. The exact `required_vars` in the JSON controls the final check.

| Column | Unit | Requirement | Description |
|---|---|---|---|
| `TIMESTAMP` | / | Required | Fixed time-column name. Preferred format is `DD/MM/YYYY HH:MM`; common ISO formats are also parsed. |
| `N` | counts | Required | Raw neutron counts. If multiple records fall in one hour, they are summed. |
| `PA_1` | hPa | Required after gap filling | Primary pressure. Hourly values are averaged. ERA5-Land can fill missing values. |
| `TA_1` | °C | Required after gap filling | Primary air temperature. Hourly values are averaged. ERA5-Land can fill missing values. |
| `RH_1` | % | Required after gap filling unless humidity alternative applies | Primary relative humidity. Values outside 0–100% are treated as missing. ERA5-Land can fill gaps. |
| `PREC` | dataset-defined, normally mm per interval | Required if listed in `required_vars` | Precipitation. Petrichor does not currently fill precipitation from ERA5-Land. Document accumulation meaning. |
| `BATT` | V | Required if listed; recommended | Battery voltage. Values below 10 V trigger `QC_FLAG4`. |
| `NET` | s | Optional | Detector live time. `N` and `NET` are summed hourly; valid totals are scaled to counts per hour. |
| `PA_2` | hPa | Optional | Secondary pressure observation. |
| `TA_2` | °C | Optional | Secondary temperature observation. |
| `AH_1` | g m⁻³ | Optional | Absolute humidity. Takes priority in humidity correction when present. |
| `RH_2` | % | Optional | Secondary relative humidity. |
| Other numeric columns | / | Optional | Usually aggregated by hourly mean and retained where appropriate. |

## How Petrichor standardises the input

1. Values listed in `missing_value` are replaced with missing data.
2. Timestamps are parsed; unparseable rows are dropped with a warning.
3. Timestamps are floored to the start of the hour. For example, `17:12` becomes `17:00`.
4. Within each hour, `N`, `NET`, and `MOD` are summed.
5. Pressure, temperature, relative humidity, battery voltage, and other numeric observations are generally averaged.
6. A continuous hourly axis is created between the first and last valid timestamps.
7. If `N` and `NET` exist, Petrichor calculates counts per hour for intervals meeting `net_min_seconds`.
8. Relative humidity outside 0–100% becomes missing.
9. If ERA5-Land gap filling is enabled, missing pressure, temperature, and relative humidity are filled only on rows with valid neutron data. Observations are never overwritten.

## ERA5-Land note

Every user who needs a new ERA5-Land download must register for their own ECMWF/Copernicus Climate Data Store account, accept the dataset terms, install `cdsapi`, and save their token as `$HOME/.cdsapirc`. See the official setup page: <https://ecds.ecmwf.int/how-to-api>.

Never upload a real `.cdsapirc` or API token to GitHub. Matching downloads are cached under `cache/` and reused.

The final repository should link here to the published USA011 example input file.