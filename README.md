# Construction Cost and Schedule Baseline

Contractor bid baseline for a fictional elevated light rail (LRT) station and guideway package in Montreal, built as a series of six mini projects: cost structure, estimate, escalation, schedule, risk and the final baseline, with Python and Excel.

*All project information, names and data in this repository are fictional and for illustration only.*

**Status:** work in progress. Mini projects 1 to 4 of 6, The Cost Structure, The Estimate, The Escalation and The Schedule, are complete.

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

Each mini project is self-contained: its folder in `sections/` holds its notebook, its Excel workbook and its controlled document.

| # | Mini project | Topics | Status |
|---|---|---|---|
| 1 | [The Cost Structure](sections/01_the-cost-structure/) | WBS and cost codes | Complete |
| 2 | [The Estimate](sections/02_the-estimate/) | Estimating and benchmarking | Complete |
| 3 | [The Escalation](sections/03_the-escalation/) | Escalation and price indices | Complete |
| 4 | [The Schedule](sections/04_the-schedule/) | Planning and resource planning | Complete |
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
- `01_the_cost_structure_CCS-01.pdf`: the Cost Coding Structure and Control Account Plan (CCS-01, revision 1), the controlled document that governs coding, control accounts and responsibilities.

## 2. The Estimate

The Class 3 bid estimate, priced bottom-up on the cost codes of The Cost Structure and checked against public benchmarks.

- **Quantities:** a takeoff generated from design rules with a fixed seed (piers, piles, spans and station elements), with design growth for a design at about 30%.
- **Rates:** labour rates from the SQI table for civil engineering and roads (in force 26 April 2026), crews, productivity and unit rates by cost type.
- **Estimate:** 204 direct cost lines, each on a valid cost code, for a direct cost of \$66.2M. Site indirects (\$16.8M, 25.3% of direct cost), design completion (\$4.0M) and allowances (\$1.3M, including permits) bring the field cost to \$88.3M in 243 cost lines; overhead (\$4.4M) and fee (\$4.6M) complete the bid.
- **Bid:** \$97.35M before escalation and contingency, which are added in The Escalation and The Risk. As a Class 3 estimate, its reference accuracy range is \$82.8M to \$116.8M (AACE 98R-18, Alberta range).
- **Benchmark:** a log-log regression on 101 urban rail projects from the Transit Costs Project gives a median of \$186.6M to \$194.6M on the bid basis, and the bid sits at about half of it, inside the extended benchmark range of \$61.5M to \$590.8M. The package (1.05 km) is shorter than every benchmark project, so the result is a reference range, not a price. One level down, the guideway is in line with comparable US viaducts from the FTA Capital Cost Database, and the station is below all comparable stations; the review added two emergency stairs, and the remaining gap is carried to The Risk.
- **Baseline budget:** 70 budget lines in the 28 control accounts, ready to become the control budget on award.

**Files**

- `02_the_estimate.ipynb`: the notebook, from the takeoff to the bid, the benchmark and the baseline budget.
- `02_the_estimate.xlsx`: the workbook, with the assumptions, labour rates, crews, productivity, unit rates, takeoff, estimate lines, indirects, bid summary, baseline budget, benchmark and glossary. The estimate is built with formulas, so changing an assumption, such as design growth, updates the quantities, the lines and the bid.
- `02_the_estimate_BOE-01.pdf`: the Basis of Estimate (BOE-01, revision 0), the controlled document that records the scope, methods, assumptions, exclusions and benchmark of the bid.

## 3. The Escalation

The escalation allowance of the bid: how much the estimate in September 2026 dollars grows by the months when the money is spent, from January 2027 to March 2030.

