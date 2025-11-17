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