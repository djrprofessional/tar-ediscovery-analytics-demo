# Defensible TAR & eDiscovery Analytics Demo

A portfolio-ready legal technology project that demonstrates a defensible workflow for litigation support, eDiscovery analytics, TAR-style prioritization, privilege escalation, QC sampling, and matter-level reporting.

## What the app does
The Streamlit app loads a synthetic legal review set and then:
1. scores documents for likely relevance using transparent factors
2. flags privilege-sensitive items for elevated review
3. recommends one of four actions:
   - Privilege Review
   - Prioritize Review
   - Sample/QC
   - Defer
4. generates validation metrics, including:
   - precision
   - recall
   - elusion rate
   - prevalence
5. creates a QC sample focused on potentially missed relevant material
6. produces a downloadable defensibility report in markdown format

## Why this project is useful
- **Defensibility:** scoring logic is transparent and auditable
- **Legal workflow alignment:** mirrors real review, escalation, and QC decisions
- **Communication:** produces matter-level reporting suitable for attorneys, project managers, and vendors
- **Practical ML posture:** prioritizes validation and explainability over black-box novelty
- **Portfolio relevance:** demonstrates analytics, TAR, ESI workflows, and litigation support concepts in a clean demo app

## Project structure
```text
defensible_tar_ediscovery_analytics_demo_generic/
├── app.py
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── synthetic_review_set.csv
├── src/
│   └── tar_ediscovery_demo/
│       ├── __init__.py
│       ├── analytics.py
│       ├── data.py
│       └── reporting.py
└── tests/
    └── test_analytics.py
```

## Local setup
```bash
git clone <your-repo-url>
cd defensible_tar_ediscovery_analytics_demo_generic
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scriptsctivate
pip install -r requirements.txt
streamlit run app.py
```

## Test the project
```bash
pytest
```

## Suggested GitHub repo name
`defensible-tar-ediscovery-analytics-demo`

## Suggested next enhancements
- add a Relativity export-style schema mapper
- add reviewer-overturn analysis and batch-level validation
- add matter budget and milestone tracking
- add a production set preparation view with redaction / privilege controls

## Disclaimer
This is a portfolio demonstration built from synthetic data. It is not legal advice and is not intended for use on real client matters without formal validation, security review, and legal supervision.