- **Spend profiles:** direct cost and allowances on a symmetric S-curve, site indirects evenly over the 36 months of construction and design completion over 2027. The profiles are provisional until The Schedule.
- **Cost content:** every cost line, subcontracts included, split into labour, materials, fuel, equipment and general, and a fixed share. By content, labour is 34.8% and materials 36.2% of the field cost, against 14% and 10% by cost type.
- **Rates:** labour from the Quebec civil engineering and roads collective agreement, with the 2029 increase assumed; materials (IPPI P63), fuel (80% diesel and 20% gasoline, Montréal) and equipment and general costs (CPI Montréal) forecast with a random walk with drift on January 2010 to September 2026 data, with the volatility corrected for autocorrelation.
- **Allowance:** \$7.81M, the expected value of the forecast. The field cost rises from \$88.30M to \$95.38M in year of expenditure dollars and the bid before contingency from \$97.35M to \$105.16M; 86% of the allowance falls in 2028 and 2029.
- **Sensitivity:** trends estimated on 2021 to 2026 raise the allowance to \$12.59M, 92% of it through their higher drift; the S-curve shape moves it between \$6.86M and \$8.75M, and the content weights by only \$0.06M.
- **Range:** 10,000 correlated price paths give a P50 of \$7.66M, a P80 of \$10.28M and a P90 of \$11.84M, a gross exposure before any price risk is transferred to subcontractors at buyout. Two robustness checks, explicit autocorrelation and a historical block bootstrap, keep the P80 within 3%, while the bootstrap raises the P90 to \$15.01M, so both distributions go to The Risk.

**Files**

- `03_the_escalation.ipynb`: the notebook, from the inputs to the allowance, the sensitivity analysis, the simulation and its robustness checks.
- `03_the_escalation.xlsx`: the workbook, with the assumptions, spend profiles, content weights, index forecasts, monthly escalation, the bid in year of expenditure dollars, the escalation by control account, the sensitivity analysis, the simulation and the glossary.
- `03_the_escalation_ESC-01.pdf`: the Escalation Allowance Basis (ESC-01, revision 0), the controlled document that records the method, the assumptions, the allowance and its range.

## 4. The Schedule

The bid schedule: whether the package fits the contract dates with the crews of the estimate, and what the plan changes in the bid.

- **Contract dates:** guideway handover to the systems contractor by 30 September 2029 and substantial completion by 31 March 2030, each with liquidated damages.
- **Schedule:** 270 activities (the guideway by pier and span, the station by element, four design packages with owner reviews, and procurement chains for girders, escalators and elevators and utility approvals) linked by 504 relationships, with crew limits written as explicit crew links instead of a leveling engine. The forward and backward passes are written in the notebook, on four working calendars: 10-hour days, Quebec construction holidays and vacations, expected weather days measured from twelve years of Environment Canada records in Montréal, and roads only from April to November.
- **Durations:** self-performed work from the crew hours of The Estimate, with a 90% unit learning curve on the guideway, scaled so total crew hours stay as estimated; subcontracted work from one stated production rate per trade.
- **Dates:** the guideway is handed over on 6 March 2029, 208 days before its contract date, and substantial completion falls on 12 February 2030, 47 days before. Construction lasts 35.2 months. The critical path runs entirely through the station (utilities, piles in rock, structure, roof, mechanical and electrical work, commissioning), while every guideway activity has at least 117 working days of float.
- **Quality:** in the DCMA 14-point assessment, 8 checks pass, 3 apply only once work starts, and 3 fail for reasons that are explained (lags 13.1%, high float 93.8%, long durations 8.6%).
- **Resources:** the self-performed crews peak at 25 workers a month in June 2028, and smoothing within float does not lower the peak. A second guideway front would finish the guideway 9 months earlier, but completion would not move and the peak would rise to 36.8 workers.
- **Schedule-based bid:** the time-based indirects are recalculated on the schedule durations (-\$1.13M of field cost), and the escalation allowance on the schedule's spend profile with the factors of The Escalation (\$7.81M becomes \$6.75M, because spend comes earlier than the provisional S-curve). The bid before contingency falls from \$105.16M to \$102.86M. BOE-01 and ESC-01 stay as published, and the notebook reconciles the two bids.

**Files**

- `04_the_schedule.ipynb`: the notebook, from the inputs to the CPM schedule, the resource loading and the schedule-based bid.
- `04_the_schedule.xml`: the schedule in MS Project XML format (MSPDI), for MS Project and ProjectLibre.
- `04_the_schedule.xer`: the schedule in Primavera P6 format, with the WBS as a hierarchy. It was generated by code and validated with two independent parsers (xerparser and MPXJ), not exported from P6, and it has not yet been imported into P6. P6 stores durations in hours: set it to 10 hours a day to read the durations in days, or the 84-day station piles appear as 105 days.
- Neither schedule file has been recalculated in a scheduling tool yet: the XML is still to be opened in ProjectLibre.
- `04_the_schedule.xlsx`: the workbook, with the project brief, the assumptions, the 270 activities, the key dates and critical path, the calendars and weather, the crews and resources, the time-based indirects, the spend profile, the escalation and bid, the escalation by control account, the schedule quality checks and the glossary. The economic side is built with formulas, so changing an assumption, such as an indirect rate, updates the indirects, the spend, the escalation and the bid; the CPM dates are imported from the notebook.
- `04_the_schedule_BOS-01.pdf`: the Basis of Schedule (BOS-01, revision 0), the controlled document that records the scope, logic, durations, calendars, contract dates and results of the bid schedule.

