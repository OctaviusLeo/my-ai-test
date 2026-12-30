# SmolLM3 3B on PIQA: 40 of 50

My testing results:

**Run 1 · 40 of 50 correct** — `run1.log`, lines 49 and 76 (`acc`), table lines 74–77

```text
|Tasks|Version|Filter|n-shot| Metric |   |Value|   |Stderr|
|-----|------:|------|-----:|--------|---|----:|---|-----:|
|piqa |      1|none  |     0|acc     |↑  | 0.80|±  |0.0571|
|     |       |none  |     0|acc_norm|↑  | 0.76|±  |0.0610|
```

**Run 2 · 40 of 50 correct** — `run2.log`, lines 58 and 86 (`acc`), table lines 84–87

```text
|Tasks|Version|Filter|n-shot| Metric |   |Value|   |Stderr|
|-----|------:|------|-----:|--------|---|----:|---|-----:|
|piqa |      1|none  |     0|acc     |↑  | 0.80|±  |0.0571|
|     |       |none  |     0|acc_norm|↑  | 0.76|±  |0.0610|
```

**Setup and commands** — `setup.txt`, lines 1–10 · `cuda.log` · `download.log` · both sample and result files

```text
December 2026 | NVIDIA GeForce RTX 3080 | cuda:0
HuggingFaceTB/SmolLM3-3B | main = fcdab600285a1a9288ed2b08a38e2499bb9cca79 (verified offline snapshot)
Python 3.12.10 | lm_eval 0.4.13 | PyTorch 2.14.1+cu130 | CUDA 13.0 | Transformers 5.27.1
PYTHONUTF8=1 | USE_HUB_KERNELS=NO | HF_HUB_OFFLINE=1 | HF_DATASETS_OFFLINE=1
HF_HOME=[redacted] | Working directory [redacted] | stdout and stderr saved in run1.log and run2.log
PIQA v1 | baber/piqa 142f6d7367fd9877f0fb3b5734ea6a545f54cdd1 | validation IDs 0–49
Zero-shot | bfloat16 | batch size 4 | seeds Python 0, NumPy 1234, PyTorch 1234, few-shot 1234

lm_eval run --model hf --model_args pretrained=HuggingFaceTB/SmolLM3-3B --tasks piqa --limit 50 --device cuda:0 --batch_size 4 --log_samples --output_path [redacted]
lm_eval run --model hf --model_args pretrained=HuggingFaceTB/SmolLM3-3B --tasks piqa --limit 50 --device cuda:0 --batch_size 4 --log_samples --output_path [redacted]
```

Everything here comes from one machine and 50 questions.
