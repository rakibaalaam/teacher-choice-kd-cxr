# Phase 5 — pre-registration (frozen 2026-10-10, before any Phase-5 stage ran)

## 0. Why Phase 5 exists
The pre-writing audit (`docs/FINAL_AUDIT.md`, item B1) found that **Rad-DINO was not fully blind to
VinDr-CXR**:
- Its authors benchmarked it by linear probing on VinDr-CXR, RSNA-Pneumonia and CANDID-PTX, and used IU-Xray for
  report generation.
- The released checkpoint "was selected using linear probing on validation sets of the evaluation
  datasets" (model card).
- VinDr images were never in Rad-DINO's pretraining, but VinDr labels helped choose the checkpoint.

Our distillation benefit is significant on VinDr and not on IU. Phase 5 tests whether that benefit
needs Rad-DINO specifically, using a teacher and a cohort with **no link** to that selection. No
Phase-1–4 verdict is changed.

## 1. New data and teacher
**External cohort 3: SIIM-FISABIO-RSNA COVID-19 (Spain, BIMCV; USA, MIDRC-RICORD).**
- Labels are study-level, from radiologists.
- Images come from a resized Kaggle copy of the competition training set. The labels come from the
  competition's `train_study_level.csv`.
- Positive = Typical, Indeterminate or Atypical appearance (pneumonia present). Negative = "Negative for
  Pneumonia". Every image of a study takes the study label.
- Clustering unit for the descriptive bootstrap CIs: the study. The confirmatory tests use the same
  image-level hierarchical bootstrap as Phases 3–4. Few studies have more than one image.
- Sensitivity definition: Typical vs Negative only.
- Exposure:
  - No teacher was trained, evaluated or selected on SIIM.
  - PadChest (in Rad-DINO's and A5's training data) comes from the same Valencian health system as BIMCV.
    That is site-level, not image-level, exposure, and it is disclosed.
- Overlap audit, primary: images that are near-identical copies of our data (thumbnail r ≥ 0.99; calibrated
  in Phase 4) are excluded. Sensitivity: the conservative r ≥ 0.95 rule.

**Teacher A5: TorchXRayVision DenseNet121 `densenet121-res224-all`.**
- Supervised on NIH, PadChest, CheXpert, MIMIC-CXR (2 label sets), Google-NIH, OpenI (= IU) and RSNA.
  It never saw VinDr or SIIM, and it had no checkpoint selection on them.
- **Same architecture as A4** (our in-domain DenseNet121), so A5 vs A4 changes only what the teacher has seen.
- Token mapping as A4: last feature map 7×7×1024 → 14×14 student grid; global token = average pool.
  Input rescaled to TorchXRayVision's [−1024, 1024] range.
- Student, recipe and seeds are identical to A4 (3 seeds).
- **IU is not used for A5 analyses** (the teacher was trained on OpenI).

## 2. Confirmatory hypotheses
All use the one-sided hierarchical bootstrap (seeds, then label-stratified images), B = 2000, 3 vs 3 seeds.
Holm correction is applied across the three tests. α = 0.05.

| | Hypothesis | Test |
|---|---|---|
| **H5** | Outside multi-site chest X-ray knowledge helps on VinDr without Rad-DINO | A5 − A4 > 0, VinDr |
| **H6** | Rad-DINO distillation helps on a third, selection-free hospital | A1 − A0 > 0, SIIM |
| **H7** | Outside multi-site knowledge helps on the selection-free hospital | A5 − A4 > 0, SIIM |

Interpretation fixed now:
- **H5 holds** → "the VinDr benefit does not depend on Rad-DINO's VinDr-based checkpoint selection: a
  teacher with no link to VinDr also beat the in-domain teacher".
- **H5 fails** → "only Rad-DINO improved VinDr beyond an in-domain teacher. Because Rad-DINO's checkpoint was
  selected partly on VinDr, that benefit cannot be separated from the selection." The paper narrows its
  claim and states this limitation in the abstract.
- **H6 holds** → "the Rad-DINO benefit replicated on a third external cohort with no teacher link".
  **H6 fails** → "the external benefit is cohort-dependent (significant on 1 of 3 external cohorts)".
- H7 is read the same way as H6, for A5.

## 3. Secondary (descriptive, labelled as such)
- **Arm AUCs and Δ on SIIM.** All arms (A0–A5, from-scratch pair) with 95 % study-clustered CIs.
  5-seed A1 − A0 on SIIM. A1 − A4 and A1 − A5 on VinDr and SIIM.
- **Sensitivity analyses.** SIIM with the r ≥ 0.95 exclusion; SIIM Typical-only.
- **Pooled external effect.** Random-effects (DerSimonian–Laird) pooling of A1 − A0 over VinDr, IU and SIIM.
  Standard errors come from the hierarchical bootstrap. I² is reported. A5 − A4 is pooled over VinDr and
  SIIM only.
- **IU minimum detectable effect.** One-sided α 0.05, power 0.80, from the bootstrap SE.
- **Final model vs every baseline on SIIM.** Holm DeLong on seed 0, plus 5-seed robustness. Clinical operating
  points on SIIM.
- **Component ablation from saved predictions.** Internal / VinDr / IU / SIIM, single seed (Phase-1 runs).
- **Localization, same architecture only.** A0, A1, A4 and A5 (3 seeds each) on the 600 RSNA radiologist-boxed
  images: pointing game and energy-in-box. Cross-architecture localization is not compared (SmoothGrad
  artifact; audit item B4).
- **Teacher-exposure table.** For every teacher and cohort: pretraining, evaluation and checkpoint-selection use.

## 4. Reporting corrections applied in the same run (audit items)
- Table P1 exposure column corrected.
- Figure 1 text corrected (training 21,592 + validation 3,016). Design figure v2 adds A5 and SIIM.
- Architecture figure redrawn from the final model itself (MobileNetV3-Small stem, dim 160).
- Label-efficiency figure: the 100 % points use the 3-seed arm means.
- Grad-CAM and "inheritance" figures are not used in the paper.

## 5. Compute
- SIIM download and ingest: ~15 min.
- A5: 3 × ~55 min.
- Inference of ~50 models on SIIM: ~25 min.
- Analyses: ~20 min.
- Total ≈ 4–4.5 h (2 Colab sessions), resumable like every earlier phase.
