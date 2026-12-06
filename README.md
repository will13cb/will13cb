Hi, I'm William 👋

Third-year Computer Science student at Université de Montréal and incoming Data Scientist Intern — Optimisation at BRP for Winter 2027.

I build data pipelines and software systems with an emphasis on correctness, reproducibility, and measured results. My interests include machine learning, optimization, quantitative finance, and systems programming.

### 🛠️ Technical Skills

- **Languages:** Python, C, Java, SQL, Bash, JavaScript/TypeScript
- **Data & ML:** PostgreSQL, Pandas, NumPy, scikit-learn, Matplotlib
- **Systems:** Linux, POSIX, pthreads, CMake, gdb, Valgrind
- **Backend & Web:** asyncio, FastAPI, REST APIs, Docker, React, Next.js
- **Testing & Tools:** pytest, JUnit, JaCoCo, PIT, GitHub Actions, Git, Make, Maven

### 📌 Selected Projects

**[Reproducing "Useful Memories Become Faulty When Continuously Updated by LLMs"](https://github.com/will13cb/faulty-llm-memories-repro)** (NeurIPS 2026 × Hugging Face ML Intern Repro Hackathon)

Reproduced Table 2 of the paper's ARC-AGI Stream experiment (GPT-5.4, 33 tasks): recomputed every printed number against the authors' archive, re-ran their code on fresh model calls, and ran four extension analyses, one pre-registered. Verdict: partially reproduced — direction of the memory-decay effect held, several printed figures and the task-pool description did not match the archive. Fully reproducible from a clean clone in about a minute, no API key required.

**[AlphaForge AI](https://github.com/will13cb/alphaforge-ai)** (PolyFinances Datathon 2026 — Banque Nationale × AWS)

A multi-agent investment advisor built with Strands on Amazon Bedrock (Claude Opus 5.5): profiles a client's real loss limits, proposes up to three portfolio strategies, and justifies every number against a 17-rule deterministic guard rather than letting the model invent figures. 16/16 adversarial test profiles pass; 400+ offline tests; every run traced to S3.

**Event-Driven Market Probability Engine**

A Python and PostgreSQL research pipeline for evaluating next-day ETF forecasts.

- Built a layered warehouse covering 15 ETFs and 32,000+ daily observations, with concurrent ingestion and SQL feature engineering.
- Implemented five expanding walk-forward folds with a 60-trading-day gap between training and evaluation.
- Added 36 pytest cases and database invariants to check temporal alignment, ingestion, and backtest arithmetic.
- Compared positioning rules against an always-invested benchmark with transaction costs. The tested strategies did not outperform the benchmark.

The price-only baseline is complete; event ingestion is a planned extension.

**[Nowcasting Company Revenue from Credit Card Data](https://github.com/will13cb/credit-card-revenue-nowcast)** (PolyFinances RITC case study)

Estimated quarterly revenue for Apple, Samsung, and Google from 158,031 synthetic credit-card transactions. Diagnosed and corrected three data traps (cents vs. dollars, a missing vendor, negative amounts), validated the cleaning against 2022's known proportionality, then modeled revenue as panel sales × a calibrated ratio. Result: 0.54% average error on held-out quarters, about 4x more accurate than a benchmark without the card data.

**Software Testing & CI Quality Gate**

University project extending a GraphHopper fork with targeted JUnit tests, JaCoCo coverage analysis, and PIT mutation testing.

Built a GitHub Actions quality gate that compares mutation scores against a persisted baseline and fails builds when the score regresses.

**Operating System Components in C**

University coursework implementing a Unix shell, concurrent scheduler, virtual memory manager, FAT32 reader, and Turing machine interpreter.

Worked with process creation, pipes, thread synchronization, page replacement, and raw filesystem structures, using gdb and Valgrind for debugging.

### 🌱 Currently Learning

Deepening my knowledge of machine learning, probability calibration, and AI agents, with a focus on evaluating their outputs and integrating them into reliable data pipelines.

### 📫 Connect

[Portfolio](https://williamcaronbastarache.com/) · [LinkedIn](https://www.linkedin.com/in/william-caron-bastarache/) · will13cb@gmail.com
