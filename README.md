### Hi, I'm Mitesh 👋

I build **AI systems** and the algorithms that make them efficient: compressing the vectors behind attention and retrieval, building LLM-powered applications, and writing performance-focused **C/C++ and Python** for AI and quantitative finance. I'm finishing a Master of Applied Science in Computer Science (MAS-CS) at the University of Pennsylvania, where I'm also a Teaching Assistant for two graduate computer systems courses: Computer Systems Programming and Introduction to Computer Systems.

Before software, I owned and ran three independent pharmacies for eight years. That's where I learned to build things that have to be right the first time.

**What I'm working on**

- **[OpenRx](https://github.com/mpatel5/open-rx)** ([live demo](https://open-rx-vkwz.onrender.com)): a medication-management digital twin I built as software architect and lead developer on a four-person team. A deterministic engine makes every clinical decision across 14 check families (interactions, contraindications, Beers criteria, renal, hepatic and pregnancy dosing, deprescribing), and an LLM layer explains them, grounded in DailyMed, openFDA, RxNorm and guideline sources. Python/FastAPI and React, with 1,600+ tests.
- **[agentrig](https://github.com/mpatel5/agentrig)**: a small agent harness in Python with schema-validated tools, sandboxed execution with scoped secrets, durable sessions, OpenTelemetry tracing, and a record/replay eval gate in CI.
- **[RxCheck](https://github.com/mpatel5/rxcheck)**: an evaluated drug-interaction checker, my entry in the AI for Medicine hackathon.
- **[ip-sketch-bench](https://github.com/mpatel5/ip-sketch-bench)**: a benchmark of vector compression schemes (scalar and adaptive stochastic quantization, JL, CountSketch, QJL, product quantization) by how well they preserve inner products, the operation behind attention and vector search.
- **[tickstream](https://github.com/mpatel5/tickstream)**: streaming sketch algorithms and pair statistics for market data. It has a header-only C++20 core (Count-Min Sketch, HyperLogLog, reservoir sampling) and Python bindings driving a pairs-trading backtester.

**Tools I use most:** Python, C, C++, Java, SQL · NumPy, scikit-learn, Numba · LLM APIs, RAG, evals · FastAPI, React, PostgreSQL, SQLite · Docker, GitHub Actions · Linux, pthreads, epoll · pybind11, CMake

**Interests:** efficient ML (quantization, KV-cache compression, vector search) · LLM systems · clinical AI · streaming and sketching algorithms · probability and statistics · quantitative finance

📫 [LinkedIn](https://linkedin.com/in/mitesh-m-patel) · patelm@engineering.upenn.edu
