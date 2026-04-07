# RAG with Amazon Bedrock

> Building production RAG pipelines on AWS using Bedrock, S3, and vector search.

---

## Why Bedrock for RAG?

| Feature | Bedrock | Self-hosted (vLLM on EKS) |
|---------|---------|--------------------------|
| GPU management | None — fully managed | You manage GPU nodes, drivers, CUDA |
| Models available | Claude, Titan, Llama, Mistral, Cohere | Any open-source model |
| Cost model | Per-token (pay as you go) | Per-hour (GPU instances always running) |
| Latency | ~1–3s for 1K tokens | ~0.5–2s (depends on hardware) |
| Scale | Auto-scales | You manage HPA/Karpenter |
| Data privacy | Your data never leaves your AWS account | Same — your infra |
| Best for | Production workloads, enterprise compliance | High-volume, cost-sensitive, custom models |

---

## Interview Questions & Answers

### Q1: Walk me through building a RAG system with Bedrock.

**Answer:**

**Step 1: Prepare your knowledge base**
```python
import boto3

s3 = boto3.client('s3')

# Upload runbooks to S3
for runbook in runbooks_directory:
    s3.upload_file(
        Filename=runbook.path,
        Bucket='cloudops-runbooks',
        Key=f'runbooks/{runbook.name}'
    )
```

**Step 2: Create embeddings with Titan**
```python
bedrock = boto3.client('bedrock-runtime')

def create_embedding(text):
    response = bedrock.invoke_model(
        modelId='amazon.titan-embed-text-v2:0',
        body=json.dumps({
            'inputText': text,
            'dimensions': 1024,
            'normalize': True
        })
    )
    return json.loads(response['body'].read())['embedding']
```

**Step 3: Store in vector database**
Options:
- **Amazon OpenSearch Serverless** (managed, k-NN plugin)
- **FAISS** (in-memory, fast, self-managed)
- **Pinecone / Weaviate** (third-party managed)

```python
import faiss
import numpy as np

dimension = 1024
index = faiss.IndexFlatIP(dimension)  # inner product similarity

for chunk in document_chunks:
    embedding = create_embedding(chunk.text)
    index.add(np.array([embedding]).astype('float32'))

faiss.write_index(index, 'runbooks.index')
```

**Step 4: Query with RAG**
```python
def rag_query(question):
    # Embed the question
    query_embedding = create_embedding(question)

    # Retrieve top-3 relevant chunks
    distances, indices = index.search(
        np.array([query_embedding]).astype('float32'), k=3
    )
    relevant_chunks = [document_chunks[i].text for i in indices[0]]

    # Build augmented prompt
    context = "\n---\n".join(relevant_chunks)
    prompt = f"""Use ONLY the following context to answer the question.
If the context doesn't contain the answer, say "I don't have enough information."

Context:
{context}

Question: {question}

Answer:"""

    # Generate with Claude via Bedrock
    response = bedrock.invoke_model(
        modelId='anthropic.claude-3-5-sonnet-20241022-v2:0',
        body=json.dumps({
            'anthropic_version': 'bedrock-2023-05-31',
            'messages': [{'role': 'user', 'content': prompt}],
            'max_tokens': 1024,
            'temperature': 0.1
        })
    )
    return json.loads(response['body'].read())['content'][0]['text']
```

---

### Q2: What's the difference between Bedrock Knowledge Bases and building your own RAG?

**Answer:**

| | Bedrock Knowledge Bases (managed) | Build your own RAG |
|---|---|---|
| **Setup time** | 30 minutes (point to S3, done) | Days–weeks |
| **Chunking** | Automatic | You control chunk size, overlap |
| **Vector store** | OpenSearch Serverless (auto) | FAISS, Pinecone, pgvector — your choice |
| **Customization** | Limited (fixed chunking strategy) | Full control over every step |
| **Cost** | Higher (managed markup) | Lower at scale |
| **Best for** | PoC, small teams, fast deployment | Production, custom requirements |

**CloudOps Agent tie-in:** We started with Bedrock Knowledge Bases for the PoC (2-day setup). Moved to custom RAG (FAISS + custom chunking) in production because we needed metadata filtering — retrieve runbooks for a specific namespace, not just the most similar text.

---

### Q3: How do you handle Bedrock IAM and security?

**Answer:**

```hcl
# IRSA (IAM Roles for Service Accounts) — K8s pod gets Bedrock access
resource "aws_iam_role" "cloudops_agent" {
  name = "cloudops-agent-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Principal = {
        Federated = aws_iam_openid_connect_provider.eks.arn
      }
      Action = "sts:AssumeRoleWithWebIdentity"
      Condition = {
        StringEquals = {
          "${aws_iam_openid_connect_provider.eks.url}:sub" =
            "system:serviceaccount:cloudops:cloudops-agent"
        }
      }
    }]
  })
}

resource "aws_iam_role_policy" "bedrock_invoke" {
  role = aws_iam_role.cloudops_agent.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect   = "Allow"
      Action   = ["bedrock:InvokeModel"]
      Resource = [
        "arn:aws:bedrock:us-east-1::foundation-model/anthropic.claude-*",
        "arn:aws:bedrock:us-east-1::foundation-model/amazon.titan-*"
      ]
    }]
  })
}
```

Key security points:
- **IRSA** — pod-level IAM, not node-level (principle of least privilege)
- **VPC Endpoints** — Bedrock calls stay within AWS network, no internet
- **Model access control** — Only approved models (Claude, Titan), not all models
- **Data residency** — Bedrock doesn't store your prompts or responses (by default)
- **CloudTrail logging** — Every Bedrock API call is logged for audit

---

### Q4: How do you optimize RAG performance?

**Answer:**

| Optimization | What it does | Impact |
|-------------|-------------|--------|
| **Chunk overlap** | 10–20% overlap between chunks | Prevents losing context at boundaries |
| **Metadata filtering** | Filter by namespace, service, severity before vector search | 3–5x faster retrieval |
| **Hybrid search** | Combine vector similarity + keyword (BM25) | Better recall for exact terms |
| **Reranking** | After retrieval, rerank results with a cross-encoder | 20–30% relevance improvement |
| **Caching** | Cache embeddings for frequent queries | 10x latency reduction for repeats |
| **Streaming** | Use Bedrock `InvokeModelWithResponseStream` | Lower time-to-first-token |

---

### Q5: What are the costs?

**Answer (approximate, us-east-1):**

| Component | Cost |
|-----------|------|
| Titan Embeddings | $0.0001 / 1K tokens |
| Claude 3.5 Sonnet (input) | $0.003 / 1K tokens |
| Claude 3.5 Sonnet (output) | $0.015 / 1K tokens |
| OpenSearch Serverless | ~$700/month (2 OCU minimum) |
| FAISS on EKS | $0 (runs in your pod memory) |

**Example:** 100 incidents/day × 2K input tokens × 500 output tokens = ~$1.35/day for Bedrock. Extremely cheap compared to running GPU instances.

---

## Interviewer Tips

- Bedrock is AWS's answer to OpenAI API — managed, no GPU, pay-per-token
- Always mention IRSA for security — interviewers love hearing "least privilege at pod level"
- Know the difference between Bedrock Knowledge Bases (managed) and custom RAG (DIY)
- Cost comparison between Bedrock and self-hosted LLM is a common senior-level question
