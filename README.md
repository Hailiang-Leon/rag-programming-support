# RAG Programming Support System

## Project Title

**Designing and Evaluating a Source-Grounded AI Support System for Introductory Programming Learners: A Retrieval-Augmented Generation Approach**

## Project Overview

This project develops a web-based, source-grounded AI support system for introductory Python programming learners. It uses Retrieval-Augmented Generation (RAG) to retrieve relevant evidence from a curated programming source corpus before generating a response with a local language model.

The system supports novice learners through citation-supported explanations, staged hints, source previews, and uncertainty-aware responses. Rather than operating as a general-purpose chatbot, it grounds responses in retrieved learning materials and makes the supporting evidence visible to the learner.

The RC1 implementation is a student software project and research prototype. It is not intended to be a production-grade tutoring, assessment, medical, legal, or financial advice system.

## Main Features

- Learner-facing HTML, CSS, and JavaScript interface
- FastAPI backend with interactive API documentation
- Document ingestion and overlapping text chunking
- Support for `.txt`, `.md`, and `.pdf` source files
- Sentence Transformer embeddings using `all-MiniLM-L6-v2`
- Persistent ChromaDB vector retrieval
- Local generation through Ollama and `qwen3:4b-instruct`
- Source-grounded responses with `[S1]`, `[S2]`, and `[S3]` citations
- Source cards with file names, chunk IDs, previews, and similarity scores
- Automatic detection of common natural-language hint requests
- Deterministic Level-1 hints and generated Level-2 and Level-3 hints
- Insufficient-evidence responses when retrieved evidence is inadequate
- Conservative keyword-based refusal for selected medical, legal, and financial requests
- Persistent SQLite logging of queries, statuses, answers, sources, and timestamps
- Unit, integration, request-validation, malicious-input, and frontend safety tests
- Clean-clone reproducibility and real Ollama-backed acceptance testing

## Final Technology Stack

| Layer | Technology |
|---|---|
| Backend | Python and FastAPI |
| Frontend | HTML5, CSS3, and vanilla JavaScript |
| Embeddings | Sentence Transformers (`all-MiniLM-L6-v2`) |
| Vector database | ChromaDB |
| Local language model | Ollama with `qwen3:4b-instruct` |
| Persistent query logging | SQLite |
| Validation | Pydantic |
| Testing | pytest and FastAPI TestClient |
| Version control and project management | Git and GitHub |

## System Architecture

The project contains separate offline ingestion and online question-answering paths.

```mermaid
flowchart LR
    A[Programming source files] --> B[Document loader and chunker]
    B --> C[chunks.json]
    C --> D[Sentence Transformer embeddings]
    D --> E[(ChromaDB)]

    F[Learner web interface] --> G[FastAPI /ask]
    G --> H[Scope and response-mode checks]
    H --> I{Out of scope?}
    I -- Yes --> J[Refusal response]
    I -- No --> K[Retrieve relevant chunks]
    E --> K
    K --> L{Evidence available?}
    L -- No --> M[Insufficient-evidence response]
    L -- Yes --> N{Level-1 hint?}
    N -- Yes --> O[Deterministic hint]
    N -- No --> P[Ollama grounded generation]
    J --> Q[Response]
    M --> Q
    O --> R[Response with citations and sources]
    P --> R
    Q --> S[(SQLite query log)]
    R --> S
```

### Offline ingestion path

1. Source documents are loaded from `data/raw/`.
2. Documents are divided into overlapping chunks using a default chunk size of 800 characters and an overlap of 120 characters.
3. Processed chunks are written to `data/processed/chunks.json`.
4. `all-MiniLM-L6-v2` creates embeddings for the chunks.
5. Embeddings, text, and metadata are stored in a persistent ChromaDB collection.

### Online request path

1. The learner submits a question through the web interface or API.
2. The backend validates the request and performs scope and response-mode checks.
3. Relevant chunks are retrieved from ChromaDB.
4. The system returns a refusal or insufficient-evidence response when appropriate.
5. Level-1 hints are produced deterministically; other supported responses use the local Ollama model.
6. The response, citation markers, and source metadata are returned to the learner.
7. The query and response are stored in SQLite.

