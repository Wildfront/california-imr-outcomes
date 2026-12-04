# California Independent Medical Review outcomes, by drug and treatment

Every decision from California's Independent Medical Review (IMR) program, 2001 to 2026: 42,710 cases where a patient appealed a health plan's denial to an independent doctor. This version adds the treatment each patient asked for, read from the decision text, and matches cases to 61 named drugs and treatments, so you can see how often appeals win for, say, Wegovy (89%) or Botox (59%).

This is the data behind [Open Appeals](https://openappeals.com), which shows these win rates by drug and explains how to appeal. See the [methodology](https://openappeals.com/methodology) for how cases are matched and counted.

## Files

| File | What it is |
|---|---|
| `data/imr_decisions.csv.gz` | One row per IMR decision (42,710 rows, about 18 MB compressed). |
| `data/win_rates_by_treatment.csv` | Reviews, overturned decisions and win rate for each of the 61 drugs and treatments with at least 20 reviews. |
| `data/win_rates_by_year.csv` | Reviews and win rate for each report year. |
| `audit/audit_2026-12-04.csv` | The 250 decisions read to check the matching, with what each one actually requested (see below). |

A "win" means the reviewer overturned the health plan's denial. The 2026 figures cover only part of the year.

### Columns in `imr_decisions.csv.gz`

| Column | Source |
|---|---|
| `case_id`, `report_year`, `determination`, `case_type`, `review_speed`, `days_to_review`, `days_to_adopt`, `diagnosis_category`, `diagnosis_subcategory`, `treatment_category`, `treatment_subcategory`, `age_range`, `gender`, `findings` | As published by the state (column names shortened). |
| `overturned` | Added: `true` when `determination` is "Overturned Decision of Health Plan". |
| `requested_treatment` | Added: the treatment named in `findings`, read with text patterns. It can be blank or imperfect. |
| `matched_treatment`, `matched_treatment_slug` | Added: the Open Appeals drug or treatment the request matched, if any (8,042 cases with matching version 2). Each case matches at most one drug. The slug gives the page at `https://openappeals.com/odds/<slug>`. |

## Matching version and audit

The added columns come from **matching version 2** (December 4, 2026), run on the state file pulled November 25, 2026. Version 1 (the first release) matched 7,628 cases.

Counting rules:
- Each case counts toward one drug at most.
- When a request names more than one drug ("Ajovy, used with the approved Nurtec"), it counts toward the drug named first. 102 cases name two or more listed drugs.
- Brand names count before generic names ("sofosbuvir/ledipasvir (Harvoni)" counts as Harvoni).
- A request for a lab test that only names a drug (for example, a blood test for adalimumab levels) doesn't count toward that drug.

To check version 1, we drew three random samples (seed 20261204) and recorded the drug each decision actually requested:

| Sample | Cases | Version 1 right | Version 2 right |
|---|---|---|---|
| A. Matched to a drug | 100 | 98 | 100 |
| B. Not matched to any drug | 100 | 99 | 100 |
| C. Not matched, but the findings name a listed drug somewhere (1,170 such cases) | 50 | 25 | 47 |

Version 1's two wrong matches were a lab test counted as Humira and a two-drug request counted under the wrong drug. Most misses came from older wordings ("the enrollee requested X", "a request has been made for X") and "H.P. Acthar" being cut off at the first period. Version 2 adds those wordings and the counting rules above. Overall, version 2 adds 457 cases that version 1 missed, drops 43 (mostly lab tests) and moves 57 two-drug requests to the drug named first. The audit file lists every sampled case.

Two caveats. Version 2 was written after reading these samples, so its scores on them are optimistic; a fresh sample would give a fairer estimate. And the samples were read by an AI model (Claude), not by a person.

## Source and credit

The decisions come from the California Department of Managed Health Care (DMHC), published on the CalHHS Open Data Portal as [Independent Medical Review (IMR) Determinations, Trend](https://data.chhs.ca.gov/dataset/independent-medical-review-imr-determinations-trend). This copy was pulled on November 25, 2026.

**This is a modified copy, not official government data.** Open Appeals added the columns marked "Added" above and reformatted the file. Any analysis or conclusions here are Open Appeals', not the State of California's or DMHC's. Use of the state's data is subject to the [CalHHS Open Data Portal Terms of Use](https://data.chhs.ca.gov/pages/terms), which require crediting DMHC and citing the dataset page.

## License

- The state's original decision data: [CalHHS Open Data Portal Terms of Use](https://data.chhs.ca.gov/pages/terms). Credit the California Department of Managed Health Care.
- What Open Appeals added (the extracted and matched treatment columns and the summary files): [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit "Open Appeals" and link to https://openappeals.com.

Suggested citation:

> Open Appeals. California Independent Medical Review outcomes by drug and treatment, 2001–2026. https://openappeals.com. Source data: California Department of Managed Health Care, Independent Medical Review (IMR) Determinations, Trend, CalHHS Open Data Portal, accessed November 25, 2026.

## Not medical or legal advice

Past outcomes don't predict any single case. Most denials never reach independent review, and these numbers cover California plans regulated by DMHC only.

Questions or corrections: https://openappeals.com/contact
