
***
# RAG System Architecture Comparison

This document compares the two ingestion pipelines developed for the legal RAG system, specifically optimized for the **NVIDIA RTX 5060 Ti (Blackwell)** architecture.

---
🟢 Green = GPU components (RapidOCR ONNX, Ollama Embeddings)  
🟣 Pink = CPU components (Docling Converter, Tokenizer, Text Splitter)
***


## 1. Standard Pipeline (`ingest.py`)

This is the baseline stable architecture. It uses a hybrid approach where document conversion is handled by the CPU to ensure compatibility.

### Standard Flow Diagram
```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'fontSize':'16px'}}}%%
graph TB
    subgraph Ingestion1["Ingestion Phase(ingest.py)"]
        A1[PDF Documents]
        B1[Docling Converter<br/>CPU: Layout Analysis<br/>4 threads]
        C1[CPU: OCR Text Recognition<br/>4 threads]
        D1[Document Pages<br/>Text Extraction]
        E1[Tokenizer<br/>multilingual-e5-large]
        F1[Text Splitter<br/>1000 tokens, 200 overlap]
        G1[Document Chunks]
        H1[Ollama Embeddings<br/>GPU: mxbai-embed-large]
        I1[FAISS Vector DB]
        J1[index.faiss + index.pkl]
        
        A1 --> B1
        B1 --> C1
        C1 --> D1
        D1 --> E1
        E1 --> F1
        F1 --> G1
        G1 --> H1
        H1 --> I1
        I1 --> J1
    end
    
    subgraph Retrieval1["Retrieval & Generation (rag.py)"]
        K1[User Question]
        L1[Ollama Embeddings<br/>GPU: mxbai-embed-large]
        M1[Vector Search<br/>FAISS k=3]
        N1[Retrieved Chunks]
        O1[Prompt Builder<br/>Context + Question]
        P1[Ollama LLM<br/>GPU: phi3]
        Q1[Final Answer + Sources]
        
        K1 --> L1
        L1 --> M1
        M1 --> N1
        N1 --> O1
        K1 --> O1
        O1 --> P1
        P1 --> Q1
    end
    
    J1 -.->|Loads| M1
    
    style B1 fill:#f9f,stroke:#333,stroke-width:2px
    style C1 fill:#f9f,stroke:#333,stroke-width:2px
    style E1 fill:#f9f,stroke:#333,stroke-width:2px
    style F1 fill:#f9f,stroke:#333,stroke-width:2px
    style H1 fill:#00ff00,stroke:#333,stroke-width:4px
    style L1 fill:#00ff00,stroke:#333,stroke-width:4px
    style P1 fill:#00ff00,stroke:#333,stroke-width:4px
```

### Characteristics
*   **OCR Device**: **CPU** (4 threads).
*   **Stability**: Highest. Avoids all PyTorch/Blackwell compatibility issues.
*   **Performance**: Baseline speed (~153s per large PDF).

---

## 2. Optimized GPU-OCR Pipeline (`ingest2.py`)

This advanced architecture offloads the OCR (Text Recognition) task to the GPU using the **ONNX Runtime** backend, which supports the Blackwell architecture.

### Optimized Flow Diagram
```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'fontSize':'16px'}}}%%
graph TB
    subgraph Ingestion["Ingestion Phase(ingest2.py)"]
        A2[PDF Documents]
        B2[Docling Converter<br/>CPU: Layout Analysis]
        C2[RapidOCR Engine<br/>GPU: Text Recognition ONNX]
        D2[Document Pages<br/>Text Extraction]
        E2[Tokenizer<br/>multilingual-e5-large]
        F2[Text Splitter<br/>1000 tokens, 200 overlap]
        G2[Document Chunks]
        H2[Ollama Embeddings<br/>GPU: mxbai-embed-large]
        I2[FAISS Vector DB]
        J2[index.faiss + index.pkl]
        
        A2 --> B2
        B2 --> C2
        C2 --> D2
        D2 --> E2
        E2 --> F2
        F2 --> G2
        G2 --> H2
        H2 --> I2
        I2 --> J2
    end
    
    subgraph Retrieval["Retrieval & Generation (rag.py)"]
        K2[User Question]
        L2[Ollama Embeddings<br/>GPU: mxbai-embed-large]
        M2[Vector Search<br/>FAISS k=3]
        N2[Retrieved Chunks]
        O2[Prompt Builder<br/>Context + Question]
        P2[Ollama LLM<br/>GPU: phi3]
        Q2[Final Answer + Sources]
        
        K2 --> L2
        L2 --> M2
        M2 --> N2
        N2 --> O2
        K2 --> O2
        O2 --> P2
        P2 --> Q2
    end
    
    J2 -.->|Loads| M2
    
    style B2 fill:#f9f,stroke:#333,stroke-width:2px
    style C2 fill:#00ff00,stroke:#333,stroke-width:4px
    style H2 fill:#00ff00,stroke:#333,stroke-width:4px
    style E2 fill:#f9f,stroke:#333,stroke-width:2px
    style F2 fill:#f9f,stroke:#333,stroke-width:2px
    style L2 fill:#00ff00,stroke:#333,stroke-width:4px
    style P2 fill:#00ff00,stroke:#333,stroke-width:4px
```

### Characteristics
*   **OCR Device**: **GPU** (NVIDIA RTX 5060 Ti via ONNX).
*   **Stability**: High (uses ONNX instead of PyTorch for GPU tasks).
*   **Performance**: **~24% Faster** than standard (~116s per large PDF).
*   **GPU Utility**: Reaches **80-90%** during OCR phase.

---

## Comparison Summary

| Feature | `ingest.py` (Standard) | `ingest2.py` (Optimized) |
| :--- | :--- | :--- |
| **OCR Processing** | CPU | **GPU (ONNX)** |
| **Embeddings** | GPU (Ollama) | GPU (Ollama) |
| **LLM (rag.py)** | GPU (Ollama) | GPU (Ollama) |
| **Test Speed (1 PDF)** | ~153 seconds | **~116 seconds** |
| **Best For** | Maximum Stability | **Maximum Performance** |

## Vector Storage Detail (FAISS)

When the system saves the vector database to `vectorstore/db_faiss`, it creates two critical files that work in tandem:

### 1. `index.faiss` (The Search Engine)
*   **Role**: Binary vector index.
*   **Content**: High-dimensional mathematical "fingerprints" (embeddings) of your document chunks.
*   **Function**: Optimized for lightning-fast similarity searching. It identifies *which* chunks are relevant to your query but doesn't store the actual text.

### 2. `index.pkl` (The Knowledge Base)
*   **Role**: Metadata & Text storage (Python Pickle).
*   **Content**: The actual human-readable text, filenames, and page numbers.
*   **Function**: Acts as a lookup table. Once `index.faiss` finds the most relevant IDs, this file provides the corresponding text and source info to the LLM.

---

## How to Verify GPU Usage
1.  Open a terminal and run `nvidia-smi -l 1`.
2.  Run `python ingest2.py`.
3.  Watch for **GPU-Util** spikes during the "Processing PDFs" phase. This confirms the OCR is being offloaded to your card.
