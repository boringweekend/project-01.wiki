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

---

# 💻 Front-End UI (Open Source Options)

This section lists popular open-source frameworks for building the user interface of the legal application.

---

## Primary Frameworks

These frameworks are commonly used for building modern, performant, and scalable web applications.

* **Next.js:** A **React framework** that enables server-side rendering (SSR) and static site generation (SSG). Excellent for complex, SEO-sensitive applications.
* **React:** A flexible JavaScript library for building user interfaces, focusing on component-based development.
* **Vue.js (Vue):** A progressive framework that is often praised for its ease of use and gentle learning curve.
* **Svelte:** A compiler that shifts work away from the browser and into a compile step, resulting in very fast, lightweight applications.

---

## ☁️ Deployment Option

* **Use Nginx Ingress Controller in AKS for routing:** For deploying the front-end application (and routing traffic to the API/Orchestration layer) within **AKS (Azure Kubernetes Service)**, the **Nginx Ingress Controller** is the recommended open-source tool. It handles external access to the services in the cluster, providing load balancing, SSL termination, and name-based virtual hosting.

---

# ☁️ Azure Blob Storage (PAID)

This service is recommended as the **single managed cloud service** to utilize within an otherwise open-source stack.

---

## 🎯 Why Use Azure Blob Storage?

Azure Blob Storage is Microsoft's object storage solution for the cloud. It is highly optimized for storing massive amounts of unstructured data.

* **Highly Durable:** Offers industry-leading data durability (e.g., 99.999999999% durability).
* **Cost-Effective (Cheap):** Provides low-cost options, especially when using Cool or Archive tiers for less-frequently accessed data.
* **Perfect for Storing Unstructured Data:** It is the ideal, secure repository for all core document types in a legal setting.
* **Integrates Easily:** Access and management are straightforward via the **SDK** and can be implemented directly inside any container (pod) running in AKS.

---

## 📁 Recommended Data Storage

Use Blob Storage as the central, durable repository for all raw and processed unstructured legal data:

* **Contracts**
* **Case PDFs**
* **Court Submissions**
* **Evidence**
* **Audio Files**
* **Images**
* **Attachments**