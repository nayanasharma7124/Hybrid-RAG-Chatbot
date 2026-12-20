# 🤖 Hybrid RAG Chatbot

## 📌 Project Description

This project implements a Hybrid Retrieval-Augmented Generation (RAG) chatbot that combines document-based information retrieval with Large Language Models (LLMs) to generate accurate and context-aware responses.

The chatbot retrieves relevant information from uploaded PDF documents using vector embeddings and similarity search, while also leveraging the LLM's general knowledge to answer queries beyond the uploaded documents.

---

## ✨ Features

- Upload and process multiple PDF documents
- Extract and split documents into smaller text chunks
- Generate vector embeddings for document content
- Store and retrieve embeddings using FAISS vector database
- Semantic similarity search for relevant information retrieval
- Context-aware response generation using LLMs
- Hybrid approach combining document-based RAG and general LLM responses
- Reduced hallucinations through context-based retrieval

---

## 📸 Screenshots

### 📄 Document Upload
![Document Upload](<img width="1144" height="425" alt="image" src="https://github.com/user-attachments/assets/3096afb0-2509-410e-903b-b2ecf83ca3ca" />
)


### 🤖 Chatbot Response
![Chatbot Response](<img width="1207" height="438" alt="image" src="https://github.com/user-attachments/assets/5f470683-de7b-484f-99ec-19f8c5d09566" />
)

---

## 🛠️ Tech Stack

- Python
- LangChain
- Groq API
- FAISS Vector Database
- Hugging Face
- Embedding Models
- PyPDF
- Google Colab

---

## 📊 Project Workflow

1. Upload multiple PDF documents.
2. Extract text from the uploaded documents.
3. Split extracted text into smaller chunks.
4. Generate vector embeddings for each chunk.
5. Store embeddings and metadata in FAISS.
6. Convert user queries into vector embeddings.
7. Retrieve relevant document chunks using similarity search.
8. Pass retrieved context and user queries to the LLM.
9. Generate context-aware responses.
10. Handle general queries using the LLM when document retrieval is not required.

---

## 📈 Results

Successfully developed a Hybrid RAG chatbot capable of retrieving relevant information from multiple PDF documents and generating context-aware responses. The system also supports general knowledge-based conversations through an LLM.

---

## ⚙️ Installation & Setup

```bash
git clone https://github.com/nayanasharma7124/Hybrid-RAG-Chatbot.git

cd Hybrid-RAG-Chatbot

pip install -r requirements.txt
```

Configure your Groq API key before running the application.

