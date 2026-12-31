# FloodWatch

**Sentinel-1 surface water mapping during floods · v0.2**

How well does a water detection rule transfer from one flood event to another? FloodWatch compares fixed radar thresholds, per-tile Otsu segmentation and combinations of VV and VH polarisation channels using [Sen1Floods11](https://github.com/cloudtostreet/Sen1Floods11).

**Main finding.** Averaging VV and VH before applying Otsu worked well on one Spanish tile. Across two held-out events, a simple VH threshold of −24 dB achieved a mean water IoU of **0.3853**, compared with **0.0900** for the equal-weight Otsu rule.

The reference labels include permanent water. Mapping newly inundated land would require pre-event observations or flood-specific labels.

## Experiments

| Notebook | Question | Output directory |
| --- | --- | --- |
| `FloodWatch_v0.1.ipynb` | How do water and non-water backscatter distributions overlap? | `results/v0.1/` |
| `02_threshold_segmentation.ipynb` | How do threshold choice and polarisation affect segmentation? | `results/v0.2/` |
| `03_cross_event_analysis.ipynb` | Do the rules transfer to unseen flood events? | `results/v0.2/cross_event/` |

### From one tile to five events

On the [Spanish sample](https://github.com/cloudtostreet/Sen1Floods11/tree/master/sample) `Spain_7370579`, water covers 26.73% of valid pixels. The median VV backscatter was −17.61 dB over water and −9.42 dB elsewhere. A VV threshold of −17 dB missed 46.18% of water pixels. Applying Otsu to the mean of VV and VH in dB achieved a water IoU of 0.5912. Giving VV a 60% weight changed that score to 0.5913.

For the cross-event experiment, I sampled five tiles per event from the official training split using seed 42. Spain, India and Nigeria supplied the calibration data. I froze the thresholds and fusion weight before evaluating Ghana and the USA. The official validation and test splits remain reserved for future experiments.

### Held-out results

Water IoU is the number of correctly identified water pixels divided by the union of predicted and labelled water pixels. Counts are pooled within each event, then the two event scores receive equal weight. Higher is better.

| Selected method | Ghana | USA | Mean water IoU |
| --- | ---: | ---: | ---: |
| Fixed VH below −24 dB | 0.3635 | **0.4071** | **0.3853** |
| Calibrated VH below −22 dB | **0.4359** | 0.3301 | 0.3830 |
| Fixed VV below −17 dB | 0.3704 | 0.3591 | 0.3647 |
| Otsu on VH | 0.0554 | 0.1339 | 0.0947 |
| Otsu on 50% VV + 50% VH | 0.0502 | 0.1298 | 0.0900 |
| Otsu on 60% VV + 40% VH | 0.0476 | 0.1268 | 0.0872 |

The two VH thresholds had similar mean scores, but each led on a different event. With only five tiles per event, these results do not establish a universal threshold.

**Why did Otsu struggle in Ghana?** Water covered just 2.26% of valid pixels. Equal-weight Otsu recovered 70.84% of water pixels, compared with 40.09% for fixed VH. The cost was a rise in the false positive rate (FP / (FP + TN)) from 0.24% to 30.35%. This illustrates why recall alone can give a misleading impression of map quality.

## Do Fisher ratio and JM distance tell the same story?

I compared the Fisher discriminant ratio (FDR) with the Jeffries–Matusita (JM) distance for each feature. Two tiles, `Ghana_128663` and `Ghana_146222`, contained no labelled water. They contribute to the segmentation evaluation but cannot support a two-class separability estimate.

| Feature | Tiles | Pearson r | Spearman ρ |
| --- | ---: | ---: | ---: |
| VV | 23 | 0.9507 | 0.9763 |
| VH | 23 | 0.9482 | 0.9447 |
| Mean of VV and VH in dB | 23 | 0.9065 | 0.9536 |

The two measures ranked tiles similarly across all three features. For the next analysis, I will retain **JM distance** to summarise differences in class means and variances, and compare it with the **overlap coefficient (OVL)** estimated from normalised histograms. This comparison will test how well a Gaussian approximation describes the observed distributions. Both measures require reference labels.

<details>
<summary>Reproduce the correlations after running Notebook 03</summary>

Run this cell with the default 25-tile manifest. The calculation uses population variances and the 0–2 convention for Gaussian JM distance. Each tile contributes one pair of scores per feature.

```python
rows = []
for row in manifest.itertuples():
    vv, vh, _, valid, water = read_tile(row)
    for feature, x in {"VV": vv, "VH": vh, "Mean": (vv + vh) / 2}.items():
        a = x[valid & water].astype(float)
        b = x[valid & ~water].astype(float)
        if min(a.size, b.size) < 2:
            continue
        u, v = a.var(), b.var()
        if min(u, v) <= 0:
            continue
        fdr = (a.mean() - b.mean())**2 / (u + v)
        distance = fdr / 4 + 0.5 * np.log((u + v) / (2 * np.sqrt(u * v)))
        jm = -2 * np.expm1(-distance)
        rows.append((row.chip, feature, fdr, jm))

sep = pd.DataFrame(rows, columns=["chip", "feature", "FDR", "JM"])
for feature, group in sep.groupby("feature"):
    x, y = group["FDR"], group["JM"]
    print(feature, len(group), round(x.corr(y), 4),
          round(x.corr(y, method="spearman"), 4))
```

</details>

## Run locally

Use Python 3.11 and VS Code with the Python and Jupyter extensions. Keep the notebooks in the project root or in `notebooks/`. Run these commands from the project root in Anaconda Prompt. Skip the first line if the environment already exists.

```shell
conda create -n floodwatch2 python=3.11 pip -y
conda activate floodwatch2
python -m pip install -r requirements.txt
python -m pip install scikit-image scipy
python -c "import rasterio; print(rasterio.__version__, rasterio.__gdal_version__)"
```

Select the **floodwatch2** kernel and run any notebook from top to bottom. On Windows, use the Rasterio wheel in a clean environment to avoid conflicting GDAL libraries.

- **Notebooks 01 and 02** share a 1.5 MB sample cached in `data/raw/`.
- **Notebook 03** downloads approximately 41 MB to `data/raw/cross_event/`. Check `manifest.csv` for the exact tile selection, `tile_scores.csv` for individual errors and `event_scores.csv` for all 11 methods. The event heatmap is saved as `cross_event_performance.png`.

## Data credit

Bonafilia et al. (2020), [Sen1Floods11](https://github.com/cloudtostreet/Sen1Floods11). The notebooks download imagery and labels from the original dataset sources.
