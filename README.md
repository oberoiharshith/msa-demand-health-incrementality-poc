# Microsoft Advertising Market Sciences – Demand Health + Incrementality POC (Synthetic)

This project is a hiring-manager-friendly demonstration of:
- Demand health metric design
- Incrementality measurement via holdout experiments
- Quasi-experimental causal inference via staggered rollout DiD + event study
- Bayesian decision readouts
- Sequential testing / safe peeking logic
- Optional predictive modeling (churn risk) for targeting

## Files
- `MSA_Demand_Health_Incrementality_POC.ipynb` – end-to-end notebook
- `data/msa_demand_health_synthetic.csv` – synthetic advertiser-week panel

## Run locally
Mac/Linux
- `python -m venv .venv && source .venv/bin/activate`
- `pip install -U pandas numpy scipy matplotlib jupyter nbformat`
- `jupyter notebook`

Windows
- `python -m venv .venv`
- `.venv\Scripts\activate`
- `pip install -U pandas numpy scipy matplotlib jupyter nbformat`
- `jupyter notebook`

Open the notebook and Run All.

## Notes
All data is synthetic and used only to demonstrate methodology and communication.
