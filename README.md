# Pakistan Solar PV System Estimator (2026)

A GitHub-ready Streamlit web app for sizing residential, commercial, and industrial solar PV systems in Pakistan under **NEPRA Prosumer Regulations 2026 (Net Billing)**.

## Features
- **Deterministic `calculations.py` engine:** PV sizing, sanctioned-load capping, 3-phase alignment for net-billed systems, roof area spacing, battery autonomy, BOM totals, ToU-aware shifting, separate import/export escalation, ±15% stress testing, and 25-year cashflow with configurable battery replacement.
- **Interactive Plotly visuals:** Monthly seasonal generation vs. consumption, cost breakdown donut chart, 25-year cumulative cashflow, and polar sun-path diagram.
- **Optional Groq AI notes:** Enriches cabling, earthing, and protection prose without altering deterministic math.

## Local Setup
```bash
pip install -r requirements.txt
streamlit run app.py
```

## GitHub & Streamlit Cloud Deployment
1. Push all files (`app.py`, `calculations.py`, `prompts.py`, `requirements.txt`, `.env.example`, `.gitignore`, `README.md`) to your GitHub repository.
2. In Streamlit Community Cloud, set the main file path to `app.py`.
3. Optionally add `GROQ_API_KEY = "gsk_..."` under **Settings -> Secrets**.
