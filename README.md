# 📄 PDF RAG AI Agent (`userPDF_AI_AGENT`)

An end-to-end Retrieval-Augmented Generation (RAG) AI assistant built with **n8n**, **Google Gemini**, **Supabase (`pgvector`)**, **PostgreSQL**, and a **Lovable** web frontend. Users can upload any PDF document and ask context-aware questions with session-isolated semantic search and persistent multi-turn conversation memory.

---

## 

https://github.com/user-attachments/assets/f737631e-ef00-430a-86b9-e87684a2faaa



🎥 Video Walkthrough & Why This Project Is Self-Hosted

<!-- Drag and drop your .mp4 screen recording directly below this line on GitHub -->


### Why a Video Demo Instead of a 24/7 Live Hosted URL?
- **Cost-Efficient, Zero-Subscription Architecture:** Rather than paying recurring monthly fees for cloud n8n hosting (`n8n Cloud`) or always-on VPS servers, this project is engineered to run completely free using **self-hosted Community n8n** (via Docker/WSL2), **free-tier Google Gemini API** (`gemini-embedding-001` + Gemini Chat), and **Supabase's free tier**.
- **Security & API Quota Protection:** Exposing local webhooks publicly 24/7 without paid authentication gateways or rate-limiting risks unauthorized API consumption against personal Gemini and Supabase quotas.
- **Full Reproducibility:** The complete end-to-end flow—PDF upload, vector embedding storage, and multi-turn RAG Q&A—is demonstrated in the walkthrough video above, and the exact workflow JSON and SQL schema are included in this repository so anyone can spin it up locally in minutes.

---

## 🏗️ System Architecture

![n8n Workflow Architecture](assets/workflow.jpeg)

The backend is orchestrated inside a single dual-webhook n8n workflow (`workflow/userPDF_AI_AGENT.json`):

### 1. PDF Ingestion Pipeline (`POST /webhook/upload-pdf`)
1. **Webhook (`POST /webhook/upload-pdf`):** Accepts a PDF file and `sessionId` from the frontend UI.
2. **Default Data Loader:** Extracts text from the uploaded PDF and splits it into searchable document chunks.
3. **Embeddings Google Gemini (`models/gemini-embedding-001`):** Converts each text chunk into a **768-dimensional** vector embedding.
4. **Supabase Vector Store:** Inserts the document text, vector embeddings, and `sessionId` metadata into the `documents` table in Supabase (`pgvector`), followed by **Respond to Webhook** confirming ingestion.

### 2. Conversational RAG Query Pipeline (`POST /webhook/rag-chat`)
1. **Webhook1 (`POST /webhook/rag-chat`):** Receives the user's question and active `sessionId` from the frontend.
2. **Edit Fields:** Normalizes and maps incoming payload fields (`chatInput`, `sessionId`) for downstream agent nodes.
3. **AI Agent:** Orchestrates reasoning, memory retrieval, and vector search:
   - **Chat Model (`Google Gemini Chat Model`):** Generates grounded, natural-language answers strictly from retrieved PDF context.
   - **Memory (`Postgres Chat Memory`):** Stores and retrieves prior messages per `sessionId` so follow-up questions maintain full conversational context.
   - **Tool (`Supabase Vector Store1` + `Embeddings Google Gemini1`):** Embeds the user's query using `models/gemini-embedding-001` and performs similarity search filtered by `sessionId` so each user only queries their own uploaded PDF.
4. **Respond to Webhook1:** Returns the final AI-generated answer back to the frontend interface.

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Workflow Orchestration** | n8n (Self-Hosted Community Edition) | Webhook routing, RAG pipeline orchestration, and tool calling |
| **LLM & Embeddings** | Google Gemini API (`gemini-embedding-001` & Gemini Chat) | 768-dim vector embeddings and grounded answer generation |
| **Vector Database** | Supabase (`pgvector`) | Storing and querying PDF chunk embeddings with `sessionId` filtering |
| **Conversation Memory** | PostgreSQL | Persistent multi-turn chat history keyed by `sessionId` |
| **Frontend Interface** | Lovable (React + Tailwind CSS) | Clean chat & PDF upload web UI |

---

## 📁 Repository Structure

```text
├── assets/
│   └── workflow.jpeg   # Screenshot of the complete n8n workflow canvas
├── sample-docs/
│   └── sample.pdf                  # Sample PDF file for testing ingestion and Q&A
├── workflow/
│   └── userPDF_AI_AGENT.json       # Exported n8n workflow (credentials stripped)
├── supabase_setup.sql              # SQL script to create the pgvector table & match function
└── README.md                       # Project documentation & video walkthrough
