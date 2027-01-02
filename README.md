# Kush Govani

Software, data and machine learning engineer. M.S. Computer Science, Stevens Institute of Technology — December 2026.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Kush_Govani-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kush-govani-4ab57a281/) [![GitHub](https://img.shields.io/badge/GitHub-kush--6503-181717?logo=github&logoColor=white)](https://github.com/kush-6503)

I build backend, data and machine learning systems and test them properly. Looking for full-time early-career roles in software, data, AI/ML, QA and cloud engineering.

## Skills

| Category | Technologies |
|---|---|
| Software | Java, Spring Boot, Python, FastAPI, React, TypeScript, Node.js, Express, MongoDB |
| Data and analytics | SQL, PostgreSQL, MySQL, PySpark, Airflow, Databricks, Delta Lake, Pandas |
| AI/ML | scikit-learn, Hugging Face Transformers, MLflow, retrieval evaluation, Model Context Protocol |
| Testing | Pytest, Playwright, JUnit, Mockito, Testcontainers |
| Cloud and delivery | AWS (Lambda, S3, CloudFront, SAM), Docker, Jenkins, GitHub Actions |

## Education

| Degree | School | Date |
|---|---|---|
| M.S. Computer Science | Stevens Institute of Technology | December 2026 |

## Experience

| Role | Organization | Year | Focus |
|---|---|---|---|
| Teaching Assistant | Stevens Institute of Technology | 2026 | Java-based courses, about 200 students |
| Jr. Software Intern (Python in AI/ML) | Broadsy | 2024 | Docker, Jenkins, GitHub Actions |
| Python Web App Developer Intern | Praxware | 2024 | Django, Flask, MySQL |

## Featured projects

### [AutoApply Studio](https://github.com/kush-6503/autoapply-studio)
**[Live demo](https://autoapply-studio-demo.onrender.com)** (restricted: fictional data, mock form, nothing submitted) · **Stack:** TypeScript · Node.js · Playwright · Zod · Ollama or Anthropic (local app) · Groq (demo)
- Job application assistant: evaluates a resume against the whole job posting with cited evidence, tailors it and renders a PDF
- A code-based fact guard flags many unsupported claims; it is not exhaustive, so output needs review
- Fills application forms with Playwright; dry run by default, live submission only when enabled
- 38 automated tests; forms tested on local replicas, not live employer sites
- Source code is private, available for technical review on request

### [BankSphere](https://github.com/kush-6503/banksphere)
**Stack:** Java 21 · Spring Boot · React · TypeScript · PostgreSQL
- Atomic, idempotent transfers of virtual money
- Session authentication, CSRF protection and roles

### [E-commerce Batch ETL](https://github.com/kush-6503/ecommerce-batch-etl)
**Stack:** Python · PySpark · Airflow · PostgreSQL
- Loads 1M rows into a star schema with idempotent upserts
- Validates records and runs data-quality gates

### AI-Powered Clinical Data Product & MCP Integration Platform
**Code:** [Data and ML platform](https://github.com/kush-6503/clinical-trial-databricks-ml-platform) · [MCP data product](https://github.com/kush-6503/clinical-data-mcp)<br>
**Stack:** Databricks · PySpark · Delta Lake · MLflow · Mosaic AI · Python · FastMCP · Databricks SQL · SQLite
- One project with two components that use separate synthetic data pipelines
- Medallion pipeline that quarantines bad and duplicate rows, tracks two classical models and summarizes data quality with `ai_query()`
- Three read-only Model Context Protocol tools for Claude Desktop, with an offline SQLite backend

### [API and Web Test Automation](https://github.com/kush-6503/api-web-test-automation)
**Stack:** Python · Pytest · Playwright · FastAPI
- 56 automated tests across HTTP API and real browser layers

### [PJM Demand Forecasting](https://github.com/kush-6503/pjm-electricity-demand-forecasting)
**Stack:** Python · Pandas · scikit-learn · PostgreSQL · Airflow · Plotly Dash
- Day-ahead features that use only data available at issue time
- 25.9% lower MAE than a weekly baseline on real EIA-930 data

## Results

| Result | Project |
|---|---|
| 1M rows loaded into a star schema | E-commerce ETL |
| 25.9% lower MAE than weekly baseline | PJM Forecasting |
| 56 automated tests | API and Web Test Automation |
| 38 automated tests | AutoApply Studio |
| 16 JUnit tests | BankSphere |

## Other projects

- [MERN booking platform](https://github.com/kush-6503/mern-booking-platform)
- [Serverless text analysis on AWS](https://github.com/kush-6503/serverless-text-analysis)
- [AWS SAM security architecture](https://github.com/kush-6503/aws-serverless-security-sam)
- [Service integration with JWT and HMAC](https://github.com/kush-6503/fastapi-secure-service-integration)
- [Retrieval benchmark](https://github.com/kush-6503/retrieval-benchmark)
- [Sentiment analysis service](https://github.com/kush-6503/sentiment-intelligence-platform)
- [QLoRA fine-tuning lab](https://github.com/kush-6503/qwen-qlora-finetuning-lab) (GPU training not yet run)
- [Todo app CI/CD pipelines](https://github.com/kush-6503/todo-cicd-devops)
