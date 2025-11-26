# 🚀 Personalised RAG Chatbot Agent using n8n & Pinecone

This repository contains a **Retrieval-Augmented Generation (RAG) based AI Chatbot Agent** built entirely using **n8n workflow automation**. The system provides personalised, context-aware responses by storing document embeddings in a **Pinecone vector database**, and retrieving relevant chunks dynamically during conversations.

---

## 🧠 What This Project Does

✔️ Uploads and processes your documents
✔️ Generates text embeddings
✔️ Stores them in **Pinecone** for fast vector search
✔️ Uses n8n workflows to handle retrieval + generation
✔️ Produces accurate, personalised replies using RAG
✔️ Acts as a chatbot that remembers and adapts to your data

---

## 🏗️ Architecture Overview

```
User Query → n8n Workflow → Pinecone Vector Search
           → Retrieve Relevant Context → LLM Response
```

### Key Components:

* **n8n Workflow**

  * Handles ingestion, embedding, upsert, and query generation.
  * Orchestrates the RAG pipeline end-to-end.

* **Pinecone Vector Database**

  * Stores embeddings from uploaded documents.
  * Enables fast semantic search for context retrieval.

* **LLM (OpenAI / Any API)**

  * Generates final personalised output using retrieved context.

---

## 🛠️ Tech Stack

| Component                | Description                          |
| ------------------------ | ------------------------------------ |
| **n8n**                  | Workflow automation for RAG pipeline |
| **Pinecone**             | Vector database for embeddings       |
| **OpenAI / LLM API**     | Generates responses                  |
| **Text Embedding Model** | Converts document text → vectors     |
| **Webhook / Chat UI**    | User interaction layer               |

---

## 📁 Features

* 🔹 **Document Ingestion Workflow**
  Automatically splits text, generates embeddings, and stores vectors in Pinecone.

* 🔹 **Semantic Search Retrieval**
  Fetches most relevant chunks based on user query.

* 🔹 **Dynamic Prompt Construction**
  Injects retrieved context into the final LLM prompt.

* 🔹 **Agent-style Chat Behaviour**
  Can be extended into tools, memory, and long-term conversation.

* 🔹 **Fully Low-Code / No-Code**
  100% built inside n8n without manual backend code.

---

## 📚 Folder Structure

```
📦 personalised-rag-chatbot/
 ┣ 📂 workflows/
 ┃ ┣ ingestion-workflow.json
 ┃ ┗ rag-chat-workflow.json
 ┣ 📂 sample-data/
 ┣ README.md
```

---

## ⚙️ Setup Instructions

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/personalised-rag-chatbot.git
```

### 2️⃣ Install n8n (if not installed)

```bash
npm install -g n8n
```

### 3️⃣ Create Environment Variables

Add to your `.env` or n8n credentials:

```
PINECONE_API_KEY=your_key
PINECONE_ENVIRONMENT=your_environment
PINECONE_INDEX=your_index_name
OPENAI_API_KEY=your_llm_key
```

### 4️⃣ Import Workflows

Go to **n8n → Workflows → Import** and upload:

* `ingestion-workflow.json`
* `rag-chat-workflow.json`

### 5️⃣ Start n8n

```bash
n8n start
```

---

## 💬 How It Works

1. **Upload File / Add Text**
2. n8n → Splits into chunks
3. Generates **embeddings**
4. Pinecone → Stores vectors
5. User sends query
6. n8n retrieves the top-k matches
7. Builds prompt → Sends to LLM
8. Chatbot returns personalised answer

---

## 🧩 Example Workflow Diagram

```
[Trigger] → [Preprocess Text] → [Embedding Model]
      → [Pinecone Upsert] → [Wait for Query]
      → [Pinecone Query] → [LLM Generation] → [Response]
```

---

## 🔮 Future Enhancements

* 🔧 Add user-specific memory storage
* 🎤 Integrate speech-to-text / audio agent
* 📊 Add analytics dashboard inside n8n
* 🤖 Extend into multi-agent system
* 💾 Local vector DB alternative (Qdrant / Chroma)

---


Just tell me!
