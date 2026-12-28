# Deviations from the protocol

Every change after `protocol-v1` to a pre-specified procedure, value or analysis is recorded here
before it is applied (plan §2, D16). Entries are never edited or deleted; a correction is a new
entry.

| # | Date | Section | What changed | Why | Decided by | Affects locked results? |
|---|---|---|---|---|---|---|
| 1 | 2026-11-13 | S5.1, D2 | Clarification, no change of analysis: "Imputation per D2" in S5.1 applies to the logistic tabular model only. The spline logistic regression follows D2 without z_p (SMC-FCS with the outcome, device as a fully observed auxiliary variable, 16 subset models routed by the observed core variables; its no-metadata subset is intercept-only by design). LightGBM and CatBoost use their native missing-value handling, with encoders fitted on the training fold and no imputation. Every tabular learner gets the same predictors (the feature set's variables, never device). | S5.1 did not say how the tree learners handle missing values; D2 was written for the logistic L1 model | Study lead (T2 request, 2026-11-13) | No (before the lock) |
| 2 | 2026-11-13 | D7, §6 | Clarification, no change of analysis: the training-size drift diagnostic is the one D7 defines, nested inner models (60% of B-DEV, train.mode=inner) against fold models (80%), both scoring every B-DEV patient out of fold; refit scores of B-DEV patients are in-sample and are not compared. The 60-vs-80 difference is judged against the seed-to-seed spread of the T1 fold models. The nested development estimates follow §6 with the same inner models. D7 governs over the T2 request's wording ("compare refit and out-of-fold models"). | The request's wording and D7 disagreed | Study lead (T2 request, 2026-11-13) | No (before the lock) |
| 3 | 2026-11-14 | D2, S5.1, S7.1 | Device stays a fully observed auxiliary variable in the duration imputation model but is left out of the insulin imputation model (configs/fusion smcfcs.device_auxiliary_for: [dm_duration_y]). | B-DM has about 14 non-reference-device (non-Canon CR) patients per training fold, fewer than 5 of them with insulin observed; in fold 4 every one of them has insulin = 0, so device separates insulin, the logistic imputation model cannot estimate it and smcfcs stops (E2 pilot, tabular spline model). In the other folds the estimate rests on fewer than 5 patients. | Study lead (2026-11-14) | No (before the lock) |
| 4 | 2026-11-14 | D3, register row "Backbone benchmark (descriptive)" | Clarification, no change of a confirmatory analysis: the register row sets the candidates of the descriptive backbone benchmark. A checkpoint exposed to BRSET is excluded from it (FLAIR; KeepFIT, pretrained on FLAIR's assembly), and so is one whose pretraining data cannot be verified before the lock (VisionFM: its public fundus sources are not named); UrFound, built on FLAIR's collection without BRSET, stays and is labelled exposed to DDR. Both RETFound-DINOv2 checkpoints (MEH, Shanghai) are candidates. Excluded models and reasons are listed in PROVENANCE.md and the paper. Plan D3's rule that exposed and unknown-retinal checkpoints stay in the backbone study, labelled, still governs E17. | Plan D3 keeps exposed checkpoints in the backbone study, labelled; the register row excludes FLAIR and unverifiable models | Study lead (T3a request, 2026-11-14) | No (before the lock) |
| 5 | 2026-11-14 | S5.1, D2, register row "Tabular benchmark (descriptive)" | Extends #1 to the tabular benchmark's learners, no change of a confirmatory analysis: the logistic regression with linear terms is the routed D2 model of #1 without splines; random forest (scikit-learn >= 1.4) and XGBoost use their native missing-value handling like LightGBM and CatBoost; SVM-RBF, k-NN and MLP, which need complete inputs, use training-fold median (age, duration) or mode (sex, insulin, hypertension) imputation with a missing indicator for each variable missing in the training fold, then standardisation with the training fold's mean and SD. Every learner gets the same predictors, never device; settings are fixed, not tuned. | #1 covered the S5.1 learners only; the register row names the imputation of SVM, k-NN and MLP as [impl] | Study lead (T3a request, 2026-11-14) | No (before the lock) |
| 6 | 2026-11-30 | D7, §9 E7 | Implementation correction, no change of analysis: the driver's task lines wrote floats below 1e-2 with two significant digits, so the 50 E7 production members (25 out of fold, 5 refits, 20 E7b inner models) trained at lr 4.3e-4 instead of the selected 4.331943643138909e-4 (tuning trial 0); every other setting was exact, and the tuning trials themselves were exact. The quality step's run check refused these runs before calibration, so no downstream result was produced from them. The formatter now keeps every digit (drfair.drivers.common._fmt), prep refuses any task line whose run id differs from the one the later steps read, and production is retrained at the selected value (run 972b3db61de2). The rounded runs (ec4564b38742) are kept on the cluster and are not used for any reported result | Formatter bug found on 2026-11-30 (quality: 'unfinished members ... (of 50)'); the selected settings are pre-specified by the 1-SE rule (D7), so production must use them exactly | Study lead (2026-11-30) | No |
| 7 | 2026-12-10 | §10 step 5 (freeze-core) | Administrative note, no change of analysis: run e7/ec4564b38742 (the 50 E7 production members trained at the rounded learning rate 4.3e-4, entry 6) is listed in freeze.exclude_runs, so it is not part of the freeze_core record and is never scored on a locked set. The frozen E7 runs are the primary image-only run 972b3db61de2 (with the shared quality model) and the I2 run c63978b4c89b | Entry 6 kept these runs on the cluster but never uses them; freezing them would seal predictions on B-TEST and M-ALL for models no result uses | Study lead (2026-12-10) | No |
| 8 | 2026-12-14 | §4 E6 (declared step tabular_baselines), D2 | Implementation correction during U1b, after unsealing; descriptive step only, no change of a confirmatory analysis: the frozen D2 (routed) tabular models of feature set core4_htn (spline_lr) take hypertension as a fixed covariate, which was complete in B-DEV, so D2's routing by the four core variables did not cover it, and a locked-set patient without hypertension stopped the step (D2Error, job 8607700). Such a patient is now scored by the frozen core4 model of the same learner: D2's own rule (each patient gets the model of the variables observed) applied to hypertension. The number of patients so scored is reported per set (counts below 5 suppressed). No model is refitted or re-selected; the tree learners keep their native missing-value handling; every other declared step had already run and is unchanged (drfair.tabular.train_tabular.score_with_fallback) | Hypertension missingness on the locked sets was not anticipated when D2 routing was specified for B-DM; reporting the learner as not estimable would drop a pre-specified baseline, and a complete-case evaluation would compare learners on different patients | Study lead (2026-12-14) | No |
| 9 | 2026-12-15 | §9 E10, E13, E14 (S11.1); D10 items 2-7; D11 (S9.3); S9.1, S9.4 | Scope correction recorded after `unseal-core` but before any core result was read: the unsealed outputs and their SHA-256 are listed in `protocol/unseal_inventory.txt`; no result value has been exported or displayed (only the key names and value types of the H1, H7a, H7b and H6b result files were printed, to design their export); this entry is pushed to the public protocol repository before H1 is opened. These pre-specified core analyses were not among the 13 declared U1b steps, so the unsealing guard, which checks the declared list, did not detect their absence. Rule applied: no new forward pass of an image model on locked-set images. Handling, fixed now: (a) computed from the sealed predictions and the frozen models, labelled "pre-specified, implemented after unsealing": equity (S9.4), shift attribution (S9.3), D10 items 2 and 4-7 for L1 (and for the frozen-embedding family where D10 defines them), and the L1 part of test-time missing-metadata robustness (S11.1); (b) on B-DEV only: E10 reliance (excess-encoding probes; I2 counterfactual changes) and D10 item 3 (complete-case nested likelihood-ratio tests); (c) not performed: S11.1 for I2 and reliance on the locked sets, because both need new image-model forward passes on locked images. The (a) analyses read locked labels and metadata in phase X through a new guard purpose `core_post`, allowed only for their modules and logged in `locked_access.log`; the extension track, if run later, is therefore developed after these reads and says so. Implementation choices not fixed by the protocol are listed in the appendix to this entry and are fixed before any locked-set run; each analysis is built and tested on synthetic and B-DEV data first, and writes to `results/core_post/`, never to the recorded `results/core/`. Claims are limited accordingly: the student's reduced demographic reliance rests on development-data evidence only. | Implementation gap found on 2026-12-15 while preparing the core reporting; deciding before any result is read keeps the choice independent of the outcomes | Study lead (2026-12-15) | Yes, secondary and exploratory results only: it adds the (a) results on locked sets; no family A or B result (plan §4) is changed |


## Appendix to entry 9: implementation choices, fixed on 2026-12-15 before any locked-set run

Revised on 2026-12-15, before this entry was published and before any locked-set run: probes fitted within each fold
(E3, E4); items A4, A6, B3, C1, C2, C3, C6 and D2 made precise.

Where a choice follows the plan, the section is given; "new" marks a choice the plan leaves open.

**General**
- G1 (new). Each analysis is code with unit tests on synthetic data, then runs on B-DEV out-of-fold data and is checked
  there, before any locked-set run. Outputs go to `results/core_post/<analysis>/`; the 20 files of the `unseal_core`
  record are never rewritten.
- G2 (new). Locked-set inputs: sealed predictions (ledger hash checked), the frozen L1 and quality components, labels and
  metadata through `DataAccess` with purpose `core_post` (phase X, logged). No image model runs on a locked image.
- G3 (plan §4). Intervals are 95%. Exploratory and secondary analyses use 2,000 bootstrap resamples, patient-cluster
  (super-patient group) resampling, stratified by outcome (and by level where stated). Counts below 5 follow the register
  rows on aggregate tables and on the disclosure of pre-specified performance estimates.
- G4 (new). Seed 42 for every random step not otherwise seeded.

**A. Equity (S9.4, D11)**
- A1 (plan §3.6, D11). Systems: the student, image-only and fusion systems at their frozen system thresholds (primary
  operating point 0.90) on M-ALL, V_adq, any referral counting as referred; disease level (V_ref, frozen disease
  thresholds) on B-TEST.
- A2 (plan §4). Variables: age band (< 50 / 50-64 / >= 65), sex, duration (< 10 / >= 10 years), education tier
  (low 1-2 / middle 3-4 / high 5-7), insurance, device. A patient missing a variable is left out of that variable only;
  the number is reported.
- A3 (plan §4). Per level: FNR among primary positives and FPR among primary negatives, Wilson 95% CI.
- A4 (new). Sparse levels: a level with fewer than 10 positives (for FNR) or 10 negatives (for FPR) is merged with an
  adjacent level for ordered variables (age band, duration, education tier), choosing, for a middle level, the adjacent
  level with fewer positives (or negatives), and repeating until every level has at least 10; for unordered variables
  (insurance, device) sparse levels are merged into "other". With fewer than two levels left, the variable is reported
  as not estimable for that outcome.
- A5 (plan §4 m-out-of-n; size new). Worst-group FNR (maximum over levels) and maximum gap (maximum minus minimum) per
  variable: m-out-of-n bootstrap with m = ceil(n^0.8) per level, 2,000 resamples, stratified by level x outcome.
  Sensitivity: m = n/2.
- A6 (plan §4, D15; structure new). GEE, logistic link, fitted separately among positives (outcome: missed) and among
  negatives (outcome: false positive); one model per variable, the variable categorical with the largest level as
  reference; clusters are super-patient groups; independence working correlation; robust (sandwich) standard errors;
  Wald test of the variable. Holm across the six variables within each set x system x outcome. If a variable's GEE
  does not converge or shows separation (a level with no events), that variable is reported as not estimable for that
  outcome.
- A7 (D15; method new). Empirical-Bayes beta-binomial shrinkage of the level FNRs (method-of-moments prior per
  variable), descriptive.
- A8 (D11). Calibration intercept and slope of the deployed probability per age band, descriptive.

**B. Shift attribution (S9.3, D11)**
- B1 (D11). Contrast B-TEST -> M-ALL for the image-only, fusion and student models (deployed scores; V_ref).
- B2 (D11). Factors: case mix P(Y) and metadata given label P(M|Y), M = the core four; residual = total minus both,
  described as "unexplained by the measured variables".
- B3 (new). B-TEST is reweighted towards M-ALL: P(Y) by the prevalence ratio; P(M|Y) by a density ratio from a logistic
  classifier (B-TEST vs M-ALL) on the core four with missing indicators for duration and insulin, fitted within each
  outcome, 5-fold cross-fitted; weights clipped at the 95th percentile and Kish n_eff reported (as D9). Overlap is
  reported (the classifier's score distributions by set). A core variable absent, or recorded for under 5% of patients,
  in either set is left out of the density ratio, and this is stated.
- B4 (new). Shapley shares over the two factors, averaging both orders.
- B5 (new). Metrics: AUROC, sensitivity and specificity at the frozen disease threshold (their P(Y) share is zero by
  construction, and is reported as such), Brier score and calibration intercept.
- B6 (new). Intervals: 2,000 resamples, each set resampled separately and stratified by outcome; the density-ratio
  classifier is refitted in every resample.

**C. D10 items 2-7**
- C1 (D10 item 2; contrasts new). Leave-one-out contrasts (full model vs full minus v) and add-one-in contrasts ({v} vs
  the empty subset) for each of the four variables, on M-ALL and B-TEST, for L1^ref and the frozen-embedding family:
  paired DeLong for delta-AUROC, paired bootstrap (2,000) for delta-log-loss; Holm across the four variables within
  set x family x contrast type. On locked sets the frozen-embedding family is included only if its locked-set
  embeddings already exist and verify against their recorded hash (as U1b's D10 step used them); no embedding is
  computed now, and otherwise C1 and C3 cover L1 only.
- C2 (D10 item 3). B-DEV complete-case patients only: logistic regression of the outcome on the out-of-fold calibrated
  image logit plus each variable, spline-coded with the knots of the final all-B-DEV L1 fit; likelihood-ratio tests
  for adding each variable to the
  image-only model and for dropping it from the full model; descriptive.
- C3 (D10 item 4; settings new). Permutation importance: within a set, the observed values of a variable are permuted
  among the patients who have it (missingness unchanged), 200 permutations; mean delta-AUROC and delta-log-loss with
  their 2.5-97.5 percentiles over permutations. Counterfactual changes, applied only to patients with the variable
  observed: sex flipped; insulin flipped; age +/- 10 years, bounded so that age stays within the B-DEV observed range
  and at least the patient's duration; duration +/- 5 years, bounded to [0, age]. Reported: mean |delta p| and the
  share of patients whose fusion-system decision (L1^adq, frozen threshold) changes. Model reliance only.
- C4 (D10 item 5; form new). Effect modification: logistic regression of the outcome on z_p, v and z_p x v (age and
  duration linear, sex and insulin binary), one variable at a time, complete cases, fitted separately on B-DEV
  out-of-fold data, B-TEST and M-ALL; robust standard errors clustered by super-patient group; descriptive.
- C5 (D10 item 6). Delta-AUROC of L1^ref over L1(empty) within insulin yes / no and within duration < 10 / >= 10 years, on
  M-ALL and B-TEST, paired DeLong; a stratum with fewer than 10 positives or 10 negatives is not estimated.
- C6 (D10 item 7; method new). Difference of each variable's Shapley contribution between M-ALL and B-TEST, unpaired
  bootstrap (2,000), descriptive. Value function: AUROC of the frozen routed subset model for each subset of the core
  four; exact Shapley over the 16 subsets.

**D. Test-time missing-metadata robustness, L1 part (S11.1)**
- D1 (S11.1). L1^ref (AUROC) and L1^adq (system FNR per age band at the frozen fusion threshold), on M-ALL and B-TEST.
- D2 (S11.1 rates; mechanisms' form new). Masking rates 0, 25, 50 and 75%. MCAR: each core variable masked separately.
  MAR: duration and insulin masked with odds rising by a factor of 2 per 10 years of age, intercept calibrated to the
  rate. SES-patterned: duration and insulin masked twice as often in the lowest education tier, calibrated to the rate;
  this mechanism applies to M-ALL only, because B-TEST has no education tier.
- D3 (D2). Masked patients are routed to the subset model of their remaining variables; nothing is imputed.
- D4 (new). 50 random masks per setting; mean and 2.5-97.5 percentiles over masks.

**E. Reliance on B-DEV (E10, S9.1)**
- E1 (D8). Models: image-only (run 972b3db61de2), the student S-MKD+HSIC (primary) and S-MKD; the frozen pretrained
  backbone as a reference.
- E2 (new). Embeddings: pooled penultimate backbone features from each outer fold's seed-1 model, for its own
  out-of-fold patients, averaged over the patient's V_ref images; no patient is embedded by a model that trained on it.
- E3 (new). Probes are fitted within each outer fold, on that fold model's own out-of-fold patients only: sex and
  insulin by L2-penalised logistic regression (AUROC), age and duration by ridge regression (R^2), penalty chosen by
  inner 5-fold CV within those patients over 9 log-spaced values from 1e-4 to 1e4; patients missing the attribute are
  left out for it. The metric is averaged over the five folds. Embeddings from different fold models are never pooled
  in one probe. The pretrained-backbone reference is probed the same way, fold by fold.
- E4 (D8). Excess encoding = probe metric of the model minus that of the image-only model in the same fold, averaged
  over folds; paired patient bootstrap (2,000) within folds, probes refitted in each resample, 95% CI.
- E5 (D8, D10 item 4). I2 counterfactual changes on B-DEV: the I2 fold models (all five seeds, as for its out-of-fold
  scores) score their own out-of-fold patients with the metadata changed as in C3; reported: mean |delta logit|, mean
  |delta p|, and the share crossing I2's out-of-fold disease threshold at the 0.90 operating point.

## Entry 10 (recorded after the appendix to entry 9, so that this file stays append-only)

| # | Date | Section | What changed | Why | Decided by | Affects locked results? |
|---|---|---|---|---|---|---|
| 10 | 2026-12-16 | Arm A (shift-weighted) and arm B1 operating points; D10 (reading of L1 and the tabular baselines); D2 imputation (sensitivity only) | Post hoc descriptive additions, declared on 2026-12-16 after the core secondary export (`reports/core/secondary.md`, SHA-256 `45cb7549f372ed38e39944fdedf712f04be43bfc22b9d85f671edd919812c7f1`) had been read, and before either addition was implemented or computed. Label: every entry 10 result is reported as "post hoc, declared after reading the core secondary export", distinct from entry 9's "pre-specified, implemented after unsealing". Rule applied: no new forward pass of an image model on locked-set images; only the sealed predictions, the frozen components, labels and metadata are used. Locked-set labels and metadata are read in phase X through the guard purpose `core_post` (logged in `locked_access.log`); outputs go to `results/core_post/e10_b1_cost/` and `results/core_post/e10_associations/`. (10.1) The cost of the arm B1 and arm A operating points: specificity and referral rate, with the frozen thresholds and an oracle reference as yardsticks. (10.2) The associations of the four core variables with referable DR, by dataset, without and with the frozen image-only logit. Methods and the wording of results are fixed in the appendix to this entry. | The secondary export reports coverage at the locally calibrated thresholds without its cost in specificity and referrals, and D10 attributes the fusion deficit on M-ALL to age and insulin in the model's reliance without showing how their associations with the outcome differ between datasets; both are needed to interpret results already read, and declaring them before computing them keeps their methods and wording independent of their values | Study lead (2026-12-16) | Yes, post hoc descriptive results only: no family A or B result (plan §4) and no entry 9 result is changed |


## Appendix to entry 10: methods and wording, fixed on 2026-12-16 before anything was computed

All entry 10 results are post hoc, declared after reading the core secondary export; every table and figure that shows
one says "post hoc (DEVIATIONS entry 10)".

**General**
- K1. As entry 9 G1-G4: code with unit tests on synthetic data, then a run on B-DEV data checked there, before any
  locked-set run; 95% intervals; seed 42 for every random step not otherwise seeded; counts below 5 follow the register
  rows. No image model runs on a locked image.

**10.1 Cost of the operating points**
- L1. Thresholds. On M-TEST, per age band (< 50 / 50-64 / >= 65) and overall: (i) the B1.1 marginal and PAC thresholds,
  student and image-only; (ii) the B1.3 marginal and PAC thresholds where PAC is available; (iii) the frozen primary
  thresholds, as a reference; (iv) the oracle reference (L3). On M-ALL: the arm A shift-weighted thresholds; a
  threshold of minus infinity is reported as "refers all patients in the band".
- L2. Quantities. The number of positives and of negatives per band; specificity among primary negatives and the
  referral rate (share of patients referred), each with a Wilson 95% CI; at model level (score at or above the
  threshold, among assessable patients) and at system level (any referral, quality referrals included, as in the system
  tables; for B1.3 with its local quality stage).
- L3. Oracle reference: per band, the highest threshold at which sensitivity among that band's M-TEST positives is at
  least 0.90; overall, one such threshold over all M-TEST positives. Labelled "oracle reference, chosen on test labels;
  optimistic by construction". Not computed for a band with fewer than 10 positives on M-TEST, which is reported as
  "not computed: fewer than 10 positives".
- L4. Wording. No acceptability threshold is pre-specified. Results are described as "the cost of the coverage
  guarantee", compared with the frozen thresholds and the oracle reference, and never called clinically acceptable or
  unacceptable. Differences between thresholds are described, not tested.

**10.2 Associations of the core variables with the outcome, by dataset**
- M1. Data. B-DEV and M-ALL, one row per patient; outcome: the primary referable-DR label.
- M2. Models, fitted separately in each dataset: (i) logistic regression of the outcome on the four core variables
  jointly; (ii) the same plus the frozen image-only logit (B-DEV: the out-of-fold calibrated image logit, as in entry 9
  C2; M-ALL: the sealed image-only prediction on the logit scale). Age per 10 years and duration per 5 years as linear
  terms; sex and insulin binary. These are not L1's spline form. Standard errors robust, clustered by super-patient
  group (as entry 9 C4). No model from this item is used for prediction.
- M3. Missing data. Main analysis: complete cases, with the complete-case fraction (and the outcome prevalence among
  complete cases and among all patients) reported per dataset. Sensitivity analysis: the D2 multiple imputation,
  applied in each dataset, estimates combined by Rubin's rules.
- M4. Between-dataset comparison: for each variable and model, the ratio of odds ratios (M-ALL over B-DEV) with a Wald
  95% interval on the difference of log odds ratios, SE = sqrt(SE_M-ALL^2 + SE_B-DEV^2) (independent datasets).
- M5. Multiplicity and wording. Four variables in two models give eight ratios; their intervals are unadjusted and
  descriptive, and a single interval excluding 1 is not read as a finding on its own. Results are "associations",
  never causal. An association is described as "different between datasets" only when the interval of its ratio of
  odds ratios excludes 1, and always with the unadjusted caveat.
- M6. Coding check, before interpretation: the definition, coding, units and observed range of age, sex, diabetes
  duration and insulin use are compared between BRSET and mBRSET (documentation and data); any difference is reported
  before the associations are interpreted, since a changed odds ratio may then reflect measurement rather than a
  different relationship.
- M7. This item complements entry 9 C2 (B-DEV, spline form, likelihood-ratio tests) and C4 (one variable at a time,
  with its interaction with the image logit); it replaces neither.

## Addendum to entry 10, recorded on 2026-12-18 after the coding check (M6) and before any locked entry-10 result was computed

Recorded after reading only the coding check of M6 (`results/core_post/e10_associations/coding_check.json`, SHA-256
`72d719bba9826acf004264967579293bd00425abb43b919b2cdeb64288ff0aad`; export `reports/core_post/e10_coding_check.csv`, SHA-256 `3f8e2afdb885a63b8f04241993f8278912275c5f5aec790be324b20ef372f18b`), which carries no outcome, and the B-DEV run of
10.1 (development data). No locked result of 10.1 or 10.2 existed. Code: T9 and T9b, merged at `583f548`. Every result of
entry 10 remains "post hoc, declared after reading the core secondary export".

**N1. Open choices, and the scale of the image logit in model (ii).**
- 10.1: `oracle_positives` = assessable (the positives B1's coverage and the frozen thresholds are defined on);
  `partial_overall` = not_computed (an overall row over some bands is not the policy's overall).
- 10.2, imputation: `mi_constant_auxiliary` = drop (the device indicator is constant on M-ALL, which the coding check
  confirms); `mi_unsupported_patients` = exclude, with the count reported; `mi_interval` = rubin_t.
- 10.2, the image logit (replaces M2's wording "the out-of-fold calibrated image logit" and settles `bdev_image_logit`
  and `m_all_logit_scale`): model (ii) uses the **uncalibrated** patient image-only logit z_p (V_ref) in both datasets,
  in B-DEV the out-of-fold z_p over the run's seeds (the input L1 was trained on), in M-ALL the sealed z_p. Reason: the
  patient recalibrator is linear in the logit, p = sigma(a + b z_p) (`drfair.calibrate.recalibrate`). On M-ALL one
  frozen map applies, which leaves the metadata odds ratios unchanged. On B-DEV the nested development calibration is a
  different map for each outer fold (seed 1), which does not reduce to one linear map and could shift them. The
  uncalibrated logit puts model (ii) on one scale in both datasets, the scale the fusion layer (L1, D10) and D2's
  imputation use. Only the logit's own odds ratio depends on the scale; it is reported per unit of z_p. Entry 9 C2 is
  not affected. Until T9c adds this option, `bdev_image_logit` stays null and 10.2 refuses to run.

**N2. Referral rate (10.1, L2).** The share referred among the row's primary population (positives + negatives): at model
level the assessable positives and negatives, at system level all positives and negatives, in U or not. Its denominator
is positives + negatives. The all-patient referral rate is withheld from the export because, together with the exported
rate, it would disclose a count below 5 (the indeterminate patients of a row); it is kept in the results on the cluster.
The workload over everyone screened at the frozen thresholds is reported in the core system tables.

**N3. Coding check (M6), reported before interpretation.**
- Sex is coded oppositely at source (BRSET 1 = male, 2 = female; mBRSET 0 = female, 1 = male) and harmonised to F / M.
- Diabetes duration is parsed from free text in BRSET and numeric in mBRSET; mBRSET age is top-coded at 90.
- Age differs in distribution: 5th-95th percentiles 19-83 years in B-DEV, 41-79 years in M-ALL.
- Duration and insulin are missing for 27% and 34% of B-DEV patients, and for about 1% of M-ALL patients.
- Insulin use is 52% among observed B-DEV patients and 21% in M-ALL.
- To be added to the coding check (T9c), before 10.2 is interpreted: the share of non-empty BRSET duration entries that
  failed parsing (a missingness mechanism distinct from an empty field); and diabetes-type indicators outside the core
  four: in B-DEV, the share with type 1 diabetes recorded in the free-text `comorbidities` field (a lower bound, since
  free text is incomplete), overall and by age (< 41, 41-79, >= 80 years); in M-ALL, insulin crossed with oral
  antidiabetic treatment (`oraltreatment_dm`, a type 2 proxy). Counts follow the suppression rules.

**N4. Interpretation rule.** For age and insulin, a ratio of odds ratios whose interval excludes 1 is reported with the
caveat that the age range, and plausibly the diabetes-type mix, differ between datasets (with the indicators of N3); it
is not described as a different relationship.

**N5. Common-age-range sensitivity analysis.** Models (i) and (ii), complete cases, refitted in both datasets restricted
to ages 41-79 years (M-ALL's 5th-95th percentiles, taken from the coding check, which carries no outcome), with the
ratios of odds ratios; the number of patients per dataset after the restriction is reported. Same wording rules (M5,
N4); agreement or disagreement with the main analysis is described, not used to choose which result to lead with.
Reading stated in advance: if the insulin log odds ratio of B-DEV restricted to 41-79 is closer to M-ALL's than the
unrestricted B-DEV estimate is, this is described as consistent with the diabetes-type explanation; if not, as
weakening it.

**N6. Order.** 10.1 (`e10_b1_cost --locked`) may run once this addendum is published. 10.2 runs only after T9c has added
N1's logit option, N3's indicators and N5, the coding check has been re-exported with N3's additions and read, and
`bdev_image_logit` is set to the new option in a commit that cites this addendum.

## Entry 11 (recorded after the addendum to entry 10, so that this file stays append-only)

| # | Date | Section | What changed | Why | Decided by | Affects locked results? |
|---|---|---|---|---|---|---|
| 11 | 2026-12-22 | Disclosure register (PROTOCOL.md §1): small counts in shared reports | Two register rows, recorded after the joint disclosure audit of the shared reports (code T9e-T9g, `drfair.audit.joint_check`) and before any export applies (a). (a) **Zero count of a missing-value level.** A count of exactly 0 in a level named missing, unknown, not recorded or nan, where the level has no patient, is printed as 0 and needs no complementary suppression: it shows the variable is complete and says nothing about any patient. A count of 1 to 4 in such a level stays suppressed; a 0 in any other level, or in a missing-value level with patients, stays masked. (b) **Missing-value levels are outside the row "Disclosure of pre-specified performance estimates".** That row covers pre-specified estimates by band; a count below 5 in a missing-value level stays under full suppression (with complementary cells), whatever estimate is shown beside it. Decided on 2026-12-20 and applied by the checkers from T9f (2026-12-21), where it flagged no shared file. Exports read when (a) was declared: `reports/core_post/e10_coding_check.csv` SHA-256 `3f8e2afdb885a63b8f04241993f8278912275c5f5aec790be324b20ef372f18b`, `reports/core_post/e10_coding_check_v2.csv` SHA-256 `3f8e2afdb885a63b8f04241993f8278912275c5f5aec790be324b20ef372f18b`. | (a) The joint audit found that the coding check masks the "sex not recorded" count, and one sex beside it, while `core/system_subgroups.csv` and the development subgroup tables print both sexes; the masked counts could be worked out, and every one of them is 0 (checked on the cluster, values not exported). Masking a zero that other shared files already imply protects no patient and forces an unneeded complementary mask. (b) A missing-value level is a leftover category, usually under 5 patients, where an estimate means nothing, so the reason for the performance-estimate row does not apply | Study lead (2026-12-22) | No: only which cells of shared reports are masked; no estimate, interval or decision changes |

## Entries 12 and 13 (recorded after entry 11, so that this file stays append-only)

| # | Date | Section | What changed | Why | Decided by | Affects locked results? |
|---|---|---|---|---|---|---|
| 12 | 2026-12-24 | Disclosure register (PROTOCOL.md §1): equity estimates of entry 9 (appendix A) | A register row, recorded before any entry-9 run: **deliberate disclosure of the pre-specified equity estimates of S9.4 on merged levels.** For the variables of appendix A2, on levels as merged by A4 (at least 10 positives for an FNR, at least 10 negatives for an FPR), the export shows the A3 rates with their Wilson intervals and denominators, A5's worst-group values and maximum gaps, A6's GEE odds ratios and Wald tests, and A7's shrunken rates, even where a level has fewer than 5 errors. An A3 rate shown with its denominator gives the level's number of errors exactly, as does an A5 worst-group value, which is one of those rates: this is the same kind of deliberate disclosure as the row on pre-specified performance estimates by age band. A6 odds ratios, intervals and tests are exported rounded to 3 decimals and without the intercept, but they are ratios of whole numbers and can still leave a single table of counts with a published total; A7 shrunken rates with their printed prior give back the level's patients and errors, which this row already shows. The row does not cover missing-value levels (entry 11 (b)): the equity tables must not make any suppressed count of a missing-value level (its patients, its errors or its non-errors) derivable that files shared before them do not already give, whether from the visible levels, a published total, the system's sensitivity or specificity, or any other shared table (checked with the joint audit and the nested check). The handling depends on the read-only nested check (T10d), run on the shared files before the export; it reads their disclosure structure only, not any equity result. (i) Where such a count is not derivable from files already shared, the export leaves out, for that variable and outcome only, the per-level A3 rates and denominators, the A5 values and the A7 rates with their prior; where the odds ratios, read with a published total or any other shared table (their intervals and Wald tests included), leave a single value for such a count, or where a linked table gives a level's rate, it leaves out the odds ratios and tests of that variable and outcome as well; the paper presents what remains and states what was withheld. (ii) Where the check shows that the count is already derivable exactly from files shared before the export (for example `core/system_subgroups.csv`), withholding protects nothing: the equity results of that variable and outcome are reported in full, except anything that would give a count the already-shared files do not give, which stays under (i). The existing disclosure is recorded in a dated entry as a breach of this register's rule, naming the file and the cells and stating that further withholding would protect nothing; whether to change the earlier table is decided separately. Patient counts other than these denominators follow the register as before. **Equity results are not cited as evidence for the student's reduced demographic reliance**: entry 9 limits that claim to development-data evidence (analysis E); equity reports differences in error rates across groups on the locked sets. | Without the row, any variable with a level of fewer than 5 errors would show no estimate, which would blank much of a pre-specified secondary analysis (most for the student on B-TEST). The estimates are pre-specified (S9.4, D11) and the levels are merged to at least 10 events before any is shown; error counts are model outcomes within groups whose sizes are shown anyway | Study lead (2026-12-24) | No result changes: it decides which pre-specified estimates are shown in shared reports; the export needs changes (T10c, T10d) before any entry-9 export |
| 13 | 2026-12-24 | Disclosure register (PROTOCOL.md §1): exclusion counts of the patient flow | A register row: **the exact counts of the patients removed before the analysis populations are formed** are shown in the patient-flow diagram and its text: the cross-dataset duplicate removals (step 1), the patients whose referable status cannot be determined (step 3, the "unknown" category of plan §3.2) and the super-patient reassignment (step 4). They are never split by outcome, set or subgroup. Steps 1 and 4 are already stated in PROTOCOL.md §7. **This row supersedes no earlier row.** Step 3 is the cell `excluded["referable status cannot be determined (§3.2 unknown)"]` of `splits/counts.json`, not the cell the salted commitment of that file protects (a set's `indeterminate_groups`, which follows from the other cells), and it shares no patient with the counts entry 10's addendum N2 withholds (undetermined patients are removed before the sets are formed, so N2's rows hold indeterminate patients only): both earlier withholdings stand unchanged. Step 3 could already be worked out from two shared reports (the "mBRSET post" total of `audit/cohort/missingness.csv` less the M-ALL total of the core tables) and is stated in the code's data configuration. Further flow steps (5 and 6) are not covered until `drfair.audit.flow_steps` has classified them. | STARD 2015 and TRIPOD+AI ask for a complete participant flow; an exclusion count with no outcome, set or other attribute carries little risk, and two of the three are public already | Study lead (2026-12-24) | No result changes: it decides what the flow diagram may show |

## Addendum to entry 9, recorded on 2026-12-24: its 31 open implementation choices, declared before any entry-9 run (B-DEV or locked)

The code of entry 9's analyses (T10a for A-D, T10b for E) keeps every choice its appendix does not settle as `null` in `configs/core_post/default.yaml`; a locked run refuses while one is null. The 31 choices are declared here, before any B-DEV or locked run of entry 9, so no result of either informs them. Each declared value was the recommended option; each was checked against the appendix item named.

**Revision after a B-DEV run.** The appendix puts B-DEV runs first (G1) to catch problems on development data. A choice may therefore be changed after a B-DEV run, and only before any locked run of that analysis, by a further dated addendum to entry 9 that states what the B-DEV run showed and why the choice changes. The G1 gate then requires a new B-DEV run at the commit that records the change. No choice changes after a locked run of its analysis.

**C2 and the calibration of the image logit.** The project's recalibrator is Platt's, a + b z, linear in the logit, and the image logit enters the C2 regressions as one linear term. A single linear transform common to all patients would be absorbed by the regression's own intercept and slope, and could not change the likelihood-ratio tests. The cross-fitted logit, however, is calibrated with (a, b) fitted separately for each outer fold, so the pooled calibrated logit is a fold-wise linear transform of the raw one: the fold-to-fold differences in (a, b) are not absorbed, and the choice can change the coefficients and tests slightly. C2 uses the calibrated logit because its appendix item says "calibrated"; entry 10's addendum (N1) chose the raw logit for entry 10's own model, and the two are not meant to agree.

| Key (`configs/core_post`) | Appendix | Declared | Other option | What it decides |
|---|---|---|---|---|
| `e9_shared.cluster_strata` | G3 | `whole_groups` | `within_outcome` | a super-patient group with a positive and a negative member is drawn whole, in the positives' stratum |
| `e9_equity.merge_tie` | A4 | `lower` | `higher` | a sparse middle level whose two neighbours have equally many events is merged with the lower one |
| `e9_equity.merge_order` | A4 | `fewest_first` | `lowest_first` | of several sparse levels, the one with the fewest events is merged first |
| `e9_equity.sparse_other` | A4 | `merge_smallest` | `leave_out` | an "other" level still below 10 is merged with the smallest remaining level, repeating until every level has at least 10 |
| `e9_equity.mn_unit` | A5 | `groups` | `patients` | n and m of the m-out-of-n bootstrap count super-patient groups (G3's clusters) |
| `e9_equity.mn_interval` | A5 | `scaled_basic` | `percentile` | the m-out-of-n interval is the scaled basic interval of drfair.stats.intervals |
| `e9_equity.holm_family` | A6 | `six` | `estimable` | Holm runs over the six variables; a variable not estimable counts with p = 1 |
| `e9_equity.eb_moments` | A7 | `weighted` | `unweighted` | the method-of-moments prior is weighted by level size |
| `e9_equity.calibration_score` | A8 | `as_a1` | `v_ref` | calibration per age band uses V_adq on M-ALL and V_ref on B-TEST, as A1 |
| `e9_equity.calibration_sparse` | A8 | `not_estimated` | `merge` | a band with fewer than 10 positives or 10 negatives is not estimated (C5's rule) |
| `e9_shift.missing_age_sex` | B3 | `indicator` | `exclude` | a patient without age or sex stays in, with a missing indicator |
| `e9_shift.clip_scope` | B3 | `within_outcome` | `pooled` | the 95th-percentile clip of the weights is taken within outcome, where the ratio is fitted |
| `e9_shift.crossfit_unit` | B3, B6 | `groups` | `patients` | the five cross-fitting folds split super-patient groups, so copies of a drawn patient stay in one fold |
| `e9_d10.c2_image_logit` | C2 | `crossfit` | `nested` | the out-of-fold calibrated image logit is the image-only run's cross-fitted one (dev_ref_crossfit) |
| `e9_d10.c3_population` | C3 | `primary` | `all` | the counterfactual changes are applied to the primary patients, as the permutations |
| `e9_d10.c3_outside_bounds` | C3 | `unchanged` | `clip` | a patient already outside the B-DEV age range keeps the bound as it is (the change is not clipped further) |
| `e9_d10.c3_decision` | C3 | `three_way` | `referred` | a changed decision is any change among disease referral, re-imaging and none (plan section 3.5) |
| `e9_missing.rate_base` | D2 | `observed` | `all` | a masking rate is a share of the patients who have the variable |
| `e9_missing.mask_draw` | D2 | `bernoulli` | `exact` | each patient is masked by one Bernoulli draw at the calibrated probability |
| `e9_missing.pair_masking` | D2 | `independent` | `together` | under MAR and SES, duration and insulin are masked by separate draws |
| `e9_missing.ses_twice` | D2 | `probability` | `odds` | "twice as often" doubles the masking probability, capped at 1 |
| `e9_missing.no_driver` | D2 | `overall_rate` | `never` | a patient without the variable that drives the mask (age for MAR, education tier for SES) is masked at the overall rate |
| `e9_reliance.embedding_views` | E2 | `both` | `identity` | an embedding averages the image and its mirror image, as every score does |
| `e9_reliance.pretrained_input` | E1 | `as_models` | `own` | the pretrained reference sees the images at the fine-tuned models' size and preprocessing |
| `e9_reliance.feature_scale` | E3 | `zscore` | `none` | probe features are standardised in the patients fitted |
| `e9_reliance.probe_evaluation` | E3 | `nested` | `same_cv` | the probe metric comes from patients held out from the choice of the penalty too |
| `e9_reliance.probe_metric` | E3 | `pooled` | `averaged` | within a fold, the metric is computed once over all held-out predictions |
| `e9_reliance.penalty_score` | E3 | `metric` | `loss` | the penalty is chosen by AUROC (binary attributes) and R^2 (continuous ones) |
| `e9_reliance.probe_split_unit` | E3 | `groups` | `patients` | super-patient groups stay together in every probe split |
| `e9_reliance.excess_interval` | E4 | `percentile` | `basic` | the 95% interval of the excess encoding is the percentile interval, as elsewhere in the project |
| `e9_reliance.i2_calibration` | E5 | `final` | `crossfit` | E5 uses I2's final recalibrator, as every frozen threshold does |

## Entry 14 (recorded after the addendum to entry 9, so that this file stays append-only)

| # | Date | Section | What changed | Why | Decided by | Affects locked results? |
|---|---|---|---|---|---|---|
| 14 | 2026-12-27 | D6 (I2 FiLM), D7 (its tuning), D8 (teachers and students' targets); contrast S2 (plan §4); entry 9, item E5 | A fault found after unsealing, declared here; no model, prediction or number changes. (a) **I2 never received insulin.** The I2 run e7/c63978b4c89b, the D8 teachers (d8_teachers/c63978b4c89b) and the two I2 runs of the E2 pilot (e2_full/53e8693d7544, e2_image/068d731bbf67) received insulin as missing for every patient, in training and in scoring, on every set they scored; so did the trials of I2's tuning, which train through the same code. I2 is therefore the image with age, sex and diabetes duration, and is described so wherever it is reported. On B-DEV, insulin is missing for 34% of the patients in the table and for 100% at the input of all 72 members of these runs, and in each of them the insulin bias, which only a recorded value can train, is still exactly 0, its starting value; age, sex and duration arrive as recorded. (b) **Age, sex and duration reach I2 but hardly move it.** In float32 (one member, 64 B-DEV images), changing one of them (sex flipped, age by 10 years, duration by 5 years) moves the logit by 0.011 at most, below one bfloat16 step at the logits' typical size (median absolute logit 4.6, step 0.031); bfloat16 is the precision I2 was scored in, and no stored bfloat16 pass of the 25 out-of-fold members shows a change of more than that step. Another patient's whole metadata row moves the logit by 0.012 at the median and 0.079 at most. **S2 (I2 minus image-only) therefore compares, in practice, two image models. It does not test whether metadata add information to the image**, and it is not cited for or against that. (c) **D8.** H7a and H7b stand as measured. The students were distilled from teachers whose output barely depends on metadata (SD of a target logit over the 64 drawn rows: median about 0.01), so the paper must not say the students learned from a teacher that relied on metadata. (d) **E5.** The insulin row reads "not received by the model", not an effect of 0. (e) **What is kept.** The frozen models and the sealed predictions stand. The encoder is not corrected for them, because it would then pass insulin values that no member was trained on. I2 is not trained again: that would be a new model after unsealing, and it would need new forward passes on locked-set images, which entry 9 excludes. (f) **Not affected:** the L1 fusion, the tabular baselines, the students' HSIC penalty and entry 9's analyses A to D, which read insulin as a number. | I2's metadata encoder looks insulin up by its text. It learned the two categories as "0" and "1", but in a whole-number column with missing values pandas 2.2.3 passes "0.0" and "1.0", so no value matched and each was taken as missing, without an error. Each set is encoded as one table, in training and in scoring, so the fault reaches a whole set as soon as one of its patients lacks insulin; B-DEV, B-TEST and M-ALL all have such patients. It was found on 2026-12-26, when analysis C of entry 9 stopped on B-DEV at a patient without insulin, and measured by a read-only check on B-DEV. S2 had already been read, in the core secondary export (entry 10); this entry rests on the code, B-DEV and the shared cohort tables, not on S2's values | Study lead (2026-12-27) | No number changes. The reading of S2 on B-TEST and M-ALL changes, as in (b), and so does the description of I2; no family A or B result (plan §4) is changed |
