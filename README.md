# LLM Emails: AI Sales Email Agent

An LLM-powered agent that sends personalized sales emails, monitors the inbox for replies, classifies customer intent, and looks up products in PostgreSQL to recommend relevant offers. Built as a hands-on project to practice tool-calling agents, SQL-backed tools, and email I/O.

> **Status:** learning/portfolio project, not production-hardened. See [Known Limitations](#known-limitations).

## What It Does

1. **Sends** personalized offer emails over SMTP.
2. **Listens** for replies by polling the inbox over IMAP in a background thread.
3. **Analyzes** each reply with an LLM (interest level, objections, intent).
4. **Looks up** products and related items in PostgreSQL through a dedicated tool.
5. **Logs** every interaction to a JSONL file to build a per-customer history.

## Architecture

```
                 +------------------+
                 |   SalesAgent     |
                 | (ReAct, LangChain)|
                 +--------+---------+
                          |
              +-----------v-----------+
              |        Tools          |
              +--+---------+--------+-+
                 |         |        |
        ProductManager  EmailHandler  CustomerAnalyzer
        (SQLAlchemy/    (SMTP + IMAP)     (LLM)
         PostgreSQL)
                 |
          monitor.py (inbox polling thread)
                 |
        customer_interactions.jsonl
```

| Module | Responsibility |
|---|---|
| `sales_agent.py` | ReAct agent + `AgentExecutor`, tool registration |
| `email_handler.py` | Send via SMTP (`yagmail`), read via IMAP, retries with Tenacity |
| `product_manager.py` | Product lookup and related-product queries (SQLAlchemy) |
| `analyzer.py` | LLM-based analysis of customer replies |
| `monitor.py` | Background inbox polling |
| `api.py` | FastAPI app exposing the agent and new-email feed (rename to your actual file) |
| `utils.py` | Shared logger |
| `main.py` | CLI entry point |

## Tech Stack

Python 3.10+, FastAPI, Pydantic, LangChain, Groq (Llama 3), PostgreSQL, SQLAlchemy, yagmail (SMTP wrapper), IMAP, Tenacity, python-dotenv.

## Setup

```bash
git clone https://github.com/mohamedmagdy203/sales_llm_emails.git
cd sales_llm_emails

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env
```

Fill in `.env`:

```
GROQ_API_KEY=
EMAIL_USERNAME=
EMAIL_PASSWORD=        # use an app password, not your account password
DATABASE_URL=postgresql://user:pass@localhost:5432/dbname
```

## Usage

```bash
python main.py
```

Or run the REST API:

```bash
uvicorn api:app --host 0.0.0.0 --port 8000 --workers 1
```

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/run` | Run the sales agent with `{"input": "<prompt>"}` |
| `GET` | `/emails` | Return new incoming emails detected by the inbox monitor |

Interactive docs at `http://localhost:8000/docs`. Keep `--workers 1`: the inbox monitor starts a thread per process (see limitations).

Or call the agent directly:

```python
sales_agent.run({
    "input": "Send an email to customer@example.com offering the Smart Watch "
             "at a 20% discount. Keep it polite and signed as 'Acme Sales Team'."
})
```

## Known Limitations

Being explicit about these is intentional. They are the next things to fix.

- **No automated tests or evaluation.** Reply-analysis accuracy has not been measured.
- **JSONL persistence is not concurrency-safe.** The inbox thread and the agent can write at the same time. Should move to PostgreSQL.
- **No API authentication.** `/run` can trigger outbound email from the configured account. Do not expose it publicly until an API key / auth layer is added.
- **Monitor starts at import time.** With multiple workers, each process starts its own IMAP poller. Should move to a FastAPI lifespan handler or a separate worker.
- **No send guardrails.** No recipient allow-list, rate limit, or human approval before sending.
- **Prompt injection risk.** Customer replies are untrusted input fed to an agent that can send email. Needs input isolation and output constraints.
- **Polling, not push.** IMAP polling adds latency and doesn't scale to many mailboxes.
- **No containerization or CI yet.**

## Roadmap

- [ ] Replace JSONL with a PostgreSQL `interactions` table
- [ ] Human-in-the-loop approval before sending
- [ ] Unit tests + a labeled set of replies to evaluate the analyzer
- [ ] Dockerfile + GitHub Actions
- [ ] API-key auth, lifespan-managed monitor, response models, `/health`

## License

MIT
