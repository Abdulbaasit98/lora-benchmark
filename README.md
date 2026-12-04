# LoRA rank sweep and QLoRA comparison

Status: the LoRA rank sweep is done (9 runs). The QLoRA comparison has not been run yet.

## Results: LoRA rank sweep on KLUE-YNAT

Base model `klue/roberta-base`, LoRA on query and value projections, alpha = 2r, 3 epochs, lr 2e-4,
batch 16, max length 128, NVIDIA L4. KLUE-YNAT has no public test labels, so the validation split
(9,107 headlines, 7 classes) is used as the test set.

| Method | Rank | Seeds | Accuracy (mean ± std) | Macro F1 (mean ± std) | Trainable params | % of total | Peak GPU mem (GB) | Train time (s) |
|---|---|---|---|---|---|---|---|---|
| LoRA | 4 | 3 | 0.8699 ± 0.0007 | 0.8688 ± 0.0003 | 743,431 | 0.67% | 0.88 | 464 |
| LoRA | 8 | 3 | 0.8710 ± 0.0021 | 0.8699 ± 0.0019 | 890,887 | 0.80% | 0.91 | 460 |
| LoRA | 16 | 3 | 0.8716 ± 0.0017 | 0.8705 ± 0.0016 | 1,185,799 | 1.06% | 0.91 | 465 |

**Finding:** going from rank 4 to rank 16 changes accuracy by 0.0017 and macro F1 by 0.0017.
That is smaller than the standard deviation across seeds at rank 8 and 16 (about 0.002), so by the
reporting rule below this counts as **no measurable difference**. Rank 4 trains 0.67% of the
parameters and gives the same accuracy as rank 16 with 37% fewer trainable parameters.

Peak GPU memory was under 1 GB for every run, so on this model size QLoRA's main benefit
(lower memory) is not needed; the QLoRA runs are kept as the next step to measure the accuracy cost of 4-bit loading.

Per-run results: `results/lora_r*_seed*.json`. Table: `results/summary.md`.

## Question

How does the LoRA rank affect accuracy and trainable parameter count on a Korean text
classification task, and does QLoRA (4-bit base model) lose accuracy compared with
standard LoRA?

## Planned protocol

- Task: NSMC (Naver movie review sentiment) or KLUE-YNAT (topic classification). The choice is made before any run.
- Base model: a small Korean-capable encoder or decoder model, fixed for all runs.
- Rank sweep: r = 4, 8, 16, with alpha = 2r and the same learning rate, batch size and epochs.
- QLoRA: the same ranks with a 4-bit NF4 base model, compared against standard LoRA at matching rank.
- Seeds: 3 per configuration. Report mean and standard deviation.
- Metrics: test accuracy, macro F1, trainable parameters, peak GPU memory, and training time per epoch.

## Reporting rules

- Report the mean and standard deviation over seeds. Do not report a single run as a result.
- A difference smaller than the seed standard deviation is reported as no difference.
- Latency numbers come from warmed-up batch timing only.

## Layout (planned)

- `configs/`: one YAML file per run configuration
- `src/`: training and evaluation code
- `results/`: JSON output per run, plus a summary table generated from them

## Run in Colab

Open the notebook directly from GitHub, select a GPU runtime, and run all cells:

https://colab.research.google.com/github/Abdulbaasit98/lora-benchmark/blob/main/notebooks/lora_rank_sweep.ipynb

The notebook writes one JSON file per run to `results/` and a summary table to `results/summary.md`.
Download the `results/` folder and commit it here, or share it, so the numbers can be added to this README.
