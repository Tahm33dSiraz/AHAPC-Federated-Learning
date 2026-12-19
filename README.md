# AHAPC: Federated Chest X-Ray Classification

This repository contains the research notebooks for the study:

**Evaluating Heterogeneity-Guided Local-Global Mixing for Federated Chest X-Ray Classification under Simulated Hospital Heterogeneity**

## Overview

The project investigates heterogeneity-guided local-global model mixing in a simulated federated chest X-ray classification setting.

The proposed Adaptive Hospital-Aware Personalization Controller (AHAPC) uses information about hospital-level data heterogeneity and model-update direction to guide personalized local-global mixing.

## Repository contents

| Notebook | Description |
|---|---|
| `01_core_experiments.ipynb` | Core experiments, including AHAPC and APFL |
| `02_ablations.ipynb` | FedProx and ablation experiments |
| `03_additional_baselines.ipynb` | Additional baseline experiments, including FedAvg and Ditto |

Each notebook loads the dataset independently. They do not need to be executed in a fixed sequence.

## Experimental setting

The experiments use the CheXpert chest radiograph dataset and simulate 20 hospitals (federated clients).

The experimental configuration includes:
- 20 simulated hospitals
- Dirichlet-based non-IID data partitioning
- Dirichlet concentration settings of 0.1 and 1.0
- Five communication rounds

Further implementation and configuration details are provided in the notebooks.

## Dataset

The CheXpert dataset is not included in this repository.

Researchers must obtain access to CheXpert through the [official CheXpert project](https://stanfordmlgroup.github.io/competitions/chexpert/) and comply with its applicable terms of use.

The notebooks currently expect the dataset at:

`/kaggle/input/datasets/ashery/chexpert`

If using a different Kaggle dataset location or another environment, update the dataset path in the relevant notebook.

## Requirements

The notebooks use Python and the following main libraries:

- PyTorch
- Torchvision
- NumPy
- Pandas
- scikit-learn
- Pillow
- tqdm

The original experiments were designed to run in a Kaggle notebook environment with GPU support. Exact package versions and additional execution details will be documented as the environment is finalized.

## Running the experiments

1. Open a notebook in Kaggle or another compatible Jupyter environment.
2. Make the CheXpert dataset available to the environment.
3. Verify that the dataset path in the notebook is correct.
4. Enable GPU acceleration where available.
5. Run the notebook.

The notebooks write experiment outputs to `/kaggle/working/ahapc_results` by default. Save or rename outputs between notebook runs to avoid overwriting files.

## Reproducibility

The notebooks contain the implementation, experimental configuration, and evaluation procedures used in this study. Results may vary with hardware, software versions, and execution environment.

## Authors

Tahmeed Siraz  
Mohammad Mahadi Hassan
