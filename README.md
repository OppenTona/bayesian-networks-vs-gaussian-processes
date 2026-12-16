# CMP9794 A1

These notebooks compare discrete, Gaussian and hybrid Bayesian networks with Gaussian Process models on two tasks: credit card default prediction and HateXplain text classification.

## How to run

1. Open PowerShell in the project folder, install the dependencies and start Jupyter:
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   python -m pip install -r requirements.txt
   python -m pip install notebook
   jupyter notebook
   ```
2. Open a notebook in Jupyter and select **Run All**. Start Jupyter from the project folder because the notebooks use `Path.cwd()` to locate data.
3. The HateXplain notebooks can use the included `hatexplain/hatexplain_clean.csv`. To regenerate it from `hatexplain/dataset.json`, run `hatexplain_preprocessing.ipynb` first. This step downloads a RoBERTa sentiment model.

## Files

| File | Description |
| --- | --- |
| `hatexplain_preprocessing.ipynb` | Cleans HateXplain and extracts sentiment features. |
| `discrete_bayesian_network_credit_data.ipynb` | Discrete Bayesian network for credit default prediction. |
| `discrete_bayesian_network_HateXplain.ipynb` | Discrete Bayesian network for HateXplain classification. |
| `gaussian_bayesian_network_credit_data.ipynb` | Gaussian Bayesian network for credit default prediction. |
| `gaussian_bayesian_network_HateXplain.ipynb` | Gaussian Bayesian network for HateXplain classification. |
| `hybird_bayesian_network_credit_data.ipynb` | Hybrid Bayesian network for credit default prediction. |
| `hybird_bayesian_network_HateXplain.ipynb` | Hybrid Bayesian network for HateXplain classification. |
| `gaussian_process_credit_data.ipynb` | Gaussian Process model for credit default prediction. |
| `gaussian_process_HateXplain.ipynb` | Gaussian Process classifier for HateXplain. |
| `Dataset/UCI_Credit_Card.csv` | Credit card default dataset. |
| `hatexplain/dataset.json` | Original HateXplain data. |
| `hatexplain/hatexplain_clean.csv` | Processed HateXplain data. |
| `requirements.txt` | Python dependencies. |
| `Report.pdf` | The report |
| `README.md` | Project overview and run instructions. |
