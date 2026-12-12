# Q1 Redesign — research synthesis and Phase-2 experimental plan (2026-09-12)

## 1. Where the verified Phase-1 evidence leaves us

| Finding (independently recomputed from raw predictions) | Consequence |
|---|---|
| Distillation from Rad-DINO: +0.0111 internal AUC (DeLong p=2e-12), +0.0086 external | The one component that works; the paper must be built on it |
| Anatomy gate: ΔAUC 0.0000 (p=0.99); wavelet branch: −0.0023 (p=0.03) | Cannot be headline novelty; report as negative results |
| ImageNet-stem student (2.44 M) ranks 3rd/23 on **validation**; ties ViT-T, DenseNet121, frozen Rad-DINO probe on test | Legitimate final model (selected on validation, not test) |
| COVID-19 Radiography "external" set: every model scores higher than internal | Contaminated: its classes come from Kermany and RSNA (training sources) |
| Leave-one-domain-out: no advantage over DenseNet121 (wins 1/3) | Generalization claim currently unsupported |

## 2. What the literature says (why "we distilled a foundation model" is not enough)

- Distilling large teachers into lightweight chest X-ray students is established (Swin-L → EfficientViT/MobileViT, 2026; SSL teacher → ResNet-18, 2025; SimCLRv2 + KD for pneumonia, 2025).
- The closest pneumonia benchmark (PneumoniaMNIST, 2026) found KD gave **no consistent discrimination gain** — its teacher was a ResNet-18 trained from scratch. Our significant gain with a CXR foundation teacher is a meaningful contrast.
- Source-free/unsupervised adaptation with a vision foundation model exists for **segmentation via pseudo-labels** (Tell2Adapt, 2026). Feature-level distillation from a **CXR foundation model** on **unlabeled target-hospital images** to adapt a **compact classifier** was not found.
- COVID-19 Radiography composition problems are documented in general (arXiv 2008.11572; PMC9975856), so our audit is a supporting contribution, not the headline.
- RSNA ⊂ NIH ChestX-ray14 → ChestX-ray14 is not a valid external set.
- **Rad-DINO pretraining = MIMIC-CXR, CheXpert, NIH-CXR, PadChest, BRAX.** PadChest is therefore contaminated *for the teacher*. **VinDr-CXR is unseen by teacher and student** → the only clean external set available on Kaggle. Teacher saw RSNA/CheXpert images (unlabeled, SSL) — must be disclosed.

## 3. Reframed paper

**Working title:** *Distilling a chest X-ray foundation model into a 2.4 M-parameter pneumonia classifier: label-efficient training and label-free adaptation to new hospitals*

| # | Contribution | Status |
|---|---|---|
| C1 | Foundation distillation → compact student matching models 2–35× larger | Verified |
| C2 | **Label efficiency**: distillation on *all* images, labels on 1–25 % | New experiment |
| C3 | **Label-free site adaptation**: distillation on unlabeled images from the target hospital | New experiment — headline candidate |
| C4 | Clean evaluation: VinDr-CXR external, contamination audit, quantitative localization | New, no training |
| C5 | Honest negatives: anatomy gate and wavelet branch do not improve AUC | Verified |

## 4. Pre-registered decision rules (fixed before running)

- **C3 headline** if target-KD beats source-only with Holm-adjusted DeLong p<0.05 on ≥3 of 4 targets (RSNA, CheXpert, Kermany, VinDr) and is never significantly worse. Must also beat AdaBN and TENT on the majority of targets.
- **C2 headline** (if C3 fails) if kd_all − sup ≥ 0.02 AUC at 5 % labels, consistent across seeds.
- **Anatomy gate** may be claimed to improve *localization* only if gated > ungated pointing-game hit rate, McNemar p<0.05.
- If neither C2 nor C3 holds: the paper is C1+C4+C5 and targets a Q2 journal. This is stated now so the outcome cannot be spun afterwards.

## 5. Evaluation hygiene

