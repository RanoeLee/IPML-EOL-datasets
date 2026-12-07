# IPML-EOL datasets

Test sets for **MotorEol** and **FCEol**, released for end-of-line (EOL) anomaly detection evaluation.

## Download

The MotorEol and FCEol test sets are distributed together through Baidu Netdisk.

| Item | Details |
| --- | --- |
| Archive | `Motor&FC_test_set.tar.gz` |
| Download | [Baidu Netdisk](https://pan.baidu.com/s/1wgP6qHpy036xuqYCvPCetw?pwd=IPML) |
| Extraction code | `IPML` |

Download the archive and extract it locally:

```bash
tar -xzf 'Motor&FC_test_set.tar.gz'
```

## Release plan

The test sets are being made available first. At manuscript submission, we plan to release pretrained model weights in the accompanying code repository, together with the evaluation instructions, so that reviewers and other researchers can evaluate the released models on these test sets without retraining.

The code repository and weight download links will be added here when they are available.

| Resource | Availability |
| --- | --- |
| MotorEol and FCEol test sets | Download link above |
| Evaluation code and instructions | Planned for manuscript submission |
| Pretrained model weights | Planned for manuscript submission |

## Evaluation protocol

Use the released test sets for final evaluation. Keep model weights, preprocessing, score definitions, and any decision thresholds fixed before evaluating the test labels. Fit preprocessing statistics on the training data, and choose thresholds or hyperparameters using the designated development protocol.

For reproducible comparisons, report the dataset version, checkpoint, evaluation configuration, and metrics. The accompanying code release will specify the commands and required model assets.

## Updates

This repository will host download links and release information for the datasets. Model weights and evaluation code will be maintained in the accompanying code repository.
