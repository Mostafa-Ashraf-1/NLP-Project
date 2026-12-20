# Arabic Text Diacritisation with Decoder-Only LLMs

Project 7 of the NLP course (Helwan National University, Faculty of Computers and Information Technology, 2026/2027): restore the diacritics (tashkeel) on an undiacritised Arabic line.

The input is a gold line with its marks stripped (U+064B to U+065F and U+0670 removed, whitespace normalised). The model returns the same line with the marks put back. A 1.5B decoder-only model, [Qwen/Qwen2.5-1.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct), is adapted with LoRA SFT and then DPO on top of the SFT model, and every system is scored with the Tashkeela benchmark's own script.

- **Data**: the cleaned Tashkeela benchmark of Fadel et al. (2019), official splits of 50,000 train / 2,500 validation / 2,500 test lines, mirrored on Kaggle at [abdooashraf/arabic-diacritization-model](https://www.kaggle.com/datasets/abdooashraf/arabic-diacritization-model).
- **Systems compared**: copy-input baseline (the undiacritised input returned as is), unadapted Qwen zero-shot, SFT, DPO.
- **Metrics**: DER, WER and SER from [`helpers/diacritization_stat.py`](https://github.com/AliOsm/arabic-text-diacritization/blob/master/helpers/diacritization_stat.py), used unmodified.

## Which run is the result

**v3**: the SFT adapter trained on the first 20,000 training rows. Quote the numbers below, and only these.

| Stage | What produced it |
| --- | --- |
| SFT training | [`Training/sft-training-notebook.ipynb`](Training/sft-training-notebook.ipynb) with `MODEL_VERSION = 3`; hyperparameters in [`artifacts/arguments.yaml`](artifacts/arguments.yaml) under `SFT.v3` |
| SFT adapter | Kaggle [mostafaashrafdev/model-v2](https://www.kaggle.com/datasets/mostafaashrafdev/model-v2). The slug says v2, but the folder inside is `arabic-diacritise-sft-model_v3` |
| DPO training | [`Training/dpo-training-comparison_v3.ipynb`](Training/dpo-training-comparison_v3.ipynb) with `SFT_TRAIN_ROWS = 20000` |
| DPO adapter | Kaggle [rahmamohammed06/dpo-model-v2](https://www.kaggle.com/datasets/rahmamohammed06/dpo-model-v2) |
| Evaluation | [`Evaluation/second_final/Final_Final_Model_Evaluation_and_Analysis_AFTER_20000row.ipynb`](Evaluation/second_final/Final_Final_Model_Evaluation_and_Analysis_AFTER_20000row.ipynb) |

The evaluated sample is 1,000 rows drawn with `EVAL_N = 1000` and `SEED = 42` from the 2,500-row test split. Every system sees the same rows, the same prompts and the same decoding settings.

`Evaluation/first/` holds the earlier evaluation of the v2 adapter, trained on 5,000 rows (aligned test DER 19.10). It is kept for comparison and is not the result.

## Headline test results (1,000 test rows)

Predictions are alignment-corrected before scoring (see [How everything is scored](#how-everything-is-scored)), so all 1,000 rows count for every system.

| System | DER % | WER % | SER % | Rows scored |
| --- | --- | --- | --- | --- |
| Baseline 0: undiacritised input | 82.18 | 99.47 | 100.00 | 1,000 |
| Zero-shot: base Qwen, no adapter | 80.36 | 98.21 | 99.90 | 1,000 |
| SFT | **8.32** | **17.01** | 86.10 | 1,000 |
| DPO: SFT + DPO adapter | 8.83 | 17.97 | 85.50 | 1,000 |

Source: `Evaluation/second_final/evaluation_artifacts/test_evolution(test data)/final_eval_final_comparison.csv`.

SFT takes DER from 80.36% to 8.32%, a relative cut of about 90%. The unadapted model is barely better than leaving the text undiacritised.

## Validation, and the SFT vs DPO gap

The same notebook scores 1,000 validation rows with the official script on the **raw** outputs, so the script counts only the rows it accepts:

| System | DER % | WER % | SER % | Rows scored |
| --- | --- | --- | --- | --- |
| Baseline 0: undiacritised input | 82.27 | 99.67 | 100.00 | 1,000 |
| Zero-shot: base Qwen, no adapter | 81.93 | 99.41 | 100.00 | 214 |
| SFT | 4.90 | 12.87 | 84.02 | 757 |
| DPO: SFT + DPO adapter | 5.27 | 13.76 | 85.09 | 751 |

Source: `Evaluation/second_final/evaluation_artifacts/training_evolution(val data)/official_validation_sft_vs_dpo.csv`.

Raw SFT DER is 4.91 on test and 4.90 on validation, so the two splits agree with each other. The aligned test figure is higher because alignment brings back the rows the script refuses; 4.90 and 8.32 are not the same measurement.

**The gap is small and does not hold its direction across splits and adapters.** On test DPO is 0.51 DER points behind SFT; on validation, 0.37. A paired bootstrap over the 1,000 validation rows puts the DER gap at -0.39 (95% CI -0.58 to -0.17) and the WER gap at 0.003 (95% CI -0.5 to +0.5): DER favours SFT, WER cannot separate the two. On the earlier v2 adapter the direction flipped between splits, with DPO ahead on the 200-row validation sample (13.53 against 14.53 DER, on the 50 and 52 rows the script accepted) and behind on the 1,000-row test sample (19.26 against 19.10). The defensible summary is "DPO did not beat SFT", not a ranking.

Sources: `.../training_evolution(val data)/bootstrap_ci.json`; `Evaluation/first/first_eval_all_outputs/first_eval_official_validation_sft_vs_dpo.csv`; `Evaluation/first/first_eval_all_outputs/first_eval_first_comparison.csv`.

## How everything is scored

- The official benchmark script, used unmodified, is run four ways: with and without case endings, and with and without the no-diacritic positions. On the aligned test predictions that gives:

  | Setting (DER %) | Zero-shot | SFT | DPO |
  | --- | --- | --- | --- |
  | with case-ending, incl. no-diacritic | 80.36 | 8.32 | 8.83 |
  | without case-ending, incl. no-diacritic | 81.25 | 8.24 | 8.89 |
  | with case-ending, excl. no-diacritic | 97.62 | 9.83 | 10.45 |
  | without case-ending, excl. no-diacritic | 97.54 | 9.64 | 10.43 |

  Source: `.../test_evolution(test data)/final_eval_evaluation_four_settings.csv`.
- The script refuses any row whose base letters or word count differ from the input. On raw outputs that leaves 77.0% of SFT rows, 76.3% of DPO rows and 19.4% of zero-shot rows scorable, and the score is flattered by the rows that drop out. The notebook therefore aligns each prediction back onto the input's letters, carrying the model's marks across, which makes every row scorable. Those aligned scores are the headline table; the raw ones are kept beside them in `final_eval_evaluation_raw_vs_corrected.csv`.
- Base letters kept on the test rows, before alignment: SFT 68.9%, DPO 68.6%, zero-shot 13.8%, copy-input 100% (`.../test_evolution(test data)/final_eval_teammate_style_all_rows.csv`). Alignment cannot restore letters the model never produced, which is why this is reported separately.
- 3.5% of SFT and 3.6% of DPO outputs hit the 1,024-token generation limit, against 10.6% of zero-shot outputs (`.../test_evolution(test data)/final_eval_inference_failures.csv`). Those rows stay in the denominator and are scored after alignment.

## Repo layout

```
Training/                  SFT notebook, and the DPO notebooks (v3 is the one used)
Evaluation/first/          evaluation of the 5,000-row (v2) adapter, comparison only
Evaluation/second_final/   the result: v3 evaluation notebook and its test/validation outputs
artifacts/                 arguments.yaml, DPO adapter config, DPO pairs, curves
reports/                   full report, per-member error analyses, tokenizer/length report
dataset-handle.ipynb       data cleaning, instruction sets, diacritic stripping
gui.ipynb                  Gradio demo
```

## Reproducibility

- **Seed and decoding.** Seed 42 everywhere (Python, NumPy, PyTorch, and the SFT run's `seed` and `data_seed`). Decoding is greedy (`do_sample: false`), `max_new_tokens = 1024`, `repetition_penalty = 1.0`, `batch_size = 32`, with one system prompt for every system: `أنت مساعد ذكي لتشكيل الحروف`. Sources: `.../test_evolution(test data)/final_eval_generation_config.json` and `final_eval_reproducibility.json`.
- **Evaluation environment.** Python 3.13.18, torch 2.14.1+cu130, transformers 5.27.1, peft 0.22.0, one Tesla T4 on Colab.
- **SFT.** LoRA r=16, alpha=32, dropout 0, on q/k/v/o; lr 2e-4, 1 epoch, `max_length` 1536, batch 4 with 4 accumulation steps, fp16; 1,250 steps in 2:52:39 on Kaggle GPUs (T4 x2), torch 2.11.0+cu130, transformers 5.20.2, trl 1.20.0. Sources: `artifacts/arguments.yaml`, `.../training_evolution(val data)/training_config.json`, and section 11 of the report.
- **DPO.** LoRA r=16 on the merged SFT model, beta 0.1, lr 5e-6, 1 epoch. 1,500 preference pairs generated (chosen = gold, rejected = the SFT model's own wrong output), 1,482 kept, 185 optimizer steps in 1,442 s. The reference policy is the SFT model with its adapter disabled.
- **How to re-run.** Download the dataset and both adapters with the Kaggle slugs above, then run the evaluation notebook on a T4. To retrain: the SFT notebook with `MODEL_VERSION = 3`, then `dpo-training-comparison_v3.ipynb` with `SFT_TRAIN_ROWS = 20000`.
- **What is not pinned.** The evaluation notebook reuses a prediction cache keyed on row ids (`ckpt_*.csv`, committed beside the predictions), and the Kaggle adapter slugs are versioned rather than pinned to a commit, so a re-run can pick up earlier predictions. The committed prediction files are the record of what these numbers were scored from.

## Team

| Member | Owns |
| --- | --- |
| Mostafa Ashraf | SFT training and the SFT adapter, repository |
| Abdelrahman Ashraf | Dataset preparation, instruction sets, diacritic stripping |
| Rahma Mohamed Farouk | DPO training and the SFT vs DPO comparison |
| Randa Ashraf | Evaluation notebook, alignment, error breakdown |
| Yousef Mahmoud Al-Demerdash | GUI demo and the written report |

Each member's individual error analysis, one real error each with the row it comes from, is in [`reports/Individual_Error_Analyses.docx`](reports/Individual_Error_Analyses.docx): Mostafa on a missing shadda that turns a Form II verb into Form I, Abdo on a bare shadda in the gold itself, Rahma on a case ending the DPO output gets wrong, Randa on the alignment step hiding letter damage, Yousef on the demo running a different decoder than the evaluation.

## Report and demo

- Full report: [`reports/Arabic_Diacritisation_Documentation.docx`](reports/Arabic_Diacritisation_Documentation.docx). Headline table, requirement coverage, licences, limitations, reproducibility.
- Per-member error analyses: [`reports/Individual_Error_Analyses.docx`](reports/Individual_Error_Analyses.docx).
- Tokenizer and sequence-length report: [`reports/tokenization_sequence_length_report.pdf`](reports/tokenization_sequence_length_report.pdf).
- GUI demo on Kaggle: https://www.kaggle.com/code/mostafaashrafdev/projectgui (code: `gui.ipynb`).
- Official DER/WER source code: https://github.com/AliOsm/arabic-text-diacritization/blob/master/helpers/diacritization_stat.py.

## Licence

This repository is released under the **MIT licence**; see [`LICENSE`](LICENSE). Copyright 2026 Mostafa Ashraf.

MIT covers this repository's own code and documentation only. Everything it builds on keeps its own licence:

| Component | Licence |
| --- | --- |
| Qwen/Qwen2.5-1.5B-Instruct, base model and weights | Apache-2.0 |
| Tashkeela benchmark data and `helpers/diacritization_stat.py` (Fadel et al., 2019, via AliOsm/arabic-text-diacritization) | MIT |

The SFT and DPO adapters are LoRA weights over that Apache-2.0 base model.

## References

The benchmark the data and the scoring come from:

- Fadel, A., Tuffaha, I., Al-Jawarneh, B., and Al-Ayyoub, M. (2019). *Arabic Text Diacritization Using Deep Neural Networks.* 2019 2nd International Conference on Computer Applications & Information Security (ICCAIS), IEEE. doi:[10.1109/CAIS.2019.8769512](https://doi.org/10.1109/CAIS.2019.8769512). Preprint: [arXiv:1905.01965](https://arxiv.org/abs/1905.01965).
- [AliOsm/arabic-text-diacritization](https://github.com/AliOsm/arabic-text-diacritization): the benchmark's splits, helpers and systems comparison. Its `helpers/diacritization_stat.py` is the scoring script used here, unmodified.

The model:

- Qwen Team (2024). *Qwen2.5 Technical Report.* [arXiv:2412.15115](https://arxiv.org/abs/2412.15115). Checkpoint: [Qwen/Qwen2.5-1.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct), Apache-2.0.

```bibtex
@inproceedings{fadel2019arabic,
  title     = {Arabic Text Diacritization Using Deep Neural Networks},
  author    = {Fadel, A. and Tuffaha, I. and Al-Jawarneh, B. and Al-Ayyoub, M.},
  booktitle = {2019 2nd International Conference on Computer Applications \& Information Security (ICCAIS)},
  year      = {2019},
  publisher = {IEEE},
  doi       = {10.1109/CAIS.2019.8769512}
}
```
