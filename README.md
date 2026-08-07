# Spider Circadian Rhythm Project

Analysis of locomotor activity data from *Metazygia* spiders to characterize their circadian (free-running) rhythms under different lighting conditions. This work supported the poster "Modeling Spider Circadian Rhythms through Gene Expression," presented at the Society for Neuroscience (SFN).

## Background

Spiders were housed individually in a locomotor activity monitor system (each monitor tracking up to 32 spiders) and recorded at one-minute resolution across two lighting regimes:

- **LD** – a standard light/dark cycle
- **DD** – constant darkness, used to reveal the spiders' endogenous ("free-running") circadian period

For each spider, activity counts were logged alongside a `lights` on/off indicator, which the analysis uses to identify subjective day and night.

## What's in this repo

| File | Purpose |
| --- | --- |
| `raster_and_helper_functions.ipynb` | Core helper functions: trimming data to whole days, building a `Date_Time` index, and `spiderraster()`, which plots a per-day raster (actogram) of one spider's activity with shaded dark periods. |
| `raster_plots_v1.ipynb`, `Other Spider Rasters.ipynb` | Notebooks applying the raster-plotting functions to individual spiders' data. |
| `period_estimation_astropy_scratch.ipynb`, `period_estimation_astropy_scratch_v2.ipynb` | Exploratory notebooks estimating free-running period using `astropy`'s Lomb-Scargle implementation and `scipy.signal.argrelextrema`. |
| `free_running_period_and_subjective_day_barplots.ipynb` | Estimates each spider's free-running period under LD and DD using a Lomb-Scargle periodogram (`gatspy`), searching for the best-fit period between 18–36 hours; also compares activity across subjective days. |
| `Raster Plots/` | Output figures — raster plots and average subjective activity graphs (LD/DD) — per spider. |
| `Toporikova-SFN Poster.pdf` | Conference poster summarizing the project. |
| `Modeling Spider Circadian Rhythms through Gene Expression*.pptx` | Related presentation slides. |
| `.Rhistory` | Leftover R console history (not part of the analysis pipeline). |

## Methods

1. **Preprocessing** – raw monitor exports (CSV, not included in this repo) are trimmed to whole 24-hour days and indexed by timestamp.
2. **Raster plots (actograms)** – `spiderraster()` plots each spider's minute-by-minute activity across days, shading intervals when lights were off, with the y-axis capped at mean + 3 standard deviations to control for outlier activity spikes.
3. **Period estimation** – a Lomb-Scargle periodogram (`gatspy.periodic.LombScargleFast`) is fit to each spider's activity trace (separately for LD and DD segments) to estimate the dominant circadian period, constrained to a physiologically plausible 18–36 hour range.
4. **Stationarity checks** – Augmented Dickey-Fuller, KPSS, and Phillips-Perron tests are used to assess whether activity time series show rhythmic (non-stationary) structure.

## Requirements

```
python >= 3.8
pandas
numpy
matplotlib
Pillow
gatspy
statsmodels
```

Install with:

```bash
pip install pandas numpy matplotlib Pillow gatspy statsmodels
```

## Usage

1. Place the monitor CSV export(s) (e.g. `Metazygia monitor 1.csv`, `Metazygia monitor 1_DD.csv`) in the repo root.
2. Run `raster_and_helper_functions.ipynb` first to load the helper functions.
3. Run the notebook corresponding to the analysis you want (raster plots, period estimation, subjective-day comparisons). Output figures are saved as `.jpg`/`.png` files (see `Raster Plots/` for examples).

## Notes

- Raw activity CSVs are not included in this repository.
- Notebooks were developed iteratively for exploratory analysis rather than as a packaged pipeline; expect some hard-coded spider/column names (e.g. `Monitor 1 Spider 21`) that will need updating for new data.
