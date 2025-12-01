# PDF & Document Intelligence Bot (Chat with Your Documents)

### 🚀 Overview
A document intelligence system that enables teams to upload PDFs and instantly ask questions, extract insights, and generate summaries.  
Ideal for HR, legal, finance, product operations, and compliance teams.

### 💡 Key Features
- Upload multiple PDFs / DOCX / TXT files
- Ask questions and get answers with source citations
- Generate summaries & topic-based insights
- Export full Q&A history as PDF or email

### 🧠 Tech Stack
| Layer | Technology |
|-------|------------|
| Backend | FastAPI |
| LLM | GPT / Claude |
| Vector DB | FAISS |
| Embeddings | OpenAI / SBERT |
| Deployment | AWS + Docker |

### 🏗 Architecture
```
FastAPI → Document Preprocessor → Embedding Engine → FAISS Vector DB
          ↓
GPT/Claude for Summary + Q&A
          ↓
AWS Deployment with Docker
```

### 📂 Project Structure
```
document-intelligence-bot/
┣ app/
┃ ┣ routers/
┃ ┣ services/
┃ ┣ utils/
┃ ┗ main.py
┣ data/
┣ Dockerfile
┣ requirements.txt
┗ README.md
```


### 📌 API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/upload/` | Upload documents |
| POST | `/ask/` | Ask question across all docs |
| GET | `/summary/` | Auto-generate document summary |

### 🚀 Deployment
```
docker build -t document-intelligence-bot .
docker run -p 8000:8000 document-intelligence-bot
```
---

### 🤝 Ideal Use Cases
- HR policy search
- Legal contract analysis
- Compliance & audit documents
- Product documentation search

### 📩 Contact
For custom integrations with CRMs or internal portals, feel free to connect.

