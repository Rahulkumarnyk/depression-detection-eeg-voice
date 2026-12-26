# EEG and voice classification: a depression screening experiment

This student project explores how to combine speech and EEG features in a single classification pipeline. The notebook predicts a rule derived from speech, **not a clinical diagnosis**.

## What the notebook does

1. Cleans speech recordings and extracts acoustic features including pitch, energy and tempo.
2. Processes EEG arrays and computes frequency-domain features.
3. Joins both feature tables by filename stem and compares classifiers including SVM, KNN, random forest and XGBoost.

## Run locally

Download `EEG+VOICE.ipynb` from this repository alongside `requirements.txt`. In a fresh Python environment run:

```sh
python -m pip install -r requirements.txt
python -m notebook "EEG+VOICE.ipynb"
```

The notebook requires local data. See [input notes](data/README.md) before running cells. Replace Windows paths throughout, including output folders. The labeling cell saves `voice_features_labeled.csv` in the working directory; point the merge cell to that same file. Run preprocessing before training. Dependencies are unpinned and a clean run has not been verified.

## How to interpret the results

The label is 1 when at least three of five voice measurements fall below their respective dataset medians: pitch variability, mean RMS energy, tempo, mean spectral centroid and mean zero-crossing rate. Otherwise it is 0.

The predictors include the measurements used to create the target. A model can therefore reproduce the labeling rule without learning anything about depression. The comparison chart also uses manually entered scores. For these reasons this repository does not report a validated accuracy.

A stronger experiment would use independently assessed labels, verify participant pairing, hold out entire participants and compare voice-only, EEG-only and combined models on the same test set.
