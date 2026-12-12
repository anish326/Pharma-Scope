# Pharma Scope

Pharma Scope investigates financial questions about pharmaceutical and healthcare companies. It gathers public evidence, checks the numbers and tests competing explanations. The dashboard shows which conclusions the evidence supports and which the system withheld.

This standalone copy of [SaanviBeledeNaga/Pharma-Scope](https://github.com/SaanviBeledeNaga/Pharma-Scope) updates the setup instructions. The application code is unchanged from [34bbbf2](https://github.com/SaanviBeledeNaga/Pharma-Scope/commit/34bbbf2d557a29f66d1bc041791fe30c9cd0c04e).

## Quick start

Use Python 3.11 or newer. In PowerShell, open the project directory and install the dependencies. The following commands preserve any existing `.env` file.

```powershell
python -m pip install -e ".[ai,search]"
if (-not (Test-Path -LiteralPath .env)) {
    Copy-Item -LiteralPath .env.example -Destination .env
}
```

Edit `.env` using the [provider settings in the runbook](docs/RUNBOOK.md#configure). Set your model ID and API key, then check the configuration and launch the dashboard.

```powershell
python -m pharma_scope doctor
python -m pharma_scope web --open
```

Open [the local dashboard](http://127.0.0.1:8765/) if your browser does not open automatically. Search and model requests require internet access. Keep `.env` and `.pharma/` out of Git.

## Documentation
- [Two-page overview](docs/OVERVIEW.pdf): problem, pipeline, live evaluation and limits.
- [Overview source](docs/OVERVIEW.md): the editable overview.
- [Runbook](docs/RUNBOOK.md): installation, API settings, dashboard, resume and export commands.
- [Technical appendix](docs/APPENDIX.md): evidence rules, statuses, budgets and storage.
- [Live evaluation](docs/EVALUATION.md) and [real company walkthrough](docs/REAL_CASE.md): actual results, including failed or withheld outcomes.
- [Requirements assessment](REQUIREMENTS.md): what remains incomplete against the brief.

## Research time limits

Standard and Wider each have a 270-second research budget. Wider can check more sources and pages and make more model calls within that time. A supervisor stops stalled dashboard workers at 280 seconds. Saving and displaying results can take longer. A run may finish with too little evidence to draw a conclusion.

## Research status

The workflow, local dashboard, numeric validation, calculations, claim audit, exports and dated official eligibility snapshot are implemented. Novel discovery across unseen companies, complete five-year drivers, broad independent corroboration, scanned-document OCR and before-mainstream-coverage timing remain incomplete or unproven. Read the evaluation and evidence trail instead of inferring research quality from software test counts.