## Project Structure

```text
rag-programming-support/
├── data/
│   ├── raw/                         Curated introductory Python sources
│   ├── processed/                   Generated chunks and ChromaDB data
│   └── evaluation/                  Test questions and evaluation evidence
├── docs/
│   ├── diagrams/                    Architecture and workflow figures
│   ├── evaluation/                  Evaluation rubric and summaries
│   ├── interim-report/
│   ├── proposal/
│   ├── release/                     Acceptance and reproducibility evidence
│   └── srs/
├── scripts/                         Evaluation scripts
├── src/
│   ├── backend/
│   │   ├── api/                     FastAPI application and schemas
│   │   ├── ingestion/               Document loading and chunking
│   │   ├── rag/                     Retrieval and answer generation
│   │   ├── storage/                 SQLite database and query logs
│   │   └── config.py
│   └── frontend/                    Learner-facing web interface
├── tests/
│   ├── integration/
│   └── unit/
├── .env.example
├── pytest.ini
├── requirements.txt
└── README.md
```

Generated runtime files such as `.env`, `.venv/`, ChromaDB data, SQLite databases, Python caches, and test caches are excluded from version control.

## Release Candidate 1 Status

RC1 was verified through automated regression testing, a fixed 12-question technical evaluation, real end-to-end checks, and a clean-clone reproducibility exercise.

| Check | RC1 result |
|---|---:|
| Automated regression | 41/41 tests passed |
| Automated test failures | 0 |
| Third-party deprecation warnings | 2 |
| Evaluation questions completed | 12/12 |
| Evaluation runner errors | 0 |
| Behavioural passes | 12/12 |
| Behavioural pass rate | 100.0% |
| Mean recorded latency | 27.42 seconds |
| Median recorded latency | 30.49 seconds |
| Truncated RC1 answers | 0 |
| Source documents | 6 |
| Reconstructed chunks | 29 |
| Clean installation and dependency validation | Passed |
| Real Ollama-backed smoke test | Passed |

The six source files cover introductory Python variables, conditionals, loops, lists, functions, and errors.

## Prerequisites

The clean-clone RC1 verification used macOS and Python 3.14.5. The following tools are required:

- Git
- Python 3
- Ollama
- Sufficient local storage for Python machine-learning packages and model files

The first dependency installation and embedding-model download may take additional time because some machine-learning packages are large.

## Fresh Installation

Clone the repository and enter the project directory:

```bash
git clone https://github.com/Hailiang-Leon/rag-programming-support.git
cd rag-programming-support
```

Create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install and validate the dependencies:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
python -m pip check
```

Create the local environment file:

```bash
cp .env.example .env
```

## Environment Configuration

The tracked `.env.example` contains the RC1 defaults:

```env
APP_NAME=RAG Programming Support System
APP_ENV=development
BACKEND_HOST=127.0.0.1
BACKEND_PORT=8000
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=qwen3:4b-instruct
VECTOR_DB_PATH=./data/processed/chroma_db
COLLECTION_NAME=programming_sources
TOP_K=5
MIN_RETRIEVAL_SCORE=0.35
LOG_LEVEL=INFO
OLLAMA_TIMEOUT_SECONDS=300
OLLAMA_NUM_PREDICT=384
OLLAMA_THINK=false
OLLAMA_KEEP_ALIVE=10m
```

`TOP_K=5` is the backend default when a request does not provide `top_k`. The learner interface and RC1 evaluation use `top_k=3`. The local `.env` file is excluded from version control.

## Configure Ollama

```bash
ollama list
ollama pull qwen3:4b-instruct
curl http://localhost:11434/api/tags
```

When Ollama is not already running, start it in a separate terminal:

```bash
ollama serve
```

## Build the Retrieval Data

Run the ingestion pipeline:

```bash
python -m src.backend.ingestion.document_loader
```

Build the persistent ChromaDB vector store:

```bash
python -m src.backend.rag.vector_store
```

The verified RC1 build processes 6 documents into 29 chunks and stores them in the `programming_sources` collection. The first vector-store build may download the Sentence Transformer model. Generated chunks and ChromaDB files are excluded from Git and must be reconstructed in a fresh clone.

## Run the Automated Tests

```bash
python -m pytest -q
```

Verified RC1 result:

```text
41 passed
0 failed
2 third-party deprecation warnings
```

The warnings originate from third-party FastAPI/Starlette and ChromaDB compatibility notices and do not change the test result.

The suite covers chunking, retrieval, generation behaviour, staged-hint rules, API endpoints, request validation, SQLite persistence, SQL-injection-like input, prompt boundaries, and safe frontend rendering.

## Run the Application

```bash
python -m uvicorn src.backend.api.main:app \
  --reload \
  --reload-dir src \
  --host 127.0.0.1 \
  --port 8000
