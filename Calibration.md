# Calibration

## What is calibration?

Calibration adapts the neutron-to-soil-moisture transfer function to a specific site and detector. It uses field soil samples collected on one or more calibration dates together with corrected neutron counts from the same periods.

Because soil properties, detector response, installation conditions, and local environmental characteristics vary between sites, a calibration obtained for one site or instrument should not be transferred unchanged to another.

## Why is calibration required?

The relationship between corrected neutron counts and soil water is nonlinear and site-specific. Without suitable calibration, the resulting soil-moisture series may be systematically biased and values may be repeatedly clipped at zero or `sm_max`.

Calibration ensures that neutron measurements are converted into soil-moisture estimates that are consistent with field observations at the monitored site.

## The role of N0

A key parameter determined during calibration is `N0`.

`N0` is a site- and detector-specific reference count rate associated with dry-soil conditions under the reference correction state. It is not a directly observed hourly value. Instead, it scales the neutron-to-soil-moisture transfer function so that its predictions agree with field calibration measurements.

Because `N0` depends on both the detector and the site, it is not expected to be transferable unchanged between instruments or locations.

## How Petrichor performs calibration

When `N0` in the site JSON is `null`, Petrichor:

1. Reads all calibration sampling dates from a single calibration CSV.
2. Calculates depth- and distance-weighted soil moisture for each usable date.
3. Extracts corrected neutron counts over the configured calibration time window, falling back to the usable day when necessary.
4. Evaluates candidate integer `N0` values from 1 to 10,000.
5. Calculates predicted soil moisture for every candidate and calibration date.
6. Selects the integer `N0` that minimises the summed absolute error.
7. Writes the selected `N0` back to the site JSON and produces a relative-error plot.

## Calibration data requirements

Multiple calibration dates should be included in the same calibration CSV. Do not create a separate site JSON or calibration file for each sampling date.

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
