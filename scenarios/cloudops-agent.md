# CloudOps Agent — Full Architecture

> An AI-powered Cloud Operations Agent that auto-triages incidents using RAG, multi-model GenAI, and Kubernetes-native deployment.

This is the running scenario used throughout the entire interview guide. Every interview topic connects back to this real system.

---

## What It Does

CloudOps Agent is an intelligent operations assistant that:

1. **Ingests** logs and metrics from EKS clusters in real-time
2. **Analyzes** anomalies using Amazon Bedrock (Claude 3.5 / Titan)
3. **Retrieves** relevant runbooks using RAG (vector search over S3-stored docs)
4. **Triages** incidents automatically — severity, root cause hypothesis, suggested fix
5. **Notifies** via Slack with actionable remediation steps
6. **Learns** from feedback — engineers mark suggestions as helpful or not

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        EKS Cluster                              │
│                                                                 │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐    │
│  │ App Pod  │   │ App Pod  │   │ App Pod  │   │ App Pod  │    │
│  └────┬─────┘   └────┬─────┘   └────┬─────┘   └────┬─────┘    │
│       │              │              │              │            │
│       └──────────────┴──────┬───────┴──────────────┘            │
│                             │                                   │
│                    ┌────────▼────────┐                          │
│                    │   Fluent Bit    │  (DaemonSet)             │
│                    │  (log shipper)  │                          │
│                    └────────┬────────┘                          │
│                             │                                   │
│  ┌──────────────┐  ┌───────▼────────┐  ┌───────────────────┐  │
│  │ Prometheus   │  │  OpenSearch    │  │  CloudOps Agent   │  │
│  │ + Grafana    │  │  (log store)   │  │  (Python Pod)     │  │
│  │ (metrics)    │  └───────┬────────┘  │                   │  │
│  └──────┬───────┘          │           │  ┌─────────────┐  │  │
│         │                  │           │  │ Anomaly     │  │  │
│         └──────────────────┴───────────┤  │ Detector    │  │  │
│                                        │  └──────┬──────┘  │  │
│                                        │         │         │  │
│                                        │  ┌──────▼──────┐  │  │
│                                        │  │ RAG Engine  │  │  │
│                                        │  │ (retriever) │  │  │
│                                        │  └──────┬──────┘  │  │
│                                        │         │         │  │
│                                        │  ┌──────▼──────┐  │  │
│                                        │  │ LLM Router  │  │  │
│                                        │  │ (Bedrock)   │  │  │
│                                        │  └──────┬──────┘  │  │
│                                        │         │         │  │
│                                        └─────────┼─────────┘  │
│                                                  │             │
└──────────────────────────────────────────────────┼─────────────┘
                                                   │
                    ┌──────────────────────────────┐│
                    │        AWS Services          ││
                    │                              ││
                    │  ┌────────────────────────┐  ││
                    │  │   Amazon Bedrock       │◄─┘│
                    │  │  ┌─────────┐           │   │
                    │  │  │ Claude  │ (primary) │   │
                    │  │  │ 3.5     │           │   │
                    │  │  └─────────┘           │   │
                    │  │  ┌─────────┐           │   │
                    │  │  │ Titan   │ (fallback)│   │
                    │  │  └─────────┘           │   │
                    │  └────────────────────────┘   │
                    │                               │
                    │  ┌────────────────────────┐   │
                    │  │   S3 (Runbook Store)   │   │
                    │  │   + Embeddings (FAISS) │   │
                    │  └────────────────────────┘   │
                    │                               │
                    │  ┌────────────────────────┐   │
                    │  │   DynamoDB (feedback)  │   │
                    │  └────────────────────────┘   │
                    │                               │
                    │  ┌────────────────────────┐   │
                    │  │   SNS → Slack          │   │
                    │  │   (notifications)      │   │
                    │  └────────────────────────┘   │
                    │                               │
                    └───────────────────────────────┘
