# Awesome-HR-People-Analytics

# Top HR & People Analytics Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Workforce Intelligence, Attrition & Retention Modeling, Interactive Org Charts, Employee Pulse & eNPS Surveys, Compensation Equity & People Data Warehouses*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **HR & People Analytics**. These platforms unify HRIS, ATS recruiting, performance OKRs, payroll, and employee engagement surveys into governed people-analytics data models—delivering executive headcount dashboards, survival-analysis attrition forecasts, pay-equity audits, interactive org charts, and continuous eNPS/pulse sentiment tracking.

**Examples** include Sage HR Analytics (Sage People), Visier, ChartHop, One Model, Crunchr, Culture Amp, Orgnostic (acquired by Culture Amp), Workday Prism Analytics, Lattice Analytics, and Workday Peakon Employee Voice (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted people-analytics BI & semantic layers (`Apache Superset`, `Metabase`, `Lightdash`, `Cube`, `Evidence`, `Frappe Insights`), employee engagement & pulse survey platforms (`Formbricks`, `LimeSurvey`), dynamic org-chart & HRIS analytics suites (`d3-org-chart`, `Frappe HR`, `Horilla HR`, `MintHCM`), and people-science ML/survival & fairness toolkits (`lifelines`, `Fairlearn`, `SHAP`, `Airbyte`, `dlt`) — ideal for people-analytics leaders, HR data scientists, HRIS architects, and open-source builders.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Sage HR Analytics (Sage People)](https://sage.com)**  
  Cloud HR and people analytics suite providing real-time workforce dashboards, absenteeism trends, turnover metrics, and configurable HR reports across global teams.

- **[Visier](https://visier.com)**  
  Enterprise people analytics platform delivering pre-built workforce data models, AI-driven attrition risk predictions, compensation equity insights, and headcount planning.

- **[ChartHop](https://charthop.com)**  
  Dynamic org-chart, headcount planning, and people analytics platform uniting live HRIS/ATS visualizations, compensation review cycles, and scenario modeling.

- **[One Model](https://onemodel.co)**  
  Enterprise people data orchestration and analytics platform automating HRIS data ingestion, governed metric definitions, and explainable machine-learning workforce forecasts.

- **[Crunchr](https://crunchr.com)**  
  Self-service people analytics and strategic workforce planning solution offering intuitive dashboards for retention, diversity/DEIB, skills intelligence, and org design.

- **[Culture Amp](https://cultureamp.com)**  
  Employee experience and people analytics platform combining scientifically validated engagement surveys, 360-degree performance reviews, and benchmarked retention analytics.

- **[Orgnostic (Culture Amp)](https://cultureamp.com)**  
  People analytics platform connecting HRIS, ATS, and survey tools into automated dashboards tracking hiring velocity, onboarding health, and turnover drivers.

- **[Workday Prism Analytics](https://workday.com)**  
  Self-service enterprise data hub and analytics engine blending external operational/financial data directly with Workday HCM records for unified workforce reporting.

- **[Lattice Analytics](https://lattice.com)**  
  People strategy and performance analytics suite connecting OKRs, continuous feedback, compensation reviews, and engagement surveys into manager and executive insights.

- **[Workday Peakon Employee Voice](https://workday.com)**  
  Continuous employee listening and sentiment analytics platform using natural-language processing and real-time benchmarks to measure engagement, burnout, and retention risk.

## Open-Source GitHub Projects

- **[Apache Superset (`apache/superset`)](https://github.com)**  
  Apache-2.0 enterprise data exploration and BI platform featuring 40+ interactive chart types, Row-Level Security (RLS) for department managers, SQL Lab, and executive people-analytics dashboards.

- **[Metabase (`metabase/metabase`)](https://github.com)**  
  AGPL-3.0 self-service BI and analytics platform enabling HR business partners to build drill-through headcount, turnover, and recruiting funnel dashboards without SQL.

- **[Lightdash (`lightdash/lightdash`)](https://github.com)**  
  MIT-licensed open-source Looker alternative built natively on dbt allowing people-analytics engineers to define governed HR metrics in YAML and expose self-service dashboards.

- **[Formbricks (`formbricks/formbricks`)](https://github.com)**  
  AGPL-3.0 modern open-source experience and survey platform (Culture Amp / Peakon pulse alternative) supporting anonymous eNPS, onboarding, and exit surveys with automated analytics.

- **[LimeSurvey (`LimeSurvey/LimeSurvey`)](https://github.com)**  
  GPL-2.0 enterprise-proven open-source survey and statistical analysis suite used for large-scale 360-degree feedback, employee engagement, and organizational climate studies.

- **[d3-org-chart (`bumbeishvili/org-chart`)](https://github.com)**  
  MIT-licensed highly customizable D3.js organizational chart library powering interactive, zoomable, searchable hierarchy and span-of-control visualizations (ChartHop-style UIs).

- **[Frappe HR (`frappe/hrms`) & Frappe Insights (`frappe/insights`)](https://github.com)**  
  GPL-3.0 / AGPL-3.0 100% open-source HR suite paired with Frappe Insights BI offering interactive org charts, recruitment funnel analytics, attendance heatmaps, and payroll reports.

- **[Horilla HR (`horilla/horilla-hr`)](https://github.com)**  
  LGPL-2.1 self-hosted Django HRMS featuring built-in people analytics dashboards tracking recruitment pipelines, employee turnover, leave patterns, and performance OKRs.

- **[Cube (`cube-js/cube`)](https://github.com)**  
  Apache-2.0 open-source semantic layer and headless BI API centralizing governed people-analytics metric definitions, role-based access rules, and pre-aggregation caching.

- **[Evidence (`evidence-dev/evidence`)](https://github.com)**  
  MIT-licensed BI-as-code framework turning SQL queries and Markdown into reproducible monthly board-level People & Compensation reports powered by DuckDB WASM.

- **[lifelines (`CamDavidsonPilon/lifelines`)](https://github.com)**  
  MIT-licensed Python survival analysis library widely used by people-analytics data scientists to model employee tenure, Kaplan-Meier retention curves, and Cox proportional-hazards attrition risk.

- **[Fairlearn (`fairlearn/fairlearn`)](https://github.com)**  
  MIT-licensed Python toolkit created at Microsoft for assessing and mitigating demographic fairness and bias in compensation equity, promotion, and hiring models.

- **[SHAP (`shap/shap`)](https://github.com)**  
  MIT-licensed explainable AI library quantifying feature contributions (e.g., tenure, manager changes, compa-ratio) in employee attrition and performance models.

- **[Airbyte (`airbytehq/airbyte`)](https://github.com)**  
  ELv2 / MIT open-source ELT platform syncing incremental data from BambooHR, Workday, Greenhouse, Lever, Gusto, and ADP into PostgreSQL, Snowflake, or DuckDB for unified people analytics.

- **[dlt - data load tool (`dlt-hub/dlt`)](https://github.com)**  
  Apache-2.0 lightweight Python ELT library enabling people-analytics teams to ingest HRIS, ATS, and survey APIs with automatic schema evolution and state tracking.

- **[MintHCM (`minthcm/minthcm`)](https://github.com)**  
  GPL-3.0 open-source Human Capital Management system featuring competency/skills gap reporting, recruitment velocity metrics, time utilization, and HR analytical reports.

- **[Wren AI (`Canner/WrenAI`)](https://github.com)**  
  AGPL-3.0 open-source GenBI semantic Text-to-SQL engine enabling HR leaders to ask natural-language workforce questions safely over governed HR data warehouses.

### Additional Strong Open-Source Options

- **[dbt-core (`dbt-labs/dbt-core`)](https://github.com)** for transforming raw HRIS, ATS, and survey tables into clean, tested dimensional people-analytics data marts (`dim_employees`, `fact_attrition`).
- **[DuckDB (`duckdb/duckdb`)](https://github.com)** for running fast, local in-process SQL analytics over exported HRIS Parquet/CSV snapshots without heavy warehouse infrastructure.
- **[Presidio (`microsoft/presidio`)](https://github.com)** for automatically anonymizing and pseudonymizing employee PII (names, IDs, emails) before feeding HR datasets into BI tools or ML models.
- **[PyOD (`yzhao062/pyod`) & Scikit-Learn (`scikit-learn/scikit-learn`)](https://github.com)** for building interpretable clustering, compensation outlier detection, and workforce segmentation pipelines.
- **[Grafana (`grafana/grafana`)](https://github.com)** for real-time operational people-ops dashboards tracking helpdesk SLAs, recruiting velocity, and attendance trends.
