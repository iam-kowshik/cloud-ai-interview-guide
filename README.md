# Cloud & AI Interview Guide — by Kowshik Sakinala

> Real questions. Production answers. AI + Cloud combined.

This is not another generic interview prep repo. Every answer includes **real architecture**, **production scenarios**, and a running example: **building an AI-powered Cloud Operations Agent (CloudOps Agent)** that ties together AWS, Kubernetes, GenAI, and observability.

---

## What Makes This Different

| Other interview guides | This guide |
|----------------------|------------|
| Textbook definitions | Production war stories |
| Single-domain (just AWS or just K8s) | Cross-domain: Cloud + AI + DevOps + Security |
| No code | Working scenario with architecture diagrams |
| Surface-level answers | Deep answers with "what interviewers actually want to hear" |

---

## The Running Scenario: CloudOps Agent

Throughout this guide, we use a single real-world project as the connecting thread:

### Scenario 1: CloudOps Agent (DevOps/SRE focus)
An AI-powered operations agent built on AWS that:
- Ingests logs from EKS clusters via Fluent Bit → OpenSearch
- Uses **Amazon Bedrock** (Claude/Titan) for intelligent log analysis
- Implements **RAG** over runbooks stored in S3
- Supports **multi-model invocation** (Claude → Titan fallback)
- Auto-triages incidents and suggests remediation via Slack

→ Full architecture: [scenarios/cloudops-agent.md](scenarios/cloudops-agent.md)

### Scenario 2: MetaLink Scout (AI + Business/Supply Chain focus)
An AI-powered procurement assistant that:
- Answers "Is part X available? What's the lead time?" in seconds
- Uses **RAG** to search internal BOM/supplier databases
- Uses **MCP (Model Context Protocol)** to call DigiKey, Mouser, Arrow APIs in real-time
- **LLM combines** internal data + live external data into actionable recommendations
- Supports price comparison, alternate part discovery, and contract optimization

→ Full architecture: [scenarios/metalink-scout.md](scenarios/metalink-scout.md)

Together, these two scenarios cover every topic in the guide — Cloud, AI, Kubernetes, RAG, MCP, Observability, Security, IaC, and business impact.

---

## Table of Contents

### Cloud & DevOps

| # | Topic | File |
|---|-------|------|
| 1 | AWS Services for Interviews (Top 30) | [cloud-devops/01-aws-services.md](cloud-devops/01-aws-services.md) |
| 2 | Kubernetes Architecture & Scaling | [cloud-devops/02-kubernetes.md](cloud-devops/02-kubernetes.md) |
| 3 | ArgoCD & GitOps Patterns | [cloud-devops/03-argocd-gitops.md](cloud-devops/03-argocd-gitops.md) |
| 4 | Terraform at Scale | [cloud-devops/04-terraform.md](cloud-devops/04-terraform.md) |
| 5 | Observability (Prometheus, ELK, Splunk, Datadog) | [cloud-devops/05-observability.md](cloud-devops/05-observability.md) |
| 6 | CI vs CD vs CD (Continuous Delivery vs Deployment) | [cloud-devops/06-cicd.md](cloud-devops/06-cicd.md) |
| 7 | Networking (VPC, ALB, DNS, Service Mesh) | [cloud-devops/07-networking.md](cloud-devops/07-networking.md) |
| 8 | Security (IAM, Vault, WAF, DevSecOps) | [cloud-devops/08-security.md](cloud-devops/08-security.md) |
| 9 | SRE Practices (SLO/SLI, Incident Response, On-Call) | [cloud-devops/09-sre.md](cloud-devops/09-sre.md) |
| 10 | Multi-Cloud Architecture (EKS + AKS + GKE) | [cloud-devops/10-multi-cloud.md](cloud-devops/10-multi-cloud.md) |

### AI & GenAI

| # | Topic | File |
|---|-------|------|
| 11 | GenAI Layers Explained | [ai-genai/11-genai-layers.md](ai-genai/11-genai-layers.md) |
| 12 | Prompt Engineering vs RAG vs Fine-Tuning | [ai-genai/12-prompt-vs-rag-vs-finetune.md](ai-genai/12-prompt-vs-rag-vs-finetune.md) |
| 13 | RAG with Amazon Bedrock | [ai-genai/13-rag-bedrock.md](ai-genai/13-rag-bedrock.md) |
| 14 | GenAI Multi-Model Invocation | [ai-genai/14-multi-model-invocation.md](ai-genai/14-multi-model-invocation.md) |
| 15 | AIOps vs MLOps vs LLMOps | [ai-genai/15-aiops-mlops-llmops.md](ai-genai/15-aiops-mlops-llmops.md) |
| 16 | LangChain & Agentic Workflows | [ai-genai/16-langchain-agents.md](ai-genai/16-langchain-agents.md) |
| 17 | GPU Scheduling on Kubernetes | [ai-genai/17-gpu-scheduling.md](ai-genai/17-gpu-scheduling.md) |
| 18 | Vector Databases & Embeddings | [ai-genai/18-vector-databases.md](ai-genai/18-vector-databases.md) |

### Scenarios

| # | Scenario | File |
|---|----------|------|
| S1 | CloudOps Agent — AI-Powered Incident Triage (DevOps/SRE) | [scenarios/cloudops-agent.md](scenarios/cloudops-agent.md) |
| S2 | MetaLink Scout — AI Supply Chain Agent (RAG + MCP) | [scenarios/metalink-scout.md](scenarios/metalink-scout.md) |
| S3 | Platform vs Developer Team | [scenarios/platform-vs-dev-team.md](scenarios/platform-vs-dev-team.md) |
| S4 | Event-Driven vs Microservice Architecture | [scenarios/event-driven-vs-microservice.md](scenarios/event-driven-vs-microservice.md) |

---

## How to Use This Guide

1. **Read the CloudOps Agent scenario first** — it's the thread that connects everything
2. **Study topics in order** — Cloud → AI → Scenarios
3. **Each topic has**: Questions → Detailed Answers → "CloudOps Agent" tie-in → Interviewer Tips
4. **Star this repo** and share it — help others preparing for Cloud + AI roles

---

## About

Built by [Kowshik Sakinala](https://www.linkedin.com/in/kowshik-s-b20337179/) — Platform Engineer specializing in ArgoCD, GPU Infrastructure, Multi-Cloud Kubernetes, and AI Platform Engineering.

- Newsletter: [Kowshik's Cloud & AI Weekly](https://kowshiksakinala.beehiiv.com)
- Blog: [kowshiksakinala.hashnode.dev](https://kowshiksakinala.hashnode.dev)
- YouTube: [youtube.com/@kowshik.sakinala](https://youtube.com/@kowshik.sakinala)
- Twitter: [@kowshiksakinala](https://twitter.com/kowshiksakinala)
