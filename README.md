# Greenhouse segmentation for HOT fAIr

# Model card — Greenhouse segmentation from RGB aerial imagery

> Status: trained 2026-12-29 on Kaggle free GPU (0.95 GPU-hours for the
> training run). Metrics below are measured on held-out spatial domains.
> ONNX export completed locally 2026-12-30 from the epoch-34 checkpoint
> (`models/greenhouse_segmentation/model.onnx`, 98 MB, opset 18, dynamic
> batch; ONNX checker passed and output matched PyTorch to max abs diff
> 1.9e-05 on a 2x3x256x256 test input).

## Model details
- **Author:** F. Mohammed (f-mohammed-nyc), independent GIS / remote-sensing developer, New York.
- **Task:** binary semantic segmentation of greenhouses / glasshouses / polytunnels
  from 3-band RGB chips (256×256 px, <1 m GSD, OpenAerialMap-style imagery).
- **Output:** GeoJSON polygons, one per detected greenhouse, with `class`
  (greenhouse) and `confidence` in [0, 1].
- **Architecture:** U-Net with ResNet-34 encoder (ImageNet-pretrained),
  PyTorch; ONNX export for fAIr serving. Input `[-1, 3, 256, 256]` float32.
- **Category:** livelihood infrastructure (protected agriculture).
- **Supports:** inference and fine-tuning (spatial-split training pipeline for
  small local label sets, ~100–200 tiles).
- **License:** code MIT (LICENSE), weights CC-BY-4.0 (LICENSE-WEIGHTS.md).
- **Version:** 1.

## Intended use
- First-pass mapping of protected-agriculture structures for human validation in
  fAIr/MapSwipe workflows; food-security and land-use analysis support.
- **Out of scope:** cadastral/legal determination, crop or yield estimation,
  ownership attribution, use without human validation in a new geography.

## Training data
- IGN FLAIR (French Land cover from Aerospace ImageRy), Etalab 2.0 open license
  with attribution. 0.2 m aerial imagery; RGB channels only; class 18
  (greenhouse) as positive, all other classes as background, with hard-negative
  mining from building/impervious/pool/water-rich patches.
- Data gate measured: 1,133 positive (greenhouse-containing) 512×512 patches
  across all 40 FLAIR train-val domains (HF revision
  4e2508962a3316f348a32ee1ae865ecb0212df03, 79.43 GB scanned).
- Split by spatial domain: 28 train / 6 validation / 6 held-out test domains;
  kept patches (positives + hard negatives): 3,686 train / 951 val / 884 test.
  Evaluation uses the centre 256×256 crop of each 512×512 patch; objects are
  connected components ≥64 px matched at IoU > 0.5.
- Known bias: France-only geography and BD ORTHO radiometry. Greenhouse styles
  in LMICs (polytunnels, shade houses, smallholder structures) are
  under-represented; local fine-tuning is expected before operational mapping.

## Metrics (measured, centre-crop evaluation as described above)
Threshold 0.6 selected on validation domains only; best epoch 34/40 by
validation object F1 at threshold 0.5 (0.4978).

| Metric | Validation (6 domains) | Held-out test (6 domains) |
|---|---|---|
| Object precision | 0.5588 | 0.3093 |
| Object recall | 0.4597 | 0.3896 |
| Object F1 (IoU > 0.5) | 0.5044 | 0.3448 |
| Pixel IoU | 0.6401 | 0.3071 |
| Pixel F1 | 0.7806 | 0.4699 |
| Object TP / FP / FN | 57 / 45 / 67 | 30 / 67 / 47 |

The validation→test drop is real domain shift between French départements;
expect worse performance in a new geography without local fine-tuning.
`polymetrics` polygon score: not yet computed. Literature values for the FLAIR
greenhouse class (IoU ~0.39–0.65 across published models/inputs) are context,
not this model's results.

## Limitations
- Rare class (0.12% of FLAIR train/val pixels): expect missed small/irregular
  structures and false positives on bright roofs, pools, and water.
- Scale sensitivity: trained at 0.2 m only (no scale jitter in the training
  run); performance at other GSDs within the <1 m fAIr range is untested.
- Single-date RGB: no seasonal/temporal cue; covered vs uncovered structures
  may be confused.
- Geographic generalization beyond France is unproven until fine-tuned and
  validated locally.

## Pipelines
Pre-processing, inference, fine-tuning, and post-processing code in
`models/greenhouse_segmentation/` (`predict.py`, `pipeline.py`), following the
fAIr contributing guide. STAC-MLM description in `stac-item.json`.

## Citation
- FLAIR: Garioud et al., "FLAIR: a Country-Scale Land Cover Semantic
  Segmentation Dataset From Multi-Source Optical Imagery", NeurIPS 2023
  (dataset: IGN, Etalab 2.0).
- U-Net: Ronneberger et al., 2015. ResNet: He et al., 2016.
- Model: F. Mohammed, https://github.com/f-mohammed-nyc/fair-greenhouse-segmentation
