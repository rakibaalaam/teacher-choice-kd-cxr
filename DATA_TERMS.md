# Datasets and terms of use

This repository contains no radiographs. It contains image identifiers, binary labels derived by the rules in Section III-B of the paper, overlap-audit statistics, and model outputs. Anyone reusing the data must obtain the images from the providers and follow their terms.

| Dataset | Obtained from | What this repository includes |
|---|---|---|
| RSNA Pneumonia Detection Challenge (images from the NIH ChestX-ray14 collection) | Kaggle competition `rsna-pneumonia-detection-challenge` | Identifiers, derived labels, predictions |
| CheXpert (CheXpert-v1.0-small) | Stanford AIMI, via the Kaggle mirror `ashery/chexpert` | Identifiers and splits only |
| Kermany et al. pediatric chest radiographs | Kaggle dataset `paultimothymooney/chest-xray-pneumonia` (Mendeley Data, CC BY 4.0) | Identifiers, derived labels, predictions |
| VinDr-CXR | Kaggle competition `vinbigdata-chest-xray-abnormalities-detection` (labels) and a resized PNG copy | Identifiers and half assignments only |
| Indiana University chest radiographs (OpenI) | Kaggle dataset `raddar/chest-xrays-indiana-university` | Identifiers, derived labels, predictions |
| SIIM-FISABIO-RSNA COVID-19 | Kaggle competition `siim-covid19-detection` (labels) and a resized PNG copy | Identifiers, study labels, predictions |
| COVID-19 Radiography Database | Kaggle dataset `tawsifurrahman/covid19-radiography-database` | Audit statistics only |

CheXpert and VinDr-CXR labels and predictions are withheld because their data-use terms restrict redistribution. The scripts and the notebook regenerate them from the original files.

If you are a data provider and believe a file here goes beyond your terms, please contact the corresponding author and it will be removed.
