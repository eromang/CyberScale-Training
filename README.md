# CyberScale Training

Training scripts, data generation, and model evaluation for [CyberScale](https://github.com/eromang/CyberScale).

This repository contains the training pipeline — separate from the inference/product code to allow independent release cycles.

## Structure

```
configs/          Training configurations (hyperparameters, model settings)
scripts/          Training, generation, and evaluation scripts
data/             Training datasets and CVE data
  contextual/     Contextual severity training data
  cvelistV5/      CVE JSON data (large — download separately)
```

## Models

| Model | Phase | Script | Config | HuggingFace |
|-------|-------|--------|--------|-------------|
| Scorer v6 (multi-task) | 1 | `train_scorer_multitask.py` | `scorer_multitask.json` | `eromang/cyberscale-scorer-v6` |
| Contextual v4 | 2 | `train_contextual.py` | `contextual_cls.json` | `eromang/cyberscale-contextual-v4` |

Phase 3 (authority classification) is fully deterministic — no training required.

## Hyperparameter Stack

Validated across all phases (do not retune without evidence):

| Parameter | Value |
|-----------|-------|
| Label smoothing | 0.1 |
| Dropout | 0.3 |
| Learning rate | 1e-5 |
| Weight decay | 0.01 |
| Base model | ModernBERT-base (149M params) |
| MC passes (inference) | 5 |

## Training

```bash
# Phase 1: Vulnerability scorer
python scripts/train_scorer_multitask.py --config configs/scorer_multitask.json

# Phase 2: Contextual severity
python scripts/train_contextual.py --config configs/contextual_cls.json
```

## Data Generation

```bash
# Generate contextual training data
python scripts/generate_contextual.py

# Fetch CVE data
python scripts/fetch_training_cves.py
```

## Notes

- Train models **sequentially** on Apple MPS (parallel causes memory contention)
- Run validation after each model before starting the next
- Phase 1 has a 62% ceiling with description-only input — architecture changes won't break it
- See [CyberScale lessons learned](https://github.com/eromang/CyberScale/blob/main/docs/lessons-learned.md) for detailed training insights
