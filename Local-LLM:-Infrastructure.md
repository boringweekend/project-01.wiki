* ✔ **AKS (Azure Kubernetes Service)** — using free credits
* ✔ **Azure Container Registry (ACR)** (optional – can be replaced)

Everything else will be **open-source**

# 🔒 Authentication / RBAC / Security

This section details the recommended open-source solution for managing user authentication, authorization, and security within the application ecosystem.

---

## Keycloak

Keycloak is an open-source identity and access management solution that provides robust security features.

* **Core Functionality:**
    * **User Management:** Centralized system for registering, managing, and provisioning user accounts.
    * **SSO (Single Sign-On):** Allows users to log in once to access all integrated applications.
    * **2FA (Two-Factor Authentication):** Provides an additional layer of security beyond simple passwords.
* **RBAC (Role-Based Access Control):** Keycloak allows for defining granular roles to control what different user types can access and do within the application.
    * **Example Roles:** **Lawyer**, **Clerk**, **Partner**, **Paralegal**.
* **Deployment:** Highly recommended to deploy Keycloak within **AKS (Azure Kubernetes Service)** for high availability, scalability, and managed security operations.

---

# 🚀 CI/CD (Continuous Integration / Continuous Deployment)

This section outlines open-source tools for automating the build, testing, and deployment processes, essential for a modern legal tech stack.

---

## 1. GitHub Actions (Free)

* **Description:** A flexible, event-driven CI/CD platform built directly into GitHub.
* **Key Feature:** **Free** for public repositories and provides a generous allowance for private repositories.
* **Use Case:** Excellent for simple CI/CD pipelines, integrating testing, and managing code merges.

---

## 2. ArgoCD (Excellent Choice)

* **Paradigm:** Implements the **GitOps** methodology.
* **Key Function:** Continuously monitors your Git repository (the source of truth) and automatically ensures the state of your application in the cluster matches the state defined in Git.
* **Use Case:** Provides **Auto-deployment to AKS (Azure Kubernetes Service)**, making sure your applications are updated reliably and transparently.

---

## 3. Argo Workflows

* **Description:** A cloud-native workflow engine for orchestrating parallel jobs on Kubernetes.
* **Key Use Case:** Highly **useful for document ingestion jobs** and other complex, non-CI/CD tasks like:
    * Running long-running OCR processing.
    * Executing data conversion pipelines.
    * Managing the large-scale vector indexing of legal documents.