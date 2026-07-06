# CTRP

This repository provides the implementation of **CTRP**, a conflict-aware trustworthy relation propagation framework for semi-supervised multi-view classification. CTRP estimates reliable sample relations from multi-view evidence and conducts relation-aware propagation to improve classification under limited labeled data.

## Requirements

The code is implemented in Python and PyTorch. A typical environment is:

```bash
python >= 3.8
pytorch >= 1.12
numpy
scipy
scikit-learn
matplotlib
pandas
```

## Dataset Preparation

Place the multi-view datasets under the project data directory, for example:

```text
data/
  BBCnews/
  ALOI/
  Out_Scene/
  HW/
  GRAZ02/
  CUB/
  NUS-WIDE/
  Reuters/
  NoisyMNIST_15000/
```

Please make sure that the dataset names in the command line are consistent with those used in the dataloader.

## Training

Run CTRP on a dataset with:

```bash
python test.py \
  --method CTRP \
  --dataset ALOI \
  --label_ratio 0.1 \
  --seed 0
```
