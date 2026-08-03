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
