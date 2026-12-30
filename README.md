# Vitech AI Engineering Assistant

An AI assistant that turns a customer enquiry for industrial equipment into a specification, a budgetary quotation and a drawing. Every number is calculated by code and reviewed by an engineer.

## The problem

Engineers who sell industrial air-pollution-control equipment receive short enquiries. They must find similar past projects, calculate sizes, and prepare a specification, a price and a drawing that all agree with each other.

## Features

- Answers engineering questions from past offers and technical documents, with sources.
- Generates a technical specification, a budgetary quotation, a bill of materials and general-arrangement drawings.
- Exports quotations as PDF, bills of materials as Excel, and drawings as SVG, DXF (for CAD) and PDF.
- Checks whether a specification is an engineering draft, ready for customer review, or customer ready. Final release always needs a human engineer.
- Has sign-in, engineer and administrator roles, an audit trail and an operations console.

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 18, Vite, Framer Motion |
| Backend | Python 3.12, FastAPI, Pydantic, Uvicorn |
| AI | Ollama running Llama 3.1 8B locally, Flowise 3.0.13 for the agents |
| Search | ChromaDB with all-MiniLM-L6-v2 embeddings (ONNX) |
| Data | PostgreSQL 16 (Flowise agents), Redis 7 (sessions and cache), JSON offer files |
| Documents | pdfplumber, python-docx, openpyxl, fpdf2 |
| Deployment | Docker Compose, nginx, GPU server, GitHub Actions |

## How it works

1. The user describes the equipment. The system identifies the type and extracts sizes and other inputs.
2. It retrieves candidate passages from ChromaDB, then reranks them. Vector order and keyword order are combined with Reciprocal Rank Fusion, plus a small boost for exact metadata matches.
3. Python code calculates every dimension, quantity and price. The language model only writes the explanation.
4. Flowise agents reach the backend through tool endpoints such as `/api/tools/spec`, `/api/tools/quote` and `/api/tools/drawing`.

## Design decisions

- **Numbers come from code, not the model.** This prevents an invented price or dimension reaching a quotation.
- **Tables are never split during chunking.** Prose uses 220-word chunks with a 40-word overlap, and a price table stays whole.
- **Access is denied by default.** Any endpoint missing from the access table needs an administrator.
- **Rate and concurrency limits** stop slow model calls from using every server thread.
- **All drawing exports use one shape list,** so the SVG, DXF and PDF show the same geometry.

## Run locally

You need Python 3.12 and Node.js. [Ollama](https://ollama.com) is optional: without it, answers use a fixed template instead of the language model.

**Backend**

```sh
cd backend
python -m venv .venv
.venv\Scripts\activate            # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python -m rag.ingest data/offers
python -m app.auth.bootstrap admin <username>
uvicorn app.main:app --reload
```

The `bootstrap` command prints the new password once, so save it. The API runs at `http://localhost:8000`.

**Frontend**, in a second terminal

```sh
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`. To use the language model, run `ollama pull llama3.1:8b` and restart the backend.

The chat agents also need Flowise. See the [Flowise guide](ops/flowise/README.md) and the [production deployment guide](docs/production-deployment.md).

## Settings

| Setting | Purpose |
|---|---|
| `OLLAMA_HOST`, `OLLAMA_MODEL` | Language model address and name |
| `CHROMA_DIR` | Where the search index is stored |
| `REDIS_URL` | Sessions and cache |
| `POSTGRES_*`, `FLOWISE_*` | Database and agent logins for Docker |
| `API_KEY` | Key the agents use to call the backend |

Never commit real keys or passwords.

## Folder structure

| Path | Contents |
|---|---|
| `backend/app/api/` | API routes |
| `backend/app/engineering/` | Sizing formulas, materials and rate card |
| `backend/app/drawing/` | Drawing engine and SVG, DXF and PDF export |
| `backend/app/package/` | Combined proposal package and review |
| `backend/app/auth/` | Accounts, roles and access rules |
| `backend/rag/` | Document loading, chunking, search and reranking |
| `frontend/src/` | React interface |
| `ops/` | Backup, restore and Flowise scripts |

## Main API routes

| Route | Purpose |
|---|---|
| `POST /api/auth/login` | Sign in |
| `POST /api/tools/spec` | Generate a specification |
| `POST /api/tools/quote` | Generate a quotation |
| `POST /api/tools/drawing` | Generate a drawing |
| `POST /api/tools/retrieve` | Search the knowledge base |
| `POST /api/tools/bom` | Generate a bill of materials |
| `POST /api/package` | Build the full proposal package |
| `POST /api/drawing/export` | Export a drawing |

Every route needs a login or service key except `GET /api/health`.

## Tests

GitHub Actions runs the suites on every push to `main`. To run some of them yourself:

```sh
cd backend
pip install -r requirements-dev.txt
python tests_golden.py
python tests_engineering.py
python tests_drawing.py
```

The other `tests_*.py` files cover pricing, retrieval, PDFs, limits and more.

## Current limits

Drawings are proposal material, not fabrication drawings. A process-diagram (P&ID) engine exists in the API but is not yet offered in the interface.

## More information

- [PROJECT_REPORT.md](PROJECT_REPORT.md)
