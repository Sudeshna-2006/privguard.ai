# 🔐 PrivGuard.AI — Privacy Compliance Assistant

An AI-powered legal assistant that helps users **analyze privacy policies, check compliance, and answer legal questions** using **Retrieval-Augmented Generation (RAG)** and **LLMs**.

---

# 🚀 Overview

PrivGuard.AI is designed to simplify understanding of **data privacy laws** such as:

* 🇮🇳 DPDP Act (India)
* 🇪🇺 GDPR (Europe)
* ⚖️ IT Act

The system retrieves relevant legal text and generates **context-aware, explainable responses**.

---

# 🧠 Key Features

### 💬 AI Legal Chatbot

* Ask questions about privacy laws
* Uses **RAG pipeline** for grounded answers
* Supports multiple explanation modes:

  * Simple
  * Student
  * Professional

---

### ✅ Compliance Checker

* Interactive questionnaire
* Calculates **compliance score (0–100)**
* Identifies violations with **law references**
* Provides **risk level (Low / Moderate / High)**

---

### 📄 Privacy Policy Analyzer

* Upload or paste policy text
* Detects:

  * Missing legal elements
  * Weak compliance areas
* Generates **policy score + risk assessment**

---

### 📚 Law Data Explorer

* Browse legal documents by:

  * DPDP
  * GDPR
  * IT Act
* Search using:

  * Keywords
  * Chunk numbers
* View structured legal chunks

---

# 🏗️ Architecture

User Query
→ Retrieve relevant legal chunks (TF-IDF + cosine similarity)
→ Inject context into prompt
→ Generate answer using Gemini LLM
→ Display answer + sources + confidence

---

# ⚙️ Tech Stack

### Programming

* Python

### AI / NLP

* Retrieval-Augmented Generation (RAG)
* TF-IDF Vectorization
* Cosine Similarity
* Google Gemini API

### Data Processing

* BeautifulSoup (web scraping)
* PyPDF (PDF parsing)

### Frontend

* Streamlit

---

# 📂 Project Structure

```bash
privguard-ai/
│── app.py
│── data/
│── .env
│── requirements.txt
│── README.md
```

---

# 🔄 Workflow

## 1. Data Ingestion

* Fetch legal documents from:

  * URLs (live mode)
  * Local files

## 2. Text Processing

* Clean & extract text
* Split into chunks

## 3. Retrieval

* Convert chunks → TF-IDF vectors
* Find most relevant chunks using cosine similarity

## 4. Generation

* Pass retrieved context to Gemini LLM
* Generate structured answer

## 5. Output

* Answer
* Confidence score
* Source chunks

---

# ▶️ Installation

```bash
git clone https://github.com/your-username/privguard-ai.git
cd privguard-ai
pip install -r requirements.txt
```

---

# 🔑 Setup API Key

Create a `.env` file:

```env
GEMINI_API_KEY=your_api_key_here
```

---

# ▶️ Run

```bash
streamlit run app.py
```

---

# 💡 Example Use Cases

* Check if your app complies with DPDP or GDPR
* Analyze a company’s privacy policy
* Understand legal rights in simple language
* Explore legal documents interactively

---

# 📊 Key Concepts Demonstrated

* Retrieval-Augmented Generation (RAG)
* Semantic search
* LLM-based reasoning
* Explainable AI (source attribution)
* Legal domain NLP

---

# 🚧 Future Improvements

* Add vector databases (FAISS / Pinecone)
* Improve retrieval accuracy
* Add multi-document comparison
* Deploy as web application

---

# 👩‍💻 Contributors

* **Tejaswini ** — Core development, RAG pipeline, UI
* **sudeshna** — (Add contribution: UI / logic / data / testing)

---

# 💼 Resume Value

This project demonstrates:

* End-to-end RAG system development
* Integration of LLMs with real-world domain (Legal Tech)
* Building explainable AI systems
* Full-stack application development using Streamlit

---

# 📜 License

This project is for educational and demonstration purposes.
