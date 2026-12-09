# IPML-EOL datasets

## MotorEol

Product-level motor validation and test data for end-of-line anomaly detection evaluation.

| Resource | Link |
| --- | --- |
| Dataset documentation | [MotorEol](MotorEol/README.md) |
| Validation/test package | [Download MotorEol](https://github.com/RanoeLee/IPML-EOL-datasets/releases/download/val-test-v1-20261209/MotorEol_val_test_v1.tar.gz) |
| Release and checksums | [GitHub Release](https://github.com/RanoeLee/IPML-EOL-datasets/releases/tag/val-test-v1-20261209) |
| NREM code and evaluation instructions | [NREM](https://github.com/RanoeLee/NREM) |

| Split | Products | Normal | Abnormal |
| --- | ---: | ---: | ---: |
| val | 600 | 300 | 300 |
| test | 400 | 200 | 200 |

The package contains this dataset's fixed validation/test products, explicit
JSON labels, membership manifests, and SHA-256 checksums. Existing sample
membership and waveform bytes are preserved.

**The Motor training set will be publicly released upon acceptance of the
accompanying NREM manuscript.** Training samples and pretrained weights are
not included in the current validation/test package.

## Evaluation protocol

Fit preprocessing and reference statistics on training data. Use validation
for development. Freeze model weights, preprocessing, scoring, hyperparameters,
and decision thresholds before final test evaluation. Report the dataset
version, archive checksum, checkpoint, evaluation configuration, and metrics.
