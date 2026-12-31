# Hi, I'm Manas Agnihotri 👋

**AI Engineer building retrieval, Text-to-SQL, and NLP systems, backed by cloud data engineering.**

I graduated from Columbia University in December 2026 with an **M.S. in Data Science** and I'm looking for **full-time AI Engineer, Machine Learning, and Data** roles.

Most recently I worked as an **AI Engineer at L'Oréal**, where I designed a hybrid RAG + Text-to-SQL system over 533 processed contract files. It routes each natural-language legal question to clause-level retrieval or to validated SQL, and uses input validation and source-coverage checks to prevent unsupported counts. On an evaluation of 143 contract questions, the hybrid system reached an **88.1/100 mean answer score**, 4.9 points above standalone retrieval. [Read the case study →](https://github.com/manasagnihotri/loreal-contract-qa-case-study)

Before that, as an **AI/NLP Research Assistant in the Arinzeh Lab at Columbia University**, I built an NLP pipeline over 5,000+ biomedical papers, using BioBERT and spaCy to extract therapeutic targets and supporting evidence, then loaded the results into SQL for querying and heatmap analysis.

📫 [Email](mailto:maa2416@columbia.edu) · 💼 [LinkedIn](https://www.linkedin.com/in/manas-agnihotri) · 🌐 [Portfolio](https://manasagnihotriportfolio.vercel.app)

---

## Experience

| Role | Organization | When |
|---|---|---|
| AI Engineer | L'Oréal, New York, NY | Sep 2026 – Dec 2026 |
| Data & Automation Intern | Port Authority of New York & New Jersey, Jersey City, NJ | Jun 2026 – Sep 2026 |
| AI/NLP Research Assistant | Arinzeh Lab, Columbia University, New York, NY | Jan 2026 – May 2026 |
| Data & Analytics Intern | Sidhman Technologies, Nashik, India | Jan 2025 – May 2025 |
| Cloud Data Engineering Intern | All India Council for Technical Education (AICTE), Chennai, India | Aug 2024 – Dec 2024 |

## Education

- **M.S. in Data Science**, Columbia University, Aug 2025 – Dec 2026
- **B.Tech. in Computer Science and Engineering**, SRM Institute of Science and Technology, 2021 – 2025

---

## Featured projects

### ⚖️ [Agentic RAG and SQL for Contract Question Answering at L'Oréal](https://github.com/manasagnihotri/loreal-contract-qa-case-study)
Case study of the hybrid architecture I designed as an AI Engineer at L'Oréal. An agent routes each natural-language legal question: clause and contractual-context questions go to Quality RAG (semantic + BM25 retrieval over BGE-small-en-v1.5 embeddings), and supported counts go to prewritten SQL over DuckDB after argument and data-coverage checks. On 143 contract questions, the hybrid scored 88.1/100, compared with 83.2 for Quality RAG alone. The implementation lives in L'Oréal's environment; this repository documents the design and evaluation.
`RAG` `Text-to-SQL` `DuckDB` `Agentic routing` `LLM evaluation`

### 🐇 [Rabbit Hole Ramp](https://github.com/manasagnihotri/Rabbit-Hole-Ramp)
Chrome extension (Manifest V3) with a FastAPI backend that detects when you drift from work tabs to distracting sites, snapshots your open work tabs, and uses Claude to write a short "re-entry" summary of what you were doing and what to do next. One click restores the work session. Browsing data stays in `chrome.storage.local`.
Built as part of team **Hoppers** for the Pioneering Minds AI: Grayscale Hackathon 2026 (Attention Track).
`JavaScript` `Python` `FastAPI` `Chrome Extension` `Claude API`

### 🤖 [Tiny Transformer for Next-Token Prediction](https://github.com/manasagnihotri/aml-hw3-tiny-transformer)
PyTorch decoder-only transformer trained on Tiny Shakespeare, built from the tokenizer up: BPE tokenizer (vocab 500), sinusoidal positional encoding, causal multi-head self-attention, and RMSNorm. Includes attention heatmaps across layers, heads, and epochs, and a positional-encoding ablation (validation perplexity 44.48 with positional encoding vs. 51.49 without). Applied Machine Learning (COMS 4995) coursework.
`Python` `PyTorch` `Transformers` `NLP`

### 📊 [AML HW2: From Trees to Neural Networks](https://github.com/manasagnihotri/HW2)
Applied Machine Learning homework comparing gradient-boosted trees, logistic regression, and multilayer perceptrons on the UCI Bank Marketing dataset (predicting term-deposit subscription), with loss curves, feature importance, parameter sensitivity, and precision-recall comparisons.
`Python` `Jupyter` `Machine Learning`

### 🩺 [Non-Invasive Thyroid Detector](https://github.com/manasagnihotri/Non-Invasive-Thyroid-Detector)
Machine learning pipeline on the UCI thyroid dataset: preprocessing, feature selection, and model comparison across logistic regression, decision tree, random forest, and XGBoost. Served through a Flask web app that returns predictions from random forest, XGBoost, and an ensemble of the two, with probability bars and risk levels.
`Python` `scikit-learn` `XGBoost` `Flask`

### 🌐 [Portfolio Website](https://github.com/manasagnihotri/Portfolio)
Source for my portfolio site, built with React and Tailwind CSS. Live at [manasagnihotriportfolio.vercel.app](https://manasagnihotriportfolio.vercel.app).
`React` `JavaScript` `Tailwind CSS`

---

## Technical skills

- **LLM & agentic systems:** RAG, hybrid retrieval, Text-to-SQL, agentic query routing, LLM evaluation, context grounding
- **Retrieval & NLP:** embeddings, BM25, vector search, BioBERT, spaCy, BGE-small-en-v1.5, semantic search, source citations
- **Frameworks & backend:** Python, SQL, LangChain, LlamaIndex, Flask, DuckDB, Neo4j, NetworkX, REST APIs
- **Cloud & data systems:** AWS (S3, Glue, Redshift), Snowflake, ETL/ELT pipelines, data modeling, data quality
- **Evaluation & reliability:** golden datasets, LLM-as-judge, answer grounding, citation quality, coverage checks, testing

---

<sub>Open to full-time AI Engineer, ML, and data roles. The best way to reach me is by email or LinkedIn.</sub>
