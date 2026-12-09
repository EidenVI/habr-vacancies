<div align="center">

# 📊 habr-vacancies

**What does the analytics job market actually pay, and which skills does it ask for?**
A reproducible pipeline that scrapes [Habr Career](https://career.habr.com) vacancies, cleans them, stores them in SQLite and turns them into answers with SQL, pandas and a BI dashboard.

![Python](https://img.shields.io/badge/python-3.10%2B-blue?logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/storage-SQLite-003B57?logo=sqlite&logoColor=white)
![pandas](https://img.shields.io/badge/analysis-pandas-150458?logo=pandas&logoColor=white)
![Status](https://img.shields.io/badge/status-pipeline%20%2B%204%20notebooks-brightgreen)
![License](https://img.shields.io/badge/license-MIT-green)

[Why](#why-this-project) · [Findings](#key-findings) · [How it works](#how-it-works) · [Quick start](#quick-start) · [Notebooks](#analysis-notebooks) · [Data model](#data-model) · [Roadmap](#roadmap)

</div>

---

## Why this project

Job boards show vacancies one at a time. This project collects them into one clean dataset so you can ask questions the website can't answer:

- How much do analysts earn at each grade (Junior → Lead)?
- Which skills appear in the most vacancies, and which come with higher pay?
- How many employers actually disclose a salary?
- Remote vs. office: does it change the offer?

Every number can be traced back to a saved HTML page, and re-running the pipeline never requests a page it already has.

## Key findings

Snapshot of 170 analytics vacancies from Habr Career. Details, charts and checks are in the [notebooks](#analysis-notebooks).

| Question | Answer | Sample |
| --- | --- | --- |
| Share of vacancies with a disclosed salary | ≈ 13% (all in RUB) | 22 of 170 |
| Median salary (RUB, midpoint of the range) | ≈ 240 000 ₽, mostly Senior vacancies | n = 22 |
| Salary by grade | too few salaries per grade for firm conclusions: groups with n < 10 are only described | see notebook 02 |
| Top skills | frequencies and confidence intervals in notebook 03 | N = 170 |
| Remote vs. office salary | compared only if both groups have n ≥ 10, otherwise the notebook says "not enough data" | see notebook 04 |

The main finding is a limitation: **only about one vacancy in eight states a salary**, so salary statistics are rough. More specializations are needed before comparing grades (see the [roadmap](#roadmap)).

<!-- Add 1–2 charts from reports/figures/ and a screenshot of the BI dashboard from dashboards/ -->

## How it works

```mermaid
flowchart LR
    A[Habr Career<br/>listing + vacancy pages] -->|fetcher: timeout, delay, cache| B[(data/raw<br/>saved HTML)]
    B --> C[parser<br/>JSON embedded in the page]
    C --> D[cleaning<br/>currency, salary, skills, text]
    D --> E[(SQLite<br/>vacancies.db)]
    E --> F[CSV export]
    E --> G[Notebooks<br/>SQL · pandas · numpy · matplotlib]
    F -.-> H[BI dashboard]
```

Solid arrows are implemented, dotted ones are planned (the BI dashboard). `pipeline.py` is the only module that calls the others: the fetcher knows nothing about HTML, the parser knows nothing about the network, and storage knows nothing about the website.

### Design decisions worth a look

- **Vacancy pages are parsed from embedded JSON, not CSS classes.** Each vacancy page ships its data as JSON inside a `script` tag. Reading that is more stable than chasing class names that change with every redesign.
- **Raw HTML is cached on disk.** Re-parsing after a code change costs zero requests, and the saved pages are the source of truth.
- **Idempotent writes.** Vacancies are upserted by `vacancy_id`, so re-running the pipeline never creates duplicates.
- **Estimated salary is kept apart from the real one.** For vacancies without a salary the site shows a calculator-based estimate. It goes into separate columns (`predicted_salary_*`) so it can never leak into salary statistics.
- **Skills come from two sources.** The structured skill list of the vacancy is merged with skills found in the description text through an external alias dictionary. Matching is by whole word, so `R` does not match inside `Redis`.
- **Clean values out of the box.** Descriptions are converted to plain text, currency codes are normalized (`RUR` → `RUB`) and salaries are stored as integers.

### Skills dictionary

`data/dictionaries/skills_dictionary.json` maps a canonical skill name to the spellings that should count as that skill. New spellings are added to the JSON file, not to the code:

```json
{
  "power bi": ["power bi", "powerbi", "пауэр би"]
}
```

## Quick start

```bash
git clone https://github.com/EidenVI/habr-vacancies.git
cd habr-vacancies

python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env               # then edit the values
python src/pipeline.py
```

Start with `MAX_PAGES=1` while testing: the first run downloads every page, later runs read them from the cache.

### Configuration

Settings live in `.env` (never committed; `.env.example` shows the keys).

| Variable | Meaning |
| --- | --- |
| `BASE_URL` | Site root, used to build absolute vacancy links |
| `URL_ANALYTICS_TEMPLATE` | Listing URL for the analytics category, with a `{page}` placeholder |
| `URL_TEMPLATE` | Generic listing URL with a `{page}` placeholder |
| `VACANCY_URL_TEMPLATE` | Vacancy page URL with a `{vacancy_id}` placeholder |
| `MAX_PAGES` | How many listing pages to read |
| `DATABASE_PATH` | SQLite file, e.g. `data/vacancies.db` |
| `OUTPUT_CSV_PATH` | File for the `vacancies` CSV export, e.g. `data/processed/vacancies.csv`; `skills.csv`, `vacancy_skills.csv` and `vacancy_queries.csv` are written next to it |

### Take a first look at the data

```bash
sqlite3 data/vacancies.db "SELECT COUNT(*) FROM vacancies;"
```

Vacancies per grade and how many of them disclose a salary:

```sql
SELECT grade,
       COUNT(*)                                   AS vacancies,
       SUM(salary_from IS NOT NULL
           OR  salary_to IS NOT NULL)             AS with_salary
FROM vacancies
GROUP BY grade
ORDER BY vacancies DESC;
```

Ten most requested skills:

```sql
SELECT s.name AS skill, COUNT(*) AS vacancies
FROM vacancy_skills vs
JOIN skills s ON s.skill_id = vs.skill_id
GROUP BY s.skill_id
ORDER BY vacancies DESC
LIMIT 10;
```

## Analysis notebooks

Notebooks in [`notebooks/`](notebooks) read `data/vacancies.db` directly (run them from that folder) and save charts to `reports/figures/`. They use the view `vacancies_analytics`, which adds `salary_mid` (midpoint of the salary range), `has_salary` and `published_date`.

| Notebook | Question |
| --- | --- |
| `01_data_quality.ipynb` | Duplicates, missing values, how often a salary is disclosed (by grade, with confidence intervals) |
| `02_q1_salary_by_grade.ipynb` | Salary by grade: medians, bootstrap intervals, sensitivity to the way salary is computed |
| `03_q2_top_skills.ipynb` | Most frequent skills, differences by grade, dictionary check, SQL vs. pandas cross-check |
| `04_q3_remote_vs_office.ipynb` | Remote share by grade and salary difference between remote and non-remote |

Rules used in all of them:

- only the real salary is analysed (never `predicted_salary_*`), in RUB only;
- medians instead of means; every number comes with its sample size n;
- groups with n < 10 are described, not interpreted;
- the share of a skill is counted over all vacancies, and a skill counts once per vacancy.

## Data model

One row per vacancy in the `vacancies` table:

| Column | Type | Notes |
| --- | --- | --- |
| `vacancy_id` | INTEGER, PK | taken from the site |
| `url`, `title` | TEXT | required |
| `company`, `grade`, `city`, `employment` | TEXT | `NULL` if missing |
| `is_remote` | INTEGER | 1, 0 or `NULL` |
| `salary_from`, `salary_to` | INTEGER | salary stated by the employer |
| `salary_currency` | TEXT | normalized, e.g. `RUB` |
| `predicted_salary_from`, `predicted_salary_to` | INTEGER | the site's estimate, **not** a real salary |
| `published_at` | TEXT | ISO date |
| `description` | TEXT | plain text |
| `scraped_at` | TEXT | when the page was parsed |

Missing values are stored as `NULL`, never as `0` or an empty string. The schema lives in [`sqlite.sql`](sqlite.sql).

Skills are normalized: each skill is stored once in `skills`, and `vacancy_skills` links skills to vacancies (many-to-many). That makes "top skills" a plain `JOIN` + `GROUP BY` and lets BI tools use them directly. `vacancy_queries` records which search query found a vacancy; it is created but still empty until several specializations are collected. The view `vacancies_analytics` (see [`sqlite.sql`](sqlite.sql)) is what the notebooks query.

```mermaid
erDiagram
    VACANCIES ||--o{ VACANCY_SKILLS : has
    SKILLS ||--o{ VACANCY_SKILLS : "used in"
    VACANCIES ||--o{ VACANCY_QUERIES : "found by"

    VACANCIES {
        int vacancy_id PK
        text title
        text grade
        int salary_from
        int salary_to
    }
    SKILLS {
        int skill_id PK
        text name UK
    }
    VACANCY_SKILLS {
        int vacancy_id FK
        int skill_id FK
    }
    VACANCY_QUERIES {
        int vacancy_id FK
        text query
    }
```

Only key columns are shown in the diagram; the full list is in the table above. Foreign keys use `ON DELETE CASCADE`, and every connection enables `PRAGMA foreign_keys` so the database enforces them.

## Project structure

```text
habr-vacancies/
├── src/
│   ├── models.py        # Vacancy dataclass
│   ├── fetcher.py       # downloads pages: cache, timeout, delay
│   ├── parser.py        # HTML -> Vacancy
│   ├── cleaning.py      # salary, currency, skills, description text
│   ├── storage.py       # SQLite upsert, CSV export
│   └── pipeline.py      # runs the steps in order
├── data/
│   ├── dictionaries/    # skills_dictionary.json (alias -> skill)
│   ├── raw/             # saved HTML (listings/, vacancies/), git-ignored
│   └── processed/       # CSV export for pandas and BI
├── sqlite.sql           # database schema and the analytics view
├── tests/               # saved pages for parser checks
├── docs/                # notes on the site structure
├── notebooks/           # 01–04: data quality, salary, skills, remote
├── reports/figures/     # charts saved by the notebooks
└── dashboards/          # BI screenshots and project file (planned)
```

## Tech stack

| Layer | Tools |
| --- | --- |
| Collection | `requests`, `BeautifulSoup` + `lxml`, `fake-headers`, `python-dotenv` |
| Storage | SQLite (`sqlite3`), plain SQL |
| Analysis | `pandas`, `numpy`, `matplotlib`, Jupyter |
| Planned | a BI tool for the dashboard |

## Limitations (read before trusting the numbers)

- The dataset is a **snapshot** of one site on the date in `scraped_at`, not the whole market.
- **Many vacancies do not disclose a salary.** Salary statistics describe only those that do, and they may differ from the rest.
- Salaries are compared **within one currency** (RUB by default).
- Skills found in descriptions depend on the dictionary: a skill missing from it is not detected. Short names (`r`, `go`) are the riskiest and are checked by hand in notebook 03.
- With about 20 salaries, grade-level and remote/office comparisons are weak; the notebooks say so instead of forcing a conclusion.
- Every statistic is reported together with its sample size; small groups are not interpreted.

## Responsible scraping

This is an educational project. It reads only public pages, waits between requests, caches everything it downloads, and collects no personal data. Check the site's `robots.txt` and terms of use before running it, and keep the request volume low. The scraped content belongs to its authors, so raw HTML and the database are not published in this repository.

## Roadmap

- [x] Fetcher with on-disk cache, timeout and delay
- [x] Listing and vacancy parsers (embedded JSON)
- [x] `Vacancy` model, cleaning and the skills dictionary
- [x] SQLite storage with idempotent upsert and CSV export
- [x] Normalized `skills` / `vacancy_skills` tables
- [ ] Several specializations (data, BI, product, system analyst), filling `vacancy_queries`
- [ ] Logging and skipping of broken pages
- [x] Notebooks 01–04: data quality, salary by grade, top skills, remote vs office
- [x] SQL vs. pandas cross-check for the skill counts (notebook 03)
- [ ] Salary vs. skills (needs at least 80–100 vacancies with a salary)
- [ ] BI dashboard with filters
- [ ] Parser tests on saved pages

## Contributing

Issues and pull requests are welcome, especially new entries for the skills dictionary, analysis ideas or parser edge cases.

## License

Code is released under the [MIT License](LICENSE).