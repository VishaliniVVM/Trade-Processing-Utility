# Trade-Processing-Utility
To process the trades which are not in workflow or having issues
# Trade Processing Utility 
A production-style backend system built using FastAPI to process and manage financial trade data.

## ⚙️ Features
- Create and fetch trade records via REST APIs
- SQLite database integration for persistence
- Retry mechanism using Tenacity
- Structured logging with Loguru
- Modular architecture (API, DB, Processor layers)

## 🛠️ Tech Stack
- Python
- FastAPI
- SQLite
- Loguru
- Tenacity

## 🚀 How to Run
```bash
uvicorn app.main:app --reload