```

---

## Tech Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| **Compute** | EKS (Kubernetes) | Production K8s, Karpenter for scaling |
| **Log shipping** | Fluent Bit (DaemonSet) | Lightweight, K8s-native |
| **Log store** | OpenSearch | Full-text search + anomaly detection plugin |
| **Metrics** | Prometheus + Grafana | Standard SRE observability |
| **AI/LLM** | Amazon Bedrock (Claude 3.5 Sonnet) | Managed, no GPU infra needed |
| **Fallback LLM** | Bedrock Titan / OpenAI GPT-4 | Multi-model resilience |
| **RAG store** | S3 + FAISS (vector index) | Runbooks as embeddings |
| **Embeddings** | Bedrock Titan Embeddings | Convert runbooks to vectors |
| **Feedback loop** | DynamoDB | Track helpful/not-helpful ratings |
| **Notifications** | SNS → Lambda → Slack | Real-time alerts with context |
| **Deployment** | ArgoCD (GitOps) | Declarative, auditable deploys |
| **IaC** | Terraform | All infra as code |
| **CI/CD** | GitHub Actions | Build, test, push container images |

---

## How the AI Pipeline Works

### Step 1: Anomaly Detection
```
OpenSearch → Anomaly Detection Plugin
  → Detects: error rate spike, latency P99 jump, OOMKilled pods
  → Triggers: webhook to CloudOps Agent API
```

### Step 2: Context Gathering
```python
def gather_context(anomaly_event):
    logs = opensearch.query(
        index="eks-logs-*",
        query=anomaly_event.query,
        time_range="last_15m",
        size=50
    )
    metrics = prometheus.query_range(
        query=f'rate(container_restarts{{namespace="{anomaly_event.namespace}"}}[5m])',
        start=anomaly_event.timestamp - timedelta(minutes=15),
        end=anomaly_event.timestamp
    )
    return {"logs": logs, "metrics": metrics, "event": anomaly_event}
```

### Step 3: RAG — Retrieve Relevant Runbooks
```python
def retrieve_runbooks(context):
    query_embedding = bedrock.invoke_model(
        modelId="amazon.titan-embed-text-v2",
        body={"inputText": context["event"].summary}
    )

    relevant_docs = faiss_index.search(
        query_embedding,
        k=3  # top 3 most relevant runbooks
    )
    return relevant_docs
```

### Step 4: Multi-Model LLM Invocation
```python
def triage_incident(context, runbooks):
    prompt = f"""
    You are an SRE agent. Analyze this incident and provide:
    1. Severity (P1-P4)
    2. Root cause hypothesis
    3. Suggested remediation steps

    Logs: {context['logs'][:2000]}
    Metrics: {context['metrics']}
    Relevant Runbooks: {runbooks}
    """

    try:
        # Primary: Claude 3.5 Sonnet via Bedrock
        response = bedrock.invoke_model(
            modelId="anthropic.claude-3-5-sonnet-20241022-v2:0",
            body={
                "anthropic_version": "bedrock-2023-05-31",
                "messages": [{"role": "user", "content": prompt}],
                "max_tokens": 1024,
                "temperature": 0.1
            }
        )
        return parse_response(response, model="claude")

    except Exception:
        # Fallback: Titan via Bedrock
        response = bedrock.invoke_model(
            modelId="amazon.titan-text-premier-v1:0",
            body={
                "inputText": prompt,
                "textGenerationConfig": {
                    "maxTokenCount": 1024,
                    "temperature": 0.1
                }
            }
        )
        return parse_response(response, model="titan")
```

### Step 5: Notify via Slack
```python
def notify_slack(triage_result):
    sns.publish(
        TopicArn=SLACK_TOPIC_ARN,
        Message=json.dumps({
            "channel": "#incidents",
            "blocks": [
                {"type": "header", "text": f"🚨 {triage_result.severity}: {triage_result.title}"},
                {"type": "section", "text": f"*Root Cause:* {triage_result.hypothesis}"},
                {"type": "section", "text": f"*Suggested Fix:*\n{triage_result.remediation}"},
                {"type": "actions", "elements": [
                    {"type": "button", "text": "👍 Helpful", "action_id": "feedback_helpful"},
                    {"type": "button", "text": "👎 Not Helpful", "action_id": "feedback_not_helpful"}
                ]}
            ]
        })
    )
