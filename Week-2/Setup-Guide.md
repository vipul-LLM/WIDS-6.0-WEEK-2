# Setup guide

## Local environment
Install Python 3.11 or 3.12 and Git. Fork this repository and clone your fork (replace YOUR-USERNAME).

```bash
git clone https://github.com/YOUR-USERNAME/WIDS-6.0-WEEK-2.git
cd WIDS-6.0-WEEK-2
python -m venv .venv
```

Activate the environment: on Windows PowerShell use `.venv\Scripts\Activate.ps1`; on macOS/Linux use `source .venv/bin/activate`.

```bash
python -m pip install -r requirements.txt
python -m jupyter notebook
```

Open [Starter-Notebook.ipynb](Starter-Notebook.ipynb). Place your Week 1 CSV or the source dataset named `dataset.csv` in the repository root or Week-2 folder. See [Dataset guide](Dataset-Guide.md). Reapply your documented Week 1 cleaning choices in the notebook.

## Google Colab
Open or upload the notebook in [Colab](https://colab.research.google.com/) and upload dataset.csv into the current session. Install the listed dependencies if missing. Save a copy for submission; Colab session files are temporary.

## Troubleshooting
- FileNotFoundError: confirm the working directory and filename.
- Missing column: inspect the CSV header and confirm the correct dataset.
- NaN or infinite values: inspect numerical conversion and filtering.
- Empty results: inspect cleaning counts; do not silently discard more data.
- When reporting bugs, share the traceback, package versions, and a minimal example.
