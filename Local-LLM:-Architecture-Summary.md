
# 🏛️ Architecture Summary: Legal Multi-Agent System

This summarizes the functional components and their relationship within the open-source legal multi-agent architecture.

---

## 🤖 Orchestrator Agent

* **Framework:** Built using **LangGraph** (or similar orchestration tool).
* **Core Function:** Acts as the central brain of the system, responsible for **agent routing**—deciding which of the specialist agents is best equipped to handle a specific user query.

---

## ⚖️ Specialist Legal Agents

These are purpose-built agents designed to handle domain-specific tasks and interact with the Tools Layer.

* Contract Agent
* Case Agent
* Billing Agent
* Client Agent
* Compliance Agent
* OCR Agent
* Time Tracking Agent
* Knowledge Base Agent (Utilizes the RAG/Search Microservice)

---

## 🔧 Tools Layer (Open-source Microservices in AKS)

This layer consists of microservices—containerized and deployed in **AKS (Azure Kubernetes Service)**—that provide the computational and transactional capabilities for the agents.

| Microservice | Primary Function |
| :--- | :--- |
| **PDF OCR Service** | Handles high-volume optical character recognition. |
| **Document Parser** | Extracts text and structure from various document formats. |
| **Billing Microservice** | Manages financial transactions and time records (FastAPI + Postgres). |
| **Case Management Microservice** | Manages case lifecycle and related structured data. |
| **Contract Analyzer** | Executes the complex **RAG pipeline** for semantic search and analysis. |
| **Search Microservice** | Provides fast, full-text, and vector search capabilities (using OpenSearch). |
| **Client Microservice** | Manages client profile data and communication history. |
| **Time Tracking Microservice** | Records and manages lawyer and staff billable hours. |

---

## 💾 Data Layer

The foundational data components supporting the entire system:

* **✔ PostgreSQL:** For structured, transactional data (Case Management, Billing, Time Tracking, etc.).
* **✔ OpenSearch:** For full-text search and built-in vector search for document retrieval.
* **✔ Azure Blob Storage:** The highly durable, single paid service for unstructured document storage (PDFs, images, evidence).
* **✔ Vector Embeddings:** Stored in the **`pgvector`** extension within PostgreSQL, supporting advanced RAG workflows.