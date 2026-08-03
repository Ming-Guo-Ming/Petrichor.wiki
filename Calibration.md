## What is N0?

`N0` is a site- and detector-specific calibration parameter in the neutron-to-soil-moisture transfer function. It represents a reference count rate associated with dry-soil conditions under the reference correction state. It is not a directly observed hourly value and is not expected to be transferable unchanged between instruments or sites.

## Why is N0 required?

The relationship between corrected neutron counts and soil water is nonlinear. `N0` scales that relationship for the local detector and site. An unsuitable `N0` can bias the entire soil-moisture series and cause values to be repeatedly clipped at zero or `sm_max`.

## How Petrichor calculates N0

When JSON `N0` is null, Petrichor:

1. reads all calibration sampling dates from one calibration CSV;
2. calculates depth- and distance-weighted soil moisture for each usable date;
3. extracts corrected neutron counts over the configured calibration time window, falling back to the usable day when necessary;
4. evaluates candidate integer `N0` values from 1 to 10,000;
5. calculates predicted soil moisture for each candidate and calibration day;
6. selects the integer `N0` that minimises the summed absolute error;
7. writes `N0` back to the site JSON and produces a relative-error plot.

Multiple calibration dates belong in the same CSV. Do not create one JSON or one calibration file per date.

## Calibration CSV

Recommended filenames:

```text
USA011_calibration.csv
USA011_calib.csv
```

The filename must contain `calib` or `calibration` so automatic discovery can distinguish it from the main input CSV.

| Column | Unit / format | Required? | Description |
|---|---|---|---|
| `DATE` | date or datetime | Yes | Sampling date. Day-first formats are recommended. Several dates may appear in one file. |
| `DIST` | m | Yes | Horizontal distance from the detector to the sampling profile. |
| `DEPTH_AVG` | cm | Yes | Representative midpoint depth of the sample layer. |
| `SWV` | m³ m⁻³ preferred; percent accepted | Yes | Sample volumetric water content. Petrichor divides by 100 when the daily median indicates percentage input. Decimal input is less ambiguous. |
| `PROFILE` | integer ID | Yes | Groups depths belonging to the same horizontal profile. |


Example:

```csv
DATE,PROFILE,DIST,DEPTH_AVG,SWV
10/10/2010,3,35.0,2.5,4.80
10/10/2010,3,35.0,7.5,5.43
10/10/2010,3,35.0,12.5,6.22
```

In this example, `SWV` is expressed as percent and is converted internally. A decimal representation such as `0.048` is preferred for new datasets.
