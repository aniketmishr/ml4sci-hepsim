# ML4SCI HEPSIM GSoC 2026 Evaluation

This project analyzes the Pythia8 Quark and Gluon Jets dataset as part of the ML4SCI HEPSIM GSoC 2026 evaluation task. The goal is to study jet physics properties, perform transformations to the jet rest frame, and build a machine learning model to distinguish between quark and gluon jets.

## Overview

The notebook covers the following:

- **Data Loading & Exploration**
  - Handling zero-padded jet constituents
  - Multiplicity and leading particle distributions

- **Jet Observables**
  - Jet mass, jet width, and $p_T^D$ computation
  - Comparison between quark and gluon jets

- **Lorentz Boost**
  - Transformation of jets to their center-of-mass (rest) frame
  - Verification of correct boost implementation

- **Visualization**
  - Jet constituent distributions in the rest frame

- **Classification**
  - Feature extraction from jet observables
  - Training a Random Forest classifier
  - Evaluation using ROC, AUC, and feature importance
  - Comparison between lab-frame and rest-frame features

## Key Result

Rest-frame features show slightly better performance compared to lab-frame features, indicating a modest benefit from removing the overall jet motion.

## Notebook

👉 [ml4sci-hepsim-gsoc26.ipynb](ml4sci_hepsim_gsoc26.ipynb)

## Requirements

- Python 3.13
- NumPy
- Matplotlib
- scikit-learn

## Dataset

Pythia8 Quark and Gluon Jets dataset:  
https://zenodo.org/records/3164691
