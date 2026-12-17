# Hyunjune Ji

**AI Engineer Intern at Treasurer Global** · Undergraduate Researcher  
B.S. in Artificial Intelligence, The Catholic University of Korea · Expected 2027 · GPA **4.24/4.50**

[Email](mailto:hyunjuneji@gmail.com) · [LinkedIn](https://www.linkedin.com/in/hyunjune-ji-4a6212236/)

I build and evaluate **LLM agents for financial journalists**. I design financial Q&A benchmarks and trace errors in reported figures through retrieval and tool-call logs.

My research focuses on **efficient inference** for language and time-series models. I study which computations models can skip or reuse while preserving accuracy.

## Selected Projects

| Project | My work |
|:--|:--|
| **[Semantic Alpha](https://github.com/Chanhee0129/NH-Futures-Pioneer-1st)**<br>NH Futures | Analyzed **2.18 million trades** across 4,770 Kalshi contracts. Used Granger tests to identify lead–lag pairs and backtested how LLM reranking changed U.S. futures signals. Built a dashboard to trace signals through simulated execution.<br>[Dashboard](https://semantic-alpha.pages.dev/) · [My contributions](https://github.com/Chanhee0129/NH-Futures-Pioneer-1st/blob/6c4e1fd2bfeb357cf568768ede8d8bab7c6457fc/README.md#team) |
| **[AI Chart Reader](https://github.com/boostcampaitech8/pro-nlp-finalproject-nlp-15)**<br>NAVER Boostcamp | Built two agents that make bullish and bearish cases from the same market news. Linked each claim to its source event so readers can check the evidence.<br>[Demo](https://www.youtube.com/watch?v=5Cz0nStLCY4) |

<details>
<summary>Semantic Alpha · Dashboard preview</summary>

<a href="https://semantic-alpha.pages.dev/">
  <img src="https://raw.githubusercontent.com/Chanhee0129/NH-Futures-Pioneer-1st/6c4e1fd2bfeb357cf568768ede8d8bab7c6457fc/week08/screenshots/readme/desk_chromium_1440_dark.png" alt="Semantic Alpha dashboard showing simulated futures positions and the rationale for each trading decision" width="720">
</a>

</details>

## Research

### SPEED — Shallow Prefill, Deep Decoding

Seoul National University · SKI-ML · Third author · [arXiv preprint](https://arxiv.org/abs/2605.06105) · [Code](https://github.com/jeongseokO/SPEED-Official)

- We processed most prompt tokens through fewer layers while keeping decoding at full depth. This reduced active KV cache memory by **25%** on Llama-3.1-8B with a 128K context.
- My follow-up experiments examine how skipping layers affects information extraction, numerical aggregation, and ranking.

### BOLTLEAP — Efficient Time-Series Forecasting

The Catholic University of Korea · First author · Research in progress

- I developed a method that uses linear maps to skip transformer blocks in frozen forecasting models.
- I compared forecast error and latency across **171 paths** in TimesFM 2.5-200M. The fastest path achieved a **1.95× speedup** in GPU-resident inference.

### Explanation-Driven Lifecycle Automation

KAIST · INA Research Group · KAIRI Research Intern

- I tested when an LLM should intervene in a learned network controller and how long the effects lasted as network conditions changed.

## Experience & Education

| Period | Organization | Role or program |
|:--|:--|:--|
| Oct 2026 – Present | Treasurer Global | AI Engineer Intern |
| Oct – Dec 2026 | NH Futures | REST API Pioneer · Cohort 1 |
| Jun – Aug 2026 | KAIST · INA Research Group | Research Intern · KAIRI |
| Dec 2025 – Present | Seoul National University · GSDS | Undergraduate Researcher · SKI-ML |
| Dec 2025 – Present | The Catholic University of Korea | Time-Series Foundation Model Research |
| Sep 2025 – Feb 2026 | NAVER Connect Foundation | Boostcamp AI Tech · Cohort 8 · NLP Track |
| Mar – Jun 2025 | GDG on Campus CUK | Financial Data Analysis Study Lead |

## Methods & Tools

**Languages** · `Python` `C++`  
**AI Systems** · `RAG` `Tool Calling` `LLM Evaluation` `KV Cache Optimization`  
**ML & Inference** · `PyTorch` `Hugging Face Transformers` `vLLM` `Qdrant`  
**Data Analysis** · `pandas` `NumPy` `scikit-learn`
