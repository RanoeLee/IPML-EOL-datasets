# FCEol (FC)

[All IPML-EOL datasets](../README.md)

The independent FCEol package contains this dataset's fixed validation and test products for product-level end-of-line anomaly detection evaluation.

## Download

[Download FCEol validation and test sets](https://github.com/RanoeLee/IPML-EOL-datasets/releases/download/untagged-16e81edf67153b76384d/FCEol_val_test_v1.tar.gz).

| Item | Details |
| --- | --- |
| Archive | `FCEol_val_test_v1.tar.gz` |
| Size | 198,191,875 bytes |
| SHA-256 | `8be8e70803dea9aa4923dab86bfe6be26ec17e0ff945248b97633c0a5287fde5` |

```bash
tar -xzf FCEol_val_test_v1.tar.gz
cd FCEol_val_test_v1
sha256sum -c SHA256SUMS.txt
```

## Contents

| Split | Products | Normal | Abnormal |
| --- | ---: | ---: | ---: |
| val | 600 | 420 | 180 |
| test | 400 | 280 | 120 |

```text
FCEol_val_test_v1/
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

Use val for development and test for final evaluation. Fit preprocessing statistics on training data. Freeze model weights, preprocessing, score definitions, hyperparameters, and decision thresholds before evaluating test labels. Report the FCEol release version, archive checksum, checkpoint, evaluation configuration, and metrics.

Evaluation instructions and pretrained model weights are planned for the accompanying code repository at manuscript submission.
