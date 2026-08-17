# Uncertainty-Gated Multi-Sensor Fusion for Underwater Object Detection

SIADS 699 capstone. Trains and compares six sonar–optical fusion configurations on the
DFKI-UXO dataset under a graded optical-degradation sweep, and tests whether a learned
fusion gate shifts weight toward sonar as the optical channel fails.

Benjamin Strelzoff : sole author.

## Contents

| Path | What it is |
|---|---|
| `UGM_UXO_Training_final.ipynb` | Extracts the data, derives sonar-frame labels, trains all configurations, and writes every result CSV and mechanism test to `results/<run_tag>/` |
| `UGM_UXO_Analysis_final.ipynb` | Reads one `results/<run_tag>/` directory and emits the report's tables and figures. No GPU |
| `results/run150/` | The run the report is built from: 150 frames per session, 5 folds, seed 0 |
| `requirements.txt` | Third-party packages the notebooks import |

## Running

### 1. Get the data

Download `sample.7z` and `data_export_calibration.7z` from the Zenodo record (see Data
access below) and place them in one directory. The training notebook extracts them at the locations specified inline. 

### 2. Train

Open `UGM_UXO_Training_final.ipynb`, set `data_root` in the Configuration cell (§2) to
the directory holding the archives, and run top to bottom. On a Colab T4 the full run
takes roughly four hours; it is resumable, so a disconnect costs at most one
architecture.

```python
data_root = "/content/drive/MyDrive/uxo_data"   # holds sample.7z + calibration archive
run_tag   = "run150"                            # names the output directory
max_frames_per_session = 150
```

Output lands in `results/<run_tag>/` and is mirrored to Drive after every fold. To
reproduce the reported numbers exactly, leave the remaining configuration at its
defaults — the degrader is seeded per fold, so every configuration sees identical
corrupted frames.

### 3. Analyse

Open `UGM_UXO_Analysis_final.ipynb` and run top to bottom. It locates a completed run
automatically; override with either environment variable if needed:

```bash
export UXO_RUN_TAG=run150                   # select a run by name
export UXO_RUN_DIR=/path/to/results/run150  # or point at one directly
```

It prints markdown tables that paste into a document, and writes figures to
`results/<run_tag>/figures/`.

### Local install

```bash
pip install -r requirements.txt
pip install torch          # Colab provides this; install a build suiting your machine
```

## A note on checkpoints

`.gitignore` excludes `results/**/ckpt/` and `*.pt`. The trained weights total roughly 140 MB, which exceeds GitHub's file limits, so they are hosted separately: https://drive.google.com/drive/folders/1Yi0UKr5NrDMguA7gQxB2-GtwHnUQLWy1?usp=sharing

The analysis notebook does not need them — it reads only the CSVs, which are in this repository. The training notebook needs them for sections 11, 13 and 14, which reload the trained weights to assemble decision-level fusion, sweep the gate at inference, and render the prediction panels. Two ways to get there:
Download them; Place the .pt files directly in results/run150/ckpt/, creating the directory if needed:
Run the training notebook from section 1; sections 11, 13 and 14 will then find the checkpoints it wrote. This takes roughly four hours on a Colab T4 and reproduces the weights the download contains.

## Data access

The dataset is DFKI-UXO, collected and published by the German Research Center for
Artificial Intelligence (DFKI) Robotics Innovation Center. It is **not redistributed in
this repository**; only derived results are included.

- Dataset: https://doi.org/10.5281/zenodo.13778485 (version 1.1 — `sample.7z`)
- Paper: Dahn, N. et al. (2024). *An acoustic and optical dataset for the perception of
  underwater unexploded ordnance (UXO)*. OCEANS 2024 – Halifax.
  https://doi.org/10.1109/OCEANS55160.2024.10754316
- Dataset tools: https://github.com/dfki-ric/uxo-dataset2024

The dataset is released under the **BSD 3-Clause License**, which permits use and
redistribution with attribution. This work uses the five recording sessions in
`sample.7z`; the full release contains close to 100 recordings and over 74,000 matched
frames. Please cite the paper above if you use the data.

One dataset quirk worth knowing: labels are annotated on the SD (640×360) camera frames
while the images shipped are FHD, so label coordinates need scaling by 3. The geometry
code in §4 handles this.

## Attribution

Written by the author except where noted:

- **§4, sensor geometry** — a pure-NumPy port of the author's own `uxo_geometry.py` and
  `uxo_project_boxes.py` from the DeeperSense project, noted in the cell header.
- **§11, weighted box fusion** — follows Solovyev, R., Wang, W., & Gabruseva, T. (2021),
  *Weighted boxes fusion*, Image and Vision Computing 107, 104117, with one deviation
  from the published rule documented in the cell: the agreement factor is
  `0.5 + 0.5·n_contributors` rather than a normalisation by model count.
- **§6, detector architecture** — an anchor-free single-stage detector following the
  formulation of Redmon et al. (2016), implemented from the paper rather than adapted
  from an existing codebase.
- **§8, evaluation** — a from-scratch implementation of the COCO mean average precision
  protocol (Lin et al., 2014), written because standard libraries require COCO-format
  annotation files. Verified against synthetic cases with known answers in §8a.

## License

Code in this repository is released under the BSD 3-Clause License, matching the license
of the dataset it operates on.
