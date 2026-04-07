# AWS Services for Interviews — Top 30

> The services that come up in 90% of Cloud/DevOps/SRE interviews, with CloudOps Agent examples.

---

## The 30 Services You Must Know

### Compute & Containers

| Service | What it does | CloudOps Agent usage | Interview frequency |
|---------|-------------|---------------------|-------------------|
| **EC2** | Virtual machines | Bastion hosts for SSH | Very High |
| **EKS** | Managed Kubernetes | Runs the agent + all workloads | Very High |
| **Lambda** | Serverless functions | Slack notification handler | High |
| **ECS/Fargate** | Container orchestration (simpler than EKS) | Not used (we chose EKS) | Medium |

### Networking

| Service | What it does | CloudOps Agent usage | Interview frequency |
|---------|-------------|---------------------|-------------------|
| **VPC** | Virtual network | Isolates all components | Very High |
| **ALB** | Load balancer (Layer 7) | Exposes agent API | Very High |
| **Route 53** | DNS | cloudops-agent.internal.company.com | High |
| **CloudFront** | CDN | Not used (internal tool) | Medium |
| **VPC Endpoints** | Private access to AWS services | Bedrock, S3, DynamoDB — no internet | High |

### Storage & Database

| Service | What it does | CloudOps Agent usage | Interview frequency |
|---------|-------------|---------------------|-------------------|
| **S3** | Object storage | Runbooks, FAISS index, log archives | Very High |
| **DynamoDB** | NoSQL database | Feedback storage, incident metadata | High |
| **RDS** | Managed SQL | Not used (DynamoDB fits better) | High |
| **OpenSearch** | Search & analytics | Log store + anomaly detection | Medium |

### AI/ML

| Service | What it does | CloudOps Agent usage | Interview frequency |
|---------|-------------|---------------------|-------------------|
| **Bedrock** | Managed LLM API | Claude + Titan invocation | Growing fast |
| **SageMaker** | ML model training/hosting | Future: custom classifier model | Medium |

### Security & Identity

| Service | What it does | CloudOps Agent usage | Interview frequency |
|---------|-------------|---------------------|-------------------|
| **IAM** | Access control | IRSA roles for pods | Very High |
| **KMS** | Encryption keys | Encrypt S3 runbooks, DynamoDB | High |
| **Secrets Manager** | Store secrets | API keys, Slack webhook URL | High |
| **GuardDuty** | Threat detection | Monitors for anomalous API calls | Medium |
| **WAF** | Web firewall | Protects agent API endpoint | Medium |

### Observability & Management

| Service | What it does | CloudOps Agent usage | Interview frequency |
|---------|-------------|---------------------|-------------------|
| **CloudWatch** | Metrics + logs + alarms | Bedrock API latency monitoring | Very High |
| **CloudTrail** | API audit logging | Tracks who called Bedrock, when | High |
| **SNS** | Pub/sub messaging | Incident notifications → Slack | High |
| **SQS** | Message queue | Buffer between anomaly detector and agent | High |
| **EventBridge** | Event routing | Schedule periodic runbook re-indexing | Medium |

### Infrastructure as Code

| Service | What it does | CloudOps Agent usage | Interview frequency |
|---------|-------------|---------------------|-------------------|
| **CloudFormation** | AWS-native IaC | Not used (we use Terraform) | Medium |

### Data & Analytics

| Service | What it does | CloudOps Agent usage | Interview frequency |
|---------|-------------|---------------------|-------------------|
| **Glue** | ETL + Data Catalog | Future: incident data pipeline | Medium |
| **Athena** | SQL over S3 | Query archived incident logs | Medium |
| **MSK (Kafka)** | Streaming | Future: real-time log streaming | Medium |

---

## Interview Questions

### Q1: "Tell me about a project that uses multiple AWS services together."

**Answer (CloudOps Agent):**
"I designed an AI-powered operations agent that runs on EKS. Logs flow from application pods through Fluent Bit into OpenSearch. When the anomaly detection plugin fires, it sends an event to SQS. The agent pod picks it up, retrieves relevant runbooks from S3 using RAG with FAISS embeddings, then calls Amazon Bedrock (Claude 3.5 Sonnet) for intelligent triage. The result goes to SNS which triggers a Lambda function to post to Slack. All infrastructure is managed by Terraform, deployed via ArgoCD, with IAM following least privilege through IRSA. Bedrock calls go through VPC endpoints so nothing touches the public internet."

### Q2: "How do you decide between Lambda and EKS for a workload?"

**Answer:**

| Factor | Lambda | EKS |
|--------|--------|-----|
| Execution time | < 15 minutes | Unlimited |
| Cold start | Yes (100ms–10s) | No |
| Concurrency | 1000 default (soft limit) | You control |
| State | Stateless | Stateful possible |
| Cost at low volume | Cheaper | More expensive (always-on) |
| Cost at high volume | Expensive | Cheaper |
| GPU support | No | Yes |

"For CloudOps Agent, the core agent runs on EKS because it needs persistent connections to OpenSearch, maintains a FAISS index in memory, and processes incidents continuously. But the Slack notification handler is Lambda — it's a simple, stateless, infrequent task. We match the compute model to the workload pattern."

### Q3: "How do you secure inter-service communication?"

**Answer:**
"Three layers:
1. **VPC Endpoints** — Bedrock, S3, DynamoDB, SNS calls never leave the VPC. No internet gateway needed.
2. **IRSA** — Each pod has its own IAM role. The agent pod can call Bedrock but cannot access RDS. The Slack Lambda can publish to SNS but cannot call Bedrock.
3. **Security Groups** — OpenSearch only accepts traffic from the agent pod's security group. No broad CIDR rules.

Plus encryption: S3 uses KMS, DynamoDB uses encryption at rest, and all Bedrock calls are TLS 1.2+."
