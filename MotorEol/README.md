# MotorEol (Motor)

[Dataset overview](../README.md)

The independent MotorEol package contains this dataset's fixed validation and test products for product-level end-of-line anomaly detection evaluation.

## Download

[Download MotorEol validation and test sets](https://github.com/RanoeLee/IPML-EOL-datasets/releases/download/val-test-v1-20261209/MotorEol_val_test_v1.tar.gz).

| Item | Details |
| --- | --- |
| Archive | `MotorEol_val_test_v1.tar.gz` |
| Size | 784,586,202 bytes |
| SHA-256 | `e10c273a526c2040a745bb76e41a74af98a93bf6a1d7a2b2bffaa75abef471ce` |

```bash
tar -xzf MotorEol_val_test_v1.tar.gz
cd MotorEol_val_test_v1
sha256sum -c SHA256SUMS.txt
```

## Contents

| Split | Products | Normal | Abnormal |
| --- | ---: | ---: | ---: |
| val | 600 | 300 | 300 |
| test | 400 | 200 | 200 |

```text
MotorEol_val_test_v1/
  val/*.npy
  test/*.npy
  labels/val.json
  labels/test.json
  manifests/val.json
  manifests/test.json
  README.md
  SHA256SUMS.txt
```

Each product is one NumPy file. Labels are product-level: 0 = normal and 1 = abnormal. The manifests list product IDs, relative paths, byte sizes, and SHA-256 hashes. Existing waveform bytes, sample membership, and label meanings are preserved. `val` corresponds to `validation` in the source release. No waveform has identical bytes across val and test. Training data are not included.

## Evaluation

Use val for development and test for final evaluation. Fit preprocessing statistics on training data. Freeze model weights, preprocessing, score definitions, hyperparameters, and decision thresholds before evaluating test labels. Report the MotorEol release version, archive checksum, checkpoint, evaluation configuration, and metrics.

Evaluation code and instructions are available in [NREM](https://github.com/RanoeLee/NREM).

The Motor training set will be publicly released upon acceptance of the accompanying NREM manuscript. Training samples and pretrained weights are not included in this validation/test package.
