# AudioGuard literature review

## Research gap

Published work shows that strong benchmark performance is not enough to establish a detector's usefulness on new speech. The 2022 In-the-Wild study found substantial degradation outside the benchmark, and the 2024 analysis attributes much of the domain gap to differences between attack algorithms rather than simply to newer fakes being harder. AudioGuard should therefore treat generalization as its main result, with in-domain benchmark scores as a reference.

The project-specific gap is a controlled comparison of a CNN, CNN-BiLSTM, and CNN-BiLSTM-attention detector under the same data partitions, preprocessing, training budget, and model-selection rules, then measuring performance on a generator family and a corpus kept out of training and threshold selection. Multi-seed results are needed to determine whether any gain is larger than run-to-run variation. Robustness tests should use separate, held-out corruptions. This design addresses the evidence gap; it does not assume the more complex model will win.

## Annotated bibliography

1. **ASVspoof 2019 database and protocol.** Wang et al. describe the logical-access (LA) TTS/voice-conversion and physical-access replay scenarios, with speaker-disjoint partitions and attack-specific evaluation. They establish the benchmark protocol and t-DCF, which reflects countermeasure impact alongside automatic speaker verification. The fixed challenge setup is not a substitute for external-corpus testing. [Paper](https://arxiv.org/abs/1911.01601) · [Evaluation plan](https://datashare.ed.ac.uk/bitstream/handle/10283/3336/asvspoof2019_evaluation_plan.pdf)

2. **WaveFake.** Frank and Schönherr release generated English/Japanese speech produced by multiple neural architectures and provide classical baselines. Its generator diversity supports controlled unseen-generator experiments, while its source speech is narrow: LJSpeech and JSUT reference recordings each use one female speaker, and the originals are not redistributed with WaveFake. [Paper](https://arxiv.org/abs/2111.02813) · [Dataset record](https://zenodo.org/records/5642694)

3. **Does Audio Deepfake Detection Generalize?** Müller et al. reimplement 12 systems under a common protocol and introduce the In-the-Wild corpus. They report feature front-end sensitivity and pronounced real-world degradation, supporting an external test that remains untouched during model selection. [Paper](https://www.isca-archive.org/interspeech_2022/muller22_interspeech.html)

4. **AASIST.** Jung et al. model raw-waveform spectral and temporal artifacts with heterogeneous graph attention. On ASVspoof 2019 LA they report a best pooled EER of 0.83% and min t-DCF of 0.0275, while results are still specific to that protocol. AudioGuard may cite AASIST as a reference; it is not implemented in this repository. [Paper](https://arxiv.org/abs/2110.01200)

5. **RawNet2 anti-spoofing.** Tak et al. adapt RawNet2 to classify raw speech and report strong LA results, especially on attack A17; fusion with baseline countermeasures is competitive overall. The paper motivates a raw-waveform reference but does not establish transfer to current generators. [Paper](https://arxiv.org/abs/2011.01108)

6. **Wav2vec 2.0.** Baevski et al. pretrain contextual speech representations with masked latent features and a contrastive objective, then fine-tune for speech recognition. It motivates pretrained encoders but is not itself an anti-spoofing evaluation. [Paper](https://arxiv.org/abs/2006.11477)

7. **WavLM.** Chen et al. combine masked speech prediction and denoising and evaluate the resulting representation on broad speech tasks, including SUPERB and speaker tasks. The paper does not test spoof detection, so AudioGuard must measure its value on the same held-out corpora as its other models. [Paper](https://arxiv.org/abs/2110.13900)

8. **Wav2vec 2.0 for spoofing detection.** Tak et al. use a fine-tuned wav2vec 2.0 front end with an AASIST-style classifier and report improved results on ASVspoof 2021 LA/DF over a sinc front end. This supports a pretrained comparison, but its challenge-specific augmentation and protocol must not be mistaken for universal transfer. [Paper](https://arxiv.org/abs/2202.12233)

9. **MLAAD.** Müller et al. introduce a multilingual collection of synthetic speech and compare detectors across multiple datasets. Their results show MLAAD and ASVspoof 2019 are complementary rather than interchangeable. Dataset versions differ, and the current stated CC-BY-NC 4.0 terms make it optional for non-commercial work only. [Paper](https://arxiv.org/abs/2401.09512) · [Dataset card](https://huggingface.co/datasets/mueller91/MLAAD)

10. **Attack Agnostic Dataset.** Kawa et al. combine corpora while keeping attacks disjoint across evaluation splits and report improved stability for an LCNN using LFCC and Mel features. This supports generator-disjoint evaluation and reporting variation, while their particular dataset mixture cannot guarantee transfer to every future attack. [Paper](https://www.isca-archive.org/interspeech_2022/kawa22_interspeech.html)

11. **Harder or Different?** Müller et al. compare four detector families across ASVspoof 2019, ASVspoof 2021 and In-the-Wild, separating sample difficulty from attack/domain difference. They find that attack differences account for most degradation on the DF and In-the-Wild tests; this argues against treating added model capacity as the sole route to generalization. [Paper](https://www.isca-archive.org/interspeech_2024/muller24b_interspeech.html)

## Implications for AudioGuard

- Preserve the official ASVspoof LA partitions and report EER; use official ASV scores and tooling if t-DCF is required for the benchmark claim.
- Keep In-the-Wild and held-out generator identities out of training, threshold selection, and repeated model tuning.
- Compare the CNN, CNN-BiLSTM, and attention model on identical splits and budgets; report at least three seeds for the ablation.
- Report natural test class balance, class-sensitive metrics, EER, calibration, and performance by dataset/generator. Do not interpret attention or Grad-CAM as time-localized ground truth.
- Treat pretrained speech encoders and MLAAD as extensions whose value must be measured; they are not evidence of generalization by themselves.

The bibliography was assembled from the linked primary papers and dataset records on 9 November 2026. It is a focused project review, not an exhaustive systematic review.
