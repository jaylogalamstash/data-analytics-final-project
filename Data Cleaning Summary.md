# Data Cleaning Summary

What each task in `Data_Jobs_Market_Analytics_Revised.ipynb` did, and what we ended up with. Numbers come from the last full run.

## Person A

| Task | What it did | Result |
| --- | --- | --- |
| A1 Load and inspect | Loaded `data_jobs.csv`, kept an untouched copy (`df_raw`), checked types, missing values and duplicates. | 785,741 rows, 17 columns. |
| A2 Duplicates | Removed rows that are exact copies and gave every row a permanent `record_id`. | 101 duplicates removed, 785,640 rows left. |
| A3 Types | Turned `job_posted_date` from text into a real date and checked the number and true/false columns. | 0 invalid dates. All postings are from 2023. |
| A4 Country and location | In 21,780 postings the country says "Sudan" although the job is elsewhere. Where the location clearly shows the US, the country became United States. The rest became "Unverified". Missing countries were filled in when the location named the country. | 17,196 set to United States, 4,584 set to Unverified, 33 missing countries recovered, 16 still missing. The original `job_country` is kept. |
| A5 Titles | Removed extra spaces and empty values in the title columns and checked that the 10 standard roles are the only ones. | 3,505 titles tidied, 1 title missing. 3,491 titles may be non-English; they are flagged for review but not changed. |

Section 6 checks the whole A work (10 of 10 checks pass). Section 7 saves the cleaning log.

## Person B

| Task | What it did | Result |
| --- | --- | --- |
| B1 Skills | Turned the text in `job_skills` into real lists and removed repeated skills inside one posting. | 668,654 postings have a skill list, 116,986 have none (kept as missing). 65,380 repeated entries removed across 63,807 postings. 252 different skills. |
| B2 Skill categories | Four skills were filed under two categories at once (`sas`, `mongodb`, `firebase`, `ruby`). Each now has one category. The choice is a judgement call and should be approved. | `sas` is an analyst tool, `mongodb` and `firebase` are databases, `ruby` is programming. Saved as a skill-to-category lookup. |
| B3 Salary rate | Checked that "hour" rates have an hourly amount and "year" rates have a yearly amount. Hourly and yearly pay are kept apart, not converted. | 22,002 yearly, 10,662 hourly, 752,574 with no salary. 402 postings state a rate but give no amount. |
| B4 Missing and extreme salaries | Left missing salaries empty, because filling them in would invent pay. Flagged extreme salaries per role (beyond 3 times the typical spread) and kept them out of the cleaned salary columns. No rows were deleted. | 151 yearly and 22 hourly outliers. The 960k maximum drops to about 335k. |
| B5 True/false flags | Checked the remote, no-degree and health-insurance columns for valid values. | All valid, no missing values. Remote matches the "Anywhere" location exactly. |

Note: `job_no_degree_mention` means the posting does not mention a degree. It does not mean no degree is needed.

## Joint task

| Task | What it did | Result |
| --- | --- | --- |
| J1 Merge | Checked that both people's columns line up by `record_id`, reran the checks, counted rows kept and dropped, and wrote the final files. | Only the 101 duplicates were dropped (99.99% of rows kept). Salary outliers stay as rows, with only the salary blanked. |

Rows usable for each analysis (quote these under the charts):

| Analysis | Rows |
| --- | --- |
| All postings | 785,640 |
| With a skill list | 668,654 |
| With a usable yearly salary | 21,851 |
| With a usable hourly salary | 10,640 |

## Step by step

### A1 Load and inspect
1. Read `data_jobs.csv` into `df_raw` and make a copy `df` to work on. `df_raw` is never changed.
2. Start an empty `cleaning_log` that every later step adds to.
3. Print the shape, the first and last rows and the column types.
4. Build a quality table: type, non-missing, missing, missing %, distinct values per column.
5. Count exact duplicate rows (101).

### A2 Duplicates
1. Save the original column names.
2. Count and display the duplicate rows.
3. Drop exact duplicates, keeping the first copy of each.
4. Add `record_id`, the row number from the raw file, so every row can be traced back and later columns can be joined safely.
5. Log how many were removed and confirm no duplicates remain and the IDs are unique.

### A3 Types
1. Save the column types before the change.
2. Convert `job_posted_date` with the exact format `YYYY-MM-DD HH:MM:SS`. Anything that does not fit becomes an error value instead of being guessed.
3. List the values that failed and stop if there are any (there are none).
4. Check the salary columns are numbers and the three flags are true/false.
5. Show a before and after type table and the earliest and latest posting.

### A4 Country and location
1. Count missing and distinct values in `job_country`, `job_location` and `search_location`.
2. Trim surrounding spaces and turn empty text into missing.
3. Copy `job_country` into a new column `country_clean`. The original stays as it was.
4. Look at the 21,780 postings labelled "Sudan". Their search location is also "Sudan", but the job locations are mostly US cities such as Dallas, TX.
5. Build the list of locations that already appear under "United States", and the list of locations that appear under any other country.
6. A Sudan posting becomes United States if its location ends in "United States", or if it looks like a US state (`, TX` or a full state name), appears as a US location elsewhere and never appears under another country.
7. Remaining Sudan postings become "Unverified", unless the location itself says Sudan.
8. For postings with no country, use the location when it names the country (Gabon, Sierra Leone, Saint Lucia, Vanuatu).
9. Check for other cases where the location ends in a different country than `country_clean` (none found).

### A5 Titles
1. Count missing and distinct values in both title columns.
2. Collapse repeated spaces, trim the ends and turn empty text into missing.
3. List postings with a missing title (1).
4. Search titles for common French and German words to flag possible non-English titles. They are only flagged, not translated or changed.
5. Check that `job_title_short` contains exactly the 10 expected roles.

