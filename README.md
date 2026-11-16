# RAG-Powered Economic Intelligence Assistant

**TAMU CSEGSA × Snowflake Hackathon 2026 — AI Prompt 01**

A Snowflake-native Retrieval-Augmented Generation (RAG) assistant that allows users to ask natural-language questions about **U.S. economic indicators and federal government contracts** and receive grounded, cited answers.

The entire RAG pipeline runs natively inside Snowflake — including data processing, retrieval, LLM generation, evaluation, and the Streamlit user interface.

## 🎥 Demo

A complete walkthrough of the project is available here:

**[Watch the Project Demo](https://rishitha744.github.io/assets/video/snowflake-hackathon-demo.mp4)**

> The demo shows the working Streamlit application, RAG pipeline, Cortex Search retrieval, generated answers, citations, and evaluation dashboard.

---

## 🚀 What It Does

Users can ask questions such as:

* *What is the latest U.S. unemployment rate?*
* *How has industrial production changed recently?*
* *What were some unusual economic events?*
* *What federal contracts involve maintenance or facilities support?*

The assistant retrieves relevant information from Snowflake Marketplace data and generates an answer grounded only in the retrieved evidence.

Each answer contains inline citations so users can see which retrieved passages support the response.

---

## 🏗️ Architecture

```text
User Question
      ↓
Streamlit in Snowflake
      ↓
Cortex Search Service
      ↓
Hybrid Retrieval
(Vector + Keyword + Neural Reranking)
      ↓
Relevant Passages
      ↓
Prompt + Numbered Context
      ↓
Snowflake Cortex COMPLETE
(Claude Sonnet 4.5)
      ↓
Grounded Answer + Citations
```

The application also displays the retrieved source passages alongside the generated response.

---

## 💡 Core Idea

Most RAG systems work with documents such as PDFs or web pages.

This project instead starts with **structured Snowflake Marketplace tables**.

Raw records such as:

```text
LNS14000000.M_SA | 2025-12-31 | 0.044
```

do not provide enough semantic context for effective embedding-based retrieval.

To solve this, the project converts structured rows into self-contained natural-language passages using SQL.

```text
Structured Tables
      ↓
JOIN metadata + observations
      ↓
Aggregate recent observations
      ↓
Generate natural-language passages
      ↓
Cortex Search indexing
```

This makes structured economic data searchable using natural-language questions.

---

## 📊 RAG Corpus

The final retrieval corpus contains **4,376 passages** across three categories:

| Dataset      |  Passages | Purpose                               |
| ------------ | --------: | ------------------------------------- |
| SERIES_CARDS |     1,201 | Headline U.S. economic indicators     |
| EVENT_CARDS  |       183 | Statistically unusual economic events |
| GOV_CARDS    |     2,992 | Federal contract solicitations        |
| **Total**    | **4,376** | Searchable RAG corpus                 |

### SERIES_CARDS

Combines economic-series metadata with recent observations to create semantically meaningful passages.

### EVENT_CARDS

Uses SQL window functions and statistical analysis to detect unusual economic movements.

Anomalies are identified using z-scores, with movements of **≥ 2.5σ** included in the retrieval corpus.

### GOV_CARDS

Transforms federal contract solicitations into searchable passages containing information such as:

* Department
* Agency
* Industry / NAICS
* Performance location
* Posting date
* Response deadline
* Contract description

---

## 🧠 Snowflake Technologies Used

* **Snowflake Marketplace**
* **Snowflake Cortex Search**
* **Snowflake Cortex COMPLETE**
* **snowflake-arctic-embed-l-v2.0**
* **Claude Sonnet 4.5**
* **Snowpark Python**
* **Snowflake Notebooks**
* **Streamlit in Snowflake**
* **SQL**
* **Snowflake Warehouses**

No external vector database, external compute platform, or external LLM API is required.

---

## 🔎 Retrieval Pipeline

The `ECON_SEARCH` Cortex Search service performs:

1. Query embedding
2. Vector similarity search
3. Keyword matching
4. Neural reranking
5. Top-K passage retrieval

Retrieved passages are inserted into a numbered context:

```text
[1] Retrieved passage...
[2] Retrieved passage...
[3] Retrieved passage...
```

Claude is instructed to answer using only this context and cite claims using `[1]`, `[2]`, etc.

---

## 📈 Evaluation

The RAG pipeline was evaluated using **20 ground-truth questions** covering economic indicators, anomaly events, and government contracts.

| Metric       |   Result |
| ------------ | -------: |
| Hit@5        | **100%** |
| Precision@5  |  **89%** |
| Faithfulness | **0.96** |

### Metrics

**Hit@5**
Checks whether at least one relevant passage appears among the top five retrieved results.

**Precision@5**
Measures how many of the top five retrieved passages are relevant.

**Faithfulness**
Measures whether generated answers remain grounded in retrieved evidence.

Faithfulness is evaluated using an **LLM-as-judge** pipeline running through Snowflake Cortex.

---

## 🖥️ Application

The Streamlit application contains three main sections:

### Chat

Natural-language interface with:

* RAG-powered answers
* Inline citations
* Retrieved source passages
* Conversation history
* Configurable Top-K retrieval

### Evaluation Dashboard

Displays retrieval and generation quality metrics from the evaluation pipeline.

### About

Explains the architecture and technical design of the system.

---

## 📂 Project Implementation

The working implementation and associated Snowflake objects are currently maintained **inside the Snowflake hackathon environment**.

This includes:

```text
HACKATHON.RAG.SERIES_CARDS
HACKATHON.RAG.EVENT_CARDS
HACKATHON.RAG.GOV_CARDS
HACKATHON.RAG.DOCS
HACKATHON.RAG.ECON_SEARCH
HACKATHON.RAG.EVAL_SET
HACKATHON.RAG.EVAL_RESULTS
```

The Snowflake environment also contains:

```text
economic_intelligence_assistant   → Streamlit application
rag_eval_runner                   → Snowflake Notebook
```

Because the project was developed directly within Snowflake, the primary executable source and Snowflake objects remain in the Snowflake environment.

This repository serves as the **project documentation, architecture overview, evaluation summary, and demo submission**.

---

## 🔐 Snowflake Application Access

The live Streamlit application runs inside the Snowflake hackathon/lab environment and may require access to the associated Snowflake account.

For this reason, the **demo video included in this repository provides a complete walkthrough of the working application**.

---

## 🛠️ Reproducing the Project

To reproduce the system:

1. Create a Snowflake warehouse, database, and schema.
2. Install **Snowflake Public Data (Free)** from Snowflake Marketplace.
3. Build `SERIES_CARDS`.
4. Build `EVENT_CARDS`.
5. Build `GOV_CARDS`.
6. Combine them into the `DOCS` retrieval corpus.
7. Create the Cortex Search service.
8. Create the evaluation dataset.
9. Run the evaluation pipeline from a Snowflake Notebook.
10. Create and run the Streamlit application.

---

## 🏆 Hackathon

Built for the **TAMU CSEGSA × Snowflake Hackathon 2026 — AI Prompt 01**.

The project demonstrates how Snowflake can support an end-to-end RAG architecture over structured Marketplace data without requiring external infrastructure.

---

## 📄 License

MIT License.

Snowflake Marketplace datasets remain subject to Snowflake's applicable data-sharing and usage terms.
