# AudioGuard — Final report scaffold (Phase 12)

Each section lists **where its numbers come from**. Never type a number that is not in a saved results file.
Replace every `<…>`; delete this note when done.

## 1. Introduction
Problem, motivation, research questions and hypotheses → copy from `docs/PROPOSAL.md` (update if they changed, and say so).

## 2. Related work
From `reports/LITERATURE_REVIEW.md` and `reports/literature_matrix.csv` (11 focused papers). End with the research-gap statement; expand to 10–15 papers if the course requires the upper end of the framework range.

## 3. Datasets and split design
- Corpora, versions, download dates, licences → `docs/DATASETS.md`
- Class counts, durations, sample rates → `reports/audit/class_distribution.csv`, `duration_stats.csv`, `sample_rate_counts.csv`
- Split construction and leakage checks; WaveFake single-speaker limitation → `reports/audit/audit_report.md`
- Shortcut probes → `reports/audit/shortcut_probe.csv`

## 4. Methods
Preprocessing, features, the three architectures, pretrained model, training setup, augmentation, calibration/threshold
(dev only). Config → `experiments/<run>/config.snapshot.yaml`; environment → `env.json`. Report parameter counts
(the hybrids have ~9× the parameters of the CNN baseline; note it).

## 5. Results
| Table | Source |
|---|---|
| Official ASVspoof LA eval: EER, AUC, acc, P/R/F1 | `experiments/<run>/results.json` |
| Ablation, mean ± std over seeds | `experiments/ablation_*/ablation_summary.csv` |
| Cross-corpus (In-the-Wild) | `results.json` from Exp B |
| Held-out generators | `results.json` from Exp C + `errors_*_by_generator_id.csv` |
| Robustness | `experiments/<run>/robustness/robustness.csv`, `robustness_eer.png` |
| Calibration (ECE) | `results.json` |
| Latency / memory | measure with the API on your hardware; record the machine |
State EER definition and that t-DCF was / was not computed.

## 6. Error analysis
Group by dataset, generator, duration, condition (`errors_*_by_*.csv`); list representative failure cases (respecting
dataset terms); shortcut findings.

## 7. Explainability
Grad-CAM and attention examples, **with the caveat** that they are not localisation evidence without time-aligned labels.

## 8. System
API endpoints, validation limits, security notes (`backend/app.py`, `tests/test_api.py`), screenshots.

## 9. Limitations and ethics
Generalisation limits; languages covered; codec/channel coverage; non-forensic use; consent for user-submitted voice;
dataset licences (MLAAD non-commercial); false-positive harm.

## 10. Conclusion and future work
Answer each RQ with its hypothesis outcome (supported / not supported / inconclusive), citing the table above.

## Appendix: reproducibility bundle
Manifest-building commands, configs, seeds, checkpoint sha256 (API `/model-info` `version`), `env.json`, test report.