### A validation and export (sections 6 and 7)
1. Compare original and cleaned: rows, columns, duplicates, types, missing and distinct values.
2. Run 10 pass/fail checks, for example all original columns kept, IDs unique, dates are dates, untouched columns identical to the raw file.
3. List remaining issues and print the cleaning log, then save the log as `cleaning_summary.csv` (a cleaning process file).

### B1 Skill lists
1. Take each distinct `job_skills` text once (177,562 of them), which is much faster than every row.
2. Read it as a real list, trim and lowercase each skill and remove repeats while keeping the order.
3. Put the result on every posting as `job_skills_list`, and count the skills in `skill_count`. Postings with no list stay missing.
4. Log how many lists were parsed, how many postings had repeats and how many entries were removed.

### B2 Skill categories
1. Read each distinct `job_type_skills` text as a dictionary of category to skills.
2. For every skill, count which categories it appears in. Four skills appear in two.
3. Stop if any other skill is ever filed twice. The four are fixed by hand: `sas` analyst tools, `mongodb` and `firebase` databases, `ruby` programming.
4. Rebuild each posting's category dictionary from that single choice and drop repeats (`job_type_skills_clean`).
5. Check that for every posting the skills in the dictionary match its skill list. This also explains B1's repeats: a skill filed in two categories appeared twice.
6. Save the skill-to-category lookup (a cleaning process file).

### B3 Salary rate
1. Read the rate (year, hour, month, week, day) and whether a yearly or hourly amount exists.
2. Give each posting a `salary_status`: yearly, hourly, no salary, rate without amount, amount without rate, rate and amount disagree, or both amounts.
3. Show a table of rate against status to confirm nothing is inconsistent.
4. Yearly and hourly pay are not converted into each other.

### B4 Missing and extreme salaries
1. Leave all missing salaries missing.
2. For each role, find the middle half of salaries (25th to 75th percentile) and its width.
3. Flag a salary that is more than 3 times that width above or below the middle half (`salary_year_outlier`, `salary_hour_outlier`).
4. Create `salary_year_clean` and `salary_hour_clean` with flagged values blanked. The original columns and the rows stay.
5. Show flagged counts and top flagged postings per role, and salary statistics after cleaning.

### B5 True/false flags
1. For the three flag columns, check type, missing values, that only true or false appear, and the share of true.
2. Compare work from home with a location of "Anywhere" (they match exactly).
3. Show each flag's share per role.

### B validation
1. Check rows and IDs are unchanged and the original skill, salary and flag columns still equal the raw file.
2. Save the skill lookup.

### J1 Merge
1. Check that every column from A and B exists and that `record_id` is unique and comes from the raw file.
2. Repeat A's checks (dates, titles, countries) and B's checks (salary counts, skill lists, flag types).
3. Count rows kept, dropped and usable for each analysis (`rows_kept_vs_dropped.csv`, a cleaning process file).
4. Build the main table from the cleaned columns, renaming them (for example `country_clean` becomes `job_country`). Save it as `data_jobs_clean.csv`.
5. Build `job_skills.csv` by giving each skill in a posting's list its own row, with its category.
6. Reload both files and check row count, unique IDs, skill totals, categories and salary counts against the working table.
7. Compare raw against cleaned for each column and for salaries, and save both tables as cleaning process files.

## Final output

The final output is the two CSVs in `outputs`, built for the Power BI report. The other CSVs belong to the cleaning process and are in `outputs/cleaning_process`.

| File | Rows | What it is |
| --- | --- | --- |
| `data_jobs_clean.csv` | 785,640 | Main table, one row per posting, 15 columns (103 MB). |
| `job_skills.csv` | 3,594,700 | One row per posting and skill (`record_id`, `skill`, `category`), 85 MB. For the skill charts. |

In Power BI, relate `job_skills.csv` to `data_jobs_clean.csv` by `record_id` (many skills to one posting). The raw file is 231 MB; the two big files together are 188 MB.

Columns in `data_jobs_clean.csv`:

| Column | Meaning |
| --- | --- |
| `record_id` | Row number in the raw file. Links to `job_skills.csv` and to anything left out. |
| `job_title_short`, `job_title` | Standard role and full title. |
| `job_country` | Corrected country ("Unverified" where it could not be confirmed). |
| `job_location`, `search_location` | Where the job is, and where it was searched. |
| `job_posted_date` | Posting date. |
| `job_work_from_home`, `job_no_degree_mention`, `job_health_insurance` | True/false flags. |
| `salary_rate`, `salary_year_avg`, `salary_hour_avg` | Pay. Outlier values are blank. |
| `salary_outlier` | True if a salary was removed as an outlier. |
| `skill_count` | Number of skills listed. Empty if the posting listed none. |

Left out because no project question needs them: `job_via`, `job_schedule_type`, `company_name` and the raw skill text. They are still in `data_jobs.csv` and can be joined back by `record_id`.

Remember when presenting: salary figures use only the postings that list pay, and skill figures use only the postings with a skill list, so each chart should show its row count. `job_no_degree_mention` means the posting does not mention a degree, not that no degree is needed.

## Cleaning process files

Not for the report. They record how the data changed, in `outputs/cleaning_process`:

| File | What it is |
| --- | --- |
| `cleaning_summary.csv` | Log of each cleaning step. |
| `rows_kept_vs_dropped.csv` | Rows kept, dropped and usable for each analysis (for the scope slide). |
| `skill_category_lookup.csv` | Which category each of the 252 skills belongs to (B2). Already included in `job_skills.csv`. |
| `raw_vs_clean_columns.csv` | What changed in each original column. |
| `raw_vs_clean_salary.csv` | Salary figures per role before and after removing outliers. |
