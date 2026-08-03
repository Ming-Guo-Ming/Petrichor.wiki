## Metadata example

The JSON file is the central description of a Petrichor run. The example below uses **USA011 — Santa Rita Creosote**.

```json
{
  "project": {
    "output_dir": "output",
    "cache_dir": "cache"
  },
  "site": {
    "site_id": "USA011",
    "country": "USA",
    "timezone": -7.0
  },
  "config": {
    "input_data_dir": ".",
    "calib_data_dir": ".",
    "data_source": "Local",
    "data_url": "",
    "intensity_method": "mcjannet2023",
    "missing_value": [-999, -99, "NA", "N/A", ""],
    "net_min_seconds": 1800,
    "nmdb_station": "JUNG",
    "a0": 0.0808,
    "a1": 0.372,
    "a2": 0.115,
    "site_latitude": 31.9085,
    "site_longitude": -110.8394,
    "site_elevation": 989,
    "rc": 5.21,
    "beta_B": 0.00736,
    "p0_ref": 899.945,
    "jung_ref": 163.345,
    "rhov0_ref": 0,
    "N0": 2733,
    "bulk_density": 1.43,
    "sm_max": 0.4604,
    "lattice_water": 0.01,
    "soil_organic_carbon": 0.003,
    "smwindow": 12,
    "accuracy": 0.01,
    "calib_start_time": "09:00:00",
    "calib_end_time": "17:00:00",
    "era5_land_gapfill": true,
    "era5_land_backend": "timeseries",
    "era5_land_strict": false,
    "required_vars": [
      "TIMESTAMP", "N", "PA_1", "TA_1", "RH_1", "PREC", "BATT"
    ],
    "additional_vars": ["PA_2", "TA_2", "AH_1"]
  }
}
```

The numbers above belong to the example site. Do not copy them to another site without checking their source and units.

## Metadata fields

| Field | Unit / format | Required? | Description and behaviour when absent |
|---|---|---|---|
| `project.output_dir` | / | Optional | Output root. Defaults to `output` when absent. |
| `project.cache_dir` | / | Optional | Cache root for NMDB/ERA5. Defaults to `cache`. |
| `site.site_id` | / | Recommended | Unique site name and output-folder name. Falls back to JSON filename. |
| `site.country` | / | Optional | Used in reports and calibration figure naming. |
| `site.timezone` | / | Required for reliable ERA5 matching | Example `-7` or `America/Phoenix`. Missing values fall back to UTC. IANA names are preferred where daylight saving applies. |
| `config.input_data_dir` | / | Optional | Directory searched for the main CSV; `.` means the JSON directory. |
| `config.calib_data_dir` | / | Optional | Directory searched for calibration CSV; defaults to `.`. |
| `config.data_source` | `Local` / `url` | Recommended | Normal workflow is `Local`. URL mode requires `data_url`. |
| `config.data_url` | URL | Conditional | Only needed for URL input mode. Empty for local files. |
| `config.intensity_method` | / | Recommended | `mcjannet2023` is the recommended/current example; `hawdon2014` is also implemented. |
| `config.missing_value` | / | Optional | Values converted to missing. Default behaviour recognises common sentinels; explicitly listing them is clearer. |
| `config.net_min_seconds` | s | Optional | Minimum valid `NET` for scaling to counts per hour; default 1800 s. |
| `config.nmdb_station` | / | Optional | Reference neutron monitor; default `JUNG`. Other monitors require correct reference metadata. |
| `config.a0` | dimensionless | Optional | Transfer-function coefficient; default 0.0808. |
| `config.a1` | dimensionless | Optional | Transfer-function coefficient; default 0.372. |
| `config.a2` | dimensionless | Optional | Transfer-function coefficient; default 0.115. |
| `config.site_latitude` | degrees | Required for automatic `rc`, ERA5, and McJannet correction | Must be between -90 and 90. |
| `config.site_longitude` | degrees | Required for automatic `rc` and ERA5 | Must use -180 to 180. |
| `config.site_elevation` | m a.s.l. | Required for pressure/intensity parameter calculations | Site elevation above sea level. |
| `config.rc` | GV | Optional if coordinates exist | Cutoff rigidity. Petrichor calculates and writes it when null and coordinates are available. |
| `config.beta_B` | hPa⁻¹ | Optional | Barometric coefficient. Calculated with `p0_ref` when possible. |
| `config.p0_ref` | hPa | Optional | Reference pressure. A calculated value is written with 3 decimal places. |
| `config.jung_ref` | monitor count baseline | Optional | Reference NMDB count. If missing, Petrichor may use the median of retrieved monitor data. |
| `config.rhov0_ref` | g m⁻³ | Recommended | Reference absolute humidity. If null, humidity correction is skipped. |
| `config.N0` | counts per hour | Conditional | Required for soil moisture. If null, calibration CSV and valid station/calibration data are required. Calculated `N0` is stored as an integer. |
| `config.bulk_density` | g cm⁻³ | Required for calibration, SM, uncertainty, and D86 | Must be >0 and <2.65. |
| `config.sm_max` | m³ m⁻³ | Optional | Upper SM bound. If null, calculated as `1 - bulk_density / 2.65` and stored to 4 decimals. |
| `config.lattice_water` | g g⁻¹ | Optional but scientifically important | Defaults to 0 if absent. Use measured/defensible site data. |
| `config.soil_organic_carbon` | g g⁻¹ | Optional but scientifically important | Defaults to 0; converted internally to a water equivalent using `0.556 × SOC`. |
| `config.smwindow` | hours | Optional | Soil-moisture rolling window; default 12 and must be a positive integer. |
| `config.accuracy` | fraction | Optional | Convergence target used in calibration weighting; default 0.01. |
| `config.calib_start_time` | `HH:MM:SS` | Optional | Start of calibration-day neutron averaging window; default 09:00:00. |
| `config.calib_end_time` | `HH:MM:SS` | Optional | End of calibration-day window; default 17:00:00. |
| `config.era5_land_gapfill` | / | Optional | Enables ERA5-Land gap filling; default behaviour is enabled. |
| `config.era5_land_backend` | / | Optional | `timeseries` is preferred; monthly NetCDF is the fallback. |
| `config.era5_land_strict` | / | Optional | `false` warns/falls back; `true` fails the site on an ERA5 error. |
| `config.required_vars` | / | Recommended | Columns that must exist after permissible gap filling. |
| `config.additional_vars` | / | Optional | Useful non-mandatory columns reported when present. |

Application-wide conventions such as one header row, `TIMESTAMP`, `N`, particle density 2.65 g cm⁻³, AGB coefficient, and smoothing behaviour are defined in `src/processing.py`, not in each site JSON.
