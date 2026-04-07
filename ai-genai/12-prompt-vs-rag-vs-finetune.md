# Prompt Engineering vs RAG vs Fine-Tuning

> When to use each approach, trade-offs, and how they work together.

---

## Quick Comparison

| | Prompt Engineering | RAG | Fine-Tuning |
|---|---|---|---|
| **What it is** | Crafting better instructions to the model | Feeding external data into the prompt at query time | Training the model on your own data |
| **Data needed** | None (just better prompts) | Your documents (runbooks, wikis, logs) | Thousands of labeled examples |
| **Cost** | Free (just prompt design) | Medium (embeddings + vector DB) | High ($1K–$100K+ compute) |
| **Latency** | Lowest | Medium (retrieval + generation) | Lowest (baked into model) |
| **Freshness** | N/A | Real-time (updates when docs update) | Stale (needs re-training) |
| **Best for** | Simple tasks, formatting, tone | Domain-specific Q&A, internal knowledge | Specialized behavior, custom tone/style |
| **Risk** | Hallucination | Retrieval quality dependent | Overfitting, catastrophic forgetting |
| **Time to deploy** | Minutes | Days | Weeks |

---

## Interview Questions & Answers

### Q1: When would you choose RAG over fine-tuning?

**Answer:**
RAG when:
- Your data changes frequently (runbooks, docs, policies)
- You need source attribution ("this answer came from runbook X")
- You don't have thousands of training examples
- You need it deployed this week, not next month

Fine-tuning when:
- You need the model to behave differently (custom tone, domain jargon)
- Latency is critical and you can't afford retrieval overhead
- You have a large, stable labeled dataset
- The task is narrow and repetitive (classification, extraction)

**CloudOps Agent tie-in:** We chose RAG because our runbooks update weekly. Fine-tuning would mean retraining every time an SRE writes a new runbook. With RAG, we just upload the new runbook to S3, re-embed it, and it's immediately available.

---

### Q2: What is prompt engineering and when is it enough?

**Answer:**
Prompt engineering is designing the input text to get better output from the LLM without modifying the model or adding external data.

It's enough when:
- The task is generic (summarization, translation, formatting)
- The model already knows the domain (public AWS docs, K8s concepts)
- You need quick iteration (minutes, not days)

Techniques:
- **Zero-shot:** "Classify this log as ERROR, WARNING, or INFO"
- **Few-shot:** Provide 3–5 examples in the prompt
- **Chain-of-thought:** "Think step by step: first identify the error, then..."
- **System prompts:** "You are an SRE with 10 years of experience..."

**CloudOps Agent tie-in:** We use prompt engineering for the triage output format — structured JSON with severity, hypothesis, and remediation fields. The prompt template ensures consistent output regardless of the incident type.

---

### Q3: Explain how RAG works step by step.

**Answer:**

```
Step 1: INDEXING (one-time setup)
  Documents (runbooks, wikis) → Chunk into passages
    → Generate embeddings (Bedrock Titan Embeddings)
    → Store in vector database (FAISS / OpenSearch / Pinecone)

Step 2: RETRIEVAL (at query time)
  User query → Generate query embedding
    → Vector similarity search → Top-K relevant chunks

Step 3: AUGMENTATION
  Original query + Retrieved chunks → Combined prompt

Step 4: GENERATION
  Combined prompt → LLM (Bedrock Claude) → Answer with context
```

Key decisions:
- **Chunk size:** 500–1000 tokens (too small = no context, too large = noise)
- **Top-K:** 3–5 documents (too many = diluted context, too few = missing info)
- **Embedding model:** Must match at index time and query time
- **Reranking:** Optional step between retrieval and augmentation to improve relevance

**CloudOps Agent tie-in:** We index ~200 runbooks into FAISS. When an anomaly triggers, we embed the anomaly summary, retrieve the 3 most relevant runbooks, and inject them into the Claude prompt as context.

---

### Q4: What are the failure modes of RAG?

**Answer:**

| Failure Mode | Cause | Fix |
|-------------|-------|-----|
| **Wrong retrieval** | Query doesn't match relevant docs | Better chunking, add metadata filters |
| **Outdated embeddings** | Docs changed but index wasn't rebuilt | Automated re-indexing pipeline |
| **Context window overflow** | Too many retrieved docs | Limit top-K, summarize before injection |
| **Hallucination despite RAG** | Model ignores context | Add "ONLY use provided context" in prompt |
| **Latency spike** | Large vector DB or slow embedding | Cache frequent queries, use approximate NN |

**CloudOps Agent tie-in:** We hit the "wrong retrieval" failure early — anomaly summaries were too short for good embeddings. Fix: we concatenate the anomaly summary + top 5 log lines + namespace name before embedding the query.

---

### Q5: Can you combine all three approaches?

**Answer:**
Yes — they're not mutually exclusive. The production pattern is:

```
Prompt Engineering (always — design good prompts)
  + RAG (for domain knowledge that changes)
  + Fine-Tuning (optional — for specialized behavior)
```

Example flow:
1. Fine-tune a small model to classify incident severity (P1–P4) — fast, cheap, specialized
2. Use RAG to retrieve relevant runbooks for that severity class
3. Use prompt engineering to structure the final triage output from Claude

**CloudOps Agent tie-in:** We use prompt engineering (structured output format) + RAG (runbook retrieval). We're evaluating fine-tuning a small classifier model to pre-filter which runbook category to search, reducing retrieval latency by 40%.

---

## Interviewer Tips

- They want to hear **trade-offs**, not just definitions
- Always mention **cost** and **time-to-deploy** — these are real business constraints
- If you can say "we chose X because Y, and here's what we'd do differently," you win
- Connect it to a real system you've built or designed
