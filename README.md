# IPML-EOL datasets

Product-level validation and test sets for end-of-line (EOL) anomaly detection evaluation.

## Datasets

FCEol (FC) and MotorEol (Motor) are distributed as independent packages. Each package contains only its own validation (`val`) and test (`test`) products, labels, manifests, and SHA-256 checksums.

| Dataset | Documentation | Package | Download |
| --- | --- | --- | --- |
| FCEol (FC) | [FCEol dataset](FCEol/README.md) | `FCEol_val_test_v1.tar.gz` | [Download FC](https://github.com/RanoeLee/IPML-EOL-datasets/releases/download/untagged-16e81edf67153b76384d/FCEol_val_test_v1.tar.gz) |
| MotorEol (Motor) | [MotorEol dataset](MotorEol/README.md) | `MotorEol_val_test_v1.tar.gz` | [Download Motor](https://github.com/RanoeLee/IPML-EOL-datasets/releases/download/untagged-16e81edf67153b76384d/MotorEol_val_test_v1.tar.gz) |

| Dataset | val products (normal / abnormal) | test products (normal / abnormal) |
| --- | ---: | ---: |
| FCEol | 600 (420 / 180) | 400 (280 / 120) |
| MotorEol | 600 (300 / 300) | 400 (200 / 200) |

The packages preserve the existing validation/test sample membership and waveform bytes. Training data are not included. Validation was added from the frozen development release; test was taken from the frozen test export.

## Existing combined test download

The previous combined test archive remains available during the transition to independent validation/test downloads.

| Item | Details |
| --- | --- |
| Archive | `Motor&FC_test_set.tar.gz` |
| Download | [Baidu Netdisk](https://pan.baidu.com/s/1wgP6qHpy036xuqYCvPCetw?pwd=IPML) |
| Extraction code | `IPML` |

```bash
tar -xzf 'Motor&FC_test_set.tar.gz'
```

## Evaluation protocol

Fit preprocessing statistics on training data. Use validation for development, including hyperparameter and decision-threshold selection. Freeze preprocessing, model weights, score definitions, and thresholds before final test evaluation.

Report the dataset version, archive checksum, checkpoint, evaluation configuration, and metrics. At manuscript submission, pretrained model weights and evaluation instructions are planned for the accompanying code repository. Links will be added when released.
