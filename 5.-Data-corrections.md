Raw neutron counts respond to more than soil water. Petrichor applies the following corrections sequentially.

## 1. Pressure correction

Higher atmospheric pressure places more mass above the detector and attenuates the neutron flux. Petrichor normalises counts to reference pressure `p0_ref`:

```math
f_p = \exp[\beta_B(P-p_0)]
```

```math
N_p = N_{raw}f_p
```

where `P` is `PA_1` in hPa, `p0_ref` is the reference pressure, and `beta_B` is the barometric coefficient in hPa⁻¹.

## 2. Atmospheric-humidity correction

Atmospheric water vapour moderates neutrons before they reach the detector. Petrichor uses absolute humidity directly from `AH_1` when available; otherwise it derives it from dew point or `TA_1` and `RH_1`.

```math
f_h = 1 + 0.0054(\rho_v-\rho_{v0})
```

```math
N_h = N_p f_h
```

where `ρv` is absolute humidity and `rhov0_ref` is the reference absolute humidity, both in g m⁻³. See Rosolem et al. (2013).

## 3. Incoming-neutron-intensity correction

The incoming cosmic-ray flux changes with solar activity and other temporal effects. Petrichor aligns the site series with hourly NMDB monitor data and corrects it using the selected method.

For `mcjannet2023`:

```math
r = N_m/N_{m,ref}
```

```math
f_i = \frac{1}{\tau r + 1-\tau}
```

```math
N_i = N_h f_i
```

where `Nm` is the current monitor count, `Nm,ref` is `jung_ref`, and `τ` is a location factor based on atmospheric depth and cutoff rigidity. See McJannet and Desilets (2023). Petrichor also implements the Hawdon et al. (2014) approach.

## 4. Above-ground-biomass correction

Hydrogen in vegetation moderates neutrons and can look like additional water if it is ignored. When a valid AGB series exists, Petrichor applies a time-varying factor:

```math
f_v = \frac{1}{1-0.009\,AGB}
```

```math
N_{corr} = N_i f_v
```

where `AGB` is in kg m⁻². Rows without an available AGB value keep a neutral factor of 1 and are marked as not corrected.

The complete implemented chain is therefore:

```math
N_{corr} = N_{raw}\,f_p\,f_h\,f_i\,f_v
```

Correction details and assumptions should be checked against the cited literature, especially when applying Petrichor outside the conditions for which these equations were developed.