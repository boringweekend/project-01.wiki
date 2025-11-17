# 💾 Database Layer (Open-Source Alternative): PostgreSQL

PostgreSQL is a powerful, open-source object-relational database system known for its **robustness**, **extensibility**, and strong adherence to **SQL standards**.

---

## ☁️ Deployment Options

* **Azure PostgreSQL Flexible Server Free Tier:** A recommended choice for **development** and **testing** as it provides a fully managed service with a specific monthly allowance (e.g., 750 hours of Burstable B1MS instance, 32 GB storage) for free for 12 months with an Azure free account.
* **Self-Host on AKS (Azure Kubernetes Service):** Provides greater control and cost-optimization for production workloads, allowing you to manage and scale the database within a containerized environment.

---

## 🎯 Primary Use Cases

PostgreSQL is highly suitable for managing structured, mission-critical business data due to its **ACID compliance** (Atomicity, Consistency, Isolation, Durability) and reliability.

* **Case Management**
* **Client Records**
* **Billing**
* **Time Tracking**
* **Document Metadata** (e.g., file names, dates, permissions, and structured data about documents)

---

## ✨ Enabling Vector Search with pgvector (for RAG)

* **Extension:** Add the **`pgvector`** extension.
* **Function:** `pgvector` turns PostgreSQL into a **vector database** by allowing you to store, index, and query high-dimensional vectors (or **embeddings**) alongside your existing relational data.
* **RAG (Retrieval-Augmented Generation):** This is essential for RAG workflows, enabling **semantic search**. You can convert text chunks from your documents into vectors, store them, and then quickly find the most **semantically similar** document chunks to a user's query, providing context to an LLM for informed response generation.