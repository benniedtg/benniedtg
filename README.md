I’m a Melbourne-based data scientist and AI engineer. I build AI and data products from the pipelines that prepare the data to the dashboards and deployed APIs people use.

## About

My recent work brings together large language models, retrieval systems, and data engineering. I collect and clean raw data, then train, fine-tune, and evaluate models. I focus on building reproducible pipelines, explaining model behaviour, and making findings easy to understand.

## Focus Areas

- Fine-tuning and evaluating LLMs, including Qwen3 and Llama 4
- Retrieval-augmented generation (RAG) and AI agents
- Data engineering and pipeline development with Databricks, SQL, and Power Query
- Business intelligence and data visualisation with Power BI, DAX, and Plotly


## Projects

### [DocIntel](https://github.com/benniedtg/docintel)

DocIntel gives reviewers one place to search long reports, extract fields and tables from PDFs and scans, and check results on the original page. It combines layout-aware parsing with keyword and vector retrieval, then reranks search results. On **508 held-out tables**, improved OCR and table detection raised mean table similarity (TEDS) from **0.469 to 0.696** and found **46 more tables**. [Benchmark results](https://github.com/benniedtg/docintel/blob/main/docs/table-benchmark.md#results)

### [VIC GIS Crime](https://github.com/benniedtg/VIC-GIS-Crime)

A geospatial study of **323,654 recorded drug offences** across **79 Victorian local government areas** over 10 financial years. I joined Crime Statistics Agency data with ABS boundaries and built interactive Folium maps so readers can compare regions and see how the mix of recorded drug offences shifted around the COVID-19 lockdowns.

### [Stark](https://github.com/benniedtg/stark)

Readers pick genres and like a few books in the Streamlit app to get recommendations with explanations tied to their choices. I built a two-tower model using book embeddings, served similarity search with pgvector, and evaluated retrieval over the **full catalogue of 610,814 books**, including books with no training interactions. [Ranking evaluation](https://github.com/benniedtg/stark#two-tower-hnsw-full-catalogue-retrieval)

### La Liga Match Outcome Prediction

A football analytics project that forecasts match outcomes from historical fixtures. The data is collected from 20 seasons which engineered **35+ time-aware features** across **7,600 matches**, compared five classifiers, and tuned XGBoost with Optuna. The tuned model achieved **0.91 ROC AUC** on a held-out test set.

## Toolkit

### Programming & Scripting

![Python](https://img.shields.io/badge/Python-356E9B?style=flat&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-2768A9?style=flat&logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-406884?style=flat&logo=postgresql&logoColor=white)

### Infrastructure & Tools

![Docker](https://img.shields.io/badge/Docker-166EAB?style=flat&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-BE442E?style=flat&logo=git&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-167A6D?style=flat&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-333B49?style=flat&logo=nextdotjs&logoColor=white)
![PostgreSQL + pgvector](https://img.shields.io/badge/PostgreSQL%20%2B%20pgvector-35648A?style=flat&logo=postgresql&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-B94129?style=flat&logo=databricks&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-B64731?style=flat&logo=pytorch&logoColor=white)

### Cloud & AI Agents

![Azure OpenAI](https://img.shields.io/badge/Azure%20OpenAI-285F90?style=flat)
![AWS SageMaker](https://img.shields.io/badge/AWS%20SageMaker-394B61?style=flat)
![Modal](https://img.shields.io/badge/Modal-51438B?style=flat)
![vLLM](https://img.shields.io/badge/vLLM-574977?style=flat)
![RAG](https://img.shields.io/badge/RAG-386477?style=flat)
![Tool calling](https://img.shields.io/badge/Tool%20calling-35675D?style=flat)
![Agent evaluation](https://img.shields.io/badge/Agent%20evaluation-445671?style=flat)

## How I Work

I start by clarifying the decision or workflow the system should support and what a good result looks like. I build a simple baseline and test it on cases that reflect how people will use it. I trace failures to the step that caused them and measure how changes affect accuracy, coverage, or latency. I deliver the result through an API, dashboard, or review interface and document how to reproduce the results.

## Contact

[daobao2307@gmail.com](mailto:daobao2307@gmail.com) · [LinkedIn](https://www.linkedin.com/in/bao-dao-trong-gia-11a8a5287) · [Portfolio](https://benbao.netlify.app/)