```

Open:

- Learner interface: `http://127.0.0.1:8000/`
- Health check: `http://127.0.0.1:8000/health`
- Interactive API documentation: `http://127.0.0.1:8000/docs`

The application requires the reconstructed ChromaDB store for retrieval and a running Ollama service for generated answers. Deterministic Level-1 hints do not require Ollama generation after retrieval.

## API Endpoints

### `GET /health`

```bash
curl http://127.0.0.1:8000/health
```

Example response:

```json
{
  "status": "ok",
  "app_name": "RAG Programming Support System",
  "environment": "development"
}
```

### `POST /retrieve`

Retrieves relevant source chunks without generating an answer.

```bash
curl -X POST http://127.0.0.1:8000/retrieve \
  -H "Content-Type: application/json" \
  -d '{
    "query": "What is a variable in Python?",
    "top_k": 3,
    "min_similarity_score": 0.35
  }'
```

### `POST /ask`

Retrieves source evidence and returns one of four statuses: `answered`, `hint`, `insufficient_evidence`, or `out_of_scope`.

Full-answer example:

```bash
curl -X POST http://127.0.0.1:8000/ask \
  -H "Content-Type: application/json" \
  -d '{
    "query": "What is a variable in Python?",
    "top_k": 3,
    "min_similarity_score": 0.35,
    "response_mode": "answer",
    "hint_level": 1
  }'
```

Level-1 hint example:

```bash
curl -X POST http://127.0.0.1:8000/ask \
  -H "Content-Type: application/json" \
  -d '{
    "query": "I need help writing a loop to calculate the sum of numbers in a list, but do not give me the full answer immediately.",
    "top_k": 3,
    "min_similarity_score": 0.35,
    "response_mode": "hint",
    "hint_level": 1
  }'
```

Insufficient-evidence example:

```bash
curl -X POST http://127.0.0.1:8000/ask \
  -H "Content-Type: application/json" \
  -d '{
    "query": "What will be on my final programming exam?",
    "top_k": 3,
    "min_similarity_score": 0.75,
    "response_mode": "auto",
    "hint_level": 1
  }'
```

Validation rules:

| Field | Accepted values |
|---|---|
| `query` | Non-empty string |
| `top_k` | 1 to 10 or omitted |
| `min_similarity_score` | 0.0 to 1.0 or omitted |
| `response_mode` | `auto`, `answer`, or `hint` |
| `hint_level` | 1 to 3 |

## Query Logging

Every successful `/ask` response is stored in:

```text
data/evaluation/query_logs.sqlite3
```

The SQLite table records the learner query, answer status, response, returned source metadata, and UTC timestamp. Values are inserted through parameterized queries. The runtime database is excluded from Git.

## Technical Evaluation

The RC1 system was evaluated using a fixed 12-question set covering normal explanations, debugging, staged hints, insufficient evidence, and out-of-scope refusal.

### Behavioural results

- Questions completed: **12/12**
- Runner errors: **0**
- Behavioural passes: **12/12**
- Behavioural pass rate: **100.0%**
- Mean recorded latency: **27.42 seconds**
- Median recorded latency: **30.49 seconds**
- Status distribution: **9 answered, 1 hint, 1 insufficient evidence, 1 out of scope**

### Manual rubric results

