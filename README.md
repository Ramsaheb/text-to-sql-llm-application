# Text to SQL/NoSQL LLM Application

A Streamlit app that converts natural language into SQL (SQLite) or MongoDB queries using a local Llama 3.2 model via Ollama.

## What It Does
- Translates English questions into SQL or MongoDB queries
- Executes queries against a sample student dataset
- Runs fully locally without external APIs

## Tech Used
- Python, Streamlit
- Ollama (Llama 3.2)
- SQLite, MongoDB

## Architecture / Flow
User question -> Ollama -> query -> database -> results table

## Project Structure
```
text-to-sql-llm-application/
  sql.py
  sqlite.py
  mongodb.py
  requirements.txt
```

## Run Locally
```bash
pip install -r requirements.txt
python sqlite.py
python mongodb.py
ollama serve
streamlit run sql.py
```

Open http://localhost:8501.

## Limitations / Notes
- Requires Ollama running locally and MongoDB installed.