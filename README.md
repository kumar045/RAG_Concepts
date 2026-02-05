
---

# Building a Production-Ready RAG System: From Latency to Observability

Retrieval Augmented Generation (RAG) is not just about connecting an LLM to a vector database.
To run RAG in **production**, we must focus on **latency, cost, relevance, faithfulness, monitoring, and scalability**.

This article explains how we built a **production-ready RAG system** using practical engineering choices.

---

## Performance and Cost at Scale

**p95 latency was around 700 ms**

p95 means **95% of users received a response in less than 700 ms**.
This proves the system is fast and reliable under load.

**Cost: $0.004 per request**

We achieved this by:

* **Reducing latency by 42%**
* **Batching tasks together**
* Avoiding unnecessary LLM calls

---

## Memory Design for RAG Systems

### 1. Summarization Memory

Older chat history is **periodically condensed into short summaries**.
This:

* Reduces token usage
* Keeps important context

---

### 2. Vector Memory

Older context is:

* Stored as **embeddings**
* Retrieved only when **relevant**

This prevents passing noisy or unused context to the model.

---

### 3. Hybrid Memory

We combine:

* **Summaries** (compressed context)
* **Vector retrieval** (precise context)

This gives **better accuracy with lower cost**.

---

## Advanced Retrieval Techniques

### Multi-Query RAG

Instead of relying on a single query, the system:

* Automatically generates **multiple queries**
* Covers different interpretations of the user intent

This improves **context relevance and faithfulness**.

---

### Query Fusion

Results from multiple queries are:

* Aggregated
* Deduplicated
* Ranked

Only the **most relevant chunks** are sent to the LLM.

---

### Agentic RAG

Agents are used to:

* Decide what to retrieve
* Plan retrieval steps
* Validate answers

This is useful for **complex or multi-step questions**.

---

## Hybrid Search Strategy

We use **hybrid search**, which combines:

* **BM25 (keyword-based filtering)**
* **Semantic search (vector embeddings)**

This ensures:

* Exact keyword matching
* Semantic understanding

## Optional: Graph RAG (When Needed)

After hybrid search, you can **optionally use Graph RAG**.

In Graph RAG:

* Knowledge is stored as **nodes and relationships**
* Useful when data has **strong relationships**, such as:

  * People → Organizations
  * Products → Dependencies
  * Events → Timelines

Graph RAG is commonly implemented using a **graph database like Neo4j**.

### When Graph RAG Helps

* Complex relationships
* Multi-hop reasoning
* Knowledge graphs
* Enterprise data with strong links

### Trade-offs

* **Higher cost**
* **More complex infrastructure**
* Slower than vector search in many cases

👉 **If your use case does not require relationship-heavy reasoning, you can safely avoid Graph RAG** and rely on:

* Hybrid search (BM25 + vector)
* Multi-query RAG
* Query fusion

For most production RAG systems, **hybrid search is sufficient and more cost-effective**.


---

## RAG Quality Metrics

### Context Relevance

Measures how relevant retrieved chunks are to the user query.
Low relevance means **retrieval noise**.

---

### Faithfulness (Groundedness)

Measures how much the answer is **grounded in retrieved context**.
This helps reduce hallucinations.

---

### Answer Relevance

Measures how relevant the generated answer is to the original user query.

**DeepEval** can be used to calculate all these metrics.

---

## Embedding Strategy

We use:

* **text-embedding-3-large (3072 dimensions)** for high-quality retrieval
* **text-embedding-3-small** for faster and cheaper embeddings

This gives a balance between **quality and performance**.

---

## Memory Types

### Long-Term Memory

Remembers **user preferences** over time.

### Short-Term Memory

Remembers **recent context across sessions**.

---

## Cloud Infrastructure for RAG

* **Azure AI Platform** to host models
* **Azure AI Search** for:

  * Vector storage
  * Hybrid search
  * RAG pipelines

---

## Observability and Monitoring

### Tracing

**LangSmith** is used to trace:

* User queries
* Vector retrieval
* LLM calls

This helps debug retrieval and prompt issues.

---

### Metrics Monitoring

We use:

* **Prometheus** for metrics collection
* **Grafana** for dashboards

Tracked metrics:

* CPU usage
* Memory usage
* Network bandwidth

We configure **multiple scraper jobs** in `prometheus.yml`.

---

### Logs and Request Tracing

* **Loki** for logs
* **OpenTelemetry + Tempo** for distributed tracing

We also monitor:

* Uptime
* Downtime

---

## Concurrency and Performance Optimization

### Multiprocessing

Used when:

* Generating embeddings for large document chunks
  This is CPU-intensive work.

---

### Multithreading

Used when:

* Writing to vector databases
* Retrieving chunks from vector stores

---

### Asynchronous Programming

Used for:

* Handling request/response flow
* Supporting concurrent users

This allows many users to use the RAG system simultaneously.

---

## Semantic Caching

We store:

* Embeddings of user queries
* Corresponding AI-generated answers

When a new query arrives:

1. Generate embedding
2. Match with stored query embeddings
3. Return cached response if similar

This significantly **reduces cost and latency**.

---

## Guardrails and Security

Guardrails ensure:

* What users can ask
* What the AI can respond

This prevents:

* Prompt injection
* Unsafe or malicious inputs

---

## Rate Limiting

Rate limiting ensures:

* Fair usage per user
* System stability
* Abuse prevention

---

## Data Validation

We define:

* Request schema
* Response schema
* Database schema

**Pydantic** is used for:

* Validation
* Type safety
* Error handling

---

## Background Jobs

We use **Azure WebJobs** (similar to AWS Batch Jobs) for:

* Background embedding generation
* Large batch processing
* Offline workloads

---

## Architecture Diagram (High Level)

![Image](https://miro.medium.com/v2/resize%3Afit%3A1400/1%2Ae5Ebasj-zyBEuLzRyqORFw.png)

![Image](https://images.openai.com/static-rsc-3/DYBbFVhykJ2eDqQsEzbhgBFsqeH2yeVb0RYwFDyf5Ob178Vc6vC2seycqo1j8vmZBibk12E2QXRAnjaXuhjktkThvUsbQadgZG14M386Zro?purpose=fullsize\&v=1)

![Image](https://softwarediagrams.com/assets/generated/diagrams/2025/07/21/galileo-enterprise-rag-architecture/1.webp)

### Architecture Flow (Text Explanation)

```
User
  ↓
API Gateway + Rate Limiter
  ↓
Guardrails + Validation (Pydantic)
  ↓
Semantic Cache (optional hit)
  ↓
Query Rewriting (Multi-Query RAG)
  ↓
Hybrid Search (BM25 + Vector Search)
  ↓
Query Fusion + Ranking
  ↓
Context Assembly (Hybrid Memory)
  ↓
LLM (Azure AI Platform)
  ↓
Answer Evaluation (Faithfulness / Relevance)
  ↓
Response to User
```

**Observability runs in parallel**:

* LangSmith → tracing
* Prometheus + Grafana → metrics
* Loki + Tempo → logs and traces

---

## Final Thoughts

A production-ready RAG system is built by combining:

* Hybrid memory
* Advanced retrieval
* Strong evaluation metrics
* Semantic caching
* Observability
* Guardrails
* Concurrency

This approach delivers **low latency, low cost, high relevance, and reliability at scale**.

---
