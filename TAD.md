# Technical Architecture Document (TAD)

**Project:** Self-Hosted LLM Collaboration Platform  
**Author:** [Insert Name / Organization]  
**Date:** 2025-12-30  
**Version:** 1.0

---

## 1. Executive Summary

This document describes the technical architecture for a **lean, secure, fully self-hosted Large Language Model (LLM) platform** designed for collaborative experimentation and testing in a legal-domain context.

The primary objectives are:
- Enable GPU-accelerated local LLM inference
- Support secure remote collaboration with a trusted partner
- Avoid cloud lock-in and Kubernetes complexity
- Maintain strong data privacy and compliance guarantees

The system runs entirely on a single high-performance workstation using **WSL2, Docker, and secure networking**.

---

## 2. Software Architecture (Logical Layer)

The system follows a **modular service-oriented architecture** centered around containerized LLM inference, optional UI components, and secure access tooling.

---

### 2.1 Logical Architecture Diagram

```mermaid
flowchart LR
    User1[Local User]
    User2[Remote Collaborator]

    UI[Web UI<br/>Open WebUI / Gradio]
    API[LLM Inference API<br/>vLLM / OpenAI-compatible]
    VDB[(Vector DB<br/>Optional RAG)]
    GPU[(NVIDIA GPU)]

    Tail[Tailscale / Tunnel]

    User1 --> UI
    User2 --> Tail --> UI
    UI --> API
    API --> VDB
    API --> GPU
