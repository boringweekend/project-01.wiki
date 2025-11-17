# 🗓️ 6-Week Sprint Plan: Legal Multi-Agent System

This plan outlines the 6-week development schedule, covering setup, core RAG implementation, multi-agent logic, and production readiness for the open-source legal tech stack.

---

## 🗺️ Role Mapping (Concise)

| Role | Key Ownership Area |
| :--- | :--- |
| **Person A** | **Orchestrator & Agents:** Routing logic, agent orchestration, conversation flow, intent classification. |
| **Person B** | **Microservices / Tools:** OCR, Contract/Case/Billing microservices, containerization, unit tests. |
| **Person C** | **Data & Infra:** Postgres, pgvector, OpenSearch, embeddings, storage, backups, k8s infra. |
> *(Each person owns their component but pairs for interface work. Rotate small tasks so everyone understands the full stack.)*

---

## 🚀 Sprint Breakdown

### 🎯 Sprint 0 — Day 0 (Kickoff, 1 Day)

| Goal/Completed | Task Ownership | Tasks |
| :--- | :--- | :--- |
| **Align scope, roles, and initial repo/CI.** ✅| Person A | Create **GitHub repo + wiki**. |
|✅ | Shared | Create **project board** (Backlog, Ready, In Progress, Review, Done). |
|Currently stuck here | Shared | Decide **tech stack and versions** (FastAPI, Python, Postgres, pgvector, OpenSearch, LangChain/LangGraph, Docker, Kubernetes, Helm). |
| | Shared | Create **branch naming & PR policy** (see PR checklist below). |
| **Deliverable:** Repo scaffold, board, roles assigned. | | |

---

### 🌟 Sprint 1 — Week 1: Minimal Working Pipeline (MVP Skeleton)

| Goal | Task Ownership | Tasks |
| :--- | :--- | :--- |
| **Prove core flow: orchestrator → microservice → DB.** | Person A | Scaffold orchestrator service (`FastAPI`/`Node`) with a `/query` endpoint. Implement routing stub calling a dummy agent. |
| | Person B | Build simple microservice "**doc-service**" (`/process` endpoint returning static JSON). **Containerize service** (Dockerfile). |
| | Person C | Spin up **Postgres** locally (docker-compose), create documents table, add basic schema. Write **DB migration script** (e.g., Alembic). |
| | Shared | Make basic **E2E test**: orchestrator $\to$ doc-service $\to$ doc-service writes to DB $\to$ orchestrator returns success. |
| **Deliverable:** E2E call works on dev machines. PRs merged for orchestrator, microservice, DB migrations. | | |

---

### 📄 Sprint 2 — Week 2: Core Services for Documents & OCR

| Goal | Task Ownership | Tasks |
| :--- | :--- | :--- |
| **Implement OCR service + parsing + store embeddings.** | Person B | Implement **OCR microservice** (`Tesseract` or alternative) with `/ocr` and `/extract-text`. Add unit tests for OCR edge cases. |
| | Person C | Add **pgvector** extension setup; design vector table (`id`, `doc_id`, `chunk_text`, `vector`, `metadata`). Implement **embedding ingestion script**. |
| | Person A | Update orchestrator to call **OCR** $\to$ **parser** $\to$ **embed store** for ingestion flows. |
| **Deliverable:** Upload a PDF, OCR returns text; chunks are embedded and stored in **Postgres/pgvector**. | | |

---

### 🔍 Sprint 3 — Week 3: Search & Specialist Agents

| Goal | Task Ownership | Tasks |
| :--- | :--- | :--- |
| **Implement search API and first specialist agent (Contract agent).** | Person C | Set up **OpenSearch** for keyword search; index metadata. Create a **Search microservice** that returns top N matching docs and vectors. |
| | Person B | Implement **Contract Agent microservice**: accepts question, performs **RAG** (calls search service, retrieves text, calls local LLM/mock), produces answer. Add structured output format. |
| | Person A | Extend orchestrator to route questions to **Contract Agent** when query type = contract (simple rule-based). |
| **Deliverable:** Orchestrator $\to$ Contract Agent returns coherent answer with sources for 3 test queries. | | |

---

### 🗣️ Sprint 4 — Week 4: RAG Improvements & Multi-Agent Flows

