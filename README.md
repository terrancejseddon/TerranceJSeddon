# Hi, I'm Terrance Seddon

**Staff Analytics Engineer & Product Data Analyst** with 16 years of experience building scalable data models, experimentation platforms, and Python analytics tooling for high-volume consumer products (Take-Two Interactive, Zynga).

I specialize in turning complex event telemetry and legacy reporting into tested data pipelines, self-serve analytics tools, and clear executive decisions—and currently advise indie studios on standing up modern analytics stacks.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-terranceseddon-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/terranceseddon/)
[![Portfolio](https://img.shields.io/badge/Portfolio-terrancejseddon.github.io-2EA44F?style=flat)](https://terrancejseddon.github.io/)

---

### What I Build

| Focus Area | Track Record & Core Strengths |
| :--- | :--- |
| **Analytics Engineering & ETL** | Dimensional modeling, SQL & pipeline optimization (60–70% runtime reductions), automated migrations (1,000+ self-serve reports), GDPR SQL architecture, and SOX audit certification |
| **Experimentation & Product Analytics** | Architected org-wide A/B testing platform across 30+ products (10+ releases, 12-hour SLA) featuring **CUPED variance reduction, permutation tests, and bias adjustments**; retention cohorts, LTV/monetization, and launch readiness |
| **Python Analytics Tooling** | Internal visualization packages (80% org-wide adoption), telemetry & taxonomy drift auditing across 10 years of tracking schemas, automated diagnostics (cutting triage time from 2 hrs → 25 mins), and AI-assisted research prototypes |

---

### Core Stack
- **SQL & Warehouses:** PostgreSQL, Amazon Redshift, Amazon Aurora, Vertica, Databricks SQL, Spark SQL, MySQL, DuckDB
- **Analytics Engineering & Pipelines:** dbt Core, Apache Airflow, Docker, AWS, PySpark, ETL Optimization, Data Modeling & Governance, GitHub Actions CI
- **Python & Experimentation:** pandas, NumPy, SciPy, scikit-learn, CUPED & Permutation Testing, pytest, Selenium, BeautifulSoup
- **BI & Visualization:** Tableau, Looker, Plotly, Seaborn, Bokeh, Jupyter, Quarto

---

### Featured Portfolio Projects

1. **[Subscription & Telemetry Analytics Warehouse](https://github.com/TerranceJSeddon/subscription-analytics-warehouse)** *(Live · dbt Core • DuckDB • Dockerized Airflow • GitHub Actions CI • Tableau Public)*  
   End-to-end B2C ELT pipeline ingesting 188,460 messy raw rows across 6 injected production failure modes into Kimball star-schema marts, SCD Type 2 subscription history, incremental 3-day lookback events, `84/84` passing dbt data & financial reconciliation checks, and a serialized Dockerized Airflow DAG.  
   [GitHub Repo](https://github.com/TerranceJSeddon/subscription-analytics-warehouse) · [Case Study](https://terrancejseddon.github.io/projects/subscription-analytics-warehouse.html) · [Interactive Tableau Dashboard](https://public.tableau.com/app/profile/terrance.seddon/viz/PulseStreamB2CSubscriptionTelemetryExecutiveDashboard/PulseStreamExecutiveDashboard)
2. **Product Experimentation & Churn Modeling Case Study** *(In Progress · Python • DuckDB SQL • SciPy • scikit-learn • Quarto)*  
   Point-in-time SQL churn feature store and calibrated out-of-time churn modeling tied to decile ROI targeting, paired with a 2×2 factorial experiment engine (segmented SRM detection, CUPED variance reduction, permutation tests, and contribution-margin guardrails).
3. **Telemetry Schema & Taxonomy Drift Auditor** *(Planned · Python CLI • pytest • GitHub Actions)*  
   Automated schema contract validator that checks incoming event telemetry against documented tracking specs to catch broken fields before they corrupt downstream marts and BI.

---

*Open to Senior/Staff Analytics Engineer, Product Data Analyst, and Analytics-track Data Scientist roles (Remote or South Bay Area Hybrid) across SaaS, Consumer Tech, Fintech, E-Commerce, and Gaming.*
