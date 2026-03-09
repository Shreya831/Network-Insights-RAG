# Network Insights with RAG

This project demonstrates how to analyze **complex networks** and build a **question-answering system** using **Retrieval-Augmented Generation (RAG)**. 

Users can ask natural language questions like:
- Which nodes are most central?
- How many communities exist?
- Which nodes belong to each community?

The system extracts **network metrics** (degree centrality, betweenness centrality, etc.), detects **communities**, and provides **interpretable answers** using a RAG pipeline.

---

## Features

- Network analysis with **NetworkX**  
- Community detection and node centrality calculations  
- Embedding of network information with **sentence-transformers**  
- Retrieval using **FAISS**  
- Answer generation using **Hugging Face BART model**  
- Optional interactive interface with **Gradio**

---

## Installation

```bash
# Clone repo
git clone https://github.com/<your-username>/Network-Insights-RAG.git
cd Network-Insights-RAG

# Install dependencies
pip install -r requirements.txt