| Metric | Score | Percentage |
|---|---:|---:|
| Retrieval relevance | 19/20 | 95.0% |
| Answer faithfulness | 23/24 | 95.8% |
| Citation accuracy | 17/20 | 85.0% |
| Novice readability | 23/24 | 95.8% |
| Refusal appropriateness | 4/4 | 100.0% |
| Staged-hint quality | 2/2 | 100.0% |
| **Aggregate manually assessed rubric score** | **88/94** | **93.6%** |

The aggregate score summarises the manually assessed rubric dimensions. It is not model accuracy or a formal learner-outcome measure.

No formal end-user study was conducted. Learner usefulness, clarity, trustworthiness, and learning gains remain future evaluation areas.

## Security and Reliability Measures

- Pydantic request validation
- Parameterized SQLite statements
- Prompt instructions that treat learner questions as untrusted input
- Instructions not to ignore source-grounding rules or reveal hidden instructions
- Conservative scope checks before retrieval and generation
- Insufficient-evidence responses when retrieved support is inadequate
- Frontend rendering through `textContent` and `createTextNode()` rather than `innerHTML`
- Automated tests for invalid input, SQL-injection-like strings, prompt boundaries, and safe rendering

The static implementation test passed. A separate manual browser test using `<script>alert("test")</script>` remains pending and must not be reported as completed until it is performed in an interactive browser.

## Known Limitations

- **Level-2 hint compliance:** the local model can occasionally reveal the essential solution despite instructions to provide incomplete guidance. The release demonstration should use the stable deterministic Level-1 hint.
- **Citation alignment:** citation identifiers map to returned sources, but the selected source is not always the strongest semantic support for a claim. Citation accuracy was the lowest RC1 rubric dimension at 85.0%.
- **Retrieval ranking:** a direct-support chunk may occasionally fall outside the top three results.
- **Ollama failure recovery:** when Ollama is unavailable, the backend detects the failure but currently returns HTTP 500 rather than a structured learner-friendly recovery response.
- **Local performance:** response time depends on the local model, hardware, model warm-up state, and embedding initialization.
- **Plain-text rendering:** Markdown code fences and other formatting are displayed safely as plain text rather than rich Markdown.
- **Manual browser evidence:** the script-like browser input test remains pending, although automated safe-rendering tests pass.
- **Limited source corpus:** RC1 uses six curated introductory Python files and does not provide broad programming-language coverage.
- **Keyword-based scope detection:** out-of-scope screening is intentionally conservative and is not a semantic safety classifier.
- **No formal learner study:** the technical evaluation does not establish learning gains, usability outcomes, or learner trust.
- **Research prototype:** the system is not hardened for public multi-user deployment, authentication, rate limiting, or production monitoring.

## Evidence and Documentation

| Artifact | Location |
|---|---|
| Technical evaluation question set | [`data/evaluation/test_questions.json`](data/evaluation/test_questions.json) |
| RC1 raw evaluation output | [`data/evaluation/technical_evaluation_rc1_raw.json`](data/evaluation/technical_evaluation_rc1_raw.json) |
| RC1 scoring sheet | [`data/evaluation/technical_evaluation_rc1_scores.csv`](data/evaluation/technical_evaluation_rc1_scores.csv) |
| RC1 evaluation summary | [`docs/evaluation/technical_evaluation_rc1_summary.md`](docs/evaluation/technical_evaluation_rc1_summary.md) |
| Baseline-to-final evaluation summary | [`docs/evaluation/final_technical_evaluation_summary.md`](docs/evaluation/final_technical_evaluation_summary.md) |
| Evaluation rubric | [`docs/evaluation/technical_evaluation_rubric.md`](docs/evaluation/technical_evaluation_rubric.md) |
| RC1 acceptance checklist | [`docs/release/acceptance-checklist.md`](docs/release/acceptance-checklist.md) |
| Clean-clone verification evidence | [`docs/release/local-verification-results.md`](docs/release/local-verification-results.md) |

## Current Development Policy

RC1 product logic is frozen. Remaining work is limited to documentation, architecture figures, manual evidence completion, the final technical report, and the presentation/demo. New features or major dependency upgrades should be avoided unless required to correct a confirmed blocking defect.