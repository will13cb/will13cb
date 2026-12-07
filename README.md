Hi, I'm William 👋

Third-year Computer Science student at Université de Montréal — incoming Data Scientist Intern (Optimization) at BRP for Winter 2027, and incoming Data Engineer Intern at RBC Amplify for Summer 2027. Member of UdeM AI.

I build data pipelines and software systems with an emphasis on correctness, reproducibility, and measured results. My interests include machine learning, optimization, quantitative finance, and systems programming.

### 🛠️ Technical Skills

- **Languages:** Python, C, Java, SQL, Bash, JavaScript/TypeScript
- **Data & ML:** PostgreSQL, Pandas, NumPy, scikit-learn, ETL pipelines, walk-forward validation, reproducibility
- **AI & LLMs:** LangGraph, Google ADK, multi-agent systems, Gemini (Vertex AI), AWS Bedrock, LLM evaluation
- **Cloud & Backend:** AWS (Lambda, S3, Bedrock), GCP (Cloud Run, Firestore, Vertex AI), FastAPI, Docker, REST APIs
- **Systems:** Linux, POSIX, pthreads, CMake, gdb, Valgrind
- **Testing & Tools:** pytest, JUnit, JaCoCo, PIT, GitHub Actions, Git, Make, Maven

### 📌 Selected Projects

**[Reproducing "Useful Memories Become Faulty When Continuously Updated by LLMs"](https://github.com/will13cb/faulty-llm-memories-repro)** (NeurIPS 2026 × Hugging Face ML Intern Repro Hackathon)

- Re-derived the headline ARC-Stream result from archived per-task outcomes (33 tasks): pass@1 drops from 58.5 ± 5.4 to 38.5 ± 5.3 after 10 memory-consolidation epochs (exact match to the published figure).
- Documented one cell that disagrees with the published table (epoch-1 pass@10: 27/33 archived vs. 22/33 printed).
- Noted that the paper's "10 runs" are 10 samples against a single consolidation, so its error bars may understate variance.
- Published full code and logs; fully reproducible from a clean clone in about a minute, no API key required; testing other models in progress.

**[Event-Driven Market Probability Engine](https://github.com/will13cb/edmp_engine)**

- Built a layered PostgreSQL warehouse and Python + SQL pipeline over 15 ETFs and 32,000+ daily rows, with asyncio-based concurrent ingestion.
- Enforced point-in-time correctness with 36 pytest cases and 6 database invariants checking temporal alignment, ingestion, and backtest arithmetic.
- Implemented walk-forward validation (5 expanding folds, 60-trading-day embargo) and backtested two trading rules net of transaction costs against an always-invested benchmark: both lost (Sharpe 1.22 and 0.66 vs. 1.48), confirming no exploitable edge.
- Extending it with the LangGraph multi-agent market-sentiment workflow below.

**[Market-Sentiment Agent Pipeline](https://github.com/will13cb/market-sentiment)**

- Two-layer agent design: a stateless LangGraph measurement workflow (fixed graph, parallel fan-out per source and feature) produces checkable, cacheable sentiment snapshots, while a separate tool-using event-intelligence layer (analyst → verifier → critic loop) cites every claim to a quote and checks it against SEC filings and call transcripts.
- Deterministic guardrails throughout — closed label sets, quotes checked against source text — so an agent can't talk its way past a check.
- Majority-vote sampling (3 samples per question, temperature 0) with a per-label agreement score; steps that give no valid answer are quarantined instead of failing the run.
- An offline stub mode mirrors the full graph with a keyword heuristic, so routing, schema validation, and point-in-time windowing run in CI with no API cost; labeling accuracy itself is checked separately against a stronger reference model (Claude Opus 4.5).
- Point-in-time discipline (a document only counts if available before its cutoff) and a hard per-store spend cap are built in, not bolted on.
- Proof-of-concept scope: 10 large-cap stocks, 2 earnings seasons, 4 FOMC meetings; its ETF rollup and Fed features load into EDMP's PostgreSQL warehouse.

**[AlphaForge AI](https://github.com/will13cb/alphaforge-ai)** (PolyFinances Datathon 2026 — Banque Nationale × AWS)

- Multi-agent investment advisor built with Strands on Amazon Bedrock (Claude Opus 5.5): profiles a client's real loss limits and proposes up to three portfolio strategies.
- Justifies every number against a 17-rule deterministic guard rather than letting the model invent figures.
- 16/16 adversarial test profiles pass; 400+ offline tests; every run traced to S3.

**[Compass](https://github.com/will13cb/compass)** (GDG Polytechnique Montréal × Google hackathon, Nov 2026)

- A voice browser agent for blind and low-vision users: states a goal in plain language ("pay my rent to jane@rent.example, at most 1200 dollars"), and the agent reads the page via Chrome's accessibility tree, fills forms, and clicks.
- A Guardian plugin checks every tool call against the user's stated mandate before it runs — blocking actions outside the mandate, requiring a spoken confirmation before any payment moves, and flagging page text aimed at hijacking the agent (prompt injection) via Google's Model Armor and Web Risk.
- Built on Google ADK, Gemini 3.8 (Flash + Live) on Vertex AI, Firestore, and Cloud Run, with Chrome DevTools MCP giving the agent the same accessibility-tree view a screen reader uses.

**[Nowcasting Company Revenue from Credit Card Data](https://github.com/will13cb/credit-card-revenue-nowcast)** (PolyFinances RITC case study)

- Estimated quarterly revenue for Apple, Samsung, and Google from 158,031 synthetic credit-card transactions.
- Diagnosed and corrected three data traps (cents vs. dollars, a missing vendor, negative amounts); validated the cleaning against 2022's known proportionality.
- Modeled revenue as panel sales × a calibrated company-specific ratio.
- Result: 0.54% average error on held-out quarters, about 4x more accurate than a benchmark without the card data.

**Software Testing & CI Quality Gate**

University project extending a GraphHopper fork with targeted JUnit tests, JaCoCo coverage analysis, and PIT mutation testing.

Built a GitHub Actions quality gate that compares mutation scores against a persisted baseline and fails builds when the score regresses.

**Operating System Components in C**

University coursework implementing a Unix shell, concurrent scheduler, virtual memory manager, FAT32 reader, and Turing machine interpreter.

Worked with process creation, pipes, thread synchronization, page replacement, and raw filesystem structures, using gdb and Valgrind for debugging.

### 🌱 Currently Learning

Deepening my knowledge of machine learning, probability calibration, and AI agents, with a focus on evaluating their outputs and integrating them into reliable data pipelines. Also writing an AI research paper examining whether an LLM agent's own stored post-hoc explanations for its choices quietly steer its later behavior.

### 📫 Connect

[Portfolio](https://williamcaronbastarache.com/) · [LinkedIn](https://www.linkedin.com/in/william-caron-bastarache/) · will13cb@gmail.com
