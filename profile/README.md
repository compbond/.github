# CompBond — Statutory Insurance, Workers' Compensation & Surety Open Research

[![Website](https://img.shields.io/badge/Portal-compbond.com-0F2438.svg)](https://compbond.com)
[![Zenodo DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24745495.svg)](https://doi.org/10.5281/zenodo.24745495)
[![License: CC BY 4.0](https://img.shields.io/badge/Open%20Data-CC%20BY%204.0-0D5C48.svg)](https://creativecommons.org/licenses/by/4.0/)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0006--5709--4716-A6CE39.svg)](https://orcid.org/0009-0006-5709-4716)
[![Publisher](https://img.shields.io/badge/Prepflora%20Ltd-UK%20%2317274007-475569.svg)](https://find-and-update.company-information.service.gov.uk/company/17274007)

**CompBond** publishes paywall-free actuarial calculators, 50-state statutory schedules, and publication-grade **First Normal Form (`1NF`)** open empirical datasets covering U.S. workers' compensation, commercial surety bonding, longitudinal federal labor-market payroll exposure, and workplace injury incidence.

Published by **Prepflora Ltd** (registered in England and Wales, UK Companies House No. [17274007](https://find-and-update.company-information.service.gov.uk/company/17274007)) · Managing Editor: **Shuo Yang** ([ORCID `0009-0006-5709-4716`](https://orcid.org/0009-0006-5709-4716) · [Editorial Profile](https://compbond.com/authors/shuoyang)).

---

## Core Open Data Repository

| Repository | Scope | Standards & Verification |
| :--- | :--- | :--- |
| **[`compbond/compbond-open-data`](https://github.com/compbond/compbond-open-data)** | **10 normalized tables · 879 observations** across U.S. 50-state + DC workers' compensation bureaus, exact-cent 2026 TTD/PPD ceilings, commercial surety bond statutes, BLS QCEW (`2019–2026 Q2`, 459 rows, CIPSEA-clean), Oregon DCBS CY 2024 rate rankings, BLS SOII (`2021–2025`), and 2026 federal/state/UK compliance rules | CC BY 4.0 · Zenodo Concept DOI [`10.5281/zenodo.24745495`](https://doi.org/10.5281/zenodo.24745495) · 10 Draft 2020-12 JSON Schemas · Frictionless `datapackage.json` · 20 SHA-256 digests · Zero-dependency `validate_datasets.py` |

---

## Published Academic & Open-Data Distribution Mirrors

| Platform | Package | Coverage |
| :--- | :--- | :--- |
| **Web Portal** | [compbond.com/open-data](https://compbond.com/open-data) | Interactive 879-row explorer, 33 client-side statutory calculators, and [Methodology](https://compbond.com/methodology) |
| **Zenodo / DataCite** | [DOI `10.5281/zenodo.24745495`](https://doi.org/10.5281/zenodo.24745495) | Permanent versioned scholarly archive (`v2026.12.5` · Version DOI [`10.5281/zenodo.24885412`](https://doi.org/10.5281/zenodo.24885412)) |
| **Kaggle #1 (Master)** | [`compbond/us-workers-comp-surety-bls-open-data`](https://www.kaggle.com/datasets/compbond/us-workers-comp-surety-bls-open-data) | Full 10-table master suite (`10.0 / 10` Usability) |
| **Kaggle #2 (Labor & OSHA)** | [`compbond/us-workplace-safety-wages-osha-panel`](https://www.kaggle.com/datasets/compbond/us-workplace-safety-wages-osha-panel) | 51-jurisdiction BLS QCEW wages, 46-NAICS OSHA SOII rates & TTD benefit lag ([Notebook](https://www.kaggle.com/code/compbond/us-workplace-safety-wages-osha-econometrics)) |
| **Kaggle #3 (Surety & DMV)** | [`compbond/us-commercial-surety-bond-dmv-rules-2026`](https://www.kaggle.com/datasets/compbond/us-commercial-surety-bond-dmv-rules-2026) | 50-state contractor license, auto dealer, DMV bonded title & federal surety rules ([Notebook](https://www.kaggle.com/code/compbond/us-50-state-surety-bond-contractor-dmv-analysis)) |

---

## Editorial Governance & Non-Copyright Policy

- **Primary-Source Compilation Only**: All statutory ceilings, bond limits, and federal series are compiled directly from official `.gov` / `.gov.uk` agencies, U.S. BLS QCEW/SOII APIs, Oregon DCBS Report `440-2083`, eCFR, and independent rating bureaus.
- **No Proprietary Manual Scraping**: CompBond **never scrapes, reproduces, or redistributes** copyrighted NCCI Holdings, Inc. manuals or subscriber-only carrier loss-cost tables.
- **5-Business-Day Corrections SLA**: Documented statutory corrections may be filed via [GitHub Issues](https://github.com/compbond/compbond-open-data/issues) or [compbond.com/contact](https://compbond.com/contact) (`editorial@compbond.com`). See [Editorial Policy](https://compbond.com/editorial-policy).

---

## Citation

```bibtex
@dataset{compbond_open_data_2026,
  author       = {Yang, Shuo and {CompBond Research Desk}},
  title        = {{CompBond 2026 US Workers' Compensation, Surety Bond, Longitudinal BLS \& Oregon DCBS Open Datasets}},
  year         = {2026},
  month        = dec,
  version      = {2026.12.5},
  publisher    = {Zenodo / Prepflora Ltd (CompBond)},
  doi          = {10.5281/zenodo.24745495},
  license      = {CC-BY-4.0},
  url          = {https://doi.org/10.5281/zenodo.24745495}
}
