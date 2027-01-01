# Statiso Open Data (CC-BY-4.0)

Open, anonymized aggregate datasets from public opinion polls, cultural quizzes, and open-domain psychometric assessments hosted on **[Statiso](https://statiso.io)**.

Live interactive dashboards and open-data portal: **[https://statiso.io/open-data](https://statiso.io/open-data)**
Kaggle Dataset mirror: **[kaggle.com/datasets/statiso/statiso-open-polls-and-psychometric-aggregates](https://www.kaggle.com/datasets/statiso/statiso-open-polls-and-psychometric-aggregates)**

## What Is Inside

Every snapshot contains strictly aggregated public percentages (no individual rows, no personal identifiers, no IP addresses, and no account data). All files are ready for immediate use in Python (`pandas`), R, SQL, or spreadsheets:

- [`snapshots/2027-01/outcome_distributions.csv`](snapshots/2027-01/outcome_distributions.csv): Tidy CSV of ranked option and personality outcome percentages.
- [`snapshots/2027-01/survey_catalog.csv`](snapshots/2027-01/survey_catalog.csv): Catalog of public assessments and polls with direct links to live demographic breakdowns.
- [`snapshots/2027-01/public_aggregates.json`](snapshots/2027-01/public_aggregates.json): Full machine-readable JSON snapshot.
- [`datapackage.json`](datapackage.json): Frictionless Data descriptor.
- [`DATASET_CARD.md`](DATASET_CARD.md): Standardized dataset documentation.

## Snapshot Highlights (2027-01)

| Assessment / Poll | Category | Sample Bucket | Leading Result | Interactive View |
|---|---|---|---|---|
| [¿Qué estado de México refleja tu alma?](https://statiso.io/share/mexico-que-estado-de-mexico-eres) | `personality` | 100+ | El Chilango de Corazón (29.9%) | [Live Stats](https://statiso.io/q/mexico-que-estado-de-mexico-eres/stats) |
| [Atheist, Agnostic, or Believer?](https://statiso.io/share/atheism-agnosticism-belief) | `religion-philosophy` | 100+ | Atheist (35.3%) | [Live Stats](https://statiso.io/q/atheism-agnosticism-belief/stats) |
| [Which Hogwarts House Are You? Free Sorting Hat Quiz](https://statiso.io/share/hogwarts-house-sorting-quiz) | `personality` | 100+ | The Ravenclaw Sage (28.5%) | [Live Stats](https://statiso.io/q/hogwarts-house-sorting-quiz/stats) |
| [VIA Character Strengths Survey](https://statiso.io/share/via-is) | `personality` | 100+ | Humor (18.4%) | [Live Stats](https://statiso.io/q/via-is/stats) |
| [Quale squadra di Serie A ti rappresenta?](https://statiso.io/share/italy-quale-squadra-di-serie-a-sei) | `sports` | 100+ | Il Tifoso Doc Irriducibile (51.2%) | [Live Stats](https://statiso.io/q/italy-quale-squadra-di-serie-a-sei/stats) |
| [Tolerance for Ambiguity Test](https://statiso.io/share/tolerance-for-ambiguity-test) | `psychology` | 80+ | Low Tolerance for Ambiguity (75.9%) | [Live Stats](https://statiso.io/q/tolerance-for-ambiguity-test/stats) |
| [Which US State Matches Your Vibe?](https://statiso.io/share/usa-regional-which-us-state-are-you) | `personality` | 80+ | The California Dreamer (30.9%) | [Live Stats](https://statiso.io/q/usa-regional-which-us-state-are-you/stats) |
| [Innovation Mindset Assessment](https://statiso.io/share/innovation-mindset-assessment) | `psychology` | 40+ | Adaptability (78.0%) | [Live Stats](https://statiso.io/q/innovation-mindset-assessment/stats) |
| [Che tipo di pasta sei veramente?](https://statiso.io/share/italy-quale-pasta-sei) | `food` | 50+ | Penne all'Arrabbiata (41.4%) | [Live Stats](https://statiso.io/q/italy-quale-pasta-sei/stats) |
| [Qual time brasileiro te representa?](https://statiso.io/share/brazil-qual-time-brasileiro-voce-e) | `sports` | 50+ | O Boleiro de Resenha (40.7%) | [Live Stats](https://statiso.io/q/brazil-qual-time-brasileiro-voce-e/stats) |
| [Intrinsic vs. Extrinsic Motivation Assessment](https://statiso.io/share/intrinsic-vs-extrinsic-motivation) | `psychology` | 30+ | Balanced Motivation (51.4%) | [Live Stats](https://statiso.io/q/intrinsic-vs-extrinsic-motivation/stats) |
| [BIS/BAS Scales](https://statiso.io/share/bis-bas) | `personality` | 40+ | BAS - Reward Responsiveness (52.2%) | [Live Stats](https://statiso.io/q/bis-bas/stats) |
| [Atheist, agnostic, or believer?](https://statiso.io/share/atheist-agnostic-belief) | `religion-philosophy` | 30+ | Atheist (43.6%) | [Live Stats](https://statiso.io/q/atheist-agnostic-belief/stats) |
| [Financial Personality Test](https://statiso.io/share/financial-personality-test) | `psychology` | 40+ | The Risk Taker (47.6%) | [Live Stats](https://statiso.io/q/financial-personality-test/stats) |
| [Яке українське місто - твоя душа?](https://statiso.io/share/ukraine-) | `personality` | 30+ | Чернівецький Денді (34.4%) | [Live Stats](https://statiso.io/q/ukraine-/stats) |

## Open-Domain Psychometric Instruments on Statiso

All scientific instruments on Statiso are free to take with no registration and no result paywalls:

- [HEXACO-60 Personality Inventory](https://statiso.io/share/hexaco-60) (60 items, 6 factors)
- [IPIP-NEO-60 Big Five Inventory](https://statiso.io/share/ipip-neo-60) (60 items, OCEAN model)
- [VIA Character Strengths Survey (VIA-IS)](https://statiso.io/share/via-is) (72 items, 24 strengths)
- [Attachment Styles Questionnaire (RSQ)](https://statiso.io/share/attachment-styles-rsq) (30 items, 4 attachment styles)
- [BIS/BAS Scales](https://statiso.io/share/bis-bas) (24 items, behavioral inhibition and activation)
- [California Psychological Inventory (IPIP-CPI)](https://statiso.io/share/ipip-cpi) (28 social personality scales)

## Quick Start in Python

```python
import pandas as pd

url = "https://raw.githubusercontent.com/statisoapp/statiso-open-data/main/snapshots/2027-01/outcome_distributions.csv"
df = pd.read_csv(url)
print(df[df["slug"] == "via-is"].head(10))
```

## Embed Live Polls and Quizzes

Want to embed an interactive poll or personality test on your blog, article, or documentation site? Check out **[statiso-embed](https://github.com/statisoapp/statiso-embed)**.

## License and Citation

All aggregate snapshots in this repository are released under **[Creative Commons Attribution 4.0 International (CC-BY-4.0)](LICENSE)**.

```bibtex
@misc{statiso_open_data_2027,
  author       = {Statiso},
  title        = {Statiso Open Community Polls and Psychometric Aggregates (Snapshot 2027-01)},
  year         = {2027},
  publisher    = {GitHub},
  howpublished = {\url{https://statiso.io/open-data}}
}
```
