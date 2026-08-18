# AI-Powered College Knowledge Assistant (RAG) - GLS University

This project is a localized, offline, privacy-centric, and cost-free Retrieval-Augmented Generation (RAG) assistant designed for **GLS University, Ahmedabad, India**. It allows students, faculty, and administrative staff to query official GLS University documents (e.g., academic rules, admission guidelines, placements, events) and receive accurate, non-hallucinated answers.

---

## 🚀 Key Project Commitments

1. **Fully Free & Local**: The application runs entirely on local consumer hardware.
2. **No Paid APIs**: Does not use OpenAI, Gemini, Claude, Pinecone, or other cloud/paid APIs.
3. **Local LLM**: Uses **Qwen3 4B** through **Ollama**.
4. **Local Embedding Model**: Uses **Qwen3-Embedding-0.6B**.
5. **Vector Store**: Uses **FAISS**.
6. **Data Privacy**: No private student data (marks, passwords, credentials) is ever ingested, processed, or collected.

---

## 📅 Current Phase: Phase 1 - Ingestion & Structure Setup

We are building this project incrementally. The project is currently in **Phase 1: Project Scaffolding and Ingestion Preparation**. 

At this stage:
- **No models are downloaded.**
- **No external APIs are called.**
- **No interactive Streamlit frontend is implemented.**
- The directory structure is prepared to organize documents into distinct domains.
- Document extraction libraries (`PyMuPDF`) and test suites (`pytest`) are configured.

---

## 📂 Project Structure

```text
gls-rag-assistant/
│
├── data/
│   ├── raw/                      # Raw incoming PDFs/documents categorised by domain
│   │   ├── academic/             # Academic calendars, rules, syllabus info
│   │   ├── student/              # Codes of conduct, handbook, extracurriculars
│   │   ├── admissions/           # Eligibility, fee structures, application details
│   │   ├── departments/          # Course lists, faculty directories
│   │   ├── placements/           # Placement statistics, guidelines, recruiter lists
│   │   ├── events/               # Event schedules, circulars
│   │   └── university/           # General university history, mission, leadership
│   │
│   ├── processed/                # Extracted and structured datasets
│   │   ├── text/                 # Plain text files extracted from raw documents
│   │   ├── chunks/               # Split chunks ready for embedding
│   │   └── metadata/             # Source mappings and manifest files
│   │
│   └── manifests/                # Manifest files tracking file versions & ingestion state
│
├── ingestion/                    # Code for parsing, cleaning, and chunking documents
├── rag/                          # Retrieval logic and LLM prompt templates
├── vectorstore/                  # Scripts for managing FAISS indices
├── backend/                      # Application backend and API endpoints (SQLite)
├── frontend/                     # Streamlit frontend scripts
├── analytics/                    # Query logging and usage stats code
├── evaluation/                   # RAG testing, retrieval accuracy metrics, ground-truth QA
├── tests/                        # Unit tests for the system
│
├── .gitignore                    # Local environment and cache exclusion configurations
├── README.md                     # Current documentation (this file)
└── requirements.txt              # Project dependencies for the ingestion phase
```

---

## 🛠️ Windows Setup & Environment Strategy

To run the application locally on Windows without interfering with system-wide Python installations:

### 1. Create a Python Virtual Environment
Open PowerShell inside the project directory and run:
```powershell
python -m venv .venv
```

### 2. Activate the Virtual Environment
```powershell
.venv\Scripts\Activate.ps1
```
*Note: If you receive a permission error regarding script execution, run PowerShell as Administrator and execute `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`.*

### 3. Upgrade Pip & Install Initial Dependencies
```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
```

---

## 🧪 Verifying the Initial Setup

To verify that your environment is configured correctly:

1. **Verify Python packages**:
   ```powershell
   pip list
   ```
   *Expected output: You should see `pymupdf` (imported as `fitz`), `python-dotenv`, and `pytest` in the installed package list.*

2. **Verify directories exist**:
   Ensure all directories specified in the structure are present.

---

## 🔒 Security & Privacy Notice
This assistant handles **only official, authorized, and public GLS University materials**. Do not place credentials, API keys, database files, or private student/faculty files inside directory trees tracked by Git. The `.gitignore` file is pre-configured to ignore all files under `data/raw` and `data/processed` to prevent accidental uploads.
