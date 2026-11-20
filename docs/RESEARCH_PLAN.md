# AudioGuard — 14-week plan mapped to this repo

Tick boxes as you go. "Gate" = what must be true before moving on. All commands run from the repo root.
**Status (9 Nov 2026):** the annotated review and literature matrix are complete; the existing test suite passes (50 passed,
2 skipped). The In-the-Wild archive is downloaded, extracted, indexed into an external-only manifest (31,779 rows), and
audited: no decode errors, exact duplicates, or missing speaker/source/language metadata; duration/silence shortcut probes
are noted in the report. A synthetic-only CPU training smoke run and local demo/API prediction pass. WaveFake is
downloading outside the Git repository. ASVspoof 2019 LA requires organizer registration, so its data remains pending the
project owner's registration and download.

## Weeks 1–2 (framework §9): reduce research and data uncertainty first
- [x] **W1** Create Git repo (`git init`; raw audio, features and checkpoints are git-ignored, manifests may be committed), keep README objective + milestones current
- [x] **W1** Read ASVspoof 2019 evaluation plan (LA train/dev/eval protocol), WaveFake paper + Zenodo datasheet, In-the-Wild paper, one AASIST and one RawNet2/wav2vec paper
- [x] **W1** Fill `reports/literature_matrix.csv` with 11 primary papers; write the annotated synthesis and project research gap in `reports/LITERATURE_REVIEW.md`
- [x] **W1** Install `requirements.txt`; run the existing tests (50 passed, 2 skipped on Windows)
- [x] **W1** Run synthetic manifest + CPU smoke training; start local API with smoke checkpoint and verify health, model info, WAV prediction, and browser UI
- [x] **W2** Download/extract In-the-Wild archive, verify 31,779 WAVs and 31,779 manifest rows; keep it external-only
- [ ] **W2** Download ASVspoof 2019 LA + WaveFake (+ LJSpeech/JSUT real audio); read each licence; record version/date/URL in `docs/DATASETS.md`
- [ ] **W2** `python -m src.data.build_manifest --asvspoof … --wavefake … --ljspeech … --audio-info --out data/manifest.csv`
- [ ] **W2** `python -m src.data.audit --manifest data/manifest.csv --hash` → read `reports/audit/audit_report.md` (In-the-Wild-only audit complete; combined real-corpus audit awaits ASVspoof/WaveFake)

**Gate (framework §9 acceptance criteria → where to check):**
| Check | Evidence in repo |
|---|---|
| Audio loader reports decode errors cleanly | `reports/audit/corrupt_files.csv` |
| Manifest rows have stable path/label/dataset/split | `data/manifest.csv`; `tests/test_data.py` |
| Plots of real vs spoof | `reports/audit/examples_<dataset>.png` |
| No overlapping sources across splits | build step runs `check_leakage`; audit report section on overlap |
| Same config + seed → same split | `tests/test_data.py` (reproducibility) |
| Source, licence, label map, limitations recorded | `docs/DATASETS.md` (you fill the "checked" column) |
| Also: class counts match the dataset papers | `class_distribution.csv` vs paper tables — compare by hand |

## Weeks 3–14
| Wk | Work | Command / file | Milestone |
|---|---|---|---|
| 3 | Finish data audit, inspect `shortcut_probe.csv`, `duplicate_files.csv` | `src.data.audit` | Dataset inventory |
| 4 | Preprocessing check on real audio (resample, lengths, features) | `make test`; `src/preprocessing` | Validated data pipeline |
| 5 | CNN baseline on ASVspoof LA train/dev | `src.training.train --config configs/experiments/expA_official.yaml --set model.name=cnn` | Baseline checkpoint |
| 6 | Baseline evaluation + error analysis | `experiments/<run>/errors_*_by_*.csv`, `roc_*.png` | Baseline report |
| 7 | CNN–BiLSTM | `--set model.name=cnn_bilstm` | Hybrid checkpoint |
| 8 | Attention variant, **multi-seed** ablation | `src.evaluation.ablation --seeds 1337 2024 7` | Ablation results |
| 9 | Wav2Vec 2.0 / WavLM (`pip install transformers`) | `--set model.name=wavlm` | Advanced comparison |
| 10 | Exp B (In-the-Wild) + Exp C (held-out generators) | `expB_cross_corpus.yaml`, `src.data.splits --holdout …` + `expC_*.yaml` | Generalisation report |
| 11 | Exp D robustness + Grad-CAM | `src.evaluation.robustness`, `src/explainability/gradcam.py` | Robustness report |
| 12 | Backend integration with the final checkpoint | `AUDIOGUARD_CKPT=… make serve` | Working API |
| 13 | Frontend check in a browser, system tests | `tests/test_api.py`, manual UI pass | Working application |
| 14 | Report, slides, demo + backup recording, reproducibility bundle | `reports/REPORT_TEMPLATE.md`, `experiments/MODEL_CARD_TEMPLATE.md` | Final submission |

## If you only have 6–8 weeks (framework §8)
Keep: ASVspoof LA, CNN baseline, CNN–BiLSTM, strict In-the-Wild test, minimal upload demo.
Drop first: Wav2Vec/WavLM comparison, segment localisation, MLAAD. Do not drop leakage checks or dev-only threshold selection.

## Minimum viable submission checklist (framework §8)
- [ ] Reproducible manifests + preprocessing code
- [ ] CNN and CNN–BiLSTM checkpoints
- [ ] Benchmark + external results with EER and class-sensitive metrics
- [ ] ≥1 ablation and ≥1 cross-domain / unseen-generator experiment
- [ ] FastAPI (or equivalent) upload demo
- [ ] Final report covering limitations, licences, split design, reproducibility

## What has NOT been run yet (honest status)
Nothing in this repo has been run on real ASVspoof / WaveFake / In-the-Wild / MLAAD audio. Synthetic-data runs only
verify that the code works end to end; they say nothing about detection performance.
