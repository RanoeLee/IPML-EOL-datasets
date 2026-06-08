# IPML-Motor-Dataset

This repository provides the validation set and evaluation-only package for the IPML-Motor dataset.

At the current stage, this repository is intended as a public placeholder for dataset access and validation benchmarking. Only the validation split and evaluation-related files are released. The full training code, full dataset, and complete experimental configurations will be released after paper acceptance.

## Repository Status

| Component                        | Status                                |
| -------------------------------- | ------------------------------------- |
| Validation set                   | Available                             |
| Dataset manifest                 | Available                             |
| Evaluation protocol              | Available                             |
| Evaluation-only scripts          | To be added                           |
| Training code                    | To be released after paper acceptance |
| Full dataset                     | To be released after paper acceptance |
| Full experimental configurations | To be released after paper acceptance |

## Dataset Description

IPML-Motor is a sample-level anomaly detection dataset for motor condition monitoring under realistic contaminated training scenarios.

The currently released validation set contains normal and abnormal motor samples from multiple machine IDs. Each sample is associated with a sample-level label and metadata.

## Validation Set

The validation set will be provided through the GitHub Release page rather than being directly stored in this repository.

Expected release files:

```text
ipml_motor_validation_set_v0.1.0.zip
val_manifest.csv
checksums_sha256.txt
```

The manifest file provides metadata for each validation sample, including:

```text
sample_id
machine_id
label
file_path
```

## Evaluation

This repository will provide an evaluation-only package for calculating standard sample-level anomaly detection metrics, including:

* AUROC
* AUPRC
* best F1
* precision
* recall
* decision threshold

Users can evaluate their own anomaly scores by preparing a score file in the following format:

```csv
sample_id,score
id_00_0001,0.123
id_00_0002,0.587
id_02_0001,0.032
```

## Release Plan

| Stage                  | Content                                         |
| ---------------------- | ----------------------------------------------- |
| Current release        | Validation set and metadata                     |
| Next update            | Evaluation-only scripts                         |
| After paper acceptance | Full implementation and training configurations |

## Citation

If you use this validation set or evaluation package, please cite our paper:

```bibtex
@article{ipmlmotor2026,
  title   = {To be updated},
  author  = {To be updated},
  journal = {To be updated},
  year    = {2026}
}
```

## License

The license information will be updated before the official dataset release.
