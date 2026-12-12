# Follow-up Protocol (Draft): Experiments for the Limitations Listed in the Paper

**Status: draft, not frozen, and nothing in it has been run.** None of the results below exist, and the paper claims none of them. Each item answers a limitation stated in Section V-E of the paper. Open choices that must be fixed before the protocol is frozen are marked **[decide]**.

Prepared October 2026 for *Teacher Choice in Knowledge Distillation for Compact Pneumonia Detectors: A Prespecified Multi-Cohort Evaluation*. Table, figure, and section numbers refer to that paper; numbers with the prefix S refer to its supplementary material.

## How this protocol will be used

1. Fix the open choices, choose the teacher for F-1, and save the final version as `docs/PHASE6_PREREG.md`.
2. Compute its SHA-256 (`sha256sum docs/PHASE6_PREREG.md`) and make it public (a tagged commit in this repository or an OSF registration) **before the first run**. Unlike stages 2 to 5, this protocol will be public before any result exists.
3. Run the experiments with the stage 5 code and settings unless an item says otherwise: same split, 224 × 224 input, 24 epochs, batch size 64, cosine schedule, λ₁ = 1.5, λ₂ = 0.3, λ₃ = 0.5, and model selection by internal validation AUC.
4. Analyse with the conventions of `manuscript/build/revision_analysis.py`: audited cohorts, a hierarchical bootstrap over seeds and then patients (studies for SIIM, images for VinDr-CXR) within label strata, 2,000 replicates (10,000 for confirmatory tests), and one-sided tests at α = 0.05. Holm correction applies within the follow-up confirmatory family.
5. Report every outcome, including null and adverse ones.

Compute estimates assume about 55 minutes per student run on one NVIDIA T4, as in stages 3 to 5.

## Summary

| ID | Limitation addressed | What it adds | Runs | T4 hours (approx.) | Priority |
|---|---|---|---|---|---|
| F-1 | No second foundation teacher with a documented selection procedure | Separates checkpoint-selection coupling from label quality | 5 | 5 | Core |
| F-2 | Three seeds for most arms | Seeds 3 and 4 for A2 to A5, so every arm has five seeds | 8 | 7.5 | Core |
| F-3 | No self-distillation or random-teacher control | Separates regularization from knowledge transfer | 6 | 5.5 | Core |
| F-4 | Baselines trained with a different budget | Five closest baselines retrained with the student's recipe, three seeds | 15 | 15 to 20 | Secondary |
| F-5 | Single-seed ablation of a different architecture | Three-seed ablation of the deployed student | 9 | 8 | Secondary |
| F-6 | Source shortcut not probed | Source probe on student features; A0 and A1 trained without Kermany | 6 | 5.5 | Secondary |
| F-7 | Thumbnail audit not validated | Embedding-based duplicate detection and agreement with the thumbnail audit | 0 (inference) | 1 | Secondary |
| F-8 | Teacher resolution not tested | Rad-DINO tokens at its native 518 × 518 input | 3 | 4 to 5 | Secondary |
| F-9 | Fixed student architecture | A second student (MobileNetV3-Large), with and without Rad-DINO | 6 | 5 | Optional |
| | | | **58** | **about 57 to 63** | |

## F-1. Second chest radiograph foundation teacher

**Question.** Is the large Rad-DINO advantage on VinDr-CXR caused by checkpoint selection on VinDr-CXR, or by VinDr-CXR being an easier target for every strong teacher (cleaner radiologist labels, adult multi-site images)?

**New arm A6.** The A1 recipe with a frozen chest radiograph foundation teacher whose developers document that VinDr-CXR played no part in pretraining or checkpoint selection. **[decide]** Candidates, with the documentation to check before freezing:

- CheXzero (Tiu et al., 2022). A CLIP ViT-B/32 trained on MIMIC-CXR. Confirm from the paper and repository which validation set chose the checkpoint.
- BioViL (Boecking et al., 2022). An image encoder trained on MIMIC-CXR. Confirm the selection data.

Record in Table III what the chosen teacher saw, including any link to RSNA, CheXpert, or PadChest, and report its frozen-probe AUC per cohort (Table VI).

**Seeds.** 0 to 4.

**Confirmatory hypotheses** (one-sided; Holm across H8 to H10):

- **H8.** A6 − A0 > 0 on VinDr-CXR. This tests whether a foundation teacher without the selection link still helps there.
- **H9.** (A1 − A6) on VinDr-CXR exceeds the mean of (A1 − A6) on IU and SIIM. Coupling predicts a VinDr-specific Rad-DINO advantage; the label-quality explanation predicts none.
- **H10.** (A6 − A0) on VinDr-CXR exceeds the mean of (A6 − A0) on IU and SIIM. The label-quality explanation predicts a larger gain on VinDr-CXR for any good teacher; coupling does not.

**Interpretation rule** (fixed before running):

| H9 | H10 | Reading |
|---|---|---|
| Supported | Not supported | Consistent with checkpoint-selection coupling |
| Not supported | Supported | Consistent with VinDr-CXR being easier for every teacher |
| Supported | Supported | Both contribute |
| Not supported | Not supported | The data cannot separate them; the paper's "cannot be separated" wording stands |

## F-2. Five seeds for every arm

