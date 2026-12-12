# Haltcare 2026 - Healthcare Risk Stratification

Haltcare 2026 is a Python prototype for predicting a patient's healthcare risk level from demographic and admission information. The project includes a logistic regression training workflow, a Streamlit interface, and CSV datasets for patients, diagnoses, laboratory results, and outcomes.

> This project is for educational and demonstration purposes only. It is not intended for clinical decision-making or diagnosis.

## Features

- Generates patient-level features from admissions and laboratory data
- Trains a logistic regression risk model
- Reports a binary low-risk or high-risk prediction
- Includes an interactive Streamlit form for testing predictions
- Provides ROC curve evaluation in the analysis notebook

## Project Structure

```text
Haltcare_2026/
├── patients.csv          # Patient demographic and admission data
├── diagnoses.csv         # Diagnosis reference data
├── labs.csv              # Laboratory results by patient
├── outcomes.csv          # Outcome reference data
├── Untitled-1.ipynb      # Data preparation, model training, and evaluation
├── Risk_model.ipynb      # Serialized trained model
└── Risk_model.py         # Streamlit prediction application
```

## Data Overview

`patients.csv` contains the primary record fields:

- `PatientID`
- `Name`
- `Age`
- `Gender`
- `DiagnosisID`
- `AdmissionDate`
- `DischargeDate`
- `OutcomeID`
- `TreatmentCost`

`labs.csv` contains `PatientID`, `TestName`, `Result`, and `NormalRange`. `diagnoses.csv` maps diagnosis IDs to names, while `outcomes.csv` maps outcome IDs to outcome names.

The training notebook creates a length-of-stay feature and encodes outcomes as either recovered or complicated/deceased:

```python
LengthOfStay = DischargeDate - AdmissionDate
OutcomeEncoded = 0  # Recovered
OutcomeEncoded = 1  # Complicated or deceased
```

The logistic regression model uses age, length of stay, and treatment cost as features.

## Requirements

- Python 3.9 or newer
- pandas
- scikit-learn
- matplotlib
- joblib
- streamlit
- Jupyter Notebook or JupyterLab

## Installation

Clone the repository and install the required packages:

```bash
git clone https://github.com/Sidhu2005-samui/Haltcare_2026_Siddhartha-.git
cd Haltcare_2026_Siddhartha-
python -m venv .venv
source .venv/bin/activate
pip install pandas scikit-learn matplotlib joblib streamlit jupyter
```

On Windows, activate the virtual environment with:

```powershell
.venv\Scripts\activate
```

## Retrain the Model

Run the analysis notebook from the project directory:

```bash
cd Haltcare_2026
jupyter notebook Untitled-1.ipynb
```

The notebook loads the CSV files, merges patient, diagnosis, and outcome data, creates model features, trains a logistic regression model, evaluates it with a classification report and ROC curve, and serializes the model as `Risk_model.ipynb`.

## Run the Streamlit App

Open a terminal in `Haltcare_2026` and run:

```bash
streamlit run Risk_model.py
```

Enter an age, length of stay, and treatment cost, then select **Predict**.

Before running the app, note:

- Run commands from the `Haltcare_2026` directory so relative file paths resolve correctly.
- `Risk_model.ipynb` is loaded with `joblib.load` and must contain a compatible serialized scikit-learn model.
- Retrain or verify the serialized model after changing the notebook or feature definitions.

## Model Features

The deployed app accepts:

| Feature | Description |
| --- | --- |
| Age | Patient age |
| Length of Stay | Number of days between admission and discharge |
| Treatment Cost | Cost associated with treatment |

The model returns a binary prediction and its estimated probability of the high-risk class.

## Dataset and Privacy

Do not use personally identifiable patient information in this prototype. Use anonymized or synthetic records and apply appropriate data governance controls before working with real healthcare data.
