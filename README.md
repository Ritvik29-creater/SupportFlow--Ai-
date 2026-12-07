# 🍔 SupportFlow AI — Agentic Food Delivery Support Platform

> **Full-Stack Agentic AI Platform** | Python · FastAPI · React/Vanilla JS · PostgreSQL · Redis · LangGraph · RAG · ChromaDB · Docker · LangSmith

[![FastAPI](https://img.shields.io/badge/FastAPI-0.110+-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![LangGraph](https://img.shields.io/badge/LangGraph-Multi--Agent-orange)](https://langchain-ai.github.io/langgraph/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-336791?logo=postgresql&logoColor=white)](https://www.postgresql.org)
[![Redis](https://img.shields.io/badge/Redis-7-DC382D?logo=redis&logoColor=white)](https://redis.io)
[![ChromaDB](https://img.shields.io/badge/ChromaDB-RAG-blue)](https://www.trychroma.com)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://www.docker.com)

---

## 📌 Project Overview

**SupportFlow AI** is a production-grade, full-stack **agentic customer support platform** engineered specifically for food delivery operations. It combines **deterministic multi-agent state machines (LangGraph)**, **policy-grounded RAG (ChromaDB)**, **PostgreSQL transactional records**, **Redis background task workers**, and a **modern web interface**.

Unlike basic chatbots, the system enforces **deterministic control**: LLMs generate responses, but **Python guards determine routing, hallucination blocking, prompt-injection defense, and human escalation**.

---

## 🎯 Key Resume Highlights & Architecture

### 1. Multi-Agent Orchestration (LangGraph)
- **Specialized Sub-Agents**: 8 agents — `Order Tracking`, `Payments & Billing`, `Refunds & Cancellations`, `Restaurant & Food Quality`, `Delivery Partner`, `Account & App`, `Coupons & Offers`, and a `General Agent` for broad questions and fallback. A sentiment agent and an LLM intent classifier run first and decide which one handles each message.
- **Confidence-Aware Routing**: Evaluates response quality (0.0–1.0) with automated 3-way branching:
  - `High (> 0.65)`: Direct grounded response
  - `Medium (0.40 – 0.65)`: Policy context + Clarifying follow-up
  - `Low (< 0.40) / Force Escalate`: Creates support ticket and routes to human queue
- **Stateful Memory**: Maintains multi-turn conversation context across user queries.

### 2. Retrieval-Augmented Agents (ChromaDB + HuggingFace)
- **RAG in every agent**: Every specialist agent retrieves context from the knowledge base *before* the LLM writes its answer — not just the general agent. See [How RAG Works in Every Agent](#-how-rag-works-in-every-agent).
- **One shared knowledge base, filtered per agent**: A single ChromaDB index built from `data/docs/`; each agent searches only the folders relevant to it (e.g. the payment agent searches `payments` + `billing`).
- **Deterministic money logic**: The refund agent uses RAG for policy *explanation* only — the refund amount is computed by a Python policy engine, never by the LLM.
- **Query Rewriting & Grounding (general agent)**: Rewrites under-specified queries using conversation history, and runs a hallucination check against the retrieved context before answering.

### 3. PostgreSQL Database & REST API (FastAPI)
- **7 Relational Models**: `Customers`, `Restaurants`, `Orders`, `Order Items`, `Payments`, `Refunds`, `Support Tickets`.
- **JWT Authentication & RBAC**: Role-based access control with secure bcrypt password hashing.
- **REST Endpoints**: CRUD operations for active orders, real-time tracking, payment verification, and refund requests.

### 4. Redis Background Processing
- **Ticket Escalation Worker**: Asynchronous queue processing SLA targets, calculating ticket urgency based on sentiment/keywords.
- **Notification Worker**: Dispatches async alerts for order delays and ticket resolutions.

### 5. Dockerized Multi-Container Architecture
- One-click deployment with `docker-compose` running PostgreSQL, Redis, FastAPI Backend, and Background Worker.

---

## 🗺️ Multi-Agent Workflow Diagram

```
                              ┌───────────────────────────┐
                              │     Customer Request      │
                              └─────────────┬─────────────┘
                                            │
                                            ▼
                              ┌───────────────────────────┐
                              │  🛡️ Injection Guardrail    │
                              └─────────────┬─────────────┘
                                            │ Passed
                                            ▼
                              ┌───────────────────────────┐
                              │   🧠 Intent Classifier    │
                              └─────────────┬─────────────┘
                                            │
         ┌───────────────┬──────────────────┼───────────────┬───────────────┐
         ▼               ▼                  ▼               ▼               ▼
   ┌───────────┐   ┌───────────┐      ┌───────────┐   ┌───────────┐   ┌───────────┐
   │🛵 Order   │   │💳 Payment │      │💰 Refund  │   │🍽️ Rest.   │   │📚 General │
   │  Agent    │   │  Agent    │      │  Agent    │   │  Agent    │   │  Agent    │
   └─────┬─────┘   └─────┬─────┘      └─────┬─────┘   └─────┬─────┘   └─────┬─────┘
         └───────────────┴──────────────────┼───────────────┴───────────────┘
                                            │
                                            ▼
                              ┌───────────────────────────┐
                              │  🛡️ Grounding Guardrail   │
                              │ (Hallucination Detection) │
                              └─────────────┬─────────────┘
                                            │ Grounded
                                            ▼
                              ┌───────────────────────────┐
                              │  🎯 Confidence Agent      │
                              │   (Score: 0.0 - 1.0)      │
                              └─────────────┬─────────────┘
                                            │
                    ┌───────────────────────┼───────────────────────┐
                    │ > 0.65                │ 0.40 - 0.65           │ < 0.40
                    ▼                       ▼                       ▼
            ┌───────────────┐       ┌───────────────┐       ┌───────────────┐
            │   ✅ Final    │       │ ❓ Clarifying │       │ 🎫 Auto-Create│
            │    Answer     │       │   Question    │       │ Support Ticket│
            └───────────────┘       └───────────────┘       └───────┬───────┘
                                                                    │
                                                                    ▼
                                                            ┌───────────────┐
                                                            │ ⚡ Redis Task │
                                                            │     Queue     │
                                                            └───────────────┘
```

---

## 🔎 How RAG Works in Every Agent

Every specialist agent follows the same three steps: **retrieve → build prompt → generate**.

```
Customer message
   │
   ▼
Intent classifier picks ONE specialist agent
   │
   ▼
┌──────────────────────────── inside the agent ────────────────────────────┐
│ 1. RETRIEVE   get_rag_context(query, categories=[agent's KB folders])     │
│               → semantic search over ChromaDB, top chunks returned        │
│ 2. BUILD      prompt = agent rules + KNOWLEDGE BASE CONTEXT               │
│               + live order data (DB) + extracted details + tone           │
│ 3. GENERATE   main LLM writes the answer from that prompt                 │
└───────────────────────────────────────────────────────────────────────────┘
   │
   ▼
Confidence agent → answer | clarify | escalate
```

### One knowledge base, searched by section

There is **one** ChromaDB index, not one per agent. During ingestion every chunk is tagged with the folder it came from (`metadata.category`), so an agent can ask for only its own sections:

| Agent | Knowledge-base folders searched |
|---|---|
| `order_agent` | `order_tracking` |
| `payment_agent` | `payments`, `billing` |
| `refund_agent` | `refunds` |
| `restaurant_agent` | `restaurants`, `food_safety` |
| `delivery_partner_agent` | `delivery_partner` |
| `account_app_agent` | `account_app`, `login` |
| `coupon_offer_agent` | `coupons`, `subscription` |
| `general_agent` | all folders (general questions & fallback) |

### The shared helper: `get_rag_context()`

Defined in [`rag/retriever.py`](rag/retriever.py) and called by every specialist agent:

```python
kb_context, kb_sources = get_rag_context(query, categories=["payments", "billing"], k=3)
```

- Runs a similarity search per category and de-duplicates the results.
- Returns the joined context (capped at 2,000 characters to keep prompts cheap) and the list of source files.
- Each agent puts the context into its prompt as `KNOWLEDGE BASE CONTEXT` and returns the source files as `retrieved_docs`, so you can see which documents grounded an answer.

**Fallbacks, so an agent is never left without context:**
1. Category search finds nothing → unfiltered search across the whole knowledge base.
2. ChromaDB fails to load → keyword search over the raw markdown files.

### Why money stays out of the LLM

RAG is good at *explaining* a policy but unreliable at *computing* an exact number. So the refund agent is **hybrid**: RAG supplies the policy wording, while `database/restaurant_policies.py` decides the exact refund percentage and voucher code that get written to the database.

**Example:** *"My pizza arrived cold"* → the refund agent retrieves `refund_policy.md` and `refunds_faq.md` to explain *why* cold food gets a courtesy credit, and the policy engine fixes the amount at **25%**.

### The General Agent (`agents/general_agent.py`)

The General Agent handles the `general_support` intent, `unknown` intents, and any message that doesn't match a specialist. Because these questions can be about anything, it works differently from the seven specialists:

| | Specialist agents | General Agent |
|---|---|---|
| Search scope | Only their own folders (metadata filter) | The **whole** knowledge base |
| Search type | Similarity, top-k | **MMR**: fetch 15 relevant chunks, keep 6 that are relevant *and* different from each other |
| Thin results | Unfiltered search | **Rewrites the query** with the fast LLM using conversation history, then searches again; if still thin, uses intent-based fallback keywords |
| After generating | Returned to the confidence agent | **Grounding check**: if the answer isn't supported by the retrieved text, it is regenerated with a strict "answer only from context" prompt |

### Why the ChromaDB index is not committed

`chroma_db/` is a generated artifact (binary embeddings) and is git-ignored. The markdown in `data/docs/` is the source of truth; rebuild the index any time with `python -m rag.ingestion`. Re-run it after editing any document.

---

## 📂 Project Directory Structure

```
Langgraph-Customer-Support-Multi-Agent/
│
├── api/                           # FastAPI REST API Backend
│   ├── app.py                     # Main FastAPI application & lifecycle
│   ├── auth/                      # JWT authentication & security dependencies
│   │   ├── jwt_handler.py
│   │   └── dependencies.py
│   ├── routers/                   # Modular API routers
│   │   ├── auth.py                # Login, registration, profile
│   │   ├── orders.py              # Order tracking & management
│   │   ├── payments.py            # Payment history & receipts
│   │   ├── refunds.py             # Refund request handling
│   │   ├── restaurants.py         # Restaurant info & menus
│   │   ├── support.py             # Ticket creation & status
│   │   └── chat.py                # Main LangGraph AI endpoint
│   └── schemas/                   # Pydantic validation schemas
│       └── schemas.py
│
├── agents/                        # Specialized LangGraph Agents & Guards
│   ├── sentiment_agent.py         # Rule-based sentiment → tone guidance for other agents
│   ├── intent_agent.py            # Food delivery intent classification (fast LLM)
│   ├── order_agent.py             # Order tracking & delivery issues (reads live order DB)
│   ├── payment_agent.py           # Billing, invoices & duplicate charges
│   ├── refund_agent.py            # Refunds: amount from policy engine, wording from RAG
│   ├── restaurant_agent.py        # Food quality, hygiene & restaurant issues
│   ├── delivery_partner_agent.py  # Delivery partner conduct & safety issues
│   ├── account_app_agent.py       # Login, OTP, app bugs & profile changes
│   ├── coupon_offer_agent.py      # Promo codes, cashback & Pro/Gold benefits
│   ├── general_agent.py           # General questions & fallback (MMR retrieval + grounding)
│   ├── confidence_agent.py        # Multi-factor score evaluation & routing
│   ├── clarification_agent.py     # Targeted intent-aware clarification
│   ├── escalation_agent.py        # Ticket creation & SLA metadata
│   ├── grounding_guard.py         # Factual hallucination check
│   └── injection_guard.py         # Prompt injection sanitizer
│
├── core/                          # State & Graph Construction
│   ├── state.py                   # TypedDict SupportState with memory
│   └── graph.py                   # LangGraph StateGraph orchestration
│
├── database/                      # PostgreSQL Database Layer
│   ├── models.py                  # SQLAlchemy ORM models (7 tables)
│   ├── connection.py              # DB engine & session dependency
│   ├── seed.py                    # Demo user, orders & demo restaurant menus
│   └── seed_100_restaurants.py    # 90 more restaurants with menus
│
├── data/docs/                     # RAG Knowledge Base (Markdown) — folder name = chunk category
│   ├── order_tracking/            # → order_agent
│   ├── payments/  billing/        # → payment_agent
│   ├── refunds/                   # → refund_agent
│   ├── restaurants/  food_safety/ # → restaurant_agent
│   ├── delivery_partner/          # → delivery_partner_agent
│   ├── account_app/  login/       # → account_app_agent
│   ├── coupons/  subscription/    # → coupon_offer_agent
│   └── general_support/           # → general_agent (which also searches every folder)
│
├── rag/                           # Vector Store & Embedding Pipeline
│   ├── retriever.py               # ChromaDB retrievers + get_rag_context() used by every agent
│   └── ingestion.py               # Document parsing & chunk ingestion
│
├── workers/                       # Redis Background Workers
│   ├── ticket_worker.py           # SLA calculation & ticket processing
│   └── notification_worker.py     # Customer event notifications
│
├── evaluation/                    # Benchmarking & Testing Suite
│   ├── eval_dataset.json          # Labeled benchmark test cases
│   └── evaluate.py                # Intent, routing & injection benchmarks
│
├── frontend/                      # Web UI
│   ├── index.html                 # Modern dashboard layout
│   ├── style.css                  # Dark glassmorphism styling
│   └── app.js                     # Real-time chat & API client
│
├── Dockerfile                     # Container definition
├── docker-compose.yml             # PostgreSQL + Redis + FastAPI + Worker
├── requirements.txt               # Production dependencies
└── .env.example                   # Environment variable template
```

---

## 🚀 Quickstart & Setup Guide

### 1. Clone & Setup Virtual Environment
```bash
git clone <your-repo-url>
cd Langgraph-Customer-Support-Multi-Agent
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Configure Environment Variables
```bash
cp .env.example .env
# Edit .env and enter your GROQ_API_KEY
```

### 3. Ingest Knowledge Base into ChromaDB
Run from the project root as a module (so `config` is importable):
```bash
python -m rag.ingestion
```

### 4. Seed the Demo Database (SQLite by default)
```bash
python -m database.seed                  # demo user, orders, 3 demo restaurants with menus
python -m database.seed_100_restaurants  # 90 more restaurants with menus (93 total)
```
> **Windows:** if you see a `UnicodeEncodeError` from emoji output, set UTF-8 first: `set PYTHONUTF8=1` (cmd) or `$env:PYTHONUTF8=1` (PowerShell).

### 5. Run the Application

#### Option A: Run via Docker Compose (Recommended)
```bash
docker-compose up --build
```

#### Option B: Run Locally
```bash
# Terminal 1: FastAPI API
uvicorn api.app:app --host 0.0.0.0 --port 8000 --reload

# Terminal 2: Redis Background Worker
python workers/ticket_worker.py
```

Open your browser at **`http://localhost:8000/docs`** for the Swagger UI and open `frontend/index.html` to access the chat dashboard!

---

## 🧪 Evaluation & Benchmarks

Run the automated evaluation suite against the multi-agent graph:
```bash
python evaluation/evaluate.py
```
**Evaluates:**
- `Intent Classification Accuracy`
- `Confidence Routing Accuracy`
- `Prompt Injection Defense Rate`
- `Groundedness vs Hallucination Rate`
