## 1. Install Python dependencies

Python 3.10 or later is recommended.

```bash
conda create -n petrichor python=3.10 -y
conda activate petrichor
python -m pip install numpy pandas matplotlib scipy beautifulsoup4 timezonefinder
```

For ERA5-Land:

```bash
python -m pip install "cdsapi>=0.7.7" xarray netcdf4
```

## 2. Prepare the project directory

```text
petrichor/
├── src/(All code)
├── input/
    └── USA011/
        ├── USA011.json
        ├── USA011.csv
        └── USA011_calibration.csv
        └── USA011_AGB.csv(optional)
```
Petrichor will take care of the rest.

## 3. Run petrichor (one site)

To run the code you need only 2 things: (i) Input file from the CRNS, and (ii) a list of metadata variables. For information on the format and requirements of these please go to the wiki pages [Input file](https://github.com/Ming-Guo-Ming/Petrichor/wiki/5.-Input-file#example) and [Metadata](https://github.com/Ming-Guo-Ming/Petrichor/wiki/3.-Metadata#metadata-example) respectively. To then process and visualise your data simply open terminal and type:

Open a terminal in the project root and run:

```bash
python -m src.main --site input/USA011/USA011.json
```
**Note:** If you don't provide [calibration file](https://github.com/Ming-Guo-Ming/Petrichor/wiki/4.-Calibration#example), you have to enter the `N0` in the metadate file otherwise petrichor can't calculate `SM`.
## 4. Run petrichor (all sites)

All sites need at least one input file and one metadata file.

```bash
python -m src.main --site-dir input
```

Batch mode reports successes, failures, and sites still missing `N0`. A site failure does not automatically delete its output directory.

## 5. Review the run

At minimum:

1. read every terminal warning;
2. open `output/USA011/logs/site_summary.txt`;
3. inspect `output/USA011/figures/quicklook.png`;
4. check `QC_OK` and the four QC flags;
5. inspect ERA5 fill flags and long gaps;
6. check whether `SM` frequently equals 0 or `sm_max`;
7. preserve the JSON, code version, and run date used for analysis.

## Additionally: Configuring ERA5-Land gap filling

Petrichor can use ERA5-Land to fill missing hourly air pressure, air temperature, and relative humidity. It fills only missing values on rows containing a valid neutron count; existing meteorological observations are never overwritten. Precipitation is not filled from ERA5-Land.

### 1. Create your own Climate Data Store account

Each user who needs to download new ERA5-Land data must use their own ECMWF/Copernicus Climate Data Store (CDS) account and Personal Access Token. Petrichor does not include a shared API key.

1. Register or sign in to the [Climate Data Store](https://cds.climate.copernicus.eu/).
2. Open the ERA5-Land dataset pages used by Petrichor and accept their Terms of Use. The preferred backend uses `reanalysis-era5-land-timeseries`; the fallback uses `reanalysis-era5-land`.
3. Open the official [CDS API setup page](https://ecds.ecmwf.int/how-to-api) while signed in.
4. Copy the two configuration lines shown for your account. They contain the API URL and your personal token.

Dataset terms must be accepted manually by each user. An otherwise correct token may still receive an authorisation error if the applicable terms have not been accepted.

### 2. Create `.cdsapirc`

On macOS or Linux, create a file named `.cdsapirc` in your home directory (not your project directory):

```text
$HOME/.cdsapirc
```

On Windows, create it at:

```text
%USERPROFILE%\.cdsapirc
```

Paste the two lines supplied by the official CDS API setup page. The current format is similar to the following placeholder example:

```yaml
url: https://ecds.ecmwf.int/api
key: YOUR-PERSONAL-ACCESS-TOKEN
```

Copy the values displayed in your own CDS account rather than copying credentials from this README. The `.cdsapirc` file belongs in the user's home directory, not in the Petrichor project directory.

Never commit `.cdsapirc`, a Personal Access Token, or any other credential to GitHub. If a real token is exposed, revoke or replace it through the CDS account immediately.

### 3. Install the required packages

Activate the Python environment used for Petrichor and install:

```bash
python -m pip install "cdsapi>=0.7.7" xarray netcdf4
```

`cdsapi` submits and downloads CDS requests. `xarray` and `netcdf4` are needed when Petrichor reads NetCDF responses, including the monthly fallback backend.

To check that Python can find both the package and the credential file, run:

```bash
python -c "import cdsapi; cdsapi.Client(); print('CDS API configuration found')"
```

This confirms local configuration. A real download can still fail if dataset terms have not been accepted, the token has expired, the network blocks CDS, or the CDS service is unavailable.

### 4. Configure the site JSON

Replace the example coordinates, timezone, and site ID with values for the actual station.

For normal use, the recommended combination is:

```json
"era5_land_gapfill": true,
"era5_land_backend": "timeseries",
"era5_land_strict": false
```

Use `era5_land_strict: true` when a completed run must guarantee that requested meteorological gaps were successfully filled, for example in a controlled production workflow.

### 5. What Petrichor downloads and fills

Petrichor examines hourly rows that have a valid neutron count and requests only the variables needed for the missing meteorological fields:

| Petrichor field | ERA5-Land source | Conversion |
|---|---|---|
| `PA_1` | Surface pressure | Pa converted to hPa |
| `TA_1` | 2 m temperature | K converted to °C |
| `RH_1` | 2 m temperature and 2 m dew-point temperature | Relative humidity calculated in %, limited to 0–100 |
| `AH_1` | 2 m temperature and 2 m dew-point temperature | Absolute humidity calculated in g m⁻³; filled only when `AH_1` is listed in `required_vars` under the current default settings |

The target column names above are the defaults. If the code configuration uses alternative `pressure_col`, `temp_col`, `rh_col`, or `ah_col` names, ERA5-Land values are written to those configured columns instead.

ERA5-Land is not used when there are no meteorological gaps on rows with neutron data. Rows without a neutron count are not filled. Existing station observations are retained even when an ERA5 value is available.

### 6. Cache behaviour

Downloaded data are saved below `project.cache_dir`:

```text
cache/
├── era5_land_timeseries/
└── era5_land/
```

The first directory stores preferred point time-series downloads. The second stores monthly NetCDF fallback files. A matching cached file is reused on later runs, so another API request is not submitted.

The cache may be excluded from a small GitHub example because it can become large. Users with no API access can process a site only when all required meteorological observations are already present or when the exact required ERA5-Land cache files have been supplied separately. Do not distribute downloaded data without first checking the applicable Copernicus licence and terms.

### 7. Check whether filling worked

During processing, the terminal reports the number of values filled, for example:

```text
[ERA5] Gap-filled meteorological data from ERA5-Land: PA_1=12, TA_1=8, RH_1=8
```

Inspect `timeseries_full.csv` after the run. Petrichor adds Boolean provenance columns such as:

```text
ERA5_FILLED_PA_1
ERA5_FILLED_TA_1
ERA5_FILLED_RH_1
ERA5_FILLED_AH_1
```

`True` means that Petrichor inserted an ERA5-Land value in that row. `False` means that the value was observed, remained missing, or was not eligible for filling. Always review long filled periods and compare ERA5-Land values with nearby station observations before scientific analysis.

### 8. Common problems

| Message or symptom | Likely cause and action |
|---|---|
| `cdsapi is not installed` | Install `cdsapi` in the same Python environment used to run Petrichor. |
| Missing or invalid credentials | Confirm that `.cdsapirc` is in the current user's home directory and copy fresh values from the official API setup page. |
| `401 Unauthorized` or `403 Forbidden` | Sign in to CDS, verify the Personal Access Token, and accept the Terms of Use for both ERA5-Land datasets used by the selected/fallback backends. |
| `site_latitude is required` or `site_longitude is required` | Add valid decimal coordinates to the site JSON. |
| Data appear shifted by one or more hours | Correct `site.timezone`. Prefer an IANA timezone for locations affected by daylight-saving time. |
| Time-series backend fails and monthly downloads begin | This is the intended fallback when `era5_land_strict` is `false`. Read the preceding warning to identify the original failure. |
| No download occurs | There may be no eligible meteorological gap, no valid neutron count at the missing hours, or a matching file may already exist in the cache. |
| Some values remain missing | ERA5 returned no matching value, the local timestamp could not be matched, the row had no neutron count, or the request failed while non-strict mode allowed processing to continue. |