# RAG System Architecture

This document explains how the legal RAG (Retrieval-Augmented Generation) system is structured, specifically highlighting the hybrid **CPU/GPU** processing designed for the **NVIDIA RTX 5060 Ti (Blackwell)** architecture.

## System Flow Diagram

```mermaid
graph TD
    subgraph "1. Ingestion Phase (ingest.py)"
        A[PDF Documents] -->|Multi-threaded CPU| B(Docling Converter)
        B -->|Text Extraction| C[Document Chunks]
        C -->|GPU Acceleration| D(Ollama: mxbai-embed-large)
        D -->|Vector Embeddings| E[(FAISS Vector DB)]
    end

    subgraph "2. Retrieval & Generation (rag.py)"
        F[User Question] -->|GPU Acceleration| G(Ollama: mxbai-embed-large)
        G -->|Query Vector| H{Vector Search}
        E -->|Similarity Match| H
        H -->|Relevant Context| I(Prompt Builder)
        F --> I
        I -->|Context + Question| J(Ollama: phi3 LLM)
        J -->|GPU Accelerated| K[Final Answer]
    end

    style B fill:#f9f,stroke:#333,stroke-width:2px
    style D fill:#00ff00,stroke:#333,stroke-width:4px
    style J fill:#00ff00,stroke:#333,stroke-width:4px
    style G fill:#00ff00,stroke:#333,stroke-width:4px
```

## Component Breakdown

### 1. Document Processing (Docling)
*   **Device**: **CPU** (Optimized with 4 threads)
*   **Reason**: Your **RTX 5060 Ti** uses the brand-new **Blackwell (sm_120)** architecture. Current stable PyTorch versions do not yet support this architecture for vision/layout models. Running on CPU prevents the "no kernel image" crash while keeping the system stable.
*   **Optimization**: We use `num_threads=4` and batching to ensure fast processing without freezing your computer.

### 2. Embedding Generation (Ollama)
*   **Device**: **GPU** (NVIDIA RTX 5060 Ti)
*   **Model**: `mxbai-embed-large`
*   **Reason**: Ollama's backend (`llama.cpp`) has better early support for Blackwell than PyTorch. By offloading the math-heavy embedding process to Ollama, we get full GPU acceleration.

### 3. Vector Database (FAISS)
*   **Storage**: Local Disk (`vectorstore/db_faiss`)
*   **Function**: Stores the mathematical "fingerprints" of your legal documents for lightning-fast searching.

### 4. Large Language Model (Ollama)
*   **Device**: **GPU** (NVIDIA RTX 5060 Ti)
*   **Model**: `phi3`
*   **Function**: Acts as the "brain" that reads the retrieved legal context and writes a human-like answer.

## Why this Hybrid Setup?
| Task | Component | Device | Benefit |
| :--- | :--- | :--- | :--- |
| **PDF Reading** | Docling | **CPU** | Stability (Avoids Blackwell/PyTorch crashes) |
| **Text Math** | Ollama | **GPU** | Speed (Accelerated by RTX 5060 Ti) |
| **Brain/LLM** | Ollama | **GPU** | Intelligence (Fast response times) |
