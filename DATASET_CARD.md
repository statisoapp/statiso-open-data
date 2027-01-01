---
license: cc-by-4.0
task_categories:
- tabular-classification
- text-classification
language:
- en
- ru
- uk
- es
- it
- tr
- de
- fr
- pl
tags:
- psychometrics
- polls
- surveys
- public-opinion
- open-data
- big-five
- hexaco
pretty_name: Statiso Open Community Polls and Psychometric Aggregates
size_categories:
- n<1K
---

# Statiso Open Community Polls and Psychometric Aggregates

This dataset provides clean, anonymized, aggregated percentage distributions from public opinion polls, cultural personality quizzes, and open-domain psychometric assessments published on [Statiso](https://statiso.io).

## Privacy and Anonymization

- Contains aggregated outcome and option percentages only.
- Contains zero personally identifiable information (no names, emails, IP addresses, user IDs, session IDs, or individual response rows).
- Sample sizes are rounded into coarse public buckets (`20+`, `50+`, `100+`).

## Files Included (`snapshots/2027-01/`)

1. `survey_catalog.csv`: Metadata and live links for included public polls and quizzes.
2. `outcome_distributions.csv`: Tidy long-format table of outcome/option percentages ready for pandas, R, or spreadsheet analysis.
3. `public_aggregates.json`: Combined machine-readable JSON snapshot.

## Citation (CC-BY-4.0)

> Statiso (2027). *Statiso Open Community Polls and Psychometric Aggregates (Snapshot 2027-01)*. Retrieved from https://statiso.io/open-data
