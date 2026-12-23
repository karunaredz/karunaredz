## Hi, I'm Karuna Reddy

I am a data scientist and survey statistician at the University of Auckland, and Deputy
Director of the Data Science Academic Programme and a Professional Teaching Fellow,
Data Science, in the School of Computer Science.

I work where statistics meets data engineering: building trusted data pipelines,
predictive models that are evaluated honestly, and survey and sampling methods
for official statistics. Before Auckland, I was a Research Fellow in Survey
Statistics at the Australian National University and a lecturer in data science
at The University of the South Pacific, where I was part of the data taskforce
that analysed student data for the senior management team.

My standard for any analysis: real data with its provenance recorded, every
estimate with its uncertainty, evaluation on data the model has never seen,
checks for fairness and for change over time, and code that anyone can rerun.

---

### Data science projects

Built on real, openly licensed education data, and one simulated survey where the
true values are known. **Start with the
[university-insights-dashboard](https://github.com/karunaredz/university-insights-dashboard)**,
which brings the results of all five together
([open the live app](https://karunaredz-insights.streamlit.app)). The early-warning model
also runs as a live API ([try a prediction](https://retention-model.onrender.com/docs)).

| Repository | What it shows |
| --- | --- |
| [learning-analytics-pipeline](https://github.com/karunaredz/learning-analytics-pipeline) | Data engineering and statistics: checksummed ingestion of 10.6 million records, 19 data-quality rules, layered SQL models in DuckDB, data contracts, and an equity analysis with intervals, trend tests and adjusted models |
| [student-retention-model](https://github.com/karunaredz/student-retention-model) | A prediction study: leakage-safe features, nested cross-validation, temporal hold-out, calibration, dataset-shift diagnosis, fairness audit with intervals, SHAP, model card, FastAPI service and Docker |
| [snowflake-analytics-platform](https://github.com/karunaredz/snowflake-analytics-platform) | The same pipeline on Snowflake with governance built in: role separation, tag-based masking, row access policies, in-database scoring with SQL and Snowpark, streams and tasks, Time Travel, cost tracking, and a cell-by-cell reconciliation against DuckDB |
| [enrolment-forecasting](https://github.com/karunaredz/enrolment-forecasting) | Five-year forecasts of New Zealand tertiary enrolments and EFTS: rolling-origin backtests, Diebold-Mariano tests, hierarchical reconciliation, and prediction intervals checked for calibration |
| [student-experience-survey](https://github.com/karunaredz/student-experience-survey) | A student survey analysed end to end: design weights, non-response adjustment and raking in R, reliability and factor analysis, topic and sentiment analysis of comments, and a Monte Carlo test of whether the weights remove bias |
| [university-insights-dashboard](https://github.com/karunaredz/university-insights-dashboard) | A Streamlit app presenting all five projects in plain language, with every number traced to the commit and file it came from |
| [retention-model-service](https://github.com/karunaredz/retention-model-service) | The early-warning model in production form: a checksum-verified, input-validated API, live on Render, and packaged for AWS Lambda and API Gateway in Terraform, tested in the Lambda emulator and security-scanned in CI |

### R packages

The packages are collected in [strataVerse](https://github.com/karunaredz/strataVerse).

I like turning new statistical methods into practical, well-tested open-source tools.

| Package | What it does | Status |
| --- | --- | --- |
| [stratifyR](https://github.com/karunaredz/stratifyR) | Optimum stratification and sample allocation for survey populations, with a Shiny app | [![CRAN](https://www.r-pkg.org/badges/version/stratifyR)](https://CRAN.R-project.org/package=stratifyR) |
| [FitVerse](https://github.com/karunaredz/FitVerse) | Parametric distribution fitting across 52 families, with diagnostics and a Shiny app | [![CRAN](https://www.r-pkg.org/badges/version/FitVerse)](https://CRAN.R-project.org/package=FitVerse) |
| [multistrata](https://github.com/karunaredz/multistrata) | Joint multivariate optimum stratification and sample allocation for complex surveys | Submitted to CRAN |
| [clusta](https://github.com/karunaredz/clusta) | Spectral, distribution-aware clustering (S-MPDP) | [![CRAN](https://www.r-pkg.org/badges/version/clusta)](https://CRAN.R-project.org/package=clusta) |

### Tools

- **Languages:** Python, R, SQL
- **Data:** DuckDB, Snowflake (Snowpark, streams and tasks), pandas, pandera
- **Modelling:** scikit-learn, statsmodels, time-series forecasting, survey methods, optimisation
- **Engineering:** Git, GitHub Actions, Docker, FastAPI, Streamlit, Terraform, uv, pytest
- **Cloud:** AWS (Lambda, API Gateway, ECR), Snowflake, Render, Azure

### Areas of work

Survey methodology · Optimisation · Machine learning · Big data · Data science education

### Find me

- Blog: [karunaredz.github.io/blog](https://karunaredz.github.io/blog)
- ORCID: [0000-0002-9467-4668](https://orcid.org/0000-0002-9467-4668)
- Email: karuna.reddy@auckland.ac.nz
