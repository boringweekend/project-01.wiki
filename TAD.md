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
```
---
## 2.2 Technology Stack

### Presentation Layer
- **Technology:** Open WebUI / Gradio (optional)
- **Responsibilities:**
  - Prompt input and response visualization
  - Basic session interaction
  - Model testing and demo interface

### Application Layer
- **Technology:** vLLM (or equivalent LLM inference engine)
- **Responsibilities:**
  - Model loading and inference
  - OpenAI-compatible API exposure (`/v1`)
  - GPU utilization and batching

### Data Layer
- **Technology:** Optional Vector Database (e.g., Chroma, FAISS)
- **Responsibilities:**
  - Embedding storage
  - Retrieval-Augmented Generation (RAG)
  - Domain-specific context injection

---

## 3. Hardware & Infrastructure (Physical Layer)

The platform is hosted on a single physical workstation optimized for local LLM inference.

---

### 3.1 Compute Resources

```mermaid
classDiagram
    class Workstation {
        OS: Windows 10 + WSL2 (Ubuntu)
        CPU: Modern x86_64
        RAM: 16GB
        GPU: NVIDIA RTX 5060 TI 16GB VRAM
        Storage: NVMe SSD
    }
```
---
### 3.2 Base Environment

- Windows Subsystem for Linux (**WSL2**)
- Ubuntu (default WSL distribution)
- NVIDIA CUDA drivers for WSL
- Docker Desktop with WSL2 backend

GPU access is validated using:

```bash
nvidia-smi
```

---
## 4. Container & Runtime Architecture

All runtime services are containerized using **Docker** to ensure portability, isolation, and reproducibility.

---

### 4.1 Container Architecture Diagram

```mermaid
flowchart TB
    Docker[Docker Engine<br/>WSL2]

    subgraph Containers
        LLM[vLLM Container<br/>--gpus all]
        UI[Web UI Container]
        VDB[Vector DB Container]
    end

    Docker --> LLM
    Docker --> UI
    Docker --> VDB

    UI --> LLM
    LLM --> VDB
```
* Containers may be orchestrated using Docker Compose
* GPU access enabled using --gpus all
* LLM API exposed on port 8000

---
## 5. Network Topology & Security

The system is designed with a **private-by-default** networking model to ensure secure access and controlled exposure of services.

---

### 5.1 Secure Access Architecture

```mermaid
flowchart LR
    Local[Local Machine]
    Remote[Remote Collaborator]

    Tail[Tailscale Mesh VPN]
    API[LLM API :8000]

    Local --> API
    Remote --> Tail --> API
```