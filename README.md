# Earthquake Time-Series Analysis

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Focus](https://img.shields.io/badge/Focus-Unsupervised%20Learning-186B79)

**Status: Undergraduate thesis — in progress.**

An exploratory seismic signal analysis project investigating how earthquake waveforms can be characterized and grouped using time-domain, frequency-domain and distance-based representations.

[Open the research notebook](earthquake.analysis.fixed.ipynb)

## Research question

How do waveform preprocessing and feature representation affect unsupervised grouping of seismic traces?

## Methodology

| Stage | Methods |
| --- | --- |
| Signal preparation | SAC waveform loading with ObsPy, detrending, band-pass filtering, normalization and length alignment |
| Feature extraction | RMS, peak amplitude, threshold-based duration, spectral centroid, bandwidth and band-energy ratios |
| Temporal structure | Window-based statistics, dominant frequency and spectrograms |
| Clustering | K-means, DBSCAN, K-medians and agglomerative clustering |
| Comparison | Silhouette analysis, Davies–Bouldin index, elbow method, correlation and DTW distance |
| Visualization | PCA projections, correlation matrices and spectrograms |

## Examples of saved notebook outputs

These figures were extracted from the outputs already embedded in the notebook. They are illustrative archived outputs, not newly reproduced or independently validated results.

| Correlation of waveforms | PCA projection of clusters |
| --- | --- |
| ![Correlation matrix](figures/correlation.png) | ![PCA cluster projection](figures/pca-clusters.png) |

![Log spectrogram](figures/log-spectrogram.png)

## Repository structure

- `earthquake.analysis.fixed.ipynb` — exploratory notebook
- `figures/` — selected archived visualizations extracted from the notebook
- `requirements.txt` — inferred Python dependencies

## Reproduction

The notebook's raw SAC waveform files are **not included** in this repository. A complete replication requires the original waveform data and station/event metadata. Do not interpret the saved outputs as a fresh run of the corrected notebook.

1. Create a Python environment and install the dependencies:

   ```bash
   python -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   jupyter notebook earthquake.analysis.fixed.ipynb
   ```

2. Supply the original SAC files in the notebook's working directory. One demonstration cell also refers to a specific SAC filename which must be supplied or adapted.
3. Check sampling rates and data alignment before executing all cells. For complete reproducibility, record the exact input dataset and dependency versions.

## Limitations and next steps

- Confirm sampling-rate consistency or resample traces before comparing frequency features.
- Verify that repeated traces and stations do not distort the cluster structure.
- Use fixed random seeds uniformly, guard against degenerate clusters and rerun the corrected notebook.
- Interpret clusters against independently verified physical event and station metadata. Internal clustering scores alone cannot establish scientific validity.

This repository documents exploratory work, not a validated earthquake prediction or detection system.
