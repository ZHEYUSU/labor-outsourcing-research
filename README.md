# Research Assistant Portfolio

**Zheyu Su**

## Research Overview

As a research assistant on a cross-country labor outsourcing project, I built and maintained the OECD and additional-country data-processing pipeline for employment and value-added shares, including their annual panels. I also developed figure-generation workflows and constructed empirical moments for model calibration.

My work focused on industry classification, source comparability, panel updates, and consistent research outputs. I implemented these workflows within the project's research framework, extending existing code where appropriate.

## Research Workstreams

| Workstream | My work |
|---|---|
| **Shares and panel construction** | Processed OECD and national statistics, mapped industries, constructed employment and value-added shares, and built country-year panels. |
| **Figure generation** | Consolidated inputs for research comparisons and built a separate workflow for selected manuscript figures. |
| **Empirical moments** | Located data and constructed firm-size, enterprise-dynamics, employment, and payroll-related measures for calibration. |

## Research Workflow

![Panel construction, figure generation, and empirical moments.](workflow/research_pipeline.svg)

## Selected Technical Contributions

### 1. Cross-country harmonization

National sources differ in industry codes, reporting detail, and employment coverage. I developed source-specific readers and mappings to the project's common definitions. In the U.S. employment program, I handled selected suppressed cells with published parent aggregates while avoiding double counting. In the UK program, I kept geographic coverage consistent and preserved missing components. These choices produced standardized shares while retaining documented classification approximations.

### 2. Panel construction and updates

I extended the OECD and additional-country share calculations into annual panels. Shared OECD functions keep cross-sectional and panel calculations aligned. Updates replace the relevant country-year or country-measure cells, including intentional missing values, so obsolete observations do not remain after a source change. Checks cover duplicate keys, share ranges, and protected observations. Selected reference-year values are retained for continuity; source completeness still requires separate review.

### 3. Shared figure inputs

I consolidated overlapping datasets into a long-format table with source, country, year, measure, definition, and variable fields. I standardized country identifiers and applied explicit source precedence before combining observations. This gave comparison figures a common input structure and made their data sources easier to trace. The integration incorporates existing research calculations.

### 4. Manuscript figures

I built a separate runner for selected manuscript figures using the current panel and auxiliary inputs. It applies consistent year-selection rules, requires exact endpoints for change comparisons, labels non-target years, and reuses plotting functions. Paired skill plots share vertical scales, and correlations and sample sizes are recorded. This supports consistent figure refreshes, while nearest-year comparisons remain comparisons across potentially different dates.

### 5. Empirical moments

I combined OECD, Eurostat, CompNet, and panel inputs into a country-level moments table for calibration. I distinguished employment-weighted shares from enterprise shares, used the appropriate employment concepts, and aligned monetary scales when combining value added with reconstructed payroll. The work provides empirical calibration inputs; differences in source populations and reference years remain relevant to their interpretation.

## Technical Skills

- **Programming:** R, R Markdown, reusable functions, joins, aggregation, and reshaping.
- **Data processing:** CSV, Excel, PDF extraction, Stata-format import through `haven`, and industry mapping.
- **Validation:** units, denominators, missingness, duplicate keys, source precedence, and panel updates.
- **Visualization:** `ggplot2`, `ggrepel`, `patchwork`, and base R graphics.

## Tasks

- [Panel construction](tasks/panel_construction.md)
- [Figure generation](tasks/figure_workflow.md)
- [Empirical moments](tasks/empirical_moments.md)

## Data and Code Availability

This portfolio describes my technical contributions rather than providing a full replication package. Original research code, raw and processed data, manuscript figures, and unpublished results are excluded because of research confidentiality and data-use restrictions. The economic model and substantive findings are collaborative work. My calibration contribution concerns empirical inputs, not model parameter estimation.

Public release remains subject to review and appropriate permissions; this local version does not imply approval from the researchers or data providers.
