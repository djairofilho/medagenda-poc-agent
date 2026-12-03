# medAgenda Agent

POC for patient support at a fictional clinic. FastAPI exposes chat,
appointments, and availability; LangGraph drives the conversation;
PostgreSQL or SQLite stores clinic data and checkpoints; Langfuse is
optional for observability and experiments.

> Use fictional data only. The API does not yet have authentication for
> real patients.

The graph routes the conversation across symptom triage, clinic
information, and transactional scheduling — with an emergency check before
routing:

![Agent LangGraph diagram](docs/langgraph_diagram.png)

## Structure

```text
app/
  conversations/   # graph, state, routing, triage, and HTTP chat
  appointments/    # transactional booking and appointment reads
  availability/    # slot management and queries
  patients/        # CPF and phone validation
  clinic/          # administrative context
  infrastructure/  # SQLAlchemy and LangGraph adapters for PostgreSQL/SQLite
  observability/   # Langfuse traces with masked content
  evals/           # runner and optional judge
tests/             # tests split by the same feature areas
alembic/           # relational schema versions
```

`main.py` wires up the application and registers the routers. Existing HTTP
paths and formats remain available, including `POST /chat` and
`POST /sessions/{session_id}/reset`, used by Streamlit.

The graph diagram lives in `docs/`. To regenerate the Mermaid source and
PNG, run `uv run --locked python -m scripts.generate_graph_diagram` from the
project root.

## Running locally

Requires Python 3.11+ and [uv](https://docs.astral.sh/uv/getting-started/installation/). The default PostgreSQL flow uses Docker and Docker Compose. `pyproject.toml` declares the dependencies and `uv.lock` pins their versions.

```powershell
uv sync --locked
Copy-Item .env.example .env
docker compose up -d postgres
uv run --locked alembic upgrade head
uv run --locked python -m scripts.seed_demo
uv run --locked uvicorn app.main:app --reload
```

Set `GOOGLE_API_KEY` with `LLM_PROVIDER=gemini`, or use
`LLM_PROVIDER=openai` with `OPENAI_API_KEY`. The API starts without a key,
but `/chat` returns 503 until a model is configured. The interface can be
started with `uv run --locked streamlit run streamlit_app.py`.

For a local demo using your Codex CLI login, set `LLM_PROVIDER=codex` in
`.env` and check `codex login status`. The adapter uses
`CODEX_MODEL=gpt-6-luna` and `CODEX_REASONING_EFFORT=low` by default; both
can be changed in `.env`. Each model step spawns a `codex exec` process, so
the chat may stay slow. Use this option only on a machine you trust and
keep the API reachable only on `127.0.0.1`.

`DATABASE_URL` chooses the database for appointments, patients, and
availability. The adapter picks the matching LangGraph checkpointer. By
default, `CHECKPOINT_DATABASE_URL` uses the same database; it can be set
separately. For PostgreSQL use `postgresql+psycopg://...`; for SQLite use
`sqlite+pysqlite:///./medagenda.db`. The relational schema is created by
Alembic; `seed_demo` adds fictional data, including future slots.

To run everything on SQLite, set `.env` to
`DATABASE_URL=sqlite+pysqlite:///./medagenda.db`, leave
`CHECKPOINT_DATABASE_URL` empty, and run the three `uv run` commands above.
Compose is not needed in this mode. SQLite checkpoints live in the same
`.db` file. To switch back to PostgreSQL, restore the example URLs and
start the Compose service. Swapping the URL does not migrate records
between databases.

## Booking flow

The agent collects the specialty, an exact registered time slot, name,
valid CPF, phone, and modality. It presents a summary without the full CPF
and requires explicit confirmation. The appointments service books the
slot and writes the appointment in the same transaction; success responses
use the saved ID. Repeating the confirmation returns the same appointment.

Conversation state is persisted by `PostgresSaver` or `SqliteSaver`,
matching the URL. Restarting the API keeps the session;
`POST /sessions/{session_id}/reset` removes its checkpoints. The emergency
check runs before model routing. The POC does not provide diagnosis.
PostgreSQL remains recommended for higher concurrency; SQLite serializes
booking transactions.

## Langfuse and evals

Set `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY` and, if needed,
`LANGFUSE_BASE_URL`. Also set `LANGFUSE_TRACING_ENVIRONMENT=production` on
the service to filter the production dashboard. Without both keys the
application creates no traces. With them, every message generates a trace
grouped by a hash of the session ID. The exporter strips free-text
attributes, including prompts, responses, and clinical content; numeric
metrics and controlled dimensions remain available. Self-hosted
installations should run a Langfuse version compatible with Python SDK v5.
The [monitoring guide](docs/observability.md) specifies widgets and alerts
for manual recreation.

Publish the four initial versions with the `production` label only when you
want to activate them in the configured Langfuse project:

```powershell
uv run --locked python -m scripts.publish_prompts --publish
```

The command is not part of CI. Without a published version, each adapter
uses its corresponding local prompt.

```powershell
uv run --locked python -m pytest -q tests
uv run --locked python -m scripts.run_evals
uv run --locked python -m scripts.run_evals --publish
uv run --locked python -m scripts.run_evals --publish --live-model --judge
```

When changing dependencies, use `uv add`, `uv add --dev`, or edit
`pyproject.toml` and run `uv lock`. Commit `pyproject.toml` and `uv.lock`
together.

The runner uses temporary databases on the configured backend and a
versioned synthetic dataset at `tests/evals/dataset.json`. With no options
it uses a simulated model and fails if a critical rule regresses. CI runs
these checks on PostgreSQL and SQLite. `--publish` uploads the experiment
and objective scores to Langfuse. `--live-model` exercises the configured
provider; `--judge` adds a qualitative clarity-and-adherence score to the
experiment only. A real model and publishing are manual or scheduled
operations and do not gate every PR. None of these commands uses the main
database for the evaluation cases.

Published items contain only the scenario ID, controlled outcomes, and
computed metrics; messages and responses stay in the local process. Run
metadata includes code, prompt, and dataset versions. Remote publishing
requires valid Langfuse credentials.

## Main endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/chat` | Processes a message |
| POST | `/sessions/{session_id}/reset` | Restarts the conversation |
| GET | `/appointments` | Lists appointments, paginated |
| GET | `/appointments/{id}` | Fetches by ID |
| GET, POST, DELETE | `/slots` | Queries and administers availability |

The OpenAPI contract is at `/docs`. The administrative endpoints are part
of the POC and require authentication before any use with real patients.