Train seeds 3 and 4 of A2, A3, A4, and A5. Repeat H1 to H7 and the pooled analysis (Table VII) with five seeds as a sensitivity analysis; the prespecified three-seed results stay primary. Add the new runs to Supplementary Table S5.

## F-3. Regularization controls

**New arms**, seeds 0 to 2 each:

- **A7, self-distillation.** The teacher is a trained A0 student (frozen), and its tokens replace the foundation teacher's in the same loss. Students are trained from new initializations. **[decide]** Use teacher seed 0 for all students, or pair teacher seed *k* with student seed *k* + 1.
- **A8, random teacher.** A ViT-B/14 with Rad-DINO's architecture and random weights, frozen, run through the same projection and loss.

**Hypotheses** (secondary, one-sided, Holm across the two):

- A7 − A0 > 0 on the pooled opacity cohorts (VinDr-CXR and IU).
- A1 − A7 > 0 on the pooled opacity cohorts.

A8 is reported descriptively; a gain from a random teacher would point to a regularization effect of the loss itself. If A7 matches the foundation teachers, the gain is mainly regularization; if A1 beats A7, knowledge transfer adds to it.

## F-4. Baselines with the student's recipe

Retrain ConvNeXt-Tiny, Swin-Tiny, ViT-Tiny, DeiT-Tiny, and MobileNetV3-Large with the student's augmentation (including the Fourier amplitude augmentation), 24 epochs, and seeds 0 to 2. Compare them with the three-seed A1 mean in the Table VIII format, using the hierarchical bootstrap instead of DeLong's test, and repeat the site recalibration simulation (Supplementary Fig. S6) for ConvNeXt-Tiny. Larger backbones may take 1 to 1.5 hours per run.

## F-5. Three-seed ablation of the deployed student

The deployed student is A1 with the ImageNet-initialized trunk; seeds 0 to 2 already exist. Train three variants with seeds 0 to 2: without the wavelet branch, without the lung gate (*g*ᵢ = 1 everywhere), and without the Fourier amplitude augmentation. Report ΔAUC against full A1 per cohort with hierarchical bootstrap intervals, and the pointing game for the no-gate variant (compare Supplementary Table S12 and Fig. S4).

## F-6. Source shortcut checks

1. **Source probe (processor only).** On frozen penultimate features of A0 and A1 (seed 0), fit a multinomial logistic regression that predicts the source (RSNA, CheXpert, Kermany) on the training split. Report balanced accuracy on the internal test set, and the same for adult versus pediatric. High accuracy shows that source information is available to the classifier, not that the classifier uses it.
2. **No-Kermany run.** Train A0 and A1 without Kermany images, seeds 0 to 2, and report external AUC and A1 − A0 per cohort. A similar gain without the pediatric source argues against a source shortcut behind the distillation benefit (compare Supplementary Table S8).

## F-7. Embedding-based duplicate audit

1. Compute L2-normalized embeddings for every training, validation, and test image with a frozen general-purpose encoder **[decide: DINOv2-S, already used as A3, or an encoder that has not seen the cohorts]**, and take the cosine similarity to the nearest training or validation image.
2. Prespecify the flag threshold from the internal duplicate pairs already confirmed (the Kermany siblings and the one image with *r* ≥ 0.99).
3. Report agreement with the thumbnail flags (Cohen's κ, and counts flagged by one method only) per cohort. Add horizontal-flip and center-crop versions of each test image so that crops and flips are caught.
4. The authors inspect a random sample of 50 pairs with thumbnail *r* between 0.95 and 0.97 and 50 pairs flagged only by the embeddings, and record same patient, different patient, or unsure.
5. Rerun H1 to H7 with the union of both exclusion sets as a sensitivity analysis.

## F-8. Teacher input resolution

The paper distilled Rad-DINO at 224 × 224 pixels (a 16 × 16 token grid) rather than at its native 518 × 518. Train A1 with teacher tokens computed at 518 × 518 (37 × 37 tokens, resampled bilinearly to the student's 14 × 14 grid), seeds 0 to 2; the student input stays at 224 × 224. Teacher tokens may be computed once per training image and cached. Report the per-cohort AUC difference against the 224-pixel A1 with hierarchical bootstrap intervals (secondary, two-sided, descriptive).

## F-9. Second student architecture (optional)

Distil Rad-DINO into MobileNetV3-Large (its last feature map projected to the 14 × 14 token grid), and train the same network without distillation, seeds 0 to 2 each. Report the external gain. This addresses the limitation that the student architecture was fixed.

## What would change in the paper

| Item | Sections, tables, and figures |
|---|---|
| F-1 | Abstract; contributions; Tables I and III to VI; Section V-B; Fig. 4 |
| F-2 | Section IV-D (five-seed sensitivity); Table VII; Supplementary Table S5 |
| F-3 | Section V-A; new rows in Table V |
| F-4 | Table VIII; Section IV-E; Supplementary Fig. S6 |
| F-5 | Section IV-I; Supplementary Table S12 |
| F-6, F-7 | Sections IV-A and IV-H; Section V-E |
| F-8 | Section III-E; Section V-E |
| F-9 | Section IV-I or the supplementary material |

If F-3 is run, the self-distillation literature it rests on (for example, born-again networks and teacher-free distillation) will be added to the references.