## Repository structure

    data/
      reference/      structure tables: wbs.csv, cost_types.csv
      raw/            dated snapshots of public data (labour rates, benchmarks, price indexes, weather)
      processed/      outputs read by the mini projects: cost codes, takeoff, estimate lines, bid summary, baseline budget, escalation and simulations, schedule
    sections/
      01_the-cost-structure/
        01_the_cost_structure.ipynb
        01_the_cost_structure.xlsx
        01_the_cost_structure_CCS-01.pdf
      02_the-estimate/
        02_the_estimate.ipynb
        02_the_estimate.xlsx
        02_the_estimate_BOE-01.pdf
      03_the-escalation/
        03_the_escalation.ipynb
        03_the_escalation.xlsx
        03_the_escalation_ESC-01.pdf
      04_the-schedule/
        04_the_schedule.ipynb
        04_the_schedule.xml
        04_the_schedule.xer
        04_the_schedule.xlsx
        04_the_schedule_BOS-01.pdf

## How to reproduce

1. Clone the repository.
2. Install the requirements: `pip install -r requirements.txt` (Python 3.13; versions pinned to those used for the notebooks)
3. Run the notebooks in order, all cells: `sections/01_the-cost-structure/01_the_cost_structure.ipynb`, then `sections/02_the-estimate/02_the_estimate.ipynb`, which reads the cost code list produced by the first, then `sections/03_the-escalation/03_the_escalation.ipynb`, which reads the cost lines and bid summary produced by the second, then `sections/04_the-schedule/04_the_schedule.ipynb`, which reads the estimate tables of the second and the monthly escalation of the third. Outside Google Colab, the notebooks read the data from the repository folders.

The synthetic data use a fixed random seed and every public source is a dated snapshot, so each run gives the same results.

## Data

The WBS, the cost types, the quantities and most unit rates were built for this fictional project. The public data are saved as dated snapshots in `data/raw/`:

| Source | File | Snapshot |
|---|---|---|
| Société québécoise des infrastructures (SQI), labour rate table, civil engineering and roads | `sqi_labour_rates_2026-04-26.csv` and the source PDF | In force 26 April 2026 |
| Transit Costs Project, New York University (licence CC BY-NC 4.0) | `transit_costs_2026-12-01.csv` and its README | 1 December 2026 |
| Federal Transit Administration, Capital Cost Database | `fta_capital_cost_database_2026-12-01.csv` | 1 December 2026 |
| Statistics Canada, consumer price index | `statcan_series_2026-11-17.csv.gz` | 17 November 2026 |
| Statistics Canada, building construction price index | `statcan_bcpi_2026-12-01.csv.gz` | 1 December 2026 |
| Statistics Canada, retail prices of diesel and gasoline (Montréal), industrial product price index (IPPI P63) and consumer price index (Montréal), tables 18-10-0001-01, 18-10-0266-01 and 18-10-0004-01 | `project0_master_dataset_2026-11-17.parquet` | 17 November 2026 |
| Commission de la construction du Québec, collective agreement for civil engineering and roads, 2025 to 2029 | Constants in the notebook of The Escalation | Increases of April 2027 and April 2028 |
| Environment and Climate Change Canada, historical daily climate data, MONTREAL INTL A (climate ID 7025251), 2013 to 2025 (licence: Open Government Licence, Canada) | `eccc_montreal_intl_a_daily_2013-2025_2026-12-11.csv` | 11 December 2026 |
| Commission de la construction du Québec, statutory holidays and construction industry vacations | Constants in the notebook of The Schedule | Published for 2027 and 2028; later years assumed with the same rules |

The data sources of the later mini projects are listed here as each one is published.
