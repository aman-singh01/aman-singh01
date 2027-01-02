<p align="center"><picture><source media="(max-width: 540px)" srcset="assets/banner-phone.svg"><img src="assets/banner.svg" alt="Aman Singh Rajpoot: I build backend systems and test if AI can be trusted" width="100%"></picture></p>

**Software Engineer | Backend & AI Systems | Python, Java, Spring Boot | LLM Evaluation | Merged PRs in Angular (Google), Prowler, DeepEval**

<p align="center"><a href="https://aman-singh01.github.io/"><img src="assets/portfolio.svg" alt="Portfolio" height="44"></a> <a href="https://aman-singh01.github.io/match.html"><img src="assets/job-match.svg" alt="Try AI job match" height="44"></a> <a href="https://linkedin.com/in/aman-singh-48247618a"><img src="assets/linkedin.svg" alt="LinkedIn" height="44"></a></p>

I build backend and full-stack software, test AI systems and analyse data with the same habits: real data, stated limits and tests. I spent 10 months auditing LLM outputs at an enterprise account, and I like checking whether systems, models and datasets can be trusted, then shipping software that works end to end.

<p align="center"><img src="https://raw.githubusercontent.com/aman-singh01/judgemeter/main/examples/mt_bench/mtbench_chart.png" alt="GPT-4 agrees with experts about as well as experts agree with each other, yet about one verdict in six changes when the answer order is swapped" width="760"></p>

## Selected work

### [ClaimSaathi](https://github.com/aman-singh01/claimsaathi) · Java 21, Spring Boot, React · [live demo](https://claimsaathi-k5fj.onrender.com)
Checks a hospital bill and the insurer's letter against the health insurance policy, marks the clause behind each wrong cut and drafts the appeal letter. In the sample claim it finds Rs. 28,500 cut wrongly. A local language model only reads the documents; plain Java rules decide every amount. PostgreSQL with pgvector for policy search, OCR for scans, 114 backend tests in CI (two skipped by default). Tried only on synthetic claims. The public demo runs the sample claim; uploads and AI reading need a local run, and the first load can take a few minutes on a free server.

### [judgemeter](https://github.com/aman-singh01/judgemeter) · Python library on [PyPI](https://pypi.org/project/judgemeter/)
Tests whether an LLM judge can be trusted: agreement with humans, position bias and self-consistency. On 3,355 MT-Bench expert votes, GPT-4 agreed with experts about as well as experts agree with each other (kappa 0.48 against 0.47), but 15.8% of its verdicts flipped when the answer order was swapped. On a second dataset, LLMBar, the flip rate was 7.2% for GPT-4 and 28.4% for PaLM 2, so it depends on the judge, the prompt and the data. No dependencies, a command line, a browser version and a GitHub Action.

### [toolgate](https://github.com/aman-singh01/toolgate) · Java 21, Spring Boot 3 · [case study](https://aman-singh01.github.io/toolgate.html) · [latest release](https://github.com/aman-singh01/toolgate/releases/latest)
A security gateway between an AI agent and its MCP tool servers. It pins each tool's definition on approval and blocks a tool whose description later changes, gives the agent only decoy API keys, and holds risky data-sending actions for a person to approve. An attack lab in CI replays real incidents: in strict mode toolgate catches all 29 attacks but also blocks 3 of 10 harmless sessions. With two small local models driving the agent, attacks got through in 29 of 45 runs without toolgate and 0 of 45 with it. It adds about 1.5 ms per call (median, on a CI runner), and load tests reached 2,000 to 3,000 calls per second. Spring Security, PostgreSQL, Redis, HashiCorp Vault and Testcontainers. [Try it in five minutes](https://github.com/aman-singh01/toolgate/blob/main/quickstart/README.md). [Check an MCP tool for poisoning in your browser](https://aman-singh01.github.io/mcp-check.html).

