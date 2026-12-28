# AI Engineer Journey

**Notebooks and small modules from Python fundamentals to LLM application building, organized by topic. Classical ML algorithms are implemented from scratch before using the library version.**

This is my learning log. The projects built on top of it live in their own repositories (linked below).

## Contents

| # | Topic | What's inside |
|---|---|---|
| 01 | [Python fundamentals](01_python_basics) | Data structures, functions, file I/O and exceptions, OOP and inheritance, dunder methods, decorators and properties, modules, iterators and generators, regex, virtual environments, a small `ml_utils` module |
| 02 | [NumPy and pandas](02_numpy_pandas) | Arrays and broadcasting, Series and DataFrames, data cleaning, `groupby` |
| 03 | [Matplotlib and Seaborn](03_matplotlib_seaborn) | Line, bar, scatter and subplot layouts, heatmaps, training-curve plots |
| 04 | [Exploratory data analysis](04_eda) | End-to-end EDA on the Titanic dataset |
| 05 | [ML algorithms from scratch](05_ml_scratch) | Gradient descent, linear and logistic regression, KNN, K-Means, PCA, SVM, train/test split and scalers, all in NumPy |
| 06 | [ML with scikit-learn](06_ml_sklearn) | The same algorithms with scikit-learn, plus decision trees, XGBoost and voting ensembles |
| 07 | [LangChain](LangChain) | Prompts and chains; document loaders (PDF, web, CSV, YouTube, directory); text splitters (recursive, token, semantic, chunk-size experiment); conversation memory; vector-store retrievers |

## Where this went next

| Skill | Applied in |
|---|---|
| RAG: hybrid retrieval, reranking, citations | [gsstb-rag](https://github.com/krish-patel-ai/gsstb-rag), [AI-Codebase-Explainer](https://github.com/krish-patel-ai/AI-Codebase-Explainer) |
| Agents and LangGraph | [Autonomous-coding-agent](https://github.com/krish-patel-ai/Autonomous-coding-agent), [Autoreview-AI](https://github.com/krish-patel-ai/Autoreview-AI) |
| Transformers and fine-tuning with PyTorch | [TicketMind-AI](https://github.com/krish-patel-ai/TicketMind-AI) |

## Up next

- Fine-tuning with LoRA / QLoRA
- Serving models and agents behind FastAPI, in Docker
- Evaluation for LLM pipelines
- MLOps fundamentals

## How I work through a topic

1. Implement the idea from scratch, with only NumPy where possible.
2. Rebuild it with the standard library for the job (scikit-learn, LangChain) and compare results.
3. Only mark a topic done once I have built something with it.

## Running the notebooks

```bash
git clone https://github.com/krish-patel-ai/ai-engineer-journey.git
cd ai-engineer-journey
python -m venv .venv && source .venv/bin/activate
pip install jupyter numpy pandas matplotlib seaborn scikit-learn xgboost
jupyter lab
```

The LangChain notebooks also need `langchain`, `langchain-community`, `langchain-groq` and a `GROQ_API_KEY`.

---

[LinkedIn](https://www.linkedin.com/in/krish-patel-4951713b3/) · MIT licensed
