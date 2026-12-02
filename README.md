# TOE Audit Sampling Analytics

A Streamlit application for analyzing a Test of Operating Effectiveness (TOE) workbook using the existing two-sheet template.

## Files

- `app.py` — Streamlit application, including PDF and Excel exports
- `requirements.txt` — Python dependencies (including ReportLab and Matplotlib for PDF generation)
- `.gitignore` — excludes local environments and temporary files

## Expected workbook format

The uploaded Excel workbook must contain:

### `Testing Results`
- `Sample #` — sample identifier
- `A`, `B`, `C`, etc. — one column per attribute
- Optional `SelectionMethod` — `Random`, `Systematic`, or `Judgmental` for each sample

### `Testing Attributes`
- `Letter` — attribute code matching the Results column
- `Details` — full control attribute description

## TOE result coding

- `p` = Pass
- Any cell containing `E` = Exception
- Any cell containing `R` = Enhancement opportunity
- `N/A` = Not applicable

N/A is counted and reported separately, but excluded from the attribute's applicable-sample denominator. R-coded results are included in the applicable denominator but are not counted as exceptions.

## Run locally

Python 3.10 or newer is recommended.

```bash
python -m venv .venv
```

Windows PowerShell:
```powershell
.venv\Scripts\Activate.ps1
```

WSL / Linux / macOS:
```bash
source .venv/bin/activate
```

Install dependencies and run:
```bash
pip install -r requirements.txt
streamlit run app.py
```

Open the local URL printed in the terminal, usually `http://localhost:8501`.

## Deploy through GitHub and Streamlit Community Cloud

1. Create a GitHub repository.
2. Upload `app.py`, `requirements.txt`, and `README.md`.
3. Go to https://share.streamlit.io and sign in with GitHub.
4. Create an app and select the repository, branch (`main`), and entrypoint (`app.py`).
5. Deploy.

Do not upload completed TOE workbooks, client information, or audit evidence to a public repository. The application processes uploaded workbooks in the app session and does not save them to the repository. The PDF report is generated from the current analysis session and includes an executive snapshot, sampling parameters, attribute-level results, charts, code breakdown, statistical analysis, and methodology notes. The Excel export remains available for detailed analysis.

## Applicable population when N/A is used

For finite-population inference, the app provides an editable applicable-population count for each attribute. If some transactions are structurally not applicable to an attribute, enter the number of population items to which that attribute applies. Do not automatically use the total population if the eligible population is smaller.

## Statistical limitations

- Judgmental samples are descriptive only and excluded from population-level inference.
- Finite SRS uses a hypergeometric model; large-population analysis uses exact binomial procedures.
- Systematic inference requires a random start and no problematic periodicity.
- This version does not pool Random and Systematic samples and does not support complex stratified, cluster, PPS, or unequal-probability designs.
- The Clopper-Pearson interval shown is binomial; the finite-population upper deviation bound is calculated separately.
- Statistical results are audit-support information, not an automatic audit opinion. Validate the sampling design and interpret qualitative exceptions before concluding on control effectiveness.
