# CASMI26 Molecule ID Predictor

A Streamlit app for generating molecule-identification predictions for the CASMI26 mass-spectra task. Upload training and test Parquet files, train a Random Forest classifier on their shared scalar features, and download predictions in a CSV file.

## Features

- Finds features shared by the training and test files while excluding nested mass-spectrometry columns.
- Handles missing values and encodes categorical features before training.
- Lets you configure the training row limit and Random Forest parameters.
- Optionally formats predictions using a sample-submission CSV.
- Previews and downloads the generated `submission.csv`.

## Requirements

- Python 3.9 or newer
- Packages listed in `requirements.txt`

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

## Run the app

From the repository root, start Streamlit:

```bash
streamlit run app.py
```

In the app, upload the training and test Parquet files. You can also upload a sample-submission CSV, adjust the model settings, then select **Run Pipeline**. Download the resulting `submission.csv` when processing finishes.

## Expected data

The training Parquet file must include the target column `normalized_smiles`. The test file must include features shared with the training file. If available, `spectrum_id` is used to align predictions with the sample submission. The app excludes `ms2_mzs`, `ms2_normalized_intensities`, and `collision_energy_ev` from model features.

The notebook `spaceship-titanic-submission-v1.ipynb` contains an earlier, Kaggle-oriented version of the prediction workflow; the Streamlit app is the interactive entry point.
