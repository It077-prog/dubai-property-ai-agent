# AGENTS.md

## Project
AI agent for Dubai real-estate enquiries. It answers questions from
property documents (RAG), checks viewing slots and books viewings with
tools, and hands off to a human when unsure.

## Stack
- Python 3.13, LangGraph, FastAPI
- PostgreSQL + pgvector (retrieval)
- n8n (original workflow version)
- Docker for local and cloud runs
- LLMs: Gemini (main), local Ollama model (fallback)

## Setup
1. Copy `.env.example` to `.env` and add your own keys.
2. `docker compose up -d` starts Postgres with pgvector.
3. `pip install -r requirements.txt`
4. `uvicorn app.main:app --reload`

## Tests and evals
- Unit tests: `pytest`
- RAG eval: `python evals/run_rag_eval.py` (target: 43/50 or better)
- Booking tests: `python evals/run_booking_tests.py` (target: 18/20)
- Run both before every commit that changes prompts, tools or retrieval.

## Rules
- Never commit secrets. Keys live only in `.env`, which is git-ignored.
- Use synthetic listing data only. No real client or personal data.
- Every tool call must validate its inputs. Never guess a day, date or price.
- If the agent is unsure, it hands off to a human instead of answering.
- Keep functions small, typed and tested. Add a test for every bug fixed.
