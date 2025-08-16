# Job Match Agent

A modern microservice built with FastAPI and Docker to:
- Parse resumes (PDF) into structured JSON
- Match resumes against job posts using LLM (via OpenRouter API)
- Run with a single `docker-compose up`

## Quickstart

```bash
git clone https://github.com/zgharib/Job_Match_agent.git
cd Job_Match_agent
cp .env.example .env
docker-compose up
```

## API Endpoints

- `GET /resumes`: Extracts structured data from all PDFs
- `POST /match`: Matches a selected resume to job descriptions

## Notes

- Fully containerized (Docker)
- Async-ready (FastAPI)
- Uses OpenRouter for LLM calls
- Logs execution time and handles sensitive data securely
