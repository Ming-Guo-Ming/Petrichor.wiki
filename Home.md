Welcome to the Petrichor wiki!
## introduction
Petrichor is a Python tool for converting **Cosmic-Ray Neutron Sensor (CRNS)** observations into corrected neutron counts and field-scale soil-moisture estimates. It provides one reproducible workflow for preparing time-series data, applying environmental corrections, calibrating the site-specific parameter `N0`, calculating soil moisture and uncertainty, performing quality control, and exporting tables, metadata, reports, and figures.

> **Development status:** Petrichor is under active development. Bugs and scientific or software limitations may remain. Users must inspect warnings, configuration values, quality-control results, and diagnostic outputs before using the results in research or operational decisions.

![Python](https://img.shields.io/badge/python-3.10%2B-blue.svg)
![Status](https://img.shields.io/badge/status-active%20development-orange.svg)
![Contributions](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)

## Motivation

Soil moisture affects runoff, evapotranspiration, vegetation, drought, flood generation, agriculture, and land–atmosphere exchange. Conventional in-situ probes can provide frequent observations but represent only a small volume of soil. Satellite products cover large regions but often have coarser spatial or temporal resolution and require ground validation.

CRNS occupies an important intermediate scale. A stationary sensor is passive and non-invasive and responds to hydrogen within a footprint extending tens to hundreds of metres, with a sensing depth that changes with water content. It therefore provides an area-integrated observation rather than a point measurement. CRNS has been used for soil-moisture monitoring, drought and irrigation studies, hydrological modelling, snow-water estimation, biomass research, and satellite/model evaluation.

Existing tools and networks—including COSMOS processing workflows, crspy, crspy-lite, and other research software—have made major contributions to the community. However, a new user can still face a complicated chain of metadata preparation, correction choices, calibration files, external services, and output interpretation. Different networks may also process similar measurements differently.

Petrichor is designed to make that workflow easier to follow without hiding the scientific steps. Its main aims are to:

- process different stations through a consistent workflow;
- use a simple per-site JSON configuration;
- discover clearly named input, calibration, and AGB files;
- calculate missing site parameters when adequate information is available;
- preserve intermediate correction factors and QC flags;
- provide human-readable and machine-readable outputs;
- support beginners while remaining transparent enough for scientific review.