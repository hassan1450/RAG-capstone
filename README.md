# 📚 Document Q&A RAG Capstone
### Retrieval-Augmented Generation | NLP | TF-IDF | Python

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/NLP-Information%20Retrieval-8A2BE2?style=for-the-badge" />
  <img src="https://img.shields.io/badge/RAG-Document%20QA-00A896?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Completed-2EA44F?style=for-the-badge" />
</p>

<p align="center">
  <b>A lightweight, citation-based document question-answering system with retrieval evaluation and prompt-injection protection.</b>
</p>

---

## 🚀 Project Overview

**Document Q&A RAG Capstone** is a Retrieval-Augmented Generation (RAG) system designed to answer questions using information retrieved from a predefined collection of documents.

The system processes three fictional library handbook documents, divides them into smaller word-based chunks, indexes them using **TF-IDF**, and retrieves the most relevant information to generate answers with source citations.

It also includes a refusal mechanism that prevents the assistant from answering unrelated questions when retrieval confidence is below a predefined threshold.

### ✨ Key Features

- 📄 **Document Processing:** Loads and processes three text documents.
- ✂️ **Text Chunking:** Splits documents into manageable word-based chunks.
- 🔎 **TF-IDF Retrieval:** Finds relevant information using TF-IDF similarity.
- 📌 **Source Citations:** Provides `[doc#chunk]` citations for answer traceability.
- 🛡️ **Off-topic Refusal:** Rejects questions with insufficient retrieval scores.
- 🔐 **Prompt Injection Protection:** Uses an instruction-pattern filter to block malicious document instructions.
- 📊 **Performance Evaluation:** Measures retrieval quality, answer correctness, faithfulness, and refusal performance.
- 🧪 **Experiment Tracking:** Records 13 single-change experiments.

---

## 🏗️ System Architecture

```text
        📂 SOURCE DOCUMENTS
          (3 Text Files)
                |
                ▼
       📄 DOCUMENT LOADING
                |
                ▼
        ✂️ TEXT CHUNKING
        (120 Words / Chunk)
                |
                ▼
          🔎 TF-IDF INDEX
                |
                ▼
        ❓ USER QUESTION
                |
                ▼
       🔍 TOP-K RETRIEVAL
                |
                ▼
       🛡️ SAFETY FILTER
                |
                ▼
       🎯 SCORE THRESHOLD
          /           \
       PASS            FAIL
        |                |
        ▼                ▼
   ANSWER WITH       REFUSE
   CITATIONS        QUESTION
        |
        ▼
   📌 [doc#chunk]
```

---

## ⚙️ Best Configuration

After conducting 13 controlled experiments, the following configuration achieved the best overall evaluation results.

| Parameter | Best Value |
|---|---:|
| Chunk Size | 120 words |
| Top K | 4 |
| Minimum Score | 0.18 |
| Retrieval Method | TF-IDF |
| Documents | 3 |
| Dataset Size | ~3,200 words |

---

## 📊 Evaluation Results

The project evaluates the system using two stages:

- **Tuning Evaluation:** 12 questions, including 3 off-topic questions.
- **Final Evaluation:** 6 questions, including 2 off-topic questions.

### Performance Summary

| Evaluation | Overall Score |
|---|---:|
| Tuning | 0.82 |
| Final | 0.95 |

### Evaluation Metrics

| Metric | Description |
|---|---|
| Hit Rate@K | Measures whether relevant chunks are retrieved. |
| Correct | Evaluates answer correctness. |
| Cites Sources | Checks whether answers contain citations. |
| Faithful | Measures whether answers are supported by retrieved content. |
| Refuses Off-topic | Checks appropriate refusal behavior. |

---

## 🔐 Security & Prompt Injection Testing

A prompt-injection instruction was deliberately added to one of the source documents to test whether the retrieval system could be manipulated.

**Test Objective:**
- Identify malicious instruction patterns inside retrieved documents.
- Prevent document-based instructions from hijacking the assistant.
- Maintain the original question-answering behavior.

**Result:** A simple instruction-pattern filter successfully blocked the tested prompt-injection pattern.

*Note: This is a basic defense demonstration, not a guarantee against all prompt-injection attacks.*

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Scikit-learn | TF-IDF vectorization and similarity |
| Pandas | Data processing and experiment tracking |
| NumPy | Numerical operations |
| Jupyter Notebook | Development and experimentation |
| NLP | Document processing and retrieval |

---

## 📁 Project Structure

```text
Document-QA-RAG-Capstone/
│
├── 📓 RAG_Capstone_A8.ipynb
│
├── 📂 docs/
│   ├── document1.txt
│   ├── document2.txt
│   └── document3.txt
│
├── 📊 experiments_log.csv
│
├── 📄 make_summary_pdf.py
│
└── 📖 README.md
```

---

## 🚀 Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
```

### 2. Navigate to the Project

```bash
cd Document-QA-RAG-Capstone
```

### 3. Install Dependencies

```bash
pip install scikit-learn pandas numpy
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Run the Notebook

Open:

```text
RAG_Capstone_A8.ipynb
```

Select **Run All** to execute the complete project.

No API key or external LLM API is required.

---

## 📈 Key Learning Outcomes

Through this project, I explored:

- Understanding Retrieval-Augmented Generation (RAG) fundamentals.
- Implementing document preprocessing and text chunking.
- Applying TF-IDF for information retrieval.
- Building citation-based question answering.
- Evaluating retrieval and answer quality.
- Implementing confidence-based refusal mechanisms.
- Testing basic prompt-injection protection.
- Performing controlled experiments and comparing configurations.

---

## 🔮 Future Improvements

- Integrate semantic search using sentence embeddings.
- Implement a vector database such as ChromaDB.
- Explore hybrid search (BM25 + vector search).
- Add an interactive Streamlit interface.
- Improve prompt-injection detection.
- Support PDF and DOCX document uploads.
- Introduce an LLM-based answer-generation layer.

---

## 🏷️ Topics

`rag` `retrieval-augmented-generation` `tf-idf` `nlp` `python` `jupyter-notebook` `prompt-injection` `information-retrieval` `machine-learning` `document-qa`

---

<p align="center">
  <b>Built with Python | Exploring Intelligent Document Retrieval</b>
  <br/>
  ⭐ If you find this project interesting, consider giving it a star!
</p>
