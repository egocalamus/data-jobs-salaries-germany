# 💶 What Do Data Jobs Pay in Germany, and Which Skills Pay More?

**An analysis of the Stack Overflow Developer Survey 2022–2026 with Python and pandas.**

Project for the **Data Analytics** course at the [ReDI School of Digital Integration](https://www.redi-school.org/), Hamburg (December 2026).
Author: **Cüneyd Hamza Ağma**

![Salary by experience](figures/02_salary_by_experience.png)

## Questions
1. **Roles:** Do data jobs pay more than software developer jobs in Germany?
2. **Experience:** What do beginners earn, and how fast does the salary grow?
3. **Skills:** Which tools and skills go together with a higher salary?
4. **Education & work setting:** Does a Master's degree or remote work pay off?
5. **Countries:** How does Germany compare with other countries?

## Key findings (Germany, full-time employees, 2022–2026)

| Question | Finding |
|---|---|
| Roles | Data jobs: median **74,000 €** vs. **67,500 €** for software developers (Welch t-test p < 0.001). Data scientists / ML and data engineers: 75,000 €. Data analysts alone: 66,000 € (only 135 people). |
| Experience | Beginners (0–2 years) in data jobs: about **55,000 €** (developers: 48,000 €). The gap is biggest in the first 5 years. |
| Skills | **Python (82%) and SQL (62%) are the basics** (+2–3k €). **AWS (+13k €), BigQuery, Scala and Bash (+10–11k €)** go with the biggest salary differences, even at the same experience level. |
| Education & setting | In data jobs, Bachelor (70k €) ≈ Master (71k €); only a PhD is clearly higher. Remote data jobs: 80k €, office-only: 65k €. |
| Countries | Germany is **9th of 34 countries** for data salaries ($80k median). In Europe only Switzerland, Denmark, Ireland and Norway pay more. |

| | |
|---|---|
| ![Roles](figures/01_salary_by_role.png) | ![Skills](figures/03_skill_premium.png) |
| ![Education and setting](figures/04_education_setting.png) | ![Countries](figures/05_countries.png) |

## Data
- **Source:** [Stack Overflow Annual Developer Survey](https://survey.stackoverflow.co/), 2022–2026, published under the Open Database License (ODbL).
- About **300,000 answers worldwide**. After cleaning: **10,220 full-time employees in Germany**, of which **698 work in data jobs** (data analyst, data scientist / ML, data engineer).
- Salaries are self-reported and converted from US dollars back to euros with the exchange rate Stack Overflow used each year.

The data is **not included** in this repository (about 700 MB).

## How to run
1. Download the survey results from the [Stack Overflow survey archive on GitHub](https://github.com/StackExchange/Survey/tree/main/packages/archive):
   `2022/results.csv`, `2023/results.csv`, `2024/results.csv`, `2025/results.csv` and `2026/survey_results_public.csv`.
2. Save them as `data/survey_2022.csv` … `data/survey_2026.csv` next to the notebook.
3. `pip install -r requirements.txt`
4. Open and run `Data_Jobs_Salaries_Germany.ipynb`.

## Repository structure
```
├── Data_Jobs_Salaries_Germany.ipynb   # cleaning, exploration, 5 questions, conclusion
├── figures/                           # charts created by the notebook
├── presentation/                      # final presentation (PDF)
└── requirements.txt
```

## Methods & tools
Python · pandas (renaming and harmonising 5 survey years, groupby, pivot_table, pd.cut, splitting multi-answer columns) · Matplotlib · SciPy (Welch t-test)

## Challenges & learnings
- **The survey changes every year:** column names, role names and answer options differ, so every year had to be renamed and grouped the same way.
- **Several answers in one cell** (`Python;SQL;R`, and several roles in 2022), split with `.str.split(';')`.
- **Outliers:** salaries from 1 € to 2.4 million €, so only realistic salaries (10,000–300,000 €) are kept, and the **median** is used.
- **Small groups:** only 135 data analysts, so the number of people (n) is always shown next to the results.

## Limitations
- People who answer a Stack Overflow survey are not a perfect sample of all workers in Germany.
- Salaries are self-reported; working student wages are not in the survey.
- The skill results show a **connection, not a cause**.