- VinDr-CXR positive = ≥2 of 3 radiologists mark *Lung Opacity* or *Consolidation* (RSNA's definition); negative = all radiologists *No finding*; everything else excluded. Sensitivity analysis adds *Infiltration*.
- VinDr and every LODO target are split 50/50 into **adapt** (unlabeled, used only by adaptation methods) and **test** (reported). Labels of the adapt split are never read.
- Decision thresholds come from **source validation** only (no target labels exist in deployment).
- Holm correction across each comparison family; DeLong for AUC; McNemar for paired correctness.

## 6. Phase-2 stages (priority order, all resumable)

| Stage | Content | Training? | ~T4 time |
|---|---|---|---|
| S10 | VinDr-CXR ingest, masks, evaluate all Phase-1 models | no | 45 min |
| S11 | Contamination audit of COVID-19 Radiography (near-duplicate matching) | no | 15 min |
| S12 | Localization fidelity (pointing game / energy-in-box / lung ratio) | no | 20 min |
| S13 | Leave-one-hospital-out source-only models (final model) | yes | 1.7 h |
| S14 | Label-free site adaptation vs AdaBN, TENT, source-only | yes | 5 h |
| S15 | Label efficiency curve (1/5/10/25 %) vs DenseNet121 and Rad-DINO probe | yes | 4.5 h |
| S16 | Final model: +2 seeds, 5-fold CV on the same folds as S7 | yes | 5.6 h |
| S17 | Phase-2 tables, figures, pre-registered verdict | no | 10 min |

Stages run in this order on purpose: the decisive experiments (S14, S15) finish before the
long precision-only stage (S16), so a shortened Colab budget still yields the verdict.

Sources: Rad-DINO (arXiv 2401.10815); Tell2Adapt (arXiv 2603.05012); PneumoniaMNIST KD benchmark (PMC13330209); KD lightweight CXR (Springer SIVP 2026); RSNA ⊂ NIH (arXiv 1811.08939); COVID dataset composition (arXiv 2008.11572, PMC9975856); VinDr-CXR (Sci Data 2022).

---

## 7. Phase-2 outcome (run completed 2026-09-19, independently verified 2026-10-02)

All numbers below were recomputed from raw prediction files without the notebook's code and match it.

### Pre-registered decisions (applied as written — not revisited)
| Rule | Result | Verdict |
|---|---|---|
| C3 label-free site adaptation | Significant gain on 2/4 targets (RSNA +0.019, CheXpert +0.017); none on Kermany (−0.001) or VinDr (−0.007) | **Not supported** |
| C2 label efficiency (≥0.02 at 5 %) | kdall − sup = +0.0034, −0.0021, +0.0059 | **Not supported** |
| Anatomy gate → localization | Pointing game 0.575 vs 0.505, McNemar Holm p = 0.027 | **Supported** |

Per §4, the paper as it stands is C1 + C4 + C5 and targets a Q2 journal.

### Findings beyond the pre-registered endpoints (exploratory — require confirmation)
1. **Distillation's benefit is ~3× larger out-of-distribution.** Same student, no-KD → KD: internal +0.011; VinDr +0.030 (DeLong p = 9e-5).
2. **Final student keeps its external performance:** internal → VinDr drop 0.011, vs 0.026–0.064 for ImageNet fine-tuned models (ConvNeXt-T 0.010; frozen Rad-DINO probe 0.008).
3. **Site-adaptation gains appear only on sites in Rad-DINO's pretraining** (RSNA ⊂ NIH, CheXpert). A teacher-familiarity confound, not a general adaptation method.
4. Wavelet branch lowers external AUC (spatial-only 0.952 vs full 0.936; one seed). Distillation lowers lesion localization (0.575 vs 0.633, Holm p = 0.029); the anatomy gate partly restores it.
5. The frozen teacher probe beats the student at every label fraction ≤ 25 %, internally and on VinDr.

### Contamination audit (confirmatory)
Every COVID-19 Radiography image is a near-duplicate of an RSNA or Kermany image (min r = 0.996; matched image carries the same label in 100 % of cases). 8,077 of 11,537 are identical to images in our training split. Phase-1 Table 1b must not be reported as external validation.

### Gaps a reviewer will raise
- No "ImageNet stem without distillation" ablation, so the external gain of the final model is not yet attributed.
- `abl_no_distill` has one seed.
- One teacher only: cannot separate "distillation" from "Rad-DINO".
- Cross-architecture localization uses input gradients, which are unreliable for CNNs (MobileNetV2 pointing game 0.005); only within-student comparisons are sound.
- VinDr negatives are "all radiologists: No finding"; images with other findings are excluded, which flatters specificity.