| Goal | Task Ownership | Tasks |
| :--- | :--- | :--- |
| **Improve RAG, add more agents, and handle conversations.** | Person A | Add **conversation context handling/simple memory** (session-based). Implement more sophisticated **routing logic** (intent classifier or rules). |
| | Person B | Add **Billing Agent + Case Agent skeletons** (same API contract). Make microservices **robust** (error handling, timeouts). |
| | Person C | Improve embeddings (chunk overlap, vector size), tune search scoring, add metadata fields for **filtering by client/case**. |
| **Deliverable:** Demonstrate multi-agent flow (e.g., orchestrator forks to two agents and aggregates result). | | |

---

### 🔒 Sprint 5 — Week 5: CI/CD, Tests, Security Basics

| Goal | Task Ownership | Tasks |
| :--- | :--- | :--- |
| **Automate tests, add CI, container registry push, base k8s deployment.** | Shared | Create **GitHub Actions pipeline** (lint, tests, build Docker images, push to registry, run integration tests). |
| | Shared | Create **Helm chart or k8s manifests** for services and Postgres (use PersistentVolume). |
| | Shared | Implement **basic auth and API keys** between orchestrator and agents. |
| | Shared | Add **logging** (structured logs) and **metrics endpoints** (`/metrics` for Prometheus). |
| **Deliverable:** CI pipeline runs and deploys to a Minikube or Azure free cluster; smoke tests pass. | | |

---

### 📈 Sprint 6 — Week 6: Monitoring, Docs, Polish, Demo

| Goal | Task Ownership | Tasks |
| :--- | :--- | :--- |
| **Productionize basics, finalize docs and handover.** | Person C | Add **backups for Postgres**, retention policy for vectors, and storage lifecycle for Azure Blob. |
| | Person B | **Harden microservices**: retries, circuit breakers, timeouts, request validation. |
| | Person A | Add **observability dashboards** (Grafana) and **alerting rules** (Prometheus) for high latency, error rates. |
| | Shared | Finalize **README, architecture diagram, runbook, demo script**. Do a full E2E demo with 5 test cases. |
| **Deliverable:** Demo success, runbook exists, issues backlog created. | | |

---

## 🏃 Ongoing Tasks (Throughout Project)

* Daily/alternate-day **standups** (15 min), weekly demo + planning (30–60 min).
* **Code reviews**: at least one reviewer per PR.
* Maintain **backlog grooming**—break big tasks into <2-day tickets.
* **Security review** before public release (credentials, secrets in vault, HTTPS).

---

## 📏 Standards & Templates

### PR Checklist (Add to Repo)

* Title: `[feature|fix|ci|docs] short description`
* Linked issue or task ID.
* Tests added/updated.
* Docs updated (README or wiki) for any public API change.
* Security check (no secrets).
* One approving review from non-author.
* CI green.

### API Contract Template (Use for Orchestrator ↔ Agent)

Make every agent service follow this minimal contract to simplify orchestration.

**Request: `POST /agent/query`**

```json
{
  "session_id": "uuid",
  "query": "string",
  "metadata": { "client_id": "123", "case_id": "456" },
  "max_tokens": 512
}


Response 200
{
  "answer": "string",
  "extracted_data": { /* optional structured outputs */ },
  "sources": [{"type":"doc","id":"uuid","score":0.92}],
  "debug": { "elapsed_ms": 120 }
}
```

## ✅ Acceptance Criteria (Example)

* All core services run successfully using **`docker-compose` locally** and via **k8s manifests** in the deployed environment.
* The Orchestrator can handle **5 concurrent requests** with no errors in the test harness.
* Documents ingested must produce embeddings and be retrievable with **RAG**, showing correct and verifiable source links.
* **CI runs on PRs**, with unit tests maintaining **$\ge 80\%$ coverage** for critical business logic.
* **Basic authentication** is enforced between services, and **HTTPS** is implemented in the deployed environment.

---

## 🚨 Risks & Mitigations

| Risk | Mitigation Strategy |
| :--- | :--- |
| **Model costs / local models** | Use **open models** that run locally (quantized LLMs) or **mock responses** in dev/test environments. |
| **Integration complexity** | Define interfaces early (API contracts) and conduct **short E2E sprints** (e.g., Sprint 1). |
| **Data privacy** | Ensure **PII handling rules** are followed; implement **encryption at rest**; use **private storage** (Azure Blob). |
| **Performance of RAG** | Focus on optimizing **chunking strategy**, implementing **caching**, and tuning **vector search** parameters. |

---

## 🚀 Final Checklist (First 2 Weeks Immediate)

This list represents the high-priority, foundational tasks that must be completed by the end of Sprint 1.

* Create repo & project board.
* Agree stack & versions.
* Scaffold orchestrator, one microservice, and Postgres.
* Prove **E2E on local machine**.
* Merge initial PRs and create a development branch for integration.