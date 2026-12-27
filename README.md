# Global Financial Inclusion, Gender Equity, and Digital Resilience (2011–2024)

**Module:** DSM050 Data Visualisation — Midterm Coursework  
**Dataset:** World Bank Global Findex Database 2025 (141–162 economies, 2011–2024)

## Overview
This repository contains the reproducible data preparation, exploratory data analysis (EDA), statistical testing, and static visualisations for a longitudinal and cross-sectional visual analytics study of global financial inclusion.

The analysis addresses three research questions:
1. **Longitudinal Financial Inclusion (2011–2024):** How have global financial account ownership, formal saving, and mobile money adoption evolved across World Bank income groups and regions?
2. **Demographic Equity (2011–2024):** To what extent have gender gaps in account ownership and digital payment usage narrowed across developing versus high-income economies?
3. **Digital Connectivity and Financial Resilience (2024):** What is the cross-sectional relationship between mobile/internet connectivity, digital financial adoption, and emergency financial resilience across income tiers?

## Repository Structure
- `dsm050_midterm_1.ipynb` — Standalone, reproducible Jupyter notebook covering data ingestion, schema verification, cleaning, tidy reshaping, statistical testing, and all 13 publication-grade figures (300 DPI).
- `data/GlobalFindexDatabase2025.csv` — Primary World Bank Global Findex 2025 dataset.
- `data/GlobalFindexDatabase2025.xlsx` — Official World Bank release workbook (`Series Table`, `Updates`, and `Notes` sheets) used for primary metadata verification.
- `docs/GlobalFindex2025-glossary.xlsx` — Official World Bank indicator glossary.
- `figures/` — Exported 300 DPI static PNG visualisations (`fig01`–`fig13`, regenerated automatically on run). *(Remove this bullet if `figures/` is gitignored.)*

## Reproduction Instructions
1. Clone the repository and open `dsm050_midterm_1.ipynb` in JupyterLab, Jupyter Notebook, or VS Code.
2. Run **Restart Kernel & Run All**.
   - Cell 1 (`ensure_dependencies()`) checks for required Python packages (`pandas`, `numpy`, `scipy`, `matplotlib`, `seaborn`, `openpyxl`, `certifi`).
   - All file paths are relative to the repository root; no external scripts or manual configuration are required.
   - Executing the notebook end-to-end reproduces all summary tables, non-parametric Spearman rank tests, and all 13 figures into `figures/`.

## Data Source & Attribution
- Klapper, L., Singer, D., Starita, L., & Norris, A. (2025). *The Global Findex Database 2025: Connectivity and financial inclusion in the digital economy*. World Bank. https://doi.org/10.1596/978-1-4648-2204-9
- Demirgüç-Kunt, A., Klapper, L., Singer, D., & Ansar, S. (2022). *The Global Findex Database 2021: Financial inclusion, digital payments, and resilience in the age of COVID-19*. World Bank. https://doi.org/10.1596/978-1-4648-1897-4

