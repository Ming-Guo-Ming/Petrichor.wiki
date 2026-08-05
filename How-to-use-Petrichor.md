## 1. Install Python dependencies

Python 3.10 or later is recommended.

```bash
conda create -n petrichor python=3.10 -y
conda activate petrichor
python -m pip install numpy pandas matplotlib scipy beautifulsoup4
```

For ERA5-Land:

```bash
python -m pip install "cdsapi>=0.7.7" xarray netcdf4
```

## 2. Prepare the project directory

```text
petrichor/
├── README.md
├── src/
├── input/
│   └── USA011/
│       ├── USA011.json
│       ├── USA011.csv
│       └── USA011_calibration.csv
│       └── USA011_AGB.csv(optional)
├── cache/
└── output/
```

Add `USA011_AGB.csv` only when an AGB series exists.

## 3. Run petrichor (one site)

To run the code you need only 2 things: (i) Input file from the CRNS, and (ii) a list of metadata variables. For information on the format and requirements of these please go to the wiki pages [Input file](https://github.com/Passionfruit-ming/Petrichor.wiki.git) and [Metadata](https://github.com/Passionfruit-ming/Petrichor.wiki.git) respectively. To then process and visualise your data simply open terminal and type:

Open a terminal in the project root and run:

```bash
python -m src.main --site input/USA011/USA011.json
```
**Note:** If you don't provide calibration file, you have to enter the `N0` in the metadate file otherwise petrichor can't calculate `SM`.
## 4. Run petrichor (all sites)

All sites need at least one input file and one metadata file.

```bash
python -m src.main --site-dir input
```

Batch mode reports successes, failures, and sites still missing `N0`. A site failure does not automatically delete its output directory.

## 5. Review the run

At minimum:

1. read every terminal warning;
2. open `output/USA011/logs/site_summary.txt`;
3. inspect `output/USA011/figures/quicklook.png`;
4. check `QC_OK` and the four QC flags;
5. inspect ERA5 fill flags and long gaps;
6. check whether `SM` frequently equals 0 or `sm_max`;
7. preserve the JSON, code version, and run date used for analysis.