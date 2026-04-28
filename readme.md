# 🚀 Resume Screening System using RAG

A production-ready **Resume Screening & Job Matching System** built using **Retrieval-Augmented Generation (RAG)** principles.

This system processes resumes, stores them in a vector database, and performs **semantic + hybrid search** to match candidates with job descriptions.

---

## 📌 Features

* 📄 Resume ingestion (PDF)
* 🧠 Semantic search using embeddings
* 🗂 Vector database with persistent storage
* 🔍 Hybrid search (semantic + keyword)
* 📊 Candidate scoring (0–100 scale)
* 🧾 Metadata extraction (skills, experience, education)
* ⚡ Fast retrieval using vector similarity
* 🧪 Jupyter-based experimentation & analysis

---

## 🏗️ Project Architecture

```
                ┌──────────────────────┐
                │   Resume PDFs        │
                └─────────┬────────────┘
                          │
                          ▼
                ┌──────────────────────┐
                │  Text Extraction     │
                └─────────┬────────────┘
                          │
                          ▼
                ┌──────────────────────┐
                │   Chunking Engine    │
                └─────────┬────────────┘
                          │
                          ▼
                ┌──────────────────────┐
                │   Embedding Model    │
                │ (SentenceTransformers)
                └─────────┬────────────┘
                          │
                          ▼
                ┌──────────────────────┐
                │   Vector Database    │
                │     (ChromaDB)       │
                └─────────┬────────────┘
                          │
                          ▼
                ┌──────────────────────┐
                │   Job Matcher        │
                └─────────┬────────────┘
                          │
                          ▼
                ┌──────────────────────┐
                │   Ranked Candidates  │
                └──────────────────────┘
```

---

## 📂 Project Structure

```
.
├── data/
│   ├── resumes/              # Input resumes (PDF)
│   ├── job_descriptions/     # Sample job descriptions
├── src/
│   ├── resume_rag.py         # Resume processing & vector DB creation
│   ├── job_matcher.py        # Job matching engine
│   ├── utils.py              # Helper functions
│   ├── config.py             # Configuration settings
├── notebooks/
│   ├── analysis.ipynb        # Experimentation & evaluation
├── outputs/                  # Results
├── chroma_db/                # Vector DB (ignored in git)
├── requirements.txt
├── README.md
```

---

## ⚙️ Tech Stack

* Python
* ChromaDB (Vector Database)
* Sentence Transformers (Embeddings)
* PyMuPDF (PDF parsing)
* NumPy

---

## 🔄 How It Works

### 1️⃣ Resume Processing (`resume_rag.py`)

* Loads PDF resumes
* Extracts text using PyMuPDF
* Cleans and chunks text (400 words, 50 overlap)
* Extracts metadata:

  * Name
  * Skills
  * Experience
  * Education
* Generates embeddings
* Stores everything in ChromaDB

---

### 2️⃣ Job Matching (`job_matcher.py`)

* Accepts job description
* Extracts required skills & experience
* Converts JD into embedding
* Retrieves top-K similar resumes
* Applies hybrid scoring:

```
score = 
    (semantic_similarity * 0.6) +
    (skill_overlap * 0.3) +
    (experience_match * 0.1)
```

* Filters candidates based on must-have criteria

---

## 📊 Output Format

```json
{
  "job_description": "...",
  "top_matches": [
    {
      "candidate_name": "John Doe",
      "resume_path": "data/resumes/john_doe.pdf",
      "match_score": 92,
      "matched_skills": ["Python", "Machine Learning"],
      "relevant_excerpts": ["..."],
      "reasoning": "Strong match for ML experience"
    }
  ]
}
```

---

## 🚀 Getting Started

### 1. Clone Repository

```bash
git clone https://github.com/cnsg578/resume-rag-system.git
cd resume-rag-system
```

---

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 3. Add Resumes

Place PDF resumes inside:

```
data/resumes/
```

---

### 4. Build Vector Database

```bash
python src/resume_rag.py
```

---

### 5. Run Job Matcher

```bash
python src/job_matcher.py --jd "Looking for Python developer with 2+ years experience in ML and AWS"
```

---

## 📈 Evaluation Metrics

* Precision@K
* Recall@K
* Latency (query response time)

Experiments available in:

```
notebooks/analysis.ipynb
```

---

## ⚠️ Assumptions & Limitations

* Works best with clean, text-based resumes
* Skill extraction is keyword-based (can be improved)
* Experience estimation uses regex heuristics
* Does not yet use LLM for reasoning (future enhancement)

---

## 🔮 Future Improvements

* 🔥 Add LLM (GPT/HuggingFace) for reasoning generation
* 📊 Improve skill extraction using NLP/NER
* 🌐 Build FastAPI backend
* 🎯 Advanced ranking model
* 📱 UI dashboard for recruiters

---

## 🎥 Demo

(Attach demo video link here)

---

## 🙌 Author

**Kshitij Dhawane**

---

## ⭐ Acknowledgements

* Sentence Transformers
* ChromaDB
* Open-source ML community

---

## 📌 Conclusion

This project demonstrates:

* End-to-end RAG pipeline
* Semantic search system
* Real-world resume screening automation

It is designed to be scalable, modular, and production-ready.

---
