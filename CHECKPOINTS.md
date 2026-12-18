# Checkpoints

The demo models are trained with three seeds each: 7, 21 and 42. Every model below has all three seeds in this repository.

| Demo model | Model name used in code | Seeds present |
| --- | --- | --- |
| Classic Pretrained | classic_pretrained | 7, 21, 42 |
| Classic Scratch | classic_scratch | 7, 21, 42 |
| Modern Augmentation ON | modern | 7, 21, 42 |
| Modern Augmentation OFF | modern (augmentation_off) | 7, 21, 42 |
| Advanced Full | advanced | 7, 21, 42 |
| Advanced No-Multiscale | advanced_no_multiscale | 7, 21, 42 |
| Baseline CNN | baseline | 7, 21, 42 |

## Where the files live

`src/inference.py` builds the checkpoint path from the model and the seed, using this pattern:

```
checkpoints/<model>_results/<variant>/seed_<seed>/best.pt
```

The exact paths it expects:

- `checkpoints/classic_pretrained_results/final/seed_{seed}/best.pt`
- `checkpoints/classic_scratch_results/final/seed_{seed}/best.pt`
- `checkpoints/modern_results/final/seed_{seed}/best.pt`
- `checkpoints/modern_results/augmentation_off/seed_{seed}/best.pt`
- `checkpoints/advanced_results/final/seed_{seed}/best.pt`
- `checkpoints/advanced_results/ablation_no_multiscale/seed_{seed}/best.pt`
- `checkpoints/baseline_results/final/seed_{seed}/best.pt`

## Drive copy

The original weights also live in the team Drive folder: https://drive.google.com/drive/folders/1y6Tq6SnGyZ_oa1Vexl4Ovsx27PQArUZL?usp=sharing

## Why the repo is large

The two classic checkpoints (Classic Pretrained and Classic Scratch) are about 52 MB each, and each seed is stored separately, which is why this repository is large.
