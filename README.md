# FloodWatch

**v0.1 · Exploring surface water in Sentinel-1 radar imagery**

How reliably does a dark radar pixel indicate water? This notebook compares VV and VH backscatter with hand-labelled water pixels in one 512 × 512 tile from the [Sen1Floods11 dataset](https://github.com/cloudtostreet/Sen1Floods11).

## What the sample shows

For `Spain_7370579`, 70,035 of 262,045 valid pixels (26.73%) are labelled water. The analysis excludes 99 pixels labelled −1 and checks for missing radar values in both bands.

| Polarisation | Median over water | Median over non-water |
| --- | ---: | ---: |
| VV | −17.61 dB | −9.42 dB |
| VH | −25.16 dB | −16.55 dB |

A simple rule that classifies VV below −17 dB as water misses 46.18% of labelled water pixels on this tile. Try changing the threshold in the final code cell and inspect where the errors move.

These labels include permanent water. Identifying newly flooded areas requires a pre-event reference or equivalent labels. This single tile cannot establish performance across events.

## Run locally

Use Python 3.11 and VS Code with the Python and Jupyter extensions. Place `FloodWatch_v0.1.ipynb` in the project root or in `notebooks/`. Run the following commands from the project root in Anaconda Prompt. Skip the first line if the clean environment already exists.

```shell
conda create -n floodwatch2 python=3.11 pip -y
conda activate floodwatch2
python -m pip install -r requirements.txt
python -c "import rasterio; print(rasterio.__version__, rasterio.__gdal_version__)"
```

Select the **floodwatch2** kernel in VS Code and run the notebook from top to bottom. The first run downloads approximately 1.5 MB from the [official sample folder](https://github.com/cloudtostreet/Sen1Floods11/tree/master/sample) and checks the SHA-256 digests. Subsequent runs reuse the files in `data/raw/`.

On Windows, use the Rasterio wheel in a clean environment. Avoid adding a separate GDAL installation to this environment.

## Outputs

The notebook writes five files to `results/v0.1/`.

| File | Contents |
| --- | --- |
| `overview.png` | VV, VH and reference labels on the same grid |
| `distributions.png` | Class-specific distributions and medians |
| `exceptions.png` | Dark non-water and bright water under the selected VV threshold |
| `counts.csv` | Valid, ignored and per-class pixel counts |
| `backscatter.csv` | Backscatter percentiles by class and polarisation |

## Next experiment

Compare fixed and Otsu thresholds on multiple events. Choose settings on training data and reserve unseen events for evaluation.

## Data credit

Bonafilia et al. (2020). [Sen1Floods11](https://github.com/cloudtostreet/Sen1Floods11). The original imagery and labels are downloaded separately.
