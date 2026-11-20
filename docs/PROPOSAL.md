# AudioGuard — Project proposal and scope (Phase 1)

*Framework phase 1 deliverables: proposal, scope document, initial architecture. Literature matrix lives in
`reports/literature_matrix.csv` (Phase 2). Items marked **[decide]** are for you / your supervisor, not assumptions.*

## 1. Title
AudioGuard: Detecting AI-generated and voice-converted speech with hybrid CNN–BiLSTM–Attention models, evaluated on
unseen generators and recording conditions.

## 2. Problem statement
Synthetic-speech detectors often score very well on the benchmark they were trained for and degrade when the
generator, corpus, language, codec or recording environment changes. AudioGuard builds a reproducible
detection pipeline and measures how much that degradation occurs for a CNN baseline, a CNN–BiLSTM hybrid, a hybrid with
attention, and a pretrained speech encoder, under leakage-controlled splits.

## 3. Scope (from framework §1)
| Level | In scope | Status in repo |
|---|---|---|
| Core | Recording-level binary classification, bona fide vs spoof | implemented (`src/training`) |
| Research focus | Cross-generator and cross-corpus generalisation | implemented (Exp B/C configs); needs real data |
| Robustness | Resample / lowpass / mu-law / mp3 / noise / reverb test copies | implemented (`src/evaluation/robustness.py`) |
| Extension | Segment-level localisation | **not claimed.** Window scores, attention and Grad-CAM are shown as aids only |
| Stretch | Generator attribution, multilingual (MLAAD) | not implemented; separate research task |

**Out of scope / explicit non-claims:** forensic proof; identifying *which* generator made a clip; locating the exact
fake seconds without time-aligned ground truth; identity claims about a speaker.

## 4. Research questions
- **RQ (primary).** How well do hybrid deep models detect synthetic / converted speech from generators and recording
  conditions absent from training?
- RQ1 Does a CNN learn useful cues from log-Mel / LFCC? → baseline vs chance, both feature types
- RQ2 Does a BiLSTM over CNN features beat the CNN baseline? → `ablation` cnn vs cnn_bilstm
- RQ3 Does attention add measurable value or only complexity? → cnn_bilstm vs cnn_bilstm_attn
- RQ4 How much does EER change on unseen generators and on In-the-Wild? → Exp B, Exp C
- RQ5 How do compression, noise, resampling and reverberation affect error? → Exp D

## 5. Hypotheses (falsifiable; stated before running anything)
- H1: EER on In-the-Wild is higher than on the in-domain ASVspoof LA evaluation set for every model.
- H2: EER on held-out generator families is higher than on seen generators from the same corpus.
- H3: The hybrid models improve over the CNN baseline **only if** the gain exceeds seed-to-seed variation
  (≥3 seeds via `src.evaluation.ablation --seeds`). Otherwise report "no measurable gain".
- H4: Robustness conditions not used in training augmentation (resample, lowpass, mu-law, mp3) raise EER.
- Any hypothesis may turn out false; the report states the outcome either way.

## 6. Success criteria
Numeric targets are **[decide]** after the baseline exists; setting them before seeing baseline EER would be guesswork.
Fixed criteria that do not depend on results:
1. Every reported number is reproducible from a saved config, seed, manifest and checkpoint (`config.snapshot.yaml`, `env.json`).
2. No leakage: `check_leakage` passes for every split; In-the-Wild never used for training or threshold selection (`data.never_train`).
3. Thresholds/calibration chosen on dev only; test class balance reported as-is.
4. Minimum viable submission list from framework §8 is complete (see `docs/RESEARCH_PLAN.md`).

## 7. Datasets and roles
ASVspoof 2019 LA (train/dev/official eval) + WaveFake (source-aware split, generator holdouts) for development;
In-the-Wild held out as external test; MLAAD optional later. Details, licences and caveats: `docs/DATASETS.md`.

## 8. Initial architecture
Waveform → fixed-length window (default 4 s @ 16 kHz) → log-Mel (80 bins) or LFCC with per-clip normalisation →
shared ConvStack (4 blocks, channels 16/32/64/64) → one of:
(a) global pooling + FC (CNN baseline); (b) reshape to time sequence → BiLSTM → mean pool → FC; (c) BiLSTM → additive
attention pooling → FC. Optional Wav2Vec 2.0 / WavLM encoder with a classification head. Output: one logit,
> 0 = spoof. Training: BCEWithLogits (auto pos_weight), AdamW, cosine LR, early stopping on dev EER. All defaults in
`configs/default.yaml`; they are starting points, not tuned values.

## 9. Evaluation
EER (primary), ROC-AUC, accuracy, precision, recall, F1, ECE, confusion matrix; per-generator / per-dataset error
tables; multi-seed ablation. **t-DCF is not implemented** (needs ASV scores and the official scoring package); use the
official ASVspoof tools if the report must quote t-DCF.

## 10. Risks
| Risk | Mitigation |
|---|---|
| Source/speaker leakage inflates scores | group-hash splits, `check_leakage`, audit report |
| Models learn shortcuts (silence, loudness, codec, dataset identity) | per-clip normalisation, `shortcut_probe.csv` in audit, error analysis by metadata |
| WaveFake has one speaker per language | splits are by source utterance; stated as a limitation |
| Compute | start with a subset (`--max-files`, `--sample`), Colab/Kaggle GPU within quotas |
| Licence limits (MLAAD CC-BY-NC) | non-commercial research use only; do not redistribute raw data |
| Time | 6–8 week fallback in `docs/RESEARCH_PLAN.md` |
