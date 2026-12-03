# Construction Cost and Schedule Baseline

Contractor bid baseline for a fictional elevated light rail (LRT) station and guideway package in Montreal, built as a series of six mini projects: cost structure, estimate, escalation, schedule, risk and the final baseline, with Python and Excel.

*All project information, names and data in this repository are fictional and for illustration only.*

**Status:** work in progress. Mini project 1 of 6, The Cost Structure, is complete.

## The project

A transit authority tenders a design-build, lump sum contract for one civil package of a new elevated LRT line: one elevated station and about 1 km of elevated guideway (30 spans of 35 m), on a reference design developed to about 30%. The baseline answers the contractor's question: what price to bid, and with how much contingency, to win the contract and still make money. On award, the baseline becomes the control budget for construction.

| Item | Detail |
|---|---|
| Contract | Design-build, lump sum |
| Estimate class | AACE Class 3 |
| Base date of the estimate | September 2026 |
| Construction start | April 2027 |
| Construction duration | About 36 months |

## Mini projects

Each mini project is self-contained: its folder in `sections/` holds its notebook, its Excel workbook and, when ready, its documentation.

| # | Mini project | Topics | Status |
|---|---|---|---|
| 1 | [The Cost Structure](sections/01_the-cost-structure/) | WBS and cost codes | Complete |
| 2 | The Estimate | Estimating and benchmarking | In progress |
| 3 | The Escalation | Escalation | Planned |
| 4 | The Schedule | Planning and resource planning | Planned |
| 5 | The Risk | Risk and contingency, schedule risk analysis (QSRA) | Planned |
| 6 | The Baseline | Joint cost and schedule risk, baseline and cash flow | Planned |

## 1. The Cost Structure

The cost structure of the bid: every cost in the estimate, and later every purchase order, invoice and timesheet during construction, is coded to it.

- **WBS:** 40 elements in six areas (design and project management, utilities relocation, guideway, station, roads and urban restoration, site indirects). The guideway is broken down by segment (three segments of about 10 spans), then by element group (foundations, substructure, superstructure).
- **Work packages and control accounts:** 28 work packages, each one a control account with its dictionary entry.
- **Cost codes:** work package code plus a three-letter cost type, for example `3.1.2-LAB`. Seven cost types: LAB, MAT, EQP, SUB, TMP, ENG, OTH.
- **Checks:** eleven structure checks (unique and well formed codes, valid parents and levels, every branch ending in a work package, control accounts only on work packages, valid cost types listed once, cost type codes defined once). All pass. They prove structural integrity; scope completeness is confirmed by review, as set out in the coding structure document.
- **Output:** 84 valid cost codes out of 196 possible combinations.

**Files**

- `01_the_cost_structure.ipynb`: the notebook, with the checks and the code list.
- `01_the_cost_structure.xlsx`: the workbook, with the project brief, the WBS and its dictionary, the cost types, the cost code list and the glossary. The summary counts, the parent check and the cost code names are formulas, so they update if the structure changes.
- `01_the_cost_structure.pdf`: the Cost Coding Structure and Control Account Plan (CCS-01, revision 0), the controlled document that governs coding, control accounts and responsibilities.

## Repository structure

    data/
      reference/      structure tables: wbs.csv, cost_types.csv
      processed/      outputs read by the mini projects: cost_code_list.csv
    sections/
      01_the-cost-structure/
        01_the_cost_structure.ipynb
        01_the_cost_structure.xlsx
        01_the_cost_structure.pdf

## How to reproduce

1. Clone the repository.
2. Install the requirements: `pip install -r requirements.txt` (Python 3.13; versions pinned to those used for the notebooks)
3. Open `sections/01_the-cost-structure/01_the_cost_structure.ipynb` and run all cells. Outside Google Colab, the notebook reads the data from the repository folders.

## Data

The WBS and cost type tables were built for this fictional project; mini project 1 uses no downloaded data. The data sources of the later mini projects are listed here as each one is published.