### [Sales visit priorities](https://github.com/aman-singh01/sales-visit-priorities) · SQL, Python, Power BI · [live dashboard](https://aman-singh01.github.io/sales-visit-priorities/) · [one-page summary](https://aman-singh01.github.io/sales-visit-priorities/summary.html)
Which stores should a sales rep visit first? On 12.5M Iowa wholesale liquor invoice lines from 2022 to 2026, 100 stores, 5% of the total, held 48% of the share a supplier lost: $698,000 in six months. In three yearly tests the ranking beat the usual "biggest drop in sales" list each time. It shows where share was lost, not why, and it cannot prove that visits work. Includes a [Power BI report](https://github.com/aman-singh01/sales-visit-priorities/tree/main/powerbi) whose headlines change with the filters, and CI that checks the README numbers.

### [Quarterly business review](https://github.com/aman-singh01/quarterly-business-review) · SQL, Excel, Tableau, PowerPoint, Word · [Tableau dashboard](https://public.tableau.com/app/profile/aman.rajpoot/viz/jim-beam-q3-2026/JimBeamQ32026)
Why did Jim Beam lose sales in a flat market? Iowa stores bought $607,000 (8.8%) less Jim Beam Brands from July to September 2026 than a year earlier, while the whole market fell 0.7%. The lasting problem is one chain, Hy-Vee, which bought 1.5% more spirits but 10.4% less Jim Beam. Leaving out limited releases, Jim Beam's share there fell 0.68 points (95% interval 0.37 to 1.05) more over 12 months than elsewhere; this quarter alone is a close call. Includes an Excel model with live formulas, slides, a report and a forecast tested on past quarters. The data shows what stores bought, not why. An independent project on public data, not connected with Jim Beam or Hy-Vee.

### [Exploited or not](https://github.com/aman-singh01/exploited-or-not) · Python · [interactive results](https://aman-singh01.github.io/exploited-or-not/)
Tests whether CVSS or EPSS better ranks the CVEs that CISA later lists as exploited, on three forecast dates with only the information available at the time. The analysis plan was written before any result. Pooling the Dec 2025 and Jun 2026 forecast dates, acting on the top 5% by EPSS found 35% (26% to 45%) of the CVEs later added to the list, against 18% (13% to 24%) for CVSS; CVSS ranked the whole list better (AUC 0.76 against 0.65). EPSS faded to chance by June 2026, and only 22 to 44% of new listings could have been scored in advance. Metrics are checked against scikit-learn, with 14 tests and a CI job that reruns the study.

### [NYC Flight Delays, 2013 against 2023](https://github.com/aman-singh01/nyc-flight-delays-sql) · [interactive dashboard](https://aman-singh01.github.io/nyc-flight-delays-sql/)
SQL, Python and Power BI on 336,776 flights from 2013 and 435,352 from 2023. Delays build through the day, with the worst hour at 9 pm in 2013 and 11 pm in 2023, shown with 95% intervals. A delay-risk model fitted on 2013 is tested on 2023 and no longer predicts well at the extremes. [Explore it on the portfolio](https://aman-singh01.github.io/flights.html).

### [Khoj](https://github.com/aman-singh01/khoj-nepal-floods) · [live](https://khoj-nepal-floods.vercel.app)
A missing-persons finder built for the 2026 Nepal floods, in Nepali and English: fuzzy name matching for spelling variants, PFIF interoperability with partner registries, a moderation page. On synthetic names, fixing candidate selection lifted top-10 recall of misspelt names from 69.5% to 81.7%. Next.js, TypeScript, PostgreSQL and Drizzle, with 207 unit and 40 browser tests in CI. The Nepali text is AI-assisted.

### [India Flight Status](https://github.com/aman-singh01/india-flight-status) · [demo](https://india-flight-status.onrender.com)
A live board of domestic flights over India from public ADS-B data, with route resolution and historical playback. On 16 hours of recorded tracks, 259 of 263 lost-on-approach arrivals stayed down and 28 of 29 takeoffs kept climbing. FastAPI, WebSockets, MapLibre, Docker and Prometheus. The demo runs on a free server, so the first load can take about 20 seconds.

### [Spreadsheet Data Quality Checker](https://github.com/aman-singh01/spreadsheet-quality-checker) · [live](https://aman-singh01.github.io/spreadsheet-quality-checker/)
A free checker that runs in the browser and finds duplicates, impossible values, mixed dates and typos in Excel and CSV files, in English and Hindi. Files never leave the computer. Run on four real public datasets, with 38 automated tests.

### [flight-delay-api](https://github.com/aman-singh01/flight-delay-api) · Terraform, Python · [flight-delays-excel](https://github.com/aman-singh01/flight-delays-excel)
Two companions to the flight-delay analysis. `flight-delay-api` is a serverless API (S3, Lambda, API Gateway, least-privilege IAM) defined in Terraform, with 6 tests and CI that checks the Terraform; it was applied and destroyed against a local moto server and has not been deployed to AWS. `flight-delays-excel` rebuilds the same figures as a workbook of SUMIFS formulas with an origin dropdown, Wilson intervals and a weekday-by-hour heatmap; the totals match the SQL results (327,346 flights, 24.47% late).

## Open source

<!-- career-hq:oss -->
- **Angular (Google):** merged [#72725](https://github.com/angular/angular/pull/72725), a fix for the phone layout of the documentation site, angular.dev.
- **Prowler (cloud security):** merged [#13891](https://github.com/prowler-cloud/prowler/pull/13891), a fix for a crash that hid the results of AWS public-access checks when a policy held its only rule as a single object.
- **DefectDojo (security findings management):** merged [#17334](https://github.com/DefectDojo/django-DefectDojo/pull/17334), a fix so GitLab web scan reports import even when optional fields are missing.
- **DeepEval:** merged [#3804](https://github.com/confident-ai/deepeval/pull/3804), a fix so three evaluation metrics accept retrieval context data.
- **Opik:** merged [#9841](https://github.com/comet-ml/opik/pull/9841), an SDK option to anonymize dictionary keys.
- **lm-evaluation-harness (EleutherAI):** merged [#4675](https://github.com/EleutherAI/lm-evaluation-harness/pull/4675), a fix so `exact_match` with `ignore_punctuation` also strips Unicode punctuation.
- **AgentPrecheck:** merged [#55](https://github.com/SyedTashfin/AgentPrecheck/pull/55) and [#78](https://github.com/SyedTashfin/AgentPrecheck/pull/78), page checks for AI systems that answer from documents.
<!-- /career-hq:oss -->

## Also built

- **Bluestock Fintech** (software engineering intern, September to October 2025)
  - **IPO Web Application & REST API:** as the sole developer, set up the Django project and PostgreSQL database; built the REST API, JWT login, an admin panel to manage IPO listings and the web pages that show them.
  - **[ClaimSaathi](https://github.com/aman-singh01/claimsaathi)** · [live demo](https://claimsaathi-k5fj.onrender.com) (independent project): checks a health insurance claim for wrongful cuts and drafts the appeal.
- More full-stack, backend and cloud projects (a geofencing alert system in Go and PostGIS, an event-driven AWS compliance project with Terraform) are in private repositories; happy to walk through them.

## Stack

**Languages:** Java, Python, TypeScript/JavaScript, SQL  
**Backend:** Hibernate/JPA, Spring Boot, Django/DRF, FastAPI, Node.js  
**Frontend:** React, Next.js  
**Data and analysis:** SQL (CTEs, window functions; PostgreSQL, MySQL, SQLite, DuckDB), Power BI (DAX), Excel (formula-driven reports), statistics (Cohen's kappa, bootstrap intervals, exact binomial tests)  
**Tools:** Docker, Terraform, Git, GitHub Actions, pytest

## Contact

[Portfolio](https://aman-singh01.github.io/) | [LinkedIn](https://linkedin.com/in/aman-singh-48247618a)
