# CompBond — Statutory Workers' Compensation, Surety Bond & Federal Labor Open Research

[![Website](https://img.shields.io/badge/Portal-compbond.com-0F2438.svg)](https://compbond.com)
[![Zenodo Community](https://img.shields.io/badge/Zenodo-Community%20(6%20DOIs)-1682D4.svg)](https://zenodo.org/communities/compbond)
[![Zenodo DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24745495.svg)](https://doi.org/10.5281/zenodo.24745495)
[![PyPI](https://img.shields.io/badge/PyPI-compbond--data-3775A9.svg)](https://pypi.org/project/compbond-data/)
[![npm](https://img.shields.io/badge/npm-compbond--mcp-CB3837.svg)](https://www.npmjs.com/package/compbond-mcp)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Datasets-FFD21E.svg)](https://huggingface.co/compbond)
[![License: CC BY 4.0](https://img.shields.io/badge/Open%20Data-CC%20BY%204.0-0D5C48.svg)](https://creativecommons.org/licenses/by/4.0/)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0006--5709--4716-A6CE39.svg)](https://orcid.org/0009-0006-5709-4716)
[![Publisher](https://img.shields.io/badge/Prepflora%20Ltd-UK%20%2317274007-475569.svg)](https://find-and-update.company-information.service.gov.uk/company/17274007)

**CompBond** publishes free, zero-registration, non-broker actuarial calculators, 50-state statutory schedules, live official `.gov` API proxies, a read-only Model Context Protocol (MCP) server, freely republishable CC BY 4.0 50-state maps, and publication-grade **First Normal Form (`1NF`)** open empirical datasets covering U.S. workers' compensation, commercial surety bonding, longitudinal federal payroll exposure, and workplace injury incidence.

Published by **Prepflora Ltd** (registered in England and Wales, UK Companies House No. [17274007](https://find-and-update.company-information.service.gov.uk/company/17274007)) · Managing Editor: **Shuo Yang** ([ORCID `0009-0006-5709-4716`](https://orcid.org/0009-0006-5709-4716) · [Editorial Profile](https://compbond.com/authors/shuoyang)).

---

## Core Open Data & Developer Infrastructure

| Asset | Endpoint / Package | Scope & Verification |
| :--- | :--- | :--- |
| **Open Data Repository** | [`compbond/compbond-open-data`](https://github.com/compbond/compbond-open-data) | **11 normalized tables · 1,075 observations** (`v2026.12.7`, Schema `2.3.0`) across 50-state + DC workers' comp bureaus, exact-cent 2026 TTD/PPD schedules, commercial surety statutes, BLS QCEW (`2019–2026 Q2`, 459 rows, CIPSEA-clean), Oregon DCBS CY 2024 rankings, BLS SOII (`2021–2025`, 46 NAICS), atomic 1NF NAICS–class-code bridge & 2026 enforcement rules · 11 Draft 2020-12 JSON Schemas · `datapackage.json` · 22 SHA-256 digests |
| **Python SDK (PyPI)** | [`pip install compbond-data`](https://pypi.org/project/compbond-data/) | Zero-dependency Python loader for all 11 CSV/JSON tables with SHA-256 integrity checks, live `.gov` proxies & MCP client |
| **MCP Bridge & SDK (npm)** | [`npx -y compbond-mcp`](https://www.npmjs.com/package/compbond-mcp) | Official STDIO-to-Streamable-HTTP bridge & programmatic client for `https://compbond.com/api/mcp` (`com.compbond/us-wc-surety`) |
| **Hosted MCP & OpenAPI 3.1** | [`compbond.com/developers`](https://compbond.com/developers) · [`openapi.json`](https://compbond.com/openapi.json) | Zero-auth read-only Streamable HTTP MCP (`https://compbond.com/api/mcp`), 4 live `.gov` proxies (`/api/live/*`), and 558 AI-native `/md/*` mirrors ([`llms.txt`](https://compbond.com/llms.txt)) |
| **Interactive Portal & Maps** | [`compbond.com`](https://compbond.com) · [`/data/state-maps`](https://compbond.com/data/state-maps) | 74 browser-local statutory calculators, 50-state statutory schedules, and freely republishable CC BY 4.0 vector/PNG 50-state maps |

---

## Published Academic, Data & Package Distribution Mirrors

| Platform | Package / Identifier | Coverage |
| :--- | :--- | :--- |
| **Web Portal** | [compbond.com/open-data](https://compbond.com/open-data) · [compbond.com/research](https://compbond.com/research) | Interactive 1,075-row explorer, 74 calculators, 3 working paper pages & [Methodology](https://compbond.com/methodology) |
| **Zenodo Community** | [zenodo.org/communities/compbond](https://zenodo.org/communities/compbond) | Permanent CERN/DataCite scholarly archive housing all **6 versioned DOIs** (Concept DOI [`10.5281/zenodo.24745495`](https://doi.org/10.5281/zenodo.24745495) · `v2026.12.7` Version DOI [`10.5281/zenodo.24917465`](https://doi.org/10.5281/zenodo.24917465)) |
| **Hugging Face** | [`huggingface.co/compbond`](https://huggingface.co/compbond) · [`compbond/us-workers-comp-surety-open-data`](https://huggingface.co/datasets/compbond/us-workers-comp-surety-open-data) | 11-config Dataset Viewer (`load_dataset("compbond/us-workers-comp-surety-open-data", "<table_name>")`) with frozen SHA-256 CSVs |
| **PyPI & npm** | [`compbond-data`](https://pypi.org/project/compbond-data/) · [`compbond-mcp`](https://www.npmjs.com/package/compbond-mcp) | Official Python & Node.js packages |
| **SourceForge** | [`sourceforge.net/projects/compbond-open-data`](https://sourceforge.net/projects/compbond-open-data/) | Open-source repository & release mirror |
| **Official MCP & Glama** | `com.compbond/us-wc-surety` · [Glama Verified Connector](https://glama.ai/mcp/connectors/com.compbond/us-wc-surety) | Listed in Anthropic/Linux Foundation Official MCP Registry & Glama |
| **SSRN & OSF SocArXiv** | SSRN [`7795358`](https://ssrn.com/abstract=7795358) · [`7807658`](https://ssrn.com/abstract=7807658) · [`7807738`](https://ssrn.com/abstract=7807738) · SocArXiv [`uv9jm_v1`](https://osf.io/preprints/socarxiv/uv9jm_v1) | 3 empirical working papers with AEA-compliant Python replication packages |
| **Kaggle (5 Datasets · 4 Notebooks)** | [`kaggle.com/compbond`](https://www.kaggle.com/compbond) | Master 11-table suite, OSHA/BLS Labor panel, 50-state Surety/DMV rules, 149K WA Contractor RDD panel & 113K Border-County DiD panel |

---

## Quick Start

```bash
# Python: load any of the 11 CC BY 4.0 datasets with SHA-256 verification
pip install compbond-data

# Node.js / Claude Desktop / Cursor: connect to the zero-auth CompBond MCP server
npx -y compbond-mcp
```

```python
from datasets import load_dataset
ds = load_dataset("compbond/us-workers-comp-surety-open-data", "state-settlement-2026")
```

---

## Editorial Governance & Non-Copyright Policy

- **Primary-Source Compilation Only**: All statutory ceilings, bond limits, and federal series are compiled directly from official `.gov` / `.gov.uk` agencies, U.S. BLS QCEW/SOII APIs, Oregon DCBS Report `440-2083`, eCFR, and independent rating bureaus.
- **No Proprietary Manual Scraping**: CompBond **never scrapes, reproduces, or redistributes** copyrighted NCCI Holdings, Inc. manuals or subscriber-only carrier loss-cost tables.
- **Zero-Poaching Neutrality**: Zero registration walls, zero broker lead-capture forms, and zero commission conflicts.
- **5-Business-Day Corrections SLA**: Documented statutory corrections may be filed via [GitHub Issues](https://github.com/compbond/compbond-open-data/issues) or [compbond.com/contact](https://compbond.com/contact) (`editorial@compbond.com`). See [Editorial Policy](https://compbond.com/editorial-policy).

---

## Citation

```bibtex
@dataset{compbond_open_data_2026,
  author       = {Yang, Shuo and {CompBond Research Desk}},
  title        = {{CompBond 2026 US Workers' Compensation, Surety Bond, Longitudinal BLS \& Oregon DCBS Open Datasets}},
  year         = {2026},
  month        = dec,
  version      = {2026.12.7},
  publisher    = {Zenodo / Prepflora Ltd (CompBond)},
  doi          = {10.5281/zenodo.24745495},
  license      = {CC-BY-4.0},
  url          = {https://doi.org/10.5281/zenodo.24745495}
}
```
