## 1. What is Petrichor?

Petrichor is a command-line CRNS processing tool written in Python. One JSON file describes one site. The program reads the site time series and optional calibration/biomass data, constructs a continuous hourly dataset, applies corrections, calibrates or reuses `N0`, calculates soil moisture and sensing-depth products, and writes results under a site-specific output folder.

Petrichor is not a sensor-data archive and does not replace expert knowledge of the station. It is a processing framework: the user remains responsible for input quality, units, metadata, calibration design, and scientific interpretation.

## 2. Why use Petrichor?

- **Consistent processing:** the same code path can be used for many stations.
- **Beginner-oriented setup:** each site is controlled by one readable JSON file.
- **Traceability:** correction factors, QC flags, parameters, and run metadata are exported.
- **Automatic parameter handling:** missing `rc`, `beta_B`, `p0_ref`, `N0`, and `sm_max` can be calculated when the required information exists.
- **Meteorological gap filling:** missing pressure, temperature, and relative humidity can be filled from ERA5-Land.
- **Caching:** downloaded NMDB and ERA5-Land data can be reused.
- **Batch mode:** a directory containing many sites can be processed with one command.
- **Diagnostics:** tables, summaries, uncertainty values, and plots support review rather than presenting only a final soil-moisture series.

## 3. What can Petrichor do?

Petrichor currently supports:

- timestamp parsing and hourly aggregation;
- construction of a continuous hourly time axis;
- live-time normalisation using `NET` when available;
- missing-value replacement and relative-humidity screening;
- ERA5-Land meteorological gap filling;
- pressure correction;
- atmospheric-water-vapour correction;
- incoming-neutron-intensity correction using NMDB;
- dynamic AGB correction from a separate time series;
- site-specific `N0` calibration from one or more sampling dates;
- Desilets or Köhli-style neutron-to-soil-moisture transfer functions;
- automated QC and uncertainty estimation;
- rolling soil-moisture smoothing;
- effective sensing-depth estimates (`D86`);
- full, daily, monthly, and yearly outputs;
- diagnostic figures and a site summary report.