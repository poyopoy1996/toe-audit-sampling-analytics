# Audit Sampling Analytics

A local Python/Streamlit application for attribute testing, exception visualization, and statistical analysis.

## Run locally

1. Install Python 3.10 or newer.
2. Extract this folder.
3. Open a terminal in the extracted folder.
4. Create and activate a virtual environment:

   Windows:
   ```powershell
   py -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

   macOS/Linux:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

5. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
6. Start the app:
   ```bash
   streamlit run app.py
   ```
7. Open the local URL shown in the terminal (usually http://localhost:8501).

## Input format

Upload an Excel workbook with:
- `Results` sheet: one row per sample, a `SampleID` column, optional `SelectionMethod` column, and one column per attribute.
- `Attributes` sheet (optional): `AttributeID` and `AttributeName` columns.

Accepted outcome values:
- Pass: `Pass`, `Passed`, `Met`, `Yes`, `Compliant`, `1`, `True`, `Y`
- Exception: `Fail`, `Failed`, `Not Met`, `No`, `Exception`, `Noncompliant`, `0`, `False`, `N`

Selection method values:
- `Random`
- `Systematic`
- `Judgmental`

If no selection method column is provided, the app applies the single method selected in the interface to every row.

## Important statistical design

- Descriptive results include all uploaded samples.
- Inferential tests include only Random and Systematic selections.
- Judgmental selections are excluded from population inference.
- Finite-population SRS without replacement uses hypergeometric testing for the TDR and an exact upper bound on the population deviation count.
- Large-population analysis uses exact binomial testing and a Clopper-Pearson upper bound.
- The expected-rate test is two-sided; the tolerable deviation rate test is one-sided.
- Multiple attributes are handled with Bonferroni adjustment for the TDR tests.
- Systematic sampling inference requires a random start and no periodicity. Complex designs (stratified, cluster, unequal-probability, PPS) need additional design-specific methods.

This is an audit-support tool, not an automatic audit opinion. Review the sampling design, population completeness, exception nature, and professional judgment before concluding on control effectiveness.
