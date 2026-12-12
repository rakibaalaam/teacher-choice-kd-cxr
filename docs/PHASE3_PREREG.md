# Phase 3 — confirmatory pre-registration (frozen 2026-10-03, before any Phase-3 run)

## Why Phase 3 exists
Phase 2's pre-registered headlines failed (site adaptation, label efficiency). One exploratory
finding remained: in the from-scratch student, Rad-DINO distillation raised VinDr AUC by +0.030
but internal AUC by only +0.011. That was discovered *after* looking at the data, so it cannot be
claimed. Phase 3 is a **new, confirmatory test** of that finding with new training runs, a new
student architecture (the final model), a new external cohort, and new teachers.

An independent anatomy-based mechanism ("intervention-stable distillation", separate pilot) did
not separate from its uniform control (0.938 vs 0.937), so Phase 3 makes no anatomy claims.

## Literature position (what is and is not new)
- Robustness transfer by distillation is studied in natural images: distilling OOD robustness
  from vision-language teachers (DAD, NeurIPS 2023); students bounded by the teacher's robustness
  (arXiv 2507.04119); KD under distribution shift benchmarked without medical data (ShiftKD,
  *Neural Networks* 2025). Pathology: a distilled foundation model was more robust than larger
  ones (H0-mini, MICCAI 2025).
- **Not found:** a controlled chest X-ray study that (i) varies the teacher while holding the
  student and recipe fixed, (ii) tests on external hospitals unseen by every teacher and student,
  (iii) audits the "external" datasets the field uses, and (iv) tests against abnormal-but-not-
  pneumonia negatives. That combination is the contribution. No new architecture is claimed.

## Cohorts
| Role | Cohort | Definition |
|---|---|---|
| Internal test | RSNA + CheXpert + Kermany, patient-level split | as Phase 1 (n = 6,114) |
| **External 1 (primary)** | VinDr-CXR test half (Vietnam) | positive: ≥2/3 radiologists mark Lung Opacity or Consolidation; negative: all "No finding" (n = 5,619, 316 positive) |
| **External 2 (replication)** | Indiana University / OpenI frontal (USA, Kaggle `raddar`) | positive (primary): MeSH Pneumonia, Consolidation, Infiltrate, Airspace Disease, or lung Opacity — matching RSNA's "lung opacity" endpoint; negative: report coded `normal`. Strict sensitivity: positives without opacity-only cases |
| Case-mix negatives | VinDr images where ≥2/3 radiologists mark a finding but none marks Lung Opacity, Consolidation or Infiltration; IU reports with findings but no pneumonia-like term | never used to train any model |

Neither external cohort is in Rad-DINO's pretraining (MIMIC-CXR, CheXpert, NIH-CXR, PadChest,
BRAX) or in our training data. BiomedCLIP's PMC-15M corpus cannot be audited at image level — a
stated limitation.

## Arms (identical student, recipe, data, epochs; only the teacher changes)
Student = final architecture (ImageNet MobileNetV3-Small stride-16 stem + hybrid, 2.44 M deploy
params), gated feature distillation, FAA, 24 epochs, seeds `CFG.seed + 1000·s`, s = 0, 1, 2.

| Arm | Teacher | Teacher params | Status |
|---|---|---|---|
| A0 | none | — | new (3 seeds) |
| A1 | Rad-DINO ViT-B/14 (CXR) | 86 M | existing (FINAL, final_seed1, final_seed2) |
| A2 | BiomedCLIP ViT-B/16 (biomedical figures) | 86 M | new (3 seeds) |
| A3 | DINOv2 ViT-S/14 (natural images) | 22 M | new (3 seeds) |

Replication in a second architecture: from-scratch student, no-KD (`abl_no_distill` + 2 new
seeds) vs KD (`anadistw_full`, `anadistw_seed1`, `anadistw_seed2`).

Teacher external robustness = its frozen linear-probe AUC on each external cohort, computed
before any Phase-3 training (VinDr: Rad-DINO 0.963, BiomedCLIP 0.935, DINOv2-S 0.867; IU: S18).

## Hypotheses and tests
Statistic: seed-averaged AUC. Uncertainty: hierarchical bootstrap — resample seeds within each
arm, then images stratified by label — 2,000 replicates, one-sided.

| | Hypothesis | Test on VinDr (primary) |
|---|---|---|
| **H1** | Distillation improves external AUC | A1 − A0 > 0 |
| **H2** | The gain is larger externally than internally | (A1 − A0)ext − (A1 − A0)int > 0 |
| **H3** | Students inherit their teacher's external robustness | student means follow the teachers' probe order, **and** student(best teacher) − student(worst teacher) > 0 |

Family-wise: Holm over H1, H2, H3 on VinDr, α = 0.05.
Replication on IU: same sign for H1 and H2 and same order for H3 (point estimates, CIs reported;
significance not required because IU has few positives).

## Gate (runs first — one Colab session)
After A0 is trained: **if H1 fails on VinDr (Δ ≤ 0 or bootstrap p ≥ 0.05), Phase 3 stops.** The
final model's external robustness is then not attributable to distillation; the paper is written
as the Phase-2 Q2 version. A2, A3 and the replication are not run.

## Decision → claim
| Outcome | Paper headline | Target |
|---|---|---|
| Gate fails | Clean benchmark + contamination audit + negatives | Q2 |
| H1 + H2 hold on VinDr, same signs on IU | "Foundation-model distillation buys external generalization, not in-distribution accuracy" | Q1 (applied) |
| … and H3 holds | + "students inherit their teacher's external robustness" | Q1 (applied), stronger |
| H1 holds, H2 fails | "Distillation improves external generalization" (no asymmetry claim) | borderline |

## Pre-specified secondary analyses (descriptive, CIs, no decisions attached)
1. Case-mix: AUC vs normal negatives, AUC vs abnormal negatives, and the mixture curve
   AUC(α) = (1 − α)·AUC(P, normal) + α·AUC(P, abnormal) for every arm, baseline and probe.
2. Efficiency: params, GFLOPs, batch-1 CPU/GPU latency for every student **and all three
   teachers** — the quantitative answer to "why not deploy the teacher?".
3. Calibration (ECE) on both external cohorts at the source-validation operating point.

## Things this will not claim
No new architecture. No anatomy-gate accuracy benefit. No site-adaptation method. No reader-study
or prospective evidence. No superiority over the frozen teacher (it is expected to win on AUC).

## Compute
Session 1 (gate): IU ingest + evaluation of every existing model (~1 h) and A0 × 3 (~2 h).
Sessions 2–3: A2 × 3, A3 × 3, from-scratch no-KD × 2 (~6.5 h). Then verdict, tables, figures.
