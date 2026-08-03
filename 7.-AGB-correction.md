Petrichor performs a **dynamic** AGB correction rather than assuming one biomass value for the entire record.

If the main input is:

```text
USA011.csv
```

the automatically discovered AGB file must be:

```text
USA011_AGB.csv
```

It must be stored next to the input CSV and contain:

```csv
DATE,AGB_KGM2
03/06/2016,0.001510
10/06/2016,0.006862
16/06/2016,0.040306
```

| Column | Unit / format | Required? | Description |
|---|---|---|---|
| `DATE` | date | Yes | Date of biomass measurement. Day-first or ISO date is recommended. |
| `AGB_KGM2` | kg m⁻² | Yes | Dry above-ground biomass mass per ground area used by the correction factor. Must be non-negative. |

Petrichor uses step interpolation: a measured AGB value is carried forward and held constant until the next measurement. Rows before the first measurement have unknown AGB and receive no biomass correction. `AGB_CORRECTION_APPLIED` records whether the correction was available for each row.

If no correctly named AGB file is present, Petrichor skips the correction and continues. The USA011 example currently illustrates a site without an external AGB file; an AGB example can be supplied separately to demonstrate dynamic correction.