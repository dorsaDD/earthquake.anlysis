# Earthquake Time-Series Analysis

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![ObsPy](https://img.shields.io/badge/ObsPy-Seismology-007D8A)
![Status](https://img.shields.io/badge/Thesis-In%20Progress-D97706)

**Undergraduate thesis — in progress.** Computer Science and Data Analysis, University of Messina.

An exploratory study of unsupervised clustering of earthquake seismograms, focusing on how preprocessing, feature scaling, analysis-window selection and station/event characteristics affect waveform grouping.

**[Latest research notebook](Earthquake_analysis_final.ipynb)** · **[Saved results (ZIP)](results.zip)** · [Earlier exploratory notebook](earthquake.analysis.fixed.ipynb)

## Data and revised methodology

The latest saved run inspected **57 SAC files**, retained **48 recordings from six earthquakes** at **20 Hz**, and excluded eight byte-identical copies plus one record missing required event headers.

| Stage | Revised approach |
| --- | --- |
| Quality control | Inspect SAC headers, duplicates, duration, sampling rate and outliers |
| Signal processing | Detrend, demean, taper, common-rate resampling when needed, band-pass filtering (1–5 Hz in this run) |
| Arrival alignment | iasp91 travel-time prediction with an AIC-refined onset; full analysis windows start at P arrival (1,800 s) |
| Feature engineering | Frequency-domain features, relative band power, amplitude/duration features; remove constant features after normalization |
| Clustering | K-means, K-medians (pure Python), Ward hierarchical clustering; K=3 and 20 seeds for stochastic methods |
| Robustness | Compare unscaled, StandardScaler, MinMaxScaler and RobustScaler features; outlier and window-length sensitivity |
| Weak-wave study | Hilbert envelope, contiguous 20 s windows, 5 s subwindows and pre-P noise/SNR checks |
| Interpretation | PCA, silhouette, Davies–Bouldin, adjusted Rand index (ARI) and comparisons with station/event metadata |

## Results from the revised notebook

All figures and numbers below are saved outputs of the uploaded notebook, not results from an independent rerun.

### Clustering and feature scaling

| Feature scaling | K-means silhouette | K-medians silhouette | Ward silhouette |
| --- | ---: | ---: | ---: |
| None | 0.637 | 0.601 | 0.638 |
| Standard | 0.400 | 0.365 | 0.368 |
| Min-max | 0.433 | 0.340 | 0.420 |
| Robust | 0.546 | 0.300 | 0.552 |

Internal scores are calculated in the corresponding scaled feature spaces and are **not directly comparable across scalers**. K-means partitions for standard and min-max scaling agree (ARI 1.00), whereas Ward partitions agree less (ARI 0.41). Seed stability with standard scaling is moderate (ARI about 0.6). One full-window outlier was flagged and retained for the primary analysis; its influence was examined separately.

![PCA projections across methods and scalers](figures/revised-scaler-pca.png)

### Weak waves and noise

| Envelope threshold relative to post-P maximum | Usable weak windows |
| --- | ---: |
| 5% | 1 / 48 |
| 10% | 1 / 48 |
| 20% | 5 / 48 |

The weak-window sample did not meet the minimum size required for clustering, so those comparisons were skipped. The exploratory early-window versus noise classifier had cross-validated AUC 0.62, with further validation needed before interpreting the result.

![Window amplitude relative to pre-P noise](figures/revised-window-snr.png)

### What the clusters may represent

With standard-scaled full-window K-means, same-station/different-event pairs shared a cluster 0.63 of the time (35 pairs), versus 0.42 across all pairs. Same-event/different-station pairs shared a cluster 0.43 of the time (192 pairs). This is a preliminary hint of station/path influence, not proof; event types were missing from the SAC headers, and no earthquake-type recognition is claimed.

## Repository structure

- `Earthquake_analysis_final.ipynb` — current revised analysis and saved outputs.
- `results.zip` — accompanying saved results archive supplied with the revision.
- `figures/revised-*.png` — selected outputs extracted from the current notebook.
- `earthquake.analysis.fixed.ipynb` and earlier figures — preserved historical exploration.
- `requirements.txt` — inferred Python dependencies; consult the current notebook's run log for recorded settings.

## Reproduction

The original SAC waveforms are not included. Supply authorized copies of the input files before re-running.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook Earthquake_analysis_final.ipynb
```

Set `SEISMIC_DATA_DIR` to the waveform folder (or place the files alongside the notebook). Run cells in order. New runs write tables, figures, configuration and seed logs into `results/`. DTW is retained in the appendix but is disabled in this revision.

## Limitations and next steps

- Inspect the automatic P picks against waveforms and, where possible, independently verified arrivals.
- Instrument response has not been removed; station and propagation effects may confound clustering.
- The early-window/noise AUC uses stratified cross-validation of paired windows. A grouped split by recording (and preferably by event for event-level generalization) should be evaluated to prevent paired observations crossing folds.
- Verify event metadata with a seismic catalogue before interpreting clusters physically; the six events are not labeled earthquake types.
- Obtain more usable weak-wave windows before drawing conclusions; retain the sensitivity analysis rather than presenting exploratory scores as validated scientific claims.
