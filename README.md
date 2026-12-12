# Teacher Choice in Knowledge Distillation for Compact Pneumonia Detectors

Code, stage protocols, cohort definitions, and per-image predictions for the paper

> R. Alam, M. S. Sayeed, and S. F. B. Abdul Razak, "Teacher Choice in Knowledge Distillation for Compact Pneumonia Detectors: A Prespecified Multi-Cohort Evaluation,"

A 1.7-million-parameter convolution, wavelet, and transformer student was trained to detect radiographic pneumonia-like opacity on chest radiographs, without a teacher and with each of five frozen teachers (Rad-DINO, BiomedCLIP, DINOv2-S, and two DenseNet-121 networks). The arms were compared over three seeds on an internal test set and three overlap-audited external cohorts (VinDr-CXR, Indiana University, and SIIM-FISABIO-RSNA COVID-19) under protocols frozen before stages 2 to 5 of the study.

This is research code for a retrospective study. It is not a medical device and must not be used for clinical decisions.

## Contents

| Path | What it holds |
|---|---|
| `docs/` | The four protocol documents of stages 2 to 5, byte-identical to the versions hashed in Table I of the paper; `SHA256SUMS.txt`; `PROVENANCE.md`, the hub checkpoint revisions and the training settings of every model (Supplementary Tables S3 and S16); and `FOLLOWUP_PROTOCOL.md`, the draft protocol for the experiments listed as limitations |
| `notebooks/Pneumonia_Experiment_Notebook.ipynb` | The training and evaluation pipeline for all five stages (data preparation, lung masks, teachers, students, baselines, audit, and stage verdicts), with outputs removed |
| `manuscript/data/` | Aggregated results behind every table and figure |
| `manuscript/figures/final/` | The figures as submitted |
| `data/cohorts/` | Image identifiers that define every cohort and split, including the VinDr-CXR test and adaptation halves and every image removed by the overlap audit |
| `data/audit/` | Overlap audit: for each test image, the highest thumbnail correlation with any training or validation image and the matching image |
| `data/predictions/` | Per-image predicted probabilities of every model, keyed by image identifier (see `data/README.md`) |

## Check the protocol hashes

```bash
cd docs
sha256sum -c SHA256SUMS.txt
```

The first 16 hexadecimal digits of each hash are printed in Table I of the paper, and the full values in Supplementary Table S1. A hash shows that a file is unchanged; it does not show when the file was written.

## Quick check with the released predictions

The released files are enough to recompute the IU and SIIM results and the RSNA and Kermany parts of the internal results. For example, the IU AUC of the undistilled (A0) and Rad-DINO (A1) students, mean of three seeds:

```python
import pandas as pd
from sklearn.metrics import roc_auc_score

coh = pd.read_csv('data/cohorts/iu.csv')
pred = pd.read_csv('data/predictions/iu.csv').merge(coh[['image_id', 'in_primary_cohort']], on='image_id')
pred = pred[pred.in_primary_cohort]
runs = pd.read_csv('data/predictions/runs.csv')
for arm in ('A0', 'A1'):
    tags = runs[runs.role.str.startswith(arm + ',') & runs.seed.isin([0, 1, 2])].run
    print(arm, round(sum(roc_auc_score(pred.label, pred[t]) for t in tags) / len(tags), 3))
```

## Full reproduction

VinDr-CXR and CheXpert labels and predictions are not redistributed here (see `DATA_TERMS.md`), so the confirmatory tests on VinDr-CXR and the full internal results need the original data and the notebook.

1. **Data access.** Create a Kaggle account and an API token. Accept the rules of the competitions `rsna-pneumonia-detection-challenge`, `vinbigdata-chest-xray-abnormalities-detection`, and `siim-covid19-detection`. The releases used are listed in Supplementary Table S2; the notebook downloads them with the Kaggle API.
2. **Compute.** One NVIDIA T4 (Google Colab or Kaggle) with mixed precision; a student run takes about 55 minutes. The notebook saves checkpoints and results to MyDrive and skips finished steps when re-run.
3. **Run the notebook.** Put the Kaggle token, keep `MODE = 'full'`, and run the sections in order. Sections S1 to S9 are stage 1 (development), S10 to S17 stage 2, S18 to S21 stage 3, S22 to S24b stage 4 (including the overlap audit), and S25 to S28 stage 5. Each stage's verdict cell applies the rules of its protocol in `docs/`.
4. **Collect the outputs.** Copy the notebook's `results` folder (manifests, `registry.json`, audit files, and `preds/`) into `manuscript/raw/`.
5. **Rebuild the analysis, tables, and figures** (Python 3.10; `pip install -r requirements.txt`):

   ```bash
   cd manuscript/build
   python -I -X utf8 revision_analysis.py
   python -I -X utf8 revision2_analysis.py
   python -I -X utf8 make_fig_results.py
   python -I -X utf8 make_fig45.py
   python -I -X utf8 make_fig11.py
   python -I -X utf8 cpu_benchmark.py      # processor latency, on your own machine
   ```

   `build.py` and `make_supplement.py` rebuild the manuscript and supplement.

Library versions and checkpoint revisions were not pinned when the notebook ran (Supplementary Table S3), so reruns may differ slightly from the published numbers.

## Trained weights

The trained student weights are available from the corresponding author on request. If they are published later, they will be attached to a release of this repository.

## Licence and citation

The code is released under the MIT licence (`LICENSE`). The protocols, documentation, and figures are released under CC BY 4.0. Files derived from public datasets remain subject to the providers' terms (`DATA_TERMS.md`). Please cite the paper; `CITATION.cff` will be updated with the DOI on publication.

Parts of the code and documentation were written with the help of an AI assistant (Claude, Anthropic), as disclosed in the paper; the authors reviewed and are responsible for all of it.

## Contact

Corresponding author: Md. Shohel Sayeed, Faculty of Information Science and Technology, Multimedia University, Melaka, Malaysia (shohel.sayeed@mmu.edu.my).
