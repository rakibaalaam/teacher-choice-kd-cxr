# Data files

No images are included. Every file identifies images by the identifier used in the provider's release, so the images themselves must be obtained from the providers (Supplementary Table S2 of the paper).

## `cohorts/`

| File | Columns |
|---|---|
| `internal.csv` | `image_id`, `patient_id`, `source` (rsna, chexpert, kermany), `split` (train, val, test), `label` (1 = pneumonia-like opacity; blank for CheXpert), `view` (RSNA only), `removed_by_audit` (test images removed by the overlap audit) |
| `vindr_cxr.csv` | `image_id`, `half` (test, adaptation, or not evaluable under the label rule), `removed_by_audit`. Labels are not included; they follow from the challenge's `train.csv` and the rule in Section III-B |
| `vindr_cxr_casemix_negatives.csv` | `image_id`, `removed_by_audit`: radiographs with other findings used for the specificity analysis |
| `iu.csv` | `image_id`, `patient_id`, `group` (pos_strict, pos_opacity, normal, or other findings), `label`, `removed_by_audit`, `in_primary_cohort` |
| `siim.csv` | `image_id`, `study_id`, `siim_class` (study-level label), `label` (1 = typical, indeterminate, or atypical appearance) |

Kermany patients are parsed from file names; the bootstrap clusters sibling images by the rule in `kermany_patient()` of `manuscript/build/revision_analysis.py`.

## `audit/`

`audit_<cohort>.csv`: for each test image, `max_r` (the highest Pearson correlation between its 32 × 32 thumbnail and that of any training or validation image), the matching image, and the match's source and split. `covid19_radiography_database_vs_training.csv` is the same check for the COVID-19 Radiography Database, which was dropped as an external cohort because its normal and viral pneumonia images are copies of RSNA and Kermany images.

## `predictions/`

`internal.csv` (RSNA and Kermany test images), `val.csv` (RSNA and Kermany validation images), `iu.csv`, and `siim.csv` hold `image_id`, `source`, `label`, and one column of predicted probabilities per trained model. `runs.csv` maps each column name to its role in the paper; for example, `p3_nokd_s0` is seed 0 of arm A0 and `abl_pretrained_stem` is seed 0 of arm A1, the deployed student.

`stage2_arrays/` holds the stage 2 site adaptation and leave-one-domain-out predictions whose target was RSNA or Kermany, as JSON arrays (`p`, probabilities; `y`, labels) in the order the notebook wrote them (sections S13 and S14).

Predictions for VinDr-CXR and for CheXpert images are not included; the notebook regenerates them from the original files.
