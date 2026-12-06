# DA Final Project

Dec 6, 2026 · @Vith

## Purpose

This doc is our guide to what information we want to derive from the large CSV file for the Data Analytics final project, written before any data cleaning starts.

Settling these questions first tells us which columns and records the cleaning must preserve, and which checks it needs to run.

## What we can derive

The dataset ([lukebarousse/data\_jobs](https://huggingface.co/datasets/lukebarousse/data_jobs)) holds about 786k job postings, mainly from 2023, in 17 columns. Eleven questions it can answer, with the columns each one needs and the cleaning it depends on:

| Theme | Question | Columns | Cleaning it depends on |
| --- | --- | --- | --- |
| Roles | Which job titles are posted most, and how does demand split across the 10 short titles? | job\_title\_short, job\_title | Mixed-language titles; null titles |
| Skills | Which skills are most requested overall and per role? | job\_skills, job\_title\_short | Duplicate skills inside a list; null skill lists; parsing the list-like text |
| Skills | Which skill categories dominate (programming, cloud, analyst tools)? | job\_type\_skills | Skills filed under the wrong or multiple categories |
| Pay | What is the typical yearly salary per role, and how wide is the spread? | salary\_year\_avg, job\_title\_short | Many null salaries; outliers up to about 960k |
| Pay | Which skills go with higher pay? | job\_skills, salary\_year\_avg | Rows with both skills and salary are only a subset |
| Location | Which countries and cities post the most roles? | job\_country, job\_location, search\_location | Country values that don't match the location |
| Work style | How common are remote roles, and do they pay differently? | job\_work\_from\_home, salary\_year\_avg | Null salaries; hourly vs yearly rates |
| Trends | How does posting volume change over the months of the year? | job\_posted\_date | Converting the text timestamp to a date |
| Roles | Which job roles have the highest and lowest demand? | job\_title\_short | Duplicate records; inconsistent role labels. |
| Education | Which job roles most frequently do not mention a degree? | job\_no\_degree\_mention, job\_title\_short | Boolean value consistency; correct interpretation of degree mentions |

## Presenting it to an audience

The story is "what does the 2023 data job market ask for, and what does it pay?" Five beats, each with the visual that carries it:

1. **Scope:** 786k postings, 17 columns, one slide showing how many rows survive cleaning. Visual: a single big number and a bar of rows kept vs dropped.
2. **Roles:** which jobs are in demand. Visual: horizontal bars of postings per short job title, sorted.
3. **Skills:** the top skills overall and for the two or three roles the audience cares about. Visual: horizontal bars of skill share per role.
4. **Pay:** salary by role, and the skills linked to higher pay. Visual: boxplot of yearly salary per role, then a ranked bar of median salary per skill.
5. **Where and how:** top countries and remote share. Visual: bar chart of top countries and a simple remote vs on-site comparison.

Two points to say out loud: salary figures come only from the postings that list pay, and skill figures only from those with a skill list, so each chart should state its row count.

## Data cleaning plan

The cleaning splits into ten tasks, five per person, plus one joint merge; seven of them can start in parallel once A1 is done. Sizes are our rough estimate (S small, M medium) and come out about equal: A = 3 S + 2 M, B = 2 S + 3 M.

&#91;embedded content: cleaning task flow · 11 tasks, 7 in parallel\]

A1 comes first. A2, A3, A4, A5, B1, B3 and B5 then run side by side. B2 waits for B1, B4 waits for B3 and A2 (so outliers are judged after duplicates are removed), and J1 waits for everything.

| Task | What | Owner | Size | Starts after |
| --- | --- | --- | --- | --- |
| A1 | Load the CSV, check column types, keep an untouched copy | Person A | S | Nothing |
| A2 | Remove duplicate rows | Person A | S | A1 |
| A3 | Convert job\_posted\_date to a date and fix column types | Person A | S | A1 |
| A4 | Fix country and location mismatches | Person A | M | A1 |
| A5 | Clean job\_title\_short and job\_title: nulls, mixed-language titles | Person A | M | A1 |
| B1 | Parse job\_skills into lists and remove repeated skills | Person B | M | A1 |
| B2 | Parse job\_type\_skills and fix skills filed under the wrong category | Person B | M | B1 |
| B3 | Check salary\_rate against salary\_year\_avg and salary\_hour\_avg | Person B | S | A1 |
| B4 | Handle null salaries and outliers (up to about 960k) | Person B | M | B3, A2 |
| B5 | Check the boolean flags: work from home, no degree mention, health insurance | Person B | S | A1 |
| J1 | Merge both people's work, rerun the checks, record rows kept vs dropped | Both | S | A3, A4, A5, B2, B4, B5 |