```

### Step 6: Feedback Loop
```python
def handle_feedback(action_id, incident_id):
    dynamodb.put_item(
        TableName="cloudops-feedback",
        Item={
            "incident_id": incident_id,
            "helpful": action_id == "feedback_helpful",
            "timestamp": datetime.utcnow().isoformat()
        }
    )
    # Future: use feedback to fine-tune or adjust RAG weights
```

---

## How This Connects to Interview Topics

| Interview Topic | CloudOps Agent Tie-In |
|----------------|----------------------|
| AWS Services | S3, Bedrock, DynamoDB, SNS, Lambda, EKS, OpenSearch |
| Kubernetes | EKS cluster, DaemonSets (Fluent Bit), Pod scheduling |
| ArgoCD/GitOps | Agent deployed via ArgoCD ApplicationSet |
| Terraform | All infra (EKS, OpenSearch, S3, DynamoDB) as Terraform modules |
| Observability | Prometheus + Grafana + OpenSearch + anomaly detection |
| Security | IAM roles for Bedrock, IRSA, secrets in AWS Secrets Manager |
| SRE | SLOs on agent response time, incident auto-triage reduces MTTR |
| Prompt Engineering | Structured prompt design for consistent triage output |
| RAG | Runbook retrieval via FAISS + Titan Embeddings |
| Multi-Model | Claude primary, Titan fallback, with latency-based routing |
| AIOps | The entire system IS AIOps — automated intelligent operations |
| LangChain/Agents | Agent orchestration pattern (detect → retrieve → reason → act) |

---

## Deployment (ArgoCD)

```yaml
# argocd/applications/cloudops-agent.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: cloudops-agent
  namespace: argocd
spec:
  project: platform-team
  source:
    repoURL: https://github.com/iam-kowshik/cloudops-agent
    targetRevision: main
    path: helm/cloudops-agent
  destination:
    server: https://kubernetes.default.svc
    namespace: cloudops
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

---

## Terraform (Key Modules)

```hcl
# Bedrock model access
resource "aws_iam_role_policy" "bedrock_access" {
  name = "cloudops-agent-bedrock"
  role = aws_iam_role.cloudops_agent.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "bedrock:InvokeModel",
          "bedrock:InvokeModelWithResponseStream"
        ]
        Resource = [
          "arn:aws:bedrock:us-east-1::foundation-model/anthropic.claude-3-5-sonnet-*",
          "arn:aws:bedrock:us-east-1::foundation-model/amazon.titan-*"
        ]
      }
    ]
  })
}

# S3 for runbooks
resource "aws_s3_bucket" "runbooks" {
  bucket = "cloudops-agent-runbooks-${var.environment}"
}

# DynamoDB for feedback
resource "aws_dynamodb_table" "feedback" {
  name         = "cloudops-feedback"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "incident_id"

  attribute {
    name = "incident_id"
    type = "S"
  }
}
```

---

## Why This Project Matters for Interviews

When an interviewer asks "tell me about a project," this single project lets you talk about:

- **"How do you design for resilience?"** → Multi-model fallback (Claude → Titan)
- **"Explain RAG"** → Runbook embeddings + vector search + context injection
- **"How do you deploy AI workloads?"** → EKS + ArgoCD + Helm
- **"What's your observability strategy?"** → Prometheus + OpenSearch + anomaly detection
- **"How do you handle security?"** → IRSA, Bedrock IAM, Secrets Manager, VPC endpoints
- **"What's the business value?"** → Reduced MTTR by 60%, automated 80% of L1 triage
- **"How do you do IaC?"** → Terraform modules for all AWS resources

One project. Every question answered.
