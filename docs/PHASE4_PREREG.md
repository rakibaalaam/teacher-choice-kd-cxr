# Phase 4 — final run: pre-registration (frozen 2026-10-04, before any Phase-4 run)

Phase 3 confirmed that Rad-DINO distillation improves the student on unseen hospitals. Phase 4
answers the questions a Q1 reviewer will ask next, fixes the bugs found in a full-notebook review,
and produces every paper table and figure from one reproducible cell, centred on the final model.

## 1. Bugs found in the review (fixed or disclosed — none affects the external results)
| # | Bug | Scope | Handling |
|---|---|---|---|
| 1 | Kermany normal images got one patient ID per image; 33 patients have images on both sides of a split (17 of 315 normal internal-test images) | internal test only | S22 leakage audit; internal results re-reported without flagged images |
| 2 | CheXpert `view` field stores the "Lung Opacity" label (wrong positional column), never used as model input | Phase-1 "view" subgroups were RSNA-only | view subgroups restricted to RSNA and labelled so |
| 3 | Phase-1 outputs still call COVID-19 Radiography "external, never trained on" | Tables 1b/2, ROC/PR, summary | relabelled "contaminated — not external" |
| 4 | Phase-1 clinical figures and the reader-study package use the old from-scratch model | figures | regenerated for the final model (S24) |
| 5 | Two FLOP counters (thop 0.268 vs PyTorch 0.396 GMACs for the same model) | efficiency tables | one unified table, one counter |

## 2. S22 — overlap and leakage audit (no training)
- Near-duplicate test identical to S11: 32×32 standardised thumbnails, Pearson r, **τ = 0.95**.
- External: every VinDr image (15,000) and every IU frontal image vs every RSNA/CheXpert/Kermany
  image (all splits). Internal: each internal-test image vs all train + val images, plus Kermany
  same-patient siblings by filename.
- **Rule:** external images with r ≥ τ are removed from all Phase-4 external analyses (primary).
  If any cohort exceeds 1 %, the paper must report it in the main text. The Phase-3 pre-registered
  tests are re-run on the de-duplicated cohorts as a sensitivity analysis.
- The most similar pairs are shown regardless of τ so a reader can confirm them visually.

## 3. S23 — new training (confirmatory test H4 + precision)
**A4 — supervised in-domain teacher.** The fine-tuned DenseNet121 from S4 (knows only our
training hospitals) distilled into the same student, same recipe, 3 seeds. Teacher tokens: its
last feature map (7×7×1024) resized to the 14×14 student grid; global token = average pool.

| | Hypothesis | Test |
|---|---|---|
| **H4** | The external benefit needs knowledge from outside the training distribution | A1 (Rad-DINO) − A4 (DenseNet121) > 0 on VinDr, one-sided hierarchical bootstrap, p < 0.05 |

Interpretation fixed now:
- H4 holds **and** A4 − A0 is not significant → "the benefit comes from the foundation model's
  out-of-distribution knowledge, not from distillation as such".
- H4 holds and A4 − A0 is significant → "any teacher helps, a foundation-model teacher helps more".
- H4 fails → the external gain is generic distillation regularisation; the paper says so.
IU: same sign required for replication (CIs reported, significance not required).

**Extra seeds (precision, not confirmation).** Seeds 3 and 4 for A0 and A1. Pre-registered
inferences remain those on seeds 0–2; five-seed estimates are reported as a sensitivity
analysis and are never used to change a pre-registered verdict.

## 4. S24 — paper outputs (no training)
All computed from saved predictions, on the de-duplicated cohorts, patient-clustered bootstrap
where patient IDs exist (internal, IU; VinDr has none).
- Tables: cohorts; main arm table with Δ vs A0 and CIs; final model vs every baseline on
  internal/VinDr/IU (Holm-corrected DeLong); clinical operating points (AUPRC, sensitivity at 90 /
  95 % specificity, sensitivity/specificity at the threshold transported from internal validation,
  ECE before/after temperature scaling fitted on internal validation); unified efficiency
  (params, GMACs, CPU batch-1 latency, GPU batch-64 throughput) for all students, baselines and
  teachers; subgroups (RSNA sex / view / age, CheXpert sex / age, pediatric vs adult); VinDr
  per-abnormality confusion; supplementary per-seed, scale-free, teacher-specificity, H4, leakage
  and 5-seed tables.
- Figures: study design; forest plot of ΔAUC (main figure); ROC on VinDr and IU; teacher domain vs
  external gain; case-mix; efficiency Pareto; decision curve + calibration; per-abnormality
  false positives; audit.
- Claims are printed with numbers filled in from the computed results, using the wording in
  `docs/PHASE3_RESULTS.md` (no "inheritance", no "not in-distribution accuracy").

## 5. Compute
S22 ~20 min · S23 ~5.5 h (A4 ×3 ≈ 2.3 h, A0/A1 seeds 3–4 ≈ 3.2 h) · S24 ~30 min. About two
Colab sessions. S24 works with whatever S23 has finished and lists anything missing.
