# Similarity Search Using Vector Embeddings and Nearest Neighbor Techniques

## 📌 Project Overview

This project implements semantic similarity search using vector embeddings and nearest neighbor techniques. It converts text documents into numerical vector representations using Sentence Transformers and retrieves the most relevant documents based on cosine similarity.

The project demonstrates how AI-powered semantic search works in real-world applications such as recommendation systems, document retrieval, and Retrieval-Augmented Generation (RAG).

## 🎯 Objectives

- Generate vector embeddings from text documents.
- Implement nearest neighbor search using Scikit-learn.
- Perform cosine distance-based similarity search.
- Retrieve Top-K semantically similar documents.
- Understand the fundamentals of vector databases and semantic retrieval.

## 🛠️ Technologies Used

- Python
- Sentence Transformers
- Scikit-learn
- NumPy
- Cosine Similarity
- Nearest Neighbor Search

## ⚙️ Implementation Workflow

1. Prepare a collection of text documents.
2. Load the Sentence Transformer embedding model.
3. Convert documents into vector embeddings.
4. Build a nearest neighbor search model.
5. Convert the user query into an embedding.
6. Calculate similarity using cosine distance.
7. Retrieve and rank the Top-K most similar documents.

## 🧠 Model Used

**all-MiniLM-L6-v2**

This pretrained Sentence Transformer model generates dense vector embeddings that capture semantic information from text.

## 🔍 Similarity Search Technique

The project uses cosine distance to measure the similarity between query embeddings and document embeddings.

Cosine Similarity:

cosine_similarity(A, B) = (A · B) / (||A|| ||B||)

A higher cosine similarity score indicates greater directional similarity between vectors.

## 💻 Installation

```bash
pip install sentence-transformers scikit-learn numpy
```

## 🚀 Applications

- Semantic Search
- Document Retrieval
- Recommendation Systems
- AI-powered Search Engines
- Retrieval-Augmented Generation (RAG)

## 📚 Learning Outcomes

- Understanding vector embeddings
- Implementing similarity search
- Applying nearest neighbor algorithms
- Understanding cosine similarity
- Exploring semantic search applications

## 👩‍💻 Author

Anuksha K

M.Tech Data Science

