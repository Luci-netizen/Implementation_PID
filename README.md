# Persistent identifier adoption in Czech scholarly journals

## About the study

This research examines the implementation of persistent identifiers (PIDs) in Czech scholarly online journals, focusing on Digital Object Identifiers (DOIs), ORCID iDs and Research Organization Registry (ROR) identifiers. It investigates how PID adoption varies with publisher type, editorial workflow, journal indexing and open-access characteristics. The study is intended to inform scholarly publishers and national PID support activities and to provide a reproducible baseline for future monitoring.

The survey was initiated in 2025–2026, with subsequent metadata checks and dataset updates in 2026. Individual observation dates are not recorded in the supplied workbook; the final report should specify the collection dates for each source and survey phase.

## Research questions

1. To what extent do Czech scholarly journals implement DOIs, ORCID and ROR?
2. How does implementation differ among publisher types and editorial systems?
3. Are ORCID and ROR visible on journal/article websites, present in registered metadata, or mentioned in instructions for authors?
4. How do these indicators relate to journal indexing and open-access status?
5. Where are the main gaps in PID implementation and opportunities for publisher support?

## Dataset and scope

The unit of analysis is a **journal**, identified by its online ISSN. The supplied snapshot, `PID_Publishers_Survey_2026_Data(3).xlsx` (worksheet `Sheet1`), contains 385 journal records with distinct online ISSNs, plus one final summary row without an online ISSN. The summary row must not enter any analysis. Earlier project discussions refer to 386 journals and 231 publishers; these figures should be reconciled with the final dataset before publication. The 385 journal rows contain 225 distinct non-empty strings in the last `Publisher` column, which is not necessarily a count of distinct legal publishing entities.

The study concerns scholarly online journals published in Czechia; it is not an article-level census or a survey of all Czech serials. The precise eligibility criteria, ISSN selection procedure, exclusions and treatment of ceased or transferred titles should be documented in the accompanying research report.

## Data sources and collection

The workbook combines ISSN-based bibliographic information, editorial-system and publisher classifications, website/author-guideline observations, Crossref work-level metadata indicators, indexing indicators (Scopus and Web of Science), and open-access information (including DOAJ and the ISSN open-access portal). These fields represent different sources and levels of observation; the workbook alone does not establish exact retrieval dates, search queries, index coverage or the sampling protocol for website inspection. Record those details in the final methodology and retain any API scripts and raw source snapshots where permitted.

