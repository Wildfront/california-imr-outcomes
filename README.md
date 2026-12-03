# California Independent Medical Review outcomes, by drug and treatment

Every decision from California's Independent Medical Review (IMR) program, 2001 to 2026: 42,710 cases where a patient appealed a health plan's denial to an independent doctor. This version adds the treatment each patient asked for, read from the decision text, and matches cases to 61 named drugs and treatments, so you can see how often appeals win for, say, Wegovy (89%) or Botox (60%).

This is the data behind [Open Appeals](https://openappeals.com), which shows these win rates by drug and explains how to appeal. See the [methodology](https://openappeals.com/methodology) for how cases are matched and counted.

## Files

| File | What it is |
|---|---|
| `data/imr_decisions.csv.gz` | One row per IMR decision (42,710 rows, about 18 MB compressed). |
| `data/win_rates_by_treatment.csv` | Reviews, overturned decisions and win rate for each of the 61 drugs and treatments with at least 20 reviews. |
| `data/win_rates_by_year.csv` | Reviews and win rate for each report year. |

A "win" means the reviewer overturned the health plan's denial. The 2026 figures cover only part of the year.

### Columns in `imr_decisions.csv.gz`

| Column | Source |
|---|---|
| `case_id`, `report_year`, `determination`, `case_type`, `review_speed`, `days_to_review`, `days_to_adopt`, `diagnosis_category`, `diagnosis_subcategory`, `treatment_category`, `treatment_subcategory`, `age_range`, `gender`, `findings` | As published by the state (column names shortened). |
| `overturned` | Added: `true` when `determination` is "Overturned Decision of Health Plan". |
| `requested_treatment` | Added: the treatment named in `findings`, read with text patterns. It can be blank or imperfect. |
| `matched_treatment`, `matched_treatment_slug` | Added: the Open Appeals drug or treatment the request matched, if any (7,628 cases). The slug gives the page at `https://openappeals.com/odds/<slug>`. |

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
