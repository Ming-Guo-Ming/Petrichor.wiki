Before converting neutron counts into soil moisture, Petrichor calculates the fully corrected neutron count using four correction factors:

```math
N_{corr} = N_{raw} \times F_{pressure} \times F_{humidity} \times F_{intensity} \times F_{AGB}
```

where `N_raw` is the measured neutron count after input preparation and, when applicable, live-time normalisation.

If no valid AGB file or AGB value is available, Petrichor uses `F_AGB = 1`, so the AGB factor does not change the neutron count.

The default Desilets-style transfer function implemented in Petrichor is:

```math
\theta = \rho_b\left[\frac{a_0}{N_{corr}/N_0-a_1}-a_2-\theta_{LW}-\theta_{WSOM}\right]
```

with:

```math
\theta_{WSOM} = 0.556\,SOC
```

| Symbol | Meaning |
|---|---|
| `θ` | Estimated volumetric soil moisture, m³ m⁻³ |
| `N` | Measured neutron count after input preparation and any applicable live-time normalisation |
| `Ncorr` | Fully corrected neutron count after applying all four correction factors |
| `Fpressure` | Atmospheric-pressure correction factor |
| `Fhumidity` | Atmospheric-water-vapour correction factor |
| `Fintensity` | Incoming cosmic-ray intensity correction factor |
| `FAGB` | Above-ground biomass correction factor |
| `N0` | Site-specific calibration parameter |
| `a0` | Transfer coefficient, default 0.0808 |
| `a1` | Transfer coefficient, default 0.372 |
| `a2` | Transfer coefficient, default 0.115 |
| `ρb` | Soil bulk density, g cm⁻³ |
| `θLW` | Lattice-water correction |
| `SOC` | Soil organic carbon |
| `θWSOM` | Water equivalent of soil organic matter |

Petrichor also contains a Köhli-style option selected through the internal `theta_method` setting. The default workflow uses `desilets`.

After conversion, soil moisture is limited to:

```math
0 \leq \theta \leq sm_{max}
```

When `sm_max` is missing:

```math
sm_{max} = 1 - \frac{\rho_b}{2.65}
```

The input parameters, calibration results, and clipping limits must still be scientifically reviewed. Frequent soil-moisture values of exactly 0 or `sm_max` may indicate problems involving site parameters, calibration, measurement units, correction factors, or input-data quality.