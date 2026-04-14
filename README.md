# MarketMind

An end-to-end financial intelligence platform that ingests financial news,
runs sentiment analysis and market impact prediction using ML models,
stores results in a PostgreSQL + Snowflake data warehouse, and exposes
a conversational LLM interface for querying insights in natural language.

## Architecture
- **Ingestion**: scrapes financial news from public sources
- **ML**: DistilBERT sentiment classifier + XGBoost market impact predictor
- **Storage**: PostgreSQL (operational) + Snowflake (analytical)
- **API**: FastAPI REST endpoints
- **Chat**: LLM-powered natural language interface over the data
- **Deployment**: Docker + Azure Container Apps

## Tech Stack
Python, FastAPI, SQLAlchemy, PostgreSQL, Snowflake, PyTorch, XGBoost, ONNX, Docker, Azure, GitHub Actions
