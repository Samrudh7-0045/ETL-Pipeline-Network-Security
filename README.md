# Network Security — Phishing Detection ETL & ML Pipeline

End-to-end Machine Learning and ETL pipeline for phishing website detection using MongoDB Atlas, scikit-learn, MLflow/DagsHub, and FastAPI.

## Pipeline Architecture
1. **Data Ingestion** (`networksecurity/components/data_ingestion.py`): Fetches records from MongoDB Atlas, stores a snapshot in `feature_store/`, and splits into `train.csv` / `test.csv`.
2. **Data Validation** (`networksecurity/components/data_validation.py`): Validates column schema against `data_schema/schema.yaml` and runs KS-test drift detection (`report.yaml`).
3. **Data Transformation** (`networksecurity/components/data_transformation.py`): Applies `KNNImputer` preprocessing and saves `preprocessing.pkl` + `.npy` arrays.
4. **Model Trainer** (`networksecurity/components/model_trainer.py`): Trains & tunes classifiers with `GridSearchCV`, logs metrics to MLflow, and saves the best model to `final_model/`.
5. **FastAPI Serving** (`app.py`): Exposes `/train` and `/predict` endpoints with Swagger UI at `/docs`.

## Local Setup & Run
```bash
# Activate environment & install dependencies
pip install -r requirements.txt

# Start FastAPI server
python app.py
# Open http://localhost:8000/docs
```

---

## Deployment Setup

### 1. GitHub Secrets Configuration

Configure the following repository secrets under:

**GitHub Repository → Settings → Secrets and variables → Actions → New repository secret**

| Secret Name | Description |
|---|---|
| `AWS_ACCESS_KEY_ID` | AWS access key |
| `AWS_SECRET_ACCESS_KEY` | AWS secret access key |
| `AWS_REGION` | `us-east-1` |
| `AWS_ECR_LOGIN_URI` | `788614365622.dkr.ecr.us-east-1.amazonaws.com/networkssecurity` |
| `ECR_REPOSITORY_NAME` | `networkssecurity` |

**Important:** Never commit AWS credentials or secret values to the repository.

### 2. Docker Setup on EC2

Connect to the EC2 Ubuntu instance and execute the following commands.

#### Optional: Update system packages

```bash
sudo apt-get update -y
sudo apt-get upgrade -y
```

#### Required: Install Docker

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```

#### Configure Docker permissions

```bash
sudo usermod -aG docker ubuntu
newgrp docker
```

### 3. Deployment Status

Deployment configuration and setup instructions are documented. Actual deployment will be completed as part of the project deployment phase.