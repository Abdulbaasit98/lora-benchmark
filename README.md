# LoRA rank sweep and QLoRA comparison

Status: planned. No runs have been done yet, so there are no results in this repository.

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
