# Amsterdam Airbnb Data Engineering and Analytics Assessment

Developer: Sakshika Phadakey (Developer)

This repository contains an end-to-end data engineering and analytics assessment using the Inside Airbnb Amsterdam dataset. The project covers dataset familiarization, validation, cleaning, enrichment, dimensional modeling, pipeline design, exploratory analysis, statistical testing, data science experiments, a local dashboard, and an AI Analyst Assistant prototype.

## Review Order

For the clearest review experience, inspect the artifacts in this order:

1. `reports/final report.pdf` or `reports/final_report_amsterdam_airbnb_analysis.docx`
2. `notebooks/02-dataset_familiarization.ipynb.ipynb`
3. `notebooks/03-data_engineering_challenges.ipynb.ipynb`
4. `notebooks/03-5-pipeline_design_automation.ipynb.ipynb`
5. `notebooks/04-exploratory_data_analysis.ipynb.ipynb`
6. `notebooks/05-statistical_analysis.ipynb.ipynb`
7. `notebooks/06-data_science_challenges.ipynb`
8. `notebooks/07_08_ai_analyst_assistant_rag.ipynb`
9. `dashboard/app.py`

## Project Structure

```text
.
├── config/
│   └── pipeline_config.json
├── dashboard/
│   ├── app.py
│   ├── README.md
│   ├── requirements.txt
│   └── run_dashboard.bat
├── notebooks/
│   ├── 02-dataset_familiarization.ipynb.ipynb
│   ├── 03-data_engineering_challenges.ipynb.ipynb
│   ├── 03-5-pipeline_design_automation.ipynb.ipynb
│   ├── 04-exploratory_data_analysis.ipynb.ipynb
│   ├── 05-statistical_analysis.ipynb.ipynb
│   ├── 06-data_science_challenges.ipynb
│   └── 07_08_ai_analyst_assistant_rag.ipynb
├── reports/
│   ├── final_report_amsterdam_airbnb_analysis.docx
│   ├── final_report_amsterdam_airbnb_analysis.pdf
│   ├── final_report_amsterdam_airbnb_analysis.md
│   └── supporting CSV outputs
├── scripts/
│   ├── generate_final_report.py
│   ├── generate_section_6.py
│   └── generate_07_08_ai_assistant.py
├── src/
│   └── run_pipeline.py
├── README.md
└── .gitignore
```
## Completed Work

- Dataset familiarization and schema profiling
- Data validation and quality checks
- Cleaning and standardization
- Aggregated tables and `listing_master` creation
- Feature enrichment
- SQLite dimensional model and SQL examples
- Pipeline design and automation
- Exploratory Data Analysis sections 4.1 to 4.5
- Statistical analysis sections 5.1 to 5.4
- Section 6 data science experiments
- Sections 7+8 AI Analyst Assistant RAG prototype
- Local Streamlit dashboard
- Final DOCX/PDF/Markdown report
- AI usage disclosure and reflection

## Not Completed / Out Of Scope

The following optional production-level deliverables were not implemented:

- Docker Compose
- Cloud deployment
- dbt models
- Formal unit test suite
- Cross-city comparison

These were intentionally left out because the project prioritized a complete, explainable, local single-city workflow.

## Key Data Limitations

- Calendar-level price fields are missing in the Amsterdam extract.
- Weekend/weekday pricing and daily revenue analysis were not performed.
- Availability is treated as supply status, not confirmed demand.
- Review counts are used as demand proxies, not booking counts.
- Price prediction is useful for rough benchmarking, not automated pricing.

## Security Notes

- API keys are excluded from this repository.
- Raw and processed data are excluded from Git because they are large.
- Local environment files such as `.env` are ignored.
- Before submission, confirm no credentials are present in notebooks, scripts, or reports.

## Developer Notes

This project was developed by Sakshika Phadakey as a data engineering intern assessment. AI tools were used for coding assistance, explanation, debugging, interpretation drafting, and report organization. Final scope decisions, validation, and interpretation review were performed by Sakshika Phadakey.
