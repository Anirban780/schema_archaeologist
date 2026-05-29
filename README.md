# Schema Archaeologist

A Streamlit-based data engineering challenge for reconstructing schema evolution, auditing migration risk, and proving a silent downstream failure.

## Overview

`schema_archaeologist` is a lab project built around a fictional analytics migration at Sigma DataTech. The app compares three versions of a transaction schema, generates a business narrative for each schema change, audits migration risk, and then proves which migration step can silently break a downstream report.

The key problem:
- v1 → v2 adds customer and payment-channel metadata
- v2 → v3 renames identity fields and drops `payment_method`
- One migration is rated too low by AI, but the actual issue is a silent report failure

## What this project includes

- `app.py` — Streamlit application logic for the AI historian, risk auditor, and evidence builder
- `brief.md` — project prompt, deliverables, and the hidden trap description
- `starter.py` — starter Streamlit skeleton for students
- `verdict.json` — generated migration verdict output
- `shared/` — shared helpers, sample schema data, DuckDB setup, and requirements

## How it works

1. `app.py` loads schema definitions and migration SQL from `shared/sample_data.py`
2. It calls Nova Pro/Lite through `shared/bedrock_helper.py` to generate:
   - Business narrative for schema evolution
   - Risk ratings for migration steps
3. It uses DuckDB to compute the risk proof and identify the silent failure
4. It saves the final assessment as `verdict.json`

## Setup

From the `schema_archaeologist` folder:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r shared/requirements.txt
python shared/setup_duckdb.py
```

If you already use a workspace-level environment, just install the same requirements and ensure `shared/sigma_platform.duckdb` exists.

## Run

From `schema_archaeologist`:

```bash
streamlit run app.py
```

Then open the local Streamlit URL shown in the terminal.

## Notes

- The app expects `shared/sigma_platform.duckdb` to be present. If missing, it reports an error and stops.
- `verdict.json` is regenerated each time the app runs.

## Project goals

- Reconstruct schema history through AI-assisted analysis
- Identify migration risk with explicit business consequences
- Prove a silent failure using DuckDB queries
- Generate a migration remediation proposal

## Recommended focus areas

- `brief.md` for the lab objective and trap description
- `app.py` for the actual implementation and risk proof logic
- `shared/sample_data.py` for schema and migration definitions
- `shared/setup_duckdb.py` for database preparation

## License

This is a learning lab project. No license specified.
