## Introduction

High-energy primary cosmic rays interact with atoms in the atmosphere and generate cascades of secondary particles, including neutrons. Near the land surface, fast and epithermal neutrons interact with the atmosphere, soil, vegetation, and other materials. Hydrogen is particularly effective at moderating neutrons because its nucleus has a similar mass to a neutron.

In most mineral soils, changing soil water is a major source of changing hydrogen. Wetter conditions therefore generally produce fewer detected fast/epithermal neutrons, while drier conditions generally produce more. This inverse relationship is the basis of CRNS soil-moisture estimation.

The sensor also responds to hydrogen outside liquid soil water—including atmospheric water vapour, lattice water, soil organic matter, snow, surface water, and vegetation. Neutron counts also change with atmospheric pressure and incoming cosmic-ray intensity. These effects explain why raw counts cannot be converted directly to soil moisture without correction and calibration.

## Applications of CRNS

CRNS is used in areas including:

- continuous field-scale soil-moisture monitoring;
- validation of satellite soil-moisture products;
- hydrological and land-surface model evaluation;
- drought, rainfall, and infiltration studies;
- irrigation monitoring and agricultural water management;
- catchment and ecosystem studies;
- snow-water-equivalent research;
- spatial surveys using mobile CRNS instruments;
- investigation of vegetation and biomass effects.

The measurement footprint and effective depth are not fixed. They depend on atmospheric and environmental conditions, especially water content. CRNS should therefore be interpreted as a weighted spatial measurement rather than the soil moisture at one point or one permanent depth.

## From neutron counts to soil moisture

The high-level transformation is:

```text
Raw neutron counts
        ↓
Hourly preparation and optional NET normalisation
        ↓
Pressure correction
        ↓
Atmospheric-humidity correction
        ↓
Incoming-neutron-intensity correction
        ↓
Dynamic Above-Ground Biomass (AGB) correction (when AGB is available)
        ↓
Corrected neutron count N
        ↓
Site-specific N0 calibration or reuse
        ↓
Neutron-to-soil-moisture transfer function
        ↓
QC, uncertainty, smoothing, and effective depth
```

Petrichor applies four correction components:

1. **Pressure correction** — removes changes in detected neutrons caused by changing atmospheric mass above the site.
2. **Humidity correction** — accounts for neutron moderation by atmospheric water vapour.
3. **Incoming-intensity correction** — removes temporal changes in the cosmic-ray neutron background, using an NMDB reference monitor and a site-location adjustment.
4. **AGB correction** — accounts for neutron moderation by above-ground biomass when a valid AGB series is supplied.

The corrected counts are related to soil moisture through a nonlinear transfer function containing the site-specific `N0` parameter and soil parameters such as bulk density, lattice water, and soil organic carbon.

## Existing CRNS processing tools

Petrichor builds on scientific methods developed by the wider CRNS community. Important existing resources include the COSMOS/COSMOS-Europe processing approaches, the open-source **crspy** package, **crspy-lite**.

Petrichor does not claim that earlier tools are scientifically inadequate. Its focus is a compact, per-site, beginner-readable workflow that combines preprocessing, gap filling, correction, calibration, QC, export, and visualisation in one place.