<html>
<body>
<!--StartFragment--><h1 data-start="305" data-end="370">Project Manager: Izzlan</h1>
<!--StartFragment--><h1 data-start="305" data-end="370">🧩 Team Delegation Plan for the Law Firm Chatbot (Internal LLM)</h1>
<p data-start="372" data-end="576">This document describes the team roles, responsibilities, and development workflow for the internal <strong data-start="472" data-end="497">Legal Chatbot Project</strong> built using <strong data-start="510" data-end="554">Ollama + LangChain + FastAPI + Streamlit</strong> on <strong data-start="558" data-end="575">AWS Free Tier</strong>.</p>
<hr data-start="578" data-end="581">
<h2 data-start="583" data-end="606">🏗️ Project Overview</h2>
<p data-start="608" data-end="835">The chatbot helps the law firm’s staff and lawyers interact with internal documents (contracts, legal acts, case summaries) via natural language.<br data-start="753" data-end="756">
It runs locally or on AWS EC2 with full data privacy and no external API calls.</p>
<p data-start="837" data-end="857"><strong data-start="837" data-end="857">Core Components:</strong></p>
<ul data-start="858" data-end="1124">
<li data-start="858" data-end="911">
<p data-start="860" data-end="911">🧠 <strong data-start="863" data-end="873">Ollama</strong> – Local LLM runtime (LLaMA 3 / Phi-3)</p>
</li>
<li data-start="912" data-end="964">
<p data-start="914" data-end="964">⚙️ <strong data-start="917" data-end="928">FastAPI</strong> – Backend API and RAG orchestration</p>
</li>
<li data-start="965" data-end="1031">
<p data-start="967" data-end="1031">🔗 <strong data-start="970" data-end="992">LangChain + Chroma</strong> – Retrieval-Augmented Generation (RAG)</p>
</li>
<li data-start="1032" data-end="1077">
<p data-start="1034" data-end="1077">💬 <strong data-start="1037" data-end="1050">Streamlit</strong> – Web-based chat interface</p>
</li>
<li data-start="1078" data-end="1124">
<p data-start="1080" data-end="1124">☁️ <strong data-start="1083" data-end="1106">AWS EC2 (Free Tier)</strong> – Deployment host</p>
</li>
</ul>
<hr data-start="1126" data-end="1129">


## 👥 Team Roles & Responsibilities

| Role | Name / Alias | Primary Focus | Deliverables |
|------|---------------|----------------|---------------|
| Infrastructure & Deployment Engineer | Zamir | Set up AWS EC2, install Ollama, configure network and deployment environment. | Running EC2 instance with Ollama and accessible ports. |
| Backend & LLM Integration Engineer| Izzlan | Build FastAPI + LangChain backend, connect to Ollama, and manage vector database (Chroma). | Functional `/chat` API with RAG pipeline integrated. |
| Data  & Frontend | Raziq | Develop Streamlit chat interface and prepare legal documents for embeddings. | Chat UI connected to backend and embedded legal data. |


<hr data-start="1126" data-end="1129">
<h1> Execution Order </h1>

> 🅰️ **Person A → 🅱️ Person B → 🅲 Person C**

| Step | Owner | Dependency | Description |
|------|--------|-------------|--------------|
| 1️⃣ | Zamir | — | Set up AWS EC2, Ollama, networking, and base environment. |
| 2️⃣ | Izzlan | Zamir | Build backend API with FastAPI, LangChain, Chroma, and connect to Ollama. |
| 3️⃣ | Raziq | Izzlan | Build Streamlit UI, prepare legal data, test chatbot, and refine prompts. |


---
# Delegation for a 3-Person Team

Below is a recommended division of responsibilities for a three-member team, including areas of overlap and coordination.

---

## Person A — Orchestrator / Agent Coordination
- Develop the orchestrator agent (using LangGraph or similar frameworks).
- Define routing logic for determining which agent handles each query type or domain.
- Implement high-level controller logic and glue code.
- Maintain the GitHub repository for the orchestrator component.

---

## Person B — Microservices (Tools Layer)
- Build microservices such as OCR, billing, contract analysis, and other domain-specific tools.
- Implement APIs for each service using FastAPI or similar frameworks.
- Handle containerisation and deployment of all microservices.
- Maintain the GitHub repositories for the tools and services layer.

---

## Person C — Data Layer & Integration
- Design and implement the PostgreSQL database schema.
- Configure and manage the OpenSearch cluster and indexing workflow.
- Handle vector embeddings storage with pgvector and related retrieval operations.
- Integrate Azure Blob Storage or another object store for unstructured documents.
- Maintain the GitHub repository for the data and storage components.

---

## 🔄 Shared / Overlapping Tasks

### Person A — Shared Responsibilities
- Define the communication protocol between the orchestrator and agents.
- Work with Person B on defining the microservice API structures.
- Collaborate with Person C to enable efficient data querying from the orchestrator.
- Contribute to the design of the RAG (Retrieval-Augmented Generation) pipeline.

### Person B — Shared Responsibilities
- Collaborate with Person A to finalize API contracts and service interaction logic.
- Work with Person C to define data requirements for microservices.
- Define service-level contracts, including data format, latency expectations, and throughput.
- Participate in the overall RAG pipeline design.

### Person C — Shared Responsibilities
- Coordinate with Person A to ensure smooth data access from the orchestrator.
- Collaborate with Person B to define schemas and data needs for microservices.
- Contribute to the design and optimisation of the RAG pipeline for contract analysis and knowledge retrieval.


