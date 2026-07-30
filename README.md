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
- Document ingestion and overlapping character-based chunking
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
| Request validation | Pydantic |
| Testing | pytest and FastAPI TestClient |
| Version control and project management | Git and GitHub |

## System Architecture

The project contains separate offline ingestion and online question-answering paths.

![Overall system architecture](docs/diagrams/system-architecture.png)

*Figure 1. Overall architecture of the source-grounded RAG programming support system.*

The overall architecture contains three main layers:

1. **Learner interaction**, including question controls and the answer-and-evidence interface.
2. **Online RAG request processing**, including request interpretation, retrieval, evidence assessment, grounded generation, deterministic hints, refusal handling, and response assembly.
3. **Offline data preparation and persistent services**, including source-document ingestion, embeddings, ChromaDB retrieval data, and SQLite query logging.

### Offline ingestion path

![Offline document ingestion pipeline](docs/diagrams/offline-ingestion-pipeline.png)

*Figure 2. Offline document ingestion and vector-store construction pipeline.*

The offline pipeline prepares the source corpus before the application answers learner questions:

1. Six curated introductory Python documents are loaded from `data/raw/`.
2. Supported `.txt`, `.md`, and `.pdf` files are read by the document loader.
3. Raw text is cleaned through whitespace normalization and metadata preparation.
4. Documents are divided into overlapping character-based chunks using a default chunk size of 800 characters and an overlap of 120 characters.
5. Processed chunks are written to `data/processed/chunks.json`.
6. Each chunk records `source`, `chunk_id`, `text`, `char_start`, and `char_end`.
7. `all-MiniLM-L6-v2` creates document embeddings.
8. Embeddings, text, and metadata are stored in the persistent `programming_sources` ChromaDB collection.

The verified RC1 ingestion build processes six source files into 29 chunks. The source corpus covers:

- Variables
- Loops
- Conditionals
- Functions
- Lists
- Errors

### Online request path

![Online RAG request flow](docs/diagrams/online-rag-request-flow.png)

*Figure 3. Online RAG request flow from learner question to source-grounded response and persistent logging.*

The online request path operates as follows:

1. The learner submits a question through the web interface or `/ask` API endpoint.
2. FastAPI and Pydantic validate the incoming request.
3. The backend interprets the requested response mode and hint level and performs a conservative scope check.
4. The learner query is embedded, and the retriever obtains the highest-ranked chunks from ChromaDB.
5. Retrieved chunks are filtered using the configured similarity threshold.
6. The system assesses whether adequate evidence is available and whether a deterministic Level-1 hint is required.
7. Supported explanatory answers and higher-level hints are generated through the local Ollama model.
8. Level-1 hints, insufficient-evidence responses, and selected out-of-scope refusals are produced deterministically.
9. The backend assembles the answer status, answer text, citation markers, and retrieved source metadata.
10. The learner receives the final response with citations and source cards.
11. The query, answer status, response, returned sources, and timestamp are persisted in SQLite.

## Project Structure

```text
rag-programming-support/
├── data/
│   ├── raw/                         Curated introductory Python sources
│   ├── processed/                   Generated chunks and ChromaDB data
│   └── evaluation/                  Test questions and evaluation evidence
├── docs/
│   ├── diagrams/
│   │   ├── system-architecture.png
│   │   ├── offline-ingestion-pipeline.png
│   │   └── online-rag-request-flow.png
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

RC1 was verified through automated regression testing, a fixed 12-question technical evaluation, real end-to-end checks, a manual browser safety test, and a clean-clone reproducibility exercise.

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
| Manual browser script-execution test | Passed |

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

Upgrade pip and install the project dependencies:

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

`TOP_K=5` is the backend default when a request does not provide `top_k`. The learner interface and RC1 evaluation use `top_k=3`.

The local `.env` file is excluded from version control.

## Configure Ollama

Check the locally installed Ollama models:

```bash
ollama list
```

Install the configured model when required:

```bash
ollama pull qwen3:4b-instruct
```

Confirm that the Ollama API is available:

```bash
curl http://localhost:11434/api/tags
```

When Ollama is not already running, start it in a separate terminal:

```bash
ollama serve
```

## Build the Retrieval Data

Run the ingestion pipeline from the project root:

```bash
python -m src.backend.ingestion.document_loader
```

Build the persistent ChromaDB vector store:

```bash
python -m src.backend.rag.vector_store
```

The verified RC1 build processes six documents into 29 chunks and stores them in the `programming_sources` collection.

The first vector-store build may download the Sentence Transformer model. Generated chunks and ChromaDB files are excluded from Git and must be reconstructed in a fresh clone.

## Run the Automated Tests

Run the complete automated test suite:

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

The automated suite covers:

- Document cleaning and chunking
- Retrieval and similarity filtering
- Generation behaviour
- Staged-hint rules
- API endpoints
- Request validation
- SQLite persistence
- SQL-injection-like input
- Prompt boundaries
- Safe frontend rendering
- Invalid and malicious-input handling

## Run the Application

Start the FastAPI application from the project root:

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

The application requires the reconstructed ChromaDB store for retrieval and a running Ollama service for generated answers.

Deterministic Level-1 hints do not require Ollama generation after retrieval.

## API Endpoints

### `GET /health`

Checks whether the backend application is available.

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

Example response format:

```json
{
  "query": "What is a variable in Python?",
  "chunks_returned": 3,
  "results": [
    {
      "rank": 1,
      "chunk_id": "python_variables.txt_chunk_001",
      "source": "python_variables.txt",
      "text_preview": "Python Variables...",
      "distance": 0.2402,
      "similarity_score": 0.7598
    }
  ]
}
```

### `POST /ask`

Retrieves source evidence and returns one of four answer statuses:

- `answered`
- `hint`
- `insufficient_evidence`
- `out_of_scope`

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

Example answer response format:

```json
{
  "query": "What is a variable in Python?",
  "answer_status": "answered",
  "answer": "A variable in Python is a name used to store a value in a program [S1].",
  "sources": [
    {
      "source_id": "S1",
      "chunk_id": "python_variables.txt_chunk_001",
      "source": "python_variables.txt",
      "similarity_score": 0.7598,
      "text_preview": "Python Variables..."
    }
  ]
}
```

### Request validation rules

| Field | Accepted values |
|---|---|
| `query` | Non-empty string |
| `top_k` | 1 to 10 or omitted |
| `min_similarity_score` | 0.0 to 1.0 or omitted |
| `response_mode` | `auto`, `answer`, or `hint` |
| `hint_level` | 1 to 3 |

## Response Handling

### Source-grounded answers

When adequate evidence is retrieved, the system generates an answer grounded in the returned chunks. Citation markers such as `[S1]` and `[S2]` identify the displayed source cards.

### Staged hints

The system supports three hint levels:

- **Level 1:** deterministic conceptual clue without the complete solution
- **Level 2:** more explicit guidance or incomplete code
- **Level 3:** near-complete support generated through the local model

Level-1 hint behaviour is the most stable and is recommended for the release demonstration.

### Insufficient evidence

When retrieved chunks do not meet the required evidence threshold, the system returns:

```text
I do not have enough source evidence to answer this question reliably.
```

The system does not ask the local language model to invent an unsupported answer.

### Out-of-scope refusal

The prototype applies conservative keyword-based checks to selected medical, legal, and financial requests. These checks are intentionally limited and are not a general semantic safety classifier.

## Query Logging

Every successful `/ask` response is stored in:

```text
data/evaluation/query_logs.sqlite3
```

The SQLite table records:

- Learner query
- Answer status
- Generated or deterministic response
- Returned source metadata
- UTC timestamp

Values are inserted through parameterized queries. The runtime database is excluded from Git.

## Technical Evaluation

The RC1 system was evaluated using a fixed 12-question set covering:

- Normal programming explanations
- Debugging support
- Staged hints
- Insufficient evidence
- Out-of-scope refusal

### Behavioural results

- Questions completed: **12/12**
- Runner errors: **0**
- Behavioural passes: **12/12**
- Behavioural pass rate: **100.0%**
- Mean recorded latency: **27.42 seconds**
- Median recorded latency: **30.49 seconds**
- Truncated answers: **0**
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
- Interactive browser test using `<script>alert("test")</script>`

The static implementation test and interactive browser test both passed.

During the browser test:

- No alert dialog appeared
- No injected script executed
- The page did not redirect, refresh, crash, or undergo unexpected modification
- The script-like input remained ordinary text
- The system returned `insufficient_evidence`
- `POST /ask` returned HTTP 200
- No uncaught JavaScript error appeared in the browser console

## Known Limitations

- **Level-2 hint compliance:** the local model can occasionally reveal the essential solution despite instructions to provide incomplete guidance. The release demonstration should use the stable deterministic Level-1 hint.
- **Citation alignment:** citation identifiers map to returned sources, but the selected source is not always the strongest semantic support for a claim. Citation accuracy was the lowest RC1 rubric dimension at 85.0%.
- **Retrieval ranking:** a directly relevant chunk may occasionally fall outside the top three results.
- **Ollama failure recovery:** when Ollama is unavailable, the backend detects the failure but currently returns HTTP 500 rather than a structured learner-friendly recovery response.
- **Local performance:** response time depends on the local model, hardware, model warm-up state, and embedding initialization.
- **Plain-text rendering:** Markdown code fences and other formatting are displayed safely as plain text rather than rich Markdown.
- **Limited source corpus:** RC1 uses six curated introductory Python files and does not provide broad programming-language coverage.
- **Keyword-based scope detection:** out-of-scope screening is intentionally conservative and is not a semantic safety classifier.
- **No formal learner study:** the technical evaluation does not establish learning gains, usability outcomes, or learner trust.
- **Research prototype:** the system is not hardened for public multi-user deployment, authentication, rate limiting, or production monitoring.

## Evidence and Documentation

| Artifact | Location |
|---|---|
| Overall system architecture | [`docs/diagrams/system-architecture.png`](docs/diagrams/system-architecture.png) |
| Offline ingestion pipeline | [`docs/diagrams/offline-ingestion-pipeline.png`](docs/diagrams/offline-ingestion-pipeline.png) |
| Online RAG request flow | [`docs/diagrams/online-rag-request-flow.png`](docs/diagrams/online-rag-request-flow.png) |
| Technical evaluation question set | [`data/evaluation/test_questions.json`](data/evaluation/test_questions.json) |
| RC1 raw evaluation output | [`data/evaluation/technical_evaluation_rc1_raw.json`](data/evaluation/technical_evaluation_rc1_raw.json) |
| RC1 scoring sheet | [`data/evaluation/technical_evaluation_rc1_scores.csv`](data/evaluation/technical_evaluation_rc1_scores.csv) |
| RC1 evaluation summary | [`docs/evaluation/technical_evaluation_rc1_summary.md`](docs/evaluation/technical_evaluation_rc1_summary.md) |
| Baseline-to-final evaluation summary | [`docs/evaluation/final_technical_evaluation_summary.md`](docs/evaluation/final_technical_evaluation_summary.md) |
| Evaluation rubric | [`docs/evaluation/technical_evaluation_rubric.md`](docs/evaluation/technical_evaluation_rubric.md) |
| RC1 acceptance checklist | [`docs/release/acceptance-checklist.md`](docs/release/acceptance-checklist.md) |
| Clean-clone verification evidence | [`docs/release/local-verification-results.md`](docs/release/local-verification-results.md) |

## Current Development Policy

RC1 product logic is frozen.

Remaining work is limited to:

- Final technical report
- Requirements migration and critical analysis
- Presentation and live demonstration
- Final evidence organisation
- Submission documents

New features or major dependency upgrades should be avoided unless required to correct a confirmed blocking defect.