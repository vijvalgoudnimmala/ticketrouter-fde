# TicketRouter-FDE

TicketRouter-FDE is an MLOps pipeline that preprocesses support tickets and trains a text classifier to route tickets to the correct queue. The pipeline uses DVC for data and model versioning and MLflow for experiment tracking.

## Pipeline

The stages are defined in `dvc.yaml`:

1. **preprocess** cleans ticket text, combines subject and description fields, removes duplicates, and splits the data into training and test sets.
2. **train** builds a TF-IDF + Logistic Regression pipeline, evaluates it, writes the model to `models/ticket_router_model.pkl`, and logs the run to MLflow.

Pipeline parameters are configured in `params.yaml`.

## Project structure

```text
data/
  raw/                  # Raw tickets tracked by DVC
  processed/            # Train and test CSV files
models/                 # Trained model artifact
src/
  preprocess.py         # Data cleaning and train/test split
  train.py              # Model training and MLflow logging
dvc.yaml                # DVC pipeline definition
dvc.lock                 # Locked pipeline dependencies and outputs
params.yaml              # Preprocessing and model parameters
requirements.txt         # Python dependencies
```

## Requirements

- Python 3.10 or newer
- DVC
- MLflow

## Setup

Create a virtual environment and install the dependencies:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Restore the tracked data and model artifacts when the configured DVC remote is available:

```bash
dvc pull
```

Configure an MLflow tracking database location if needed:

```bash
export MLFLOW_TRACKING_URI="sqlite:///mlflow.db"
```

## Run the pipeline

Reproduce all stages:

```bash
dvc repro
```

This creates:

- `data/processed/train.csv`
- `data/processed/test.csv`
- `models/ticket_router_model.pkl`

Start the local MLflow UI to review runs:

```bash
mlflow ui --backend-store-uri "${MLFLOW_TRACKING_URI:-sqlite:///mlflow.db}"
```

Open `http://localhost:5000` in a browser.

## Data format

The raw dataset should be at `data/raw/tickets.csv` and contain these columns:

| Column | Description |
| --- | --- |
| `ticket_id` | Unique ticket identifier |
| `subject` | Ticket subject |
| `description` | Ticket description |
| `queue` | Destination queue/class label |

## License

This project is licensed under the [MIT License](LICENSE).
