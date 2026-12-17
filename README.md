# Hyunjune Ji

**AI Engineer Intern at Treasurer Global** · Undergraduate Researcher  
B.S. in Artificial Intelligence, The Catholic University of Korea · Expected 2027 · GPA **4.24/4.50**

[Email](mailto:hyunjuneji@gmail.com) · [LinkedIn](https://www.linkedin.com/in/hyunjune-ji-4a6212236/)

I build and evaluate **LLM agents for financial journalists**. I design financial Q&A benchmarks and trace errors in reported figures through retrieval and tool-call logs.

My research focuses on **efficient inference** for language and time-series models. I study which computations models can skip or reuse while preserving accuracy.

## Selected Projects

### Semantic Alpha

NH Futures REST API Pioneer · [Code](https://github.com/Chanhee0129/NH-Futures-Pioneer-1st) · [Dashboard](https://semantic-alpha.pages.dev/) · [My contributions](https://github.com/Chanhee0129/NH-Futures-Pioneer-1st/blob/6c4e1fd2bfeb357cf568768ede8d8bab7c6457fc/README.md#team)

- Analyzed **2.18 million Kalshi trades** across 4,770 contracts and used Granger tests to identify lead–lag pairs.
- Backtested how LLM reranking changed U.S. futures signals and built a dashboard linking signals to simulated trades.

<details>
<summary>Preview the dashboard</summary>

<a href="https://semantic-alpha.pages.dev/">
  <img src="https://raw.githubusercontent.com/Chanhee0129/NH-Futures-Pioneer-1st/6c4e1fd2bfeb357cf568768ede8d8bab7c6457fc/week08/screenshots/readme/desk_chromium_1440_dark.png" alt="Semantic Alpha dashboard showing simulated futures positions and the rationale for each trading decision" width="720">
</a>

</details>

### AI Chart Reader

NAVER Boostcamp AI Tech · [Code](https://github.com/boostcampaitech8/pro-nlp-finalproject-nlp-15) · [Demo](https://www.youtube.com/watch?v=5Cz0nStLCY4)

- Built two agents that use the same market news to argue bullish and bearish cases.
- Linked each claim to the underlying news event so readers can check the evidence for both views.


## Research

### SPEED — Shallow Prefill, Deep Decoding

Seoul National University · GSDS · SKI-ML Lab · Third Author · [arXiv Preprint](https://arxiv.org/abs/2605.06105) · [Code](https://github.com/jeongseokO/SPEED-Official)

- Contributed to research on reducing the computational cost and memory usage of large language models when processing long documents.
- Evaluated an approach that processes input through fewer transformer layers while retaining all layers during answer generation.
- Conducted follow-up experiments to investigate how skipping computation affects information extraction, numerical aggregation, and ranking tasks.

### BOLTLEAP — Efficient Time-Series Forecasting

The Catholic University of Korea · First Author · Ongoing Research

- Developed a method to accelerate time-series forecasting by skipping intermediate transformer layers without retraining the original model.
- Used linear transformations to estimate the outputs of skipped layers and preserve information needed for accurate forecasts.
- Evaluated the trade-off between forecasting accuracy and inference speed on TimesFM and explored its applicability to other foundation models, including Toto and Moirai.

### Explanation-Driven Lifecycle Automation

KAIST · INA Research Group · KAIRI Research Intern

- Investigated how changing network conditions affect the performance of machine learning-based network controllers.
- Conducted controlled experiments to evaluate when and how LLMs should intervene to improve network performance.
- Compared different intervention strategies and analyzed how long their effects persisted.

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
