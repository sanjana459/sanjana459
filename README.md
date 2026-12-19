# 👋 Hi there!

## I'm Sanjana Reddy Gurrappagaru

🎓 Master's in Computer Science from the **University of Massachusetts Amherst**

💻 Building backend systems, data pipelines, and AI-powered applications

🧠 Interested in distributed systems, applied AI, system reliability, and data infrastructure

🌱 Open-source contributor to Apache Iceberg (PyIceberg) and pyparsing

🌐 Portfolio: [sanjana-reddy-portfolio.vercel.app](https://sanjana-reddy-portfolio.vercel.app/)

✍️ Blog: [For Loop & Beyond](https://dsawithsanjana.vercel.app/)

📫 Email: [gurrappagaru@gmail.com](mailto:gurrappagaru@gmail.com)

---

## 🧭 About Me

I'm a software engineer who enjoys building backend systems, data pipelines, and AI-powered applications that solve real-world problems.

My experience spans asynchronous processing, distributed data systems, REST APIs, agentic LLM workflows, retrieval-augmented generation, cloud infrastructure, and system reliability.

I enjoy understanding how systems work behind the scenes, figuring out why things break, and building solutions that make them work better. I'm particularly interested in taking ownership of engineering problems end to end, from design and implementation to deployment, testing, and debugging.

Outside of tech, I enjoy spending time with family and friends, watching documentaries, and exploring new places.

---

## 💼 Professional Experience

### 🔹 Business Development Technical Analyst | Refyx AI

**October 2026 – Present**

Building AI-powered automation and data enrichment systems using Python and Google Cloud Platform.

- Building an agentic lead-generation system using bounded LLM tool calling across search, page-fetch, and enrichment APIs.
- Implementing structured output validation using Pydantic, tool allowlists, and untrusted-content guardrails.
- Developing verification workflows and persisting validated company records in PostgreSQL.
- Successfully produced verified records for 142 of the first 200 companies evaluated.

**Core Stack:**

`Python` `LLMs` `Agentic AI` `Pydantic` `PostgreSQL` `GCP` `REST APIs`

---

### 🔹 Research Assistant | UMass Amherst CICS

**June 2026 – October 2026**

Worked on IoT data ingestion, sensor data reliability, and system-level debugging.

- Built Python and PostgreSQL-based IoT ingestion pipelines that successfully persisted 7,480 of 7,560 expected sensor events, achieving 98.94% ingestion completeness.
- Implemented data validation and deduplication to maintain downstream data integrity.
- Investigated missing events and traced failures to schema rejection and upstream data loss.
- Isolated impossible accelerometer readings to a firmware fault, preventing corrupted sensor data from reaching downstream analysis.

**Core Stack:**

`Python` `PostgreSQL` `IoT` `Data Validation` `Data Quality` `System Reliability`

---

### 🔹 Software Engineer | JETA Software

**May 2022 – June 2024**

Developed backend services, asynchronous media-processing pipelines, and LLM-powered applications deployed on AWS.

- Migrated long-running media-processing workloads from synchronous FastAPI endpoints to Celery and Redis workers, reducing job submission time from approximately 5 minutes to under 2 seconds while supporting 2,000+ jobs per day.
- Implemented idempotent PostgreSQL state transitions, bounded retries, and timeouts, reducing failed or repeatedly retried jobs from 5% to 3%.
- Optimized PostgreSQL workloads through indexing, batched writes, and caching, reducing daily job-history rollup runtime by 90%.
- Developed a RAG pipeline over speech-to-text transcripts using ChromaDB and an open-source LLM served through vLLM, achieving grounded answers on 90 of 100 evaluation questions.
- Quantized LLM inference workloads, reducing GPU memory consumption from 18.5 GiB to 12 GiB while maintaining 1.8-second p95 warm inference latency.
- Deployed Dockerized API and worker services on AWS ECS with RDS, S3, automated testing, and CloudWatch diagnostics, reducing failed-job diagnosis time by 35%.

**Core Stack:**

`Python` `FastAPI` `Celery` `Redis` `PostgreSQL` `RAG` `ChromaDB` `vLLM` `Docker` `AWS ECS` `RDS` `S3` `CloudWatch` `Pytest` `GitHub Actions`

---

## 🌍 Open-Source Contributions

### 🔹 Apache Iceberg — PyIceberg

**Open-Source Contributor | December 2026**

Contributed to resolving a dependency regression affecting PyIceberg's row-filter parsing functionality.

- Investigated a parsing regression introduced by pyparsing 3.3.3.
- Updated PyIceberg's dependency lock file to pyparsing 3.3.4 following the upstream regression fix.
- Validated the dependency update against 651 expression tests and 5,849 unit tests.
- Connected upstream parser regression coverage with downstream dependency compatibility.

🔗 [Merged Pull Request #4858 — Bump pyparsing from 3.3.2 to 3.3.4](https://github.com/apache/iceberg-python/pull/4858)

**Technologies:**

`Python` `PyIceberg` `Apache Iceberg` `Dependency Management` `Regression Testing`

---

### 🔹 pyparsing

**Open-Source Contributor | December 2026**

Contributed regression testing coverage for a parsing library used extensively across the Python ecosystem.

- Investigated a regression in `infix_notation` that affected Apache Iceberg's row-filter parser.
- Developed a standalone grammar and a 128-test regression suite covering expressions, operator precedence, malformed inputs, exception propagation, and error locations.
- Tested parsing behavior with and without packrat memoization.
- Identified 34 failing test cases in pyparsing 3.3.3 and validated all 128 tests against the corrected version.

🔗 [Merged Pull Request #760 — Add parser test cases adapted from apache/iceberg-python](https://github.com/pyparsing/pyparsing/pull/760)

**Technologies:**

`Python` `Parser Testing` `Pytest` `Regression Testing` `Grammar Parsing`

---

## 🚀 Featured Projects

### 🔹 CROSSCHECK — Cross-Source Reconciliation & Data Quality Engine

A data reconciliation engine designed to identify inconsistencies between independently processed batch and streaming data pipelines without performing exhaustive row-level comparisons.

- Built independent SQL warehouse and Kafka streaming pipelines producing Parquet snapshots from M5-shaped sales data.
- Implemented hierarchical SHA-256 checksum reconciliation to isolate mismatching records.
- Developed a PySpark full outer join as a reference for validating reconciliation results.
- Orchestrated ingestion, validation, reconciliation, and evaluation workflows using Apache Airflow.
- Implemented fault injection for missing records, duplicate records, corrupted values, and other data inconsistencies.
- Evaluated the system on more than 3 million records per pipeline, detecting all 500 seeded defects across five trials through reconciliation and preprocessing.
- Achieved approximately 32× fewer detailed row comparisons than a full diff at a selected checksum-tree configuration.

**Stack:**

`Python` `SQL` `Apache Kafka` `Apache Airflow` `PySpark` `DuckDB` `Parquet` `SHA-256`

**Cloud Architecture Design:**

`Google BigQuery` `Google Cloud Storage` `GCP Dataproc`

🔗 [View CROSSCHECK Repository](https://github.com/sanjana459/crosscheck)

---

### 🔹 TOOLQUAKE — Fault Injection for AI Agents

A reliability testing framework designed to evaluate how tool-using LLM agents behave when external tools return incorrect, malformed, or unavailable data.

- Built an MCP-based fault-injection proxy for intercepting and modifying AI agent tool responses.
- Implemented deterministic seeded replay for reproducible failure experiments.
- Simulated timeouts, malformed responses, and silently incorrect tool results.
- Measured fault propagation rates of 58% for silently incorrect results compared with 12% for timeouts.
- Evaluated schema and semantic validation guardrails that blocked 61% of propagating faults.

**Stack:**

`Python` `MCP` `LLM Agents` `Fault Injection` `Agent Evaluation` `Structured Validation`

🔗 [View TOOLQUAKE Repository](https://github.com/sanjana459/toolquake)

---

### 🔹 DSA Blog — For Loop & Beyond

A technical blog where I break down data structures and algorithms through straightforward explanations, visual examples, and code walkthroughs.

Topics include algorithmic problem-solving, programming fundamentals, data structures, and computational complexity.

**Stack:**

`Astro` `JavaScript` `Vercel`

🔗 [GitHub Repository](https://github.com/sanjana459/dsa-blog)

🌐 [Read My Blog](https://dsawithsanjana.vercel.app/)

---

## 🔬 Research & Publications

### 🔹 Research Collaborator | JSS Academy of Technical Education

**January 2023 – August 2024**

- Contributed to VidTalk, a multimodal question-answering system combining speech transcription, optical character recognition, image captioning, and retrieval-augmented generation.
- Worked on integrating multimodal content with ChromaDB-based retrieval.
- Participated in a KSCST-sponsored state-level project exhibition.
- Co-authored a research survey on Retrieval-Augmented Generation that received the Best Paper Award at NCAIT 2024.

**Research Interests:**

Applied AI, LLM Systems, Information Retrieval, Multimodal AI, System Reliability, and Empirical Computer Science.

---

## ⚙️ Technical Skills

| Category | Technologies |
|----------|--------------|
| Languages | Python, SQL |
| Backend Engineering | FastAPI, REST APIs, Celery, Redis, Asynchronous Processing |
| AI & Generative AI | LLM Tool Calling, Agentic Workflows, MCP, RAG, Embeddings, Pydantic |
| ML Systems | ChromaDB, vLLM, Quantization, LLM Evaluation |
| Data Engineering | Apache Kafka, Apache Airflow, PySpark, ETL, Batch and Stream Processing |
| Databases & Storage | PostgreSQL, Redis, ChromaDB, Parquet, Amazon S3 |
| AWS | ECS, RDS, S3, CloudWatch |
| GCP | Dataproc, BigQuery, Cloud Storage |
| DevOps & Testing | Docker, Git, GitHub Actions, CI/CD, Pytest |
| System Reliability | Fault Injection, Idempotency, Retries, Deduplication, Data Validation, Reconciliation |

---

## 🎓 Education

### University of Massachusetts Amherst

**Master of Science in Computer Science**

GPA: 3.78/4.00

**Relevant Coursework:**

- Theory and Practice of Software Engineering
- Data Science Fundamentals
- Decarbonization and Data Science
- Optimization for Computer Science
- Quantum Communication
- Technology Policy and Innovation for the Common Good
- Introduction to Computer and Network Security
- Research Methods in Empirical Computer Science
- Theory and Practice of Cryptography
- System Defense and Test

### Visvesvaraya Technological University (VTU)

**Bachelor of Engineering in Computer Science**

GPA: 8.5/10

---

## 💬 How I Approach Engineering

I enjoy building systems, but I'm equally interested in understanding what happens when those systems fail.

Whether it's debugging a dependency regression in an open-source library, identifying inconsistencies across distributed data pipelines, improving asynchronous backend processing, or testing how AI agents respond to faulty tools, I care about understanding the problem beyond the surface level.

> Build it. Test it. Break it. Understand it. Make it better.

---

## 📫 Let's Connect

📧 **Email:** [gurrappagaru@gmail.com](mailto:gurrappagaru@gmail.com)

🔗 **LinkedIn:** [linkedin.com/in/sanjana-gurrappagaru](https://www.linkedin.com/in/sanjana-gurrappagaru/)

💻 **GitHub:** [github.com/sanjana459](https://github.com/sanjana459)

🌐 **Portfolio:** [sanjana-reddy-portfolio.vercel.app](https://sanjana-reddy-portfolio.vercel.app/)

✍️ **Technical Blog:** [For Loop & Beyond](https://dsawithsanjana.vercel.app/)

---

⭐ *Every star feels like a little high five 🤍 Thanks for cheering me on!* ✨
