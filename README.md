# Aman Singh Rajpoot

**Data analyst and full-stack engineer. I test whether LLM judges and datasets can be trusted.**

Noida, India · [Portfolio: case studies, interactive charts and writing](https://aman-singh01.github.io/)

I analyse data, test AI systems and build full-stack software with the same habits: real data, stated limits and tests. I spent a year auditing LLM outputs at an enterprise account, and I like checking whether systems, models and datasets can be trusted, then shipping software that works end to end.

<p align="center"><img src="https://raw.githubusercontent.com/aman-singh01/judgemeter/main/examples/mt_bench/mtbench_chart.png" alt="GPT-4 agrees with experts about as well as experts agree with each other, yet about one verdict in six changes when the answer order is swapped" width="760"></p>

## Selected work

### [judgemeter](https://github.com/aman-singh01/judgemeter) · Python library on [PyPI](https://pypi.org/project/judgemeter/)
Tests whether an LLM judge can be trusted: agreement with humans, position bias and self-consistency. On 3,355 MT-Bench expert votes, GPT-4 agreed with experts about as well as experts agree with each other (kappa 0.48 against 0.47), but 15.8% of its verdicts flipped when the answer order was swapped. On a second dataset, LLMBar, the flip rate was 7.2% for GPT-4 and 28.4% for PaLM 2, so it depends on the judge, the prompt and the data. No dependencies, a command line, a browser version and a GitHub Action.

### [NYC Flight Delays, 2013 against 2023](https://github.com/aman-singh01/nyc-flight-delays-sql) · [interactive dashboard](https://aman-singh01.github.io/nyc-flight-delays-sql/)
SQL, Python and Power BI on 336,776 flights from 2013 and 435,352 from 2023. Delays build through the day, with the worst hour at 9 pm in 2013 and 11 pm in 2023, shown with 95% intervals. A delay-risk model fitted on 2013 is tested on 2023 and no longer predicts well at the extremes. [Explore it on the portfolio](https://aman-singh01.github.io/flights.html).

### [Khoj](https://github.com/aman-singh01/khoj-nepal-floods) · [live](https://khoj-nepal-floods.vercel.app)
A missing-persons finder built for the 2026 Nepal floods, in Nepali and English: fuzzy name matching for spelling variants, PFIF interoperability with partner registries, a moderation page. On synthetic names, fixing candidate selection lifted top-10 recall of misspelt names from 69.5% to 81.7%. Next.js, TypeScript, PostgreSQL and Drizzle, with 174 unit and 40 browser tests in CI. The Nepali text is AI-assisted and has not been reviewed by a native speaker.

### [India Flight Status](https://github.com/aman-singh01/india-flight-status) · [demo](https://india-flight-status.onrender.com)
A live board of domestic flights over India from public ADS-B data, with route resolution and historical playback. On 16 hours of recorded tracks, 259 of 263 lost-on-approach arrivals stayed down and 28 of 29 takeoffs kept climbing. FastAPI, WebSockets, MapLibre, Docker and Prometheus. The demo runs on a free server, so the first load can take about 20 seconds.

### [Spreadsheet Data Quality Checker](https://github.com/aman-singh01/spreadsheet-quality-checker) · [live](https://aman-singh01.github.io/spreadsheet-quality-checker/)
A free checker that runs in the browser and finds duplicates, impossible values, mixed dates and typos in Excel and CSV files, in English and Hindi. Files never leave the computer. Run on four real public datasets, with 38 automated tests.

## Open source

- **DeepEval:** merged [#3804](https://github.com/confident-ai/deepeval/pull/3804), a fix so three evaluation metrics accept retrieval context data. A proposed `PositionConsistencyMetric` is open as [#3829](https://github.com/confident-ai/deepeval/pull/3829).

## Also built

- **IPO management system** (internship, Bluestock Fintech): sole developer; Django REST, PostgreSQL, role-based access control.
- **File-storage and booking apps** (internship, Labmentix Edtech): Node.js, Django, MySQL, MongoDB, React.
- More full-stack, backend and cloud projects (a geofencing alert system in Go and PostGIS, an event-driven AWS compliance project with Terraform) are in private repositories; happy to walk through them.

## Stack

**Languages:** Java, Python, TypeScript/JavaScript, SQL  
**Backend:** Hibernate/JPA, Spring Boot, Django/DRF, FastAPI, Node.js  
**Frontend:** React, Next.js  
**Data and analysis:** SQL (CTEs, window functions; PostgreSQL, MySQL, SQLite, DuckDB), Power BI (DAX), statistics (Cohen's kappa, bootstrap intervals, exact binomial tests)  
**Tools:** Docker, Git, GitHub Actions, pytest

## Contact

[Portfolio](https://aman-singh01.github.io/) | [LinkedIn](https://linkedin.com/in/aman-singh-48247618a) | singhaman232001@gmail.com