Useful source documentation: [ISSN Portal](https://portal.issn.org/), [Crossref REST API](https://www.crossref.org/documentation/retrieve-metadata/rest-api/), [ORCID](https://orcid.org/), [ROR](https://ror.org/), [DOAJ](https://doaj.org/), [Scopus Sources](https://www.scopus.com/sources), [Web of Science Master Journal List](https://mjl.clarivate.com/).

## Data dictionary

Column names below reproduce the supplied workbook exactly. The two columns named `Publisher` are distinguished by Excel column position; pandas normally imports the second as `Publisher.1`.

| Excel column | Field | Description |
|---|---|---|
| A | `ISSN (On-line)` | Online ISSN; journal-level key. Preserve as text. |
| B | `ISSN (Print)` | Print ISSN or `No print version`. |
| C | `Title proper_x` | Journal title. |
| D | `Editorial system` | Recorded editorial platform or workflow, including email/manual workflows. |
| E | `Publisher type` | Recorded publisher category. |
| F | `ORCID in metadata` | Recorded presence of ORCID in metadata. |
| G | `Crossref_total_works` | Recorded number of Crossref works. |
| H | `Crossref_works_with_ORCID` | Recorded number of Crossref works containing ORCID. |
| I | `ORCID in UI` | Recorded visibility of ORCID in the user interface. |
| J | `Publisher mentions ORCID in instructions for authors` | ORCID mentioned in author instructions; does not by itself establish mandatory use or authenticated integration. |
| K | `ROR in metadata` | Recorded presence of ROR in metadata. |
| L | `ROR in UI` | Recorded visibility of ROR in the user interface. |
| M | `Publisher mentions ROR in instructions for authors` | ROR mentioned in author instructions. |
| N | `Crossref_works_with_ROR` | Recorded number of Crossref works containing ROR. |
| O | `DOI` | Recorded DOI implementation. |
| P | `Scopus` | Recorded Scopus indexing status. |
| Q | `WOS` | Recorded Web of Science indexing status. |
| R | `Open Access_Portal_ISSN` | Recorded ISSN open-access portal indicator; not proof of diamond OA. |
| S | `DOAJ` | Recorded DOAJ inclusion status. |
| T | `Gold_OA` | Recorded gold OA classification; includes `not indexed in DOAJ` as a separate value. |
| U | `Diamond_OA` | Recorded diamond OA classification. |
| V | `Note` | Free-text observations. |
| W | `Subject` | Subject classification. |
| X | `Publisher` | Bibliographic publisher statement. |
| Y | `Frequency` | Publication frequency. |
| Z | `Language` | Recorded publication language. |
| AA | `Indexed by` | Additional recorded indexing/registry information. |
| AB | `URL` | Journal website URL. |
| AC | `Publisher` | Additional publisher name field; use a documented normalization procedure for publisher-level analyses. |

## Data preparation and quality control

- Retain the original workbook unchanged. Exclude rows without an online ISSN before processing; verify ISSN format and uniqueness and investigate any duplicates.
- Trim surrounding whitespace and normalize case for categorical comparisons. Map `Yes`/`Ano` to positive and `No`/`Ne` to negative; treat `?`, blank and unrecognized values as unknown rather than negative. Numeric work counts must remain numeric and must not be subjected to binary normalization.
- Correct the observed editorial-system typo `emai` to `email` in the analysis copy. Keep `email a pošta` separate unless the analysis explicitly combines manual workflows.
- Preserve publisher categories as recorded (including `research institute` versus `research organization`); document any grouping or translation. Do not equate publisher-name strings with verified distinct organizations.
- The final summary row contains values such as `160` in `ORCID in metadata` and `1.036269430051814` in `ROR in UI`. These are summary-row values, not individual journal coding errors. Remove the entire row, not just those cells.
- Validate that Crossref counts are non-negative integers and that counts with identifiers do not exceed corresponding total work counts when both are available. Missing counts are not zero.
- Check OA classifications before treating them as mutually exclusive: two journals are flagged both `Gold_OA = Yes` and `Diamond_OA = Yes`, and three diamond-flagged journals are not recorded as indexed in DOAJ. Resolve or explicitly report these cases. Absence from DOAJ does not establish non-OA status. Gold OA in its broad sense includes diamond OA; if using mutually exclusive categories, label the APC-charging subset explicitly and verify the underlying fee criteria. Hybrid and green OA cannot be reliably derived from these columns alone.

Minimal loading and normalization example (Python):

```python
import pandas as pd

journals = pd.read_excel('PID_Publishers_Survey_2026_Data.xlsx', sheet_name='Sheet1', dtype={'ISSN (On-line)': 'string', 'ISSN (Print)': 'string'})
journals.columns = journals.columns.str.strip()
issn = journals['ISSN (On-line)'].str.strip()
journals = journals.loc[issn.notna() & issn.ne('')].copy()
journals['ISSN (On-line)'] = issn.loc[journals.index]
assert journals['ISSN (On-line)'].is_unique
journals['Editorial system'] = journals['Editorial system'].astype('string').str.strip().replace({'emai': 'email'})

def binary_status(series):
    return series.astype('string').str.strip().str.casefold().map({'yes': 1, 'ano': 1, 'no': 0, 'ne': 0}).astype('Int64')
```

Adjust the filename to the released dataset version.

## Analysis methodology

### Journal-level PID adoption

For each identifier and each group (e.g. editorial system or publisher type), calculate:

`Adoption (%) = 100 × positive journal records / journal records with known positive or negative status`

Report the group size, valid denominator and unknown count alongside the percentage in tables or supplementary data. If a figure shows only percentages and the total group size, note that the valid denominator may differ by PID. A group with no known status has an undefined percentage, not 0%. Whole-sample percentages, if reported, must use an explicitly labelled denominator and disclose unknown cases. Do not combine missing-as-negative and complete-case estimates without explanation.

For DOI use `DOI`; for metadata-based PID matrices use `ORCID in metadata` and `ROR in metadata`. DOI implementation, UI visibility, metadata presence and author-guideline mentions are separate indicators. Mentioning ORCID does not establish that it is required, authenticated or technically integrated.

### Editorial systems and publisher types

Group journals by the relevant recorded category, count journals (not publishers), and calculate adoption separately for each PID. Sort matrix rows by number of journals or another declared rule. Exclude unknown grouping labels only when explicitly stated. Small categories should retain their sample sizes and be interpreted cautiously.

### Metadata versus user interface and guidelines

Compare ORCID and ROR across author instructions, article/journal UI and deposited metadata using cross-tabulations or ribbon diagrams. For overlap estimates, restrict to known status on all relevant dimensions, or explicitly retain unknown categories. Describe flows as combinations of observed statuses, not a temporal sequence or causal pathway.

### Crossref work-level coverage

Where work totals are positive and identifier counts are available, calculate the journal-specific share of works containing an identifier (`works_with_PID / total_works × 100`). Distinguish the median or mean of journal-level shares from pooled work-level coverage (`sum(works_with_PID) / sum(total_works)`). These estimate different quantities. A work with ORCID is not equivalent to all its authors having ORCID. The workbook contains no author-level denominator, so it cannot establish the proportion of authors with ORCID.

### Indexing and open access

Compare Scopus and WOS statuses using a two-way table or Venn diagram and distinguish journals indexed in both, only one, or neither. Use DOAJ and OA flags as recorded and resolve inconsistent classifications before OA-stratified analysis. Database coverage may vary by collection date and subject area.

### Interpretation

The survey is descriptive and observational. Associations with publisher type, editorial system or indexation do not establish causal effects. Metadata presence is not evidence that every article has complete identifiers; Crossref coverage and observation procedures may influence measured adoption. Report missingness, small groups, potential misclassification and temporal changes as limitations.

## Snapshot checks

The following are independently checked counts from the supplied workbook after removing the summary row; they are validation targets for this specific snapshot, not final published estimates.

| Indicator | Count |
|---|---:|
| Unique online ISSNs | 385 |
| DOI recorded Yes | 309 |
| ORCID in metadata recorded Yes | 160 |
| ORCID in UI recorded Yes | 140 |
| ORCID mentioned in author instructions recorded Yes | 60 |
| ROR in metadata recorded Yes | 18 |
| ROR in UI recorded Yes | 4 |
| Scopus indexed | 157 |
| WOS indexed | 83 |
| Indexed in both Scopus and WOS | 65 |
| DOAJ recorded Yes | 153 |
| Gold OA recorded Yes | 27 |
| Diamond OA recorded Yes | 119 |

Do not interpret the last two rows as mutually exclusive until the classification issue is resolved.

## Repository organization (proposed)

```text
.
├── README.md
├── data/
│   ├── raw/                     # Original, versioned dataset
│   └── processed/               # Cleaned analysis dataset
├── scripts/                    # Data retrieval, cleaning, analysis and figures
├── outputs/
│   ├── figures/                 # PNG figures
│   └── tables/                  # Counts, denominators and percentages
├── requirements.txt            # Tested dependencies and versions
└── LICENSE                     # Once approved
```

This is a suggested organization, not a claim that all folders or files already exist. Existing scripts have used a local Windows network-drive path and an `obrazky` output folder; replace these with repository-relative paths for release.

## Reproducing the analysis

Use Python 3 and a virtual environment. The existing plotting and retrieval workflows use pandas, NumPy, Matplotlib, matplotlib-venn, openpyxl and requests. Record the tested Python and package versions before release.

```bash
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
# macOS/Linux: source .venv/bin/activate
python -m pip install pandas numpy matplotlib matplotlib-venn openpyxl requests
```

1. Place the versioned Excel dataset in the chosen input directory.
2. Run the cleaning and validation procedure above before generating analyses.
3. Update each script's input/output paths and run the relevant analysis script.
4. Compare counts against the validation targets for the matching dataset version, and investigate differences.
5. Archive figures, numerical tables, dependency versions and the exact source-data version together. Freeze API snapshots if retrieval is part of the analysis.

Existing project workflows include PID adoption matrices by editorial system (`redakcni_systemy_pid_matrix.png`) and publisher type (`typ_vydavatele_pid_matrix.png`), ORCID/ROR ribbon charts, Scopus–WOS overlap visualization and OA/DOAJ analyses. Confirm actual script filenames and availability when assembling the repository. The matrix design uses DOI yellow (`#ffe98d`), ORCID green (`#c3d984`) and ROR blue (`#9bd6f0`), with colour intensity representing adoption, percentages in cells, group sizes beside row labels, and missing values in grey. PNG output is 300 DPI with a transparent background.

## Citation, licensing and contact

Before public release, add the final author list, affiliations, research report/article citation, repository URL, dataset version and persistent identifier (DOI), funding/acknowledgements, contact details, and approved data and code licenses. No license or repository DOI is assigned by this README. Verify redistribution conditions for third-party metadata and bibliographic/indexing data; publish only material that may be redistributed.

Suggested citation structure: Author(s). (Year). *Persistent identifier adoption in Czech scholarly journals: dataset and analysis scripts* (Version). Repository. DOI.
