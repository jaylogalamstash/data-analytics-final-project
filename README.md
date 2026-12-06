# Data Jobs Market Analytics

Final project in Data Analytics subject that involves cleaning and preparing about 786k data-job postings from 2023 that will be used for a Power BI presentation.

Source data: [lukebarousse/data_jobs](https://huggingface.co/datasets/lukebarousse/data_jobs) (17 columns: job titles, locations, posting dates, skills, salaries and true/false flags).

## What the project does

A single notebook, `Data_Jobs_Market_Analytics_Revised.ipynb`, cleans the raw CSV in ten tasks split between two people, plus one joint merge, and writes the files used for the report.

| Task | Owner    | What it does                                                                                    |
| ---- | -------- | ----------------------------------------------------------------------------------------------- |
| A1   | Person A | Load the CSV, check column types, keep an untouched copy                                        |
| A2   | Person A | Remove 101 exact duplicate rows and add a stable `record_id`                                    |
| A3   | Person A | Convert `job_posted_date` to a real date                                                        |
| A4   | Person A | Fix 21,780 postings labelled "Sudan" whose location is elsewhere, and recover missing countries |
| A5   | Person A | Tidy the job title columns and check the 10 standard roles                                      |
| B1   | Person B | Parse `job_skills` into lists and remove repeated skills                                        |
| B2   | Person B | Give every skill exactly one category                                                           |
| B3   | Person B | Check `salary_rate` against the yearly and hourly salary amounts                                |
| B4   | Person B | Keep missing salaries missing and flag extreme salary outliers per role                         |
| B5   | Person B | Check the remote, no-degree and health-insurance flags                                          |
| J1   | Both     | Merge, rerun the checks, record rows kept and dropped, write the final files                    |

Raw data is never overwritten. Every cleaned value sits in a new or renamed column, and `record_id` links any row back to the raw file.

## Results

- 785,741 raw rows, 785,640 kept (only exact duplicates removed).
- 668,654 postings list skills, 252 distinct skills, each in exactly one category.
- 21,851 postings have a usable yearly salary and 10,640 a usable hourly salary. 173 outlier salaries were blanked, but their rows were kept.
- 4,584 postings have an unconfirmable country and are labelled "Unverified".

## Output for Power BI

In `outputs/`:

| File                  | Rows      | Content                                                                                                   |
| --------------------- | --------- | --------------------------------------------------------------------------------------------------------- |
| `data_jobs_clean.csv` | 785,640   | One row per posting: roles, country, location, posting date, flags, salary, skill count                   |
| `job_skills.csv`      | 3,594,700 | One row per posting and skill (`record_id`, `skill`, `category`). Relate to the main table by `record_id` |

The files in `outputs/cleaning_process/` document the cleaning (log, raw vs cleaned comparison, rows kept and dropped, skill-category lookup) and are not needed for the report.

## Caveats to state when presenting

- Salary figures come only from postings that list pay. Skill figures come only from postings with a skill list. Show the row count on each chart.
- `job_no_degree_mention` means the posting does not mention a degree. It does not mean no degree is required.
- The country correction and the category choice for four skills (`sas`, `mongodb`, `firebase`, `ruby`) are judgement calls and should be approved before final reporting.

## Run it

1. Put `data_jobs.csv` in the project root.
2. Install pandas and Jupyter, for example with `uv sync`.
3. Run all cells in `Data_Jobs_Market_Analytics_Revised.ipynb` (about a minute). It creates `outputs/`.

More detail on each task and every step is in [`Data Cleaning Summary.md`](Data%20Cleaning%20Summary.md). The plan and the questions the data should answer are in [`DA Final Project.md`](DA%20Final%20Project.md).
