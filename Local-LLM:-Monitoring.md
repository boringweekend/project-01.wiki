# 📊 Monitoring / Logging (Open-Source Stack)

This section outlines the powerful, integrated open-source tools for observing the health, performance, and operational status of the entire application and infrastructure stack.

---

## 1. Prometheus (Metrics)

* **Function:** A leading open-source system for **monitoring** and alerting.
* **Key Use:** Primarily used for collecting **time-series data (metrics)**. It scrapes numerical data points from configured targets (like application services, databases, and Kubernetes nodes).

---

## 2. Grafana (Dashboards)

* **Function:** The open-source platform for **analytics and visualization**.
* **Key Use:** Used to create rich, interactive **dashboards** that visualize the data collected by Prometheus (metrics) and Loki (logs), providing real-time operational insights.

---

## 3. Loki (Logging)

* **Function:** A horizontally scalable, highly available, multi-tenant **log aggregation** system inspired by Prometheus.
* **Key Use:** Designed for storing and querying **log data**. It allows operators to search log messages effectively without full-text indexing, making it cost-efficient.

---

## ☁️ Deployment

* **Integration:** These three tools—**Prometheus, Grafana, and Loki (the "PLG" stack)**—are designed to work together seamlessly.
* **Hosting:** The entire stack **Can be deployed inside AKS (Azure Kubernetes Service)**, leveraging Kubernetes operators for simple management and scalable operation.