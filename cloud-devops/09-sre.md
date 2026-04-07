# SRE Interview Guide — Release Engineering, Observability & Incident Response

> Tailored for: Senior SRE – Release & Observability roles (Kubernetes + AWS)
> Prep time: Read through tonight, you'll be ready for tomorrow.

---

## The 20 Questions You'll Get Asked

### Section 1: Release Engineering & Deployment

#### Q1: "Walk me through your release process."

**Answer:**
"Our release pipeline follows a GitOps model:

1. Developer opens PR → GitHub Actions runs unit tests + SAST (SonarQube)
2. PR merged to `main` → CI builds container image → pushes to ECR with git SHA tag
3. CI updates Helm values in the GitOps repo (image tag)
4. ArgoCD detects the change → syncs to staging automatically
5. Smoke tests + integration tests run against staging
6. Promotion to production: another PR to update prod values → ArgoCD syncs

For high-risk changes, we use **canary deployments** via Argo Rollouts — 10% → 30% → 50% → 100% with automatic rollback if error rate exceeds SLO threshold."

#### Q2: "How do you handle rollbacks?"

**Answer:**
"Three levels of rollback, fastest first:

1. **Instant (seconds):** ArgoCD → click 'Rollback' in UI or `argocd app rollback <app> <revision>`. Reverts to previous Git commit.

2. **Canary abort (seconds):** Argo Rollouts detects degraded metrics → automatically aborts and routes 100% traffic back to stable version. No human intervention.

3. **Git revert (minutes):** `git revert <commit>` on the GitOps repo → ArgoCD auto-syncs the reverted state. Full audit trail.

The key: we never `kubectl apply` manually in production. Everything goes through Git, so rollback = `git revert`. Auditable, repeatable, safe."

#### Q3: "Blue/Green vs Canary vs Rolling — when do you use each?"

**Answer:**

| Strategy | How it works | When to use | Risk |
|----------|-------------|-------------|------|
| **Rolling** | Replace pods gradually (25% at a time) | Low-risk changes, config updates | Medium — partial rollout can cause mixed versions |
| **Blue/Green** | Run 2 full environments, switch traffic instantly | Database migrations, breaking API changes | Low risk, high cost (2x resources) |
| **Canary** | Route small % of traffic to new version, monitor, expand | Most production deployments | Lowest risk, but needs good observability |

"We default to **canary** for application deployments (Argo Rollouts handles the traffic split via Istio/ALB). Blue/green for infrastructure changes like EKS version upgrades. Rolling for non-critical services where we don't need traffic shaping."

#### Q4: "How do you manage deployment to multiple environments?"

**Answer:**
```
GitOps repo structure:
├── base/                    # Shared Helm chart / Kustomize base
├── environments/
│   ├── dev/
│   │   └── values.yaml      # Dev-specific overrides
│   ├── staging/
│   │   └── values.yaml      # Staging-specific overrides
│   └── prod/
│       └── values.yaml      # Prod-specific overrides (replicas, resources, etc.)
```

"ArgoCD ApplicationSet generates one Application per environment from a single template. Promotion is a PR that updates the image tag in the next environment's values file. We enforce PR approvals for prod — no auto-sync to production without review."

---

### Section 2: Kubernetes Operations

#### Q5: "A pod is in CrashLoopBackOff. Walk me through troubleshooting."

**Answer:**
"Systematic approach:

```bash
# 1. Check events
kubectl describe pod <pod> -n <ns>
# Look for: OOMKilled, ImagePullBackOff, FailedScheduling, readiness probe failures

# 2. Check logs (current + previous crash)
kubectl logs <pod> -n <ns>
kubectl logs <pod> -n <ns> --previous

# 3. Check resource limits
kubectl top pod <pod> -n <ns>
# Compare against limits in the deployment spec

# 4. Check if it's a config issue
kubectl get configmap,secret -n <ns>
# Verify env vars, mounted volumes, external dependencies

# 5. Check node health
kubectl describe node <node>
# Look for: DiskPressure, MemoryPressure, PIDPressure
```

Most common causes: OOMKilled (memory limit too low), failed readiness/liveness probes (wrong port or path), missing config/secret, dependency not reachable (DNS, network policy)."

#### Q6: "How do you manage Kubernetes upgrades in production?"

**Answer:**
"EKS version upgrades are our highest-risk change. The process:

1. **Pre-flight:** Check deprecation APIs (`kubectl get --raw /metrics | grep apiserver_requested_deprecated_apis`), test in staging for 1 week
2. **Control plane first:** `terraform apply` updates EKS control plane version. Zero downtime — AWS handles this.
3. **Node groups:** Karpenter nodes are easier — update the AMI family version, Karpenter rolls nodes automatically via drift detection. For managed node groups: blue/green — launch new node group, cordon old, drain, delete.
4. **Validation:** Run full integration test suite, check all ArgoCD apps are synced and healthy, verify Prometheus/Grafana dashboards
5. **Rollback plan:** Keep old node group for 24 hours. If issues, uncordon old nodes and cordon new ones."

#### Q7: "How do you handle secrets in Kubernetes?"

**Answer:**
"We use External Secrets Operator (ESO) synced with AWS Secrets Manager:

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: app-credentials
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secrets-manager
    kind: ClusterSecretStore
  target:
    name: app-credentials
  data:
    - secretKey: DB_PASSWORD
      remoteRef:
        key: prod/app/db-password
```

Why ESO over alternatives:
- Secrets Manager handles rotation (Lambda-based)
- ESO syncs to K8s Secrets automatically on refresh
- No secrets in Git (ever)
- For service-to-AWS access: IRSA (no secrets needed, IAM role assumed by pod)"

---

### Section 3: Observability & Monitoring

#### Q8: "Describe your monitoring stack."

**Answer:**
```
Metrics:    Prometheus → Grafana (dashboards + alerting)
Logs:       Fluent Bit (DaemonSet) → Splunk / OpenSearch
Traces:     OpenTelemetry Collector → Jaeger / X-Ray
Alerting:   Prometheus AlertManager → PagerDuty / OpsGenie → Slack
Uptime:     Synthetic monitoring (external health checks)
```

"We run Prometheus with Thanos for long-term storage and multi-cluster federation. Grafana dashboards are version-controlled in Git and deployed via ArgoCD. Every team owns their dashboards but we provide a standard SRE template."

#### Q9: "How do you design SLOs and SLIs?"

**Answer:**
"Start from the user experience, not the system metrics.

**Example — API service SLO:**

| SLI (what we measure) | SLO (our target) | Error budget |
|----------------------|------------------|-------------|
| Request success rate | 99.9% over 30 days | 43.2 minutes downtime/month |
| Latency P99 | < 500ms | 0.1% of requests can exceed |
| Availability | 99.95% | 21.6 minutes downtime/month |

**How we implement it:**
```yaml
# Prometheus recording rule for SLI
- record: sli:http_request_success:rate5m
  expr: |
    sum(rate(http_requests_total{status!~"5.."}[5m]))
    /
    sum(rate(http_requests_total[5m]))

# Alert when error budget is burning too fast
- alert: ErrorBudgetBurnRate
  expr: |
    sli:http_request_success:rate5m < 0.999
  for: 5m
  labels:
    severity: page
```

The error budget drives engineering decisions: if we've burned 80% of the budget, we freeze feature releases and focus on reliability."

#### Q10: "Splunk vs Prometheus vs Grafana vs Datadog — how do you decide?"

**Answer:**

| Tool | Best for | Weakness | Cost model |
|------|---------|----------|-----------|
| **Prometheus + Grafana** | Metrics, K8s-native, real-time dashboards | No logs, retention limited | Free (self-hosted) |
| **Splunk** | Log analytics, compliance, search at scale | Expensive, steep learning curve | Per GB ingested ($$$) |
| **Datadog** | All-in-one (metrics + logs + traces + APM) | Very expensive at scale | Per host + per GB |
| **ELK/OpenSearch** | Log search, free alternative to Splunk | Operational overhead | Free (self-hosted) |
| **CloudWatch** | AWS-native, simple setup | Limited dashboards, slow queries | Per metric + per GB |

"We use Prometheus + Grafana for metrics (K8s-native, free, fast), Splunk for logs (company standard, compliance requirement), and OpenTelemetry as the collection layer so we can swap backends without changing application code."

---

### Section 4: Incident Response

#### Q11: "Walk me through your incident response process."

**Answer:**
"We follow a structured incident management framework:

**Detection (0–5 min):**
- PagerDuty alert fires (from Prometheus AlertManager)
- On-call SRE acknowledges within 5 minutes
- Auto-created Slack channel: `#incident-YYYY-MM-DD-<title>`

**Triage (5–15 min):**
- Severity classification: P1 (customer-facing outage) → P4 (minor degradation)
- P1/P2: Incident Commander declared, war room opened
- Check dashboards: Grafana → error rate, latency, pod health, node health

**Mitigation (15–60 min):**
- Priority: restore service first, investigate root cause later
- Common mitigations: rollback deployment, scale up pods, failover to healthy AZ, toggle feature flag
- All actions documented in Slack thread in real-time

**Resolution:**
- Service restored, monitoring confirms metrics back to normal
- Incident ticket updated with timeline

**Post-mortem (within 48 hours):**
- Blameless post-mortem document
- Timeline, root cause, impact, what worked, what didn't
- Action items with owners and deadlines
- Shared with engineering org"

#### Q12: "Tell me about a production incident you resolved."

**Answer (CloudOps Agent scenario):**
"We had a P1 at 2am — our API latency P99 spiked from 200ms to 8 seconds. PagerDuty fired.

**What happened:**
1. Checked Grafana: request rate was normal, but latency was spiked
2. Checked pod metrics: CPU normal, memory climbing
3. Checked logs in Splunk: thousands of `connection timeout` errors to the database
4. Root cause: RDS connection pool exhaustion. A new feature released that afternoon was holding connections open without closing them properly.

**What I did:**
1. Immediate: rolled back the deployment via ArgoCD (2 minutes)
2. Confirmed latency dropped back to normal
3. Next day: identified the leaked connection in code review, added connection pool monitoring, added an alert for active connections > 80% of pool size

**Prevention:** Added a pre-production load test gate in our CI pipeline that catches connection leaks."

---

### Section 5: AWS & Infrastructure

#### Q13: "How do you manage infrastructure as code?"

**Answer:**
"All infrastructure is Terraform, organized as:

```
terraform/
├── modules/
│   ├── eks/           # EKS cluster + node groups
│   ├── networking/    # VPC, subnets, security groups
│   ├── observability/ # Prometheus, Grafana, OpenSearch
│   └── security/      # IAM, KMS, Secrets Manager
├── environments/
│   ├── dev/
│   │   ├── main.tf    # Calls modules with dev values
│   │   └── terraform.tfvars
│   ├── staging/
│   └── prod/
└── backend.tf         # S3 + DynamoDB state backend
```

State management: S3 backend with DynamoDB locking, one state file per environment. We use Terraform Cloud / Atlantis for plan-on-PR and apply-on-merge workflows. Drift detection runs nightly."

#### Q14: "How do you handle high availability on AWS?"

**Answer:**
"Multi-AZ everything:

- **EKS:** Nodes spread across 3 AZs (Karpenter topology spread constraints)
- **RDS:** Multi-AZ with automated failover
- **ALB:** Cross-zone load balancing enabled
- **S3:** 11 nines durability by default
- **ElastiCache:** Redis cluster mode with replicas in different AZs

For critical services, we also have:
- **Health checks:** Route 53 health checks with failover routing
- **Circuit breakers:** Application-level (Istio retry + timeout policies)
- **Graceful degradation:** If a dependency is down, serve cached/stale data instead of error"

---

### Section 6: REST APIs & Application Support

#### Q15: "How do you troubleshoot a slow REST API in production?"

**Answer:**
"Layer-by-layer investigation:

1. **Client side:** Is it all clients or specific ones? Check CDN/CloudFront if applicable.
2. **Load balancer:** ALB target response time metric in CloudWatch. If ALB is fast but client is slow → network issue.
3. **Application:** Check P50/P95/P99 latency in Prometheus. If P99 is bad but P50 is fine → long-tail requests (probably DB queries).
4. **Database:** Check slow query logs, connection pool utilization, IOPS.
5. **Dependencies:** If the API calls other services, check their latency too (distributed tracing with OpenTelemetry).

Common fixes: add DB indexes, implement caching (Redis), fix N+1 queries, increase connection pool, add circuit breaker for slow dependencies."

#### Q16: "How do you ensure API reliability?"

**Answer:**
- **Rate limiting:** Kong/API Gateway rate limits per client
- **Circuit breaker:** Istio/Envoy — if dependency fails 5 times in 10s, open circuit for 30s
- **Retries with backoff:** Exponential backoff + jitter for transient failures
- **Timeouts:** Every HTTP call has a timeout (don't let slow dependencies hang your service)
- **Health checks:** `/healthz` (liveness) + `/readyz` (readiness) endpoints
- **Graceful shutdown:** Handle SIGTERM, drain in-flight requests before pod termination

---

### Section 7: Networking & Linux

#### Q17: "Explain how traffic flows from a user to your Kubernetes pod."

**Answer:**
```
User → Route 53 (DNS) → CloudFront (CDN, optional)
  → ALB (TLS termination, routing rules)
  → Target Group (registered pod IPs via AWS LB Controller)
  → Kubernetes Service (ClusterIP)
  → Pod (application container)
```

"We use the AWS Load Balancer Controller which creates ALBs from Ingress resources. It registers pod IPs directly (IP mode, not instance mode) — this skips the NodePort hop and reduces latency. TLS terminates at the ALB with ACM certificates."

#### Q18: "A service can't reach another service in the cluster. How do you debug?"

**Answer:**
```bash
# 1. DNS resolution
kubectl exec -it <pod> -- nslookup <service>.<namespace>.svc.cluster.local

# 2. Network connectivity
kubectl exec -it <pod> -- curl -v http://<service>.<namespace>:8080/healthz

# 3. Network policies
kubectl get networkpolicy -n <namespace>
# Check if a policy is blocking ingress/egress

# 4. Service endpoints
kubectl get endpoints <service> -n <namespace>
# If empty → no pods matching the service selector

# 5. Pod readiness
kubectl get pods -n <namespace> -l app=<service>
# If pods aren't Ready, they won't be in Endpoints
```

"90% of the time it's: wrong namespace in the URL, network policy blocking traffic, or the target pod isn't ready (failed readiness probe)."

---

### Section 8: Behavioral / Experience

#### Q19: "How do you balance feature velocity with reliability?"

**Answer:**
"Error budgets. If we have a 99.9% SLO and we've only used 10% of our error budget this month, teams can ship fast — even risky changes. If we've burned 80% of the budget, we slow down:

- Freeze non-critical deployments
- Focus sprint on reliability improvements
- Require extra review for any production change

This removes the subjective argument. It's not SRE vs. Dev — it's math. The error budget is the shared agreement."

#### Q20: "What's the most impactful reliability improvement you've made?"

**Answer:**
"Implementing GitOps with ArgoCD for all deployments. Before:
- 3–4 failed deployments per month (manual kubectl apply, wrong cluster context)
- MTTR: 45 minutes (figure out what changed, who changed it, how to rollback)
- No audit trail

After ArgoCD:
- Zero mis-deployments (Git is the only path to production)
- MTTR: 3 minutes (git revert → auto-sync)
- Full audit trail in Git history
- Drift detection catches manual changes within 5 minutes

This single change reduced deployment-related incidents by 90%."

---

## Quick Reference Cheat Sheet

### Key Metrics to Know
| Metric | Good | Alert |
|--------|------|-------|
| Error rate | < 0.1% | > 1% |
| Latency P99 | < 500ms | > 2s |
| Pod restart rate | 0 | > 3/hour |
| CPU utilization | 40–70% | > 85% |
| Memory utilization | 50–75% | > 90% |
| Deployment frequency | Multiple/day | < 1/week |
| MTTR | < 30 min | > 1 hour |
| Change failure rate | < 5% | > 15% |

### Key Commands
```bash
# Quick cluster health
kubectl get nodes
kubectl top nodes
kubectl get pods -A | grep -v Running

# Recent events (problems surface here)
kubectl get events --sort-by='.lastTimestamp' -A | tail -20

# Resource usage
kubectl top pods -n <namespace> --sort-by=memory

# Logs from crashed pod
kubectl logs <pod> --previous -n <namespace>

# ArgoCD app status
argocd app list
argocd app get <app-name>
argocd app history <app-name>
```

---

## Interviewer Tips for SRE

- They want **stories**, not textbook answers. Every answer should end with "here's what I did in practice."
- SRE interviews test **judgment** more than knowledge. "It depends" is fine IF you explain the trade-offs.
- Mention **error budgets** and **SLOs** at least once — it shows you think like an SRE, not just an ops engineer.
- If they ask about tools, always say "we chose X because Y, not just because it's popular."
- For the Scottsdale role specifically: emphasize **release engineering** (deployment automation, rollback), **Kubernetes** (EKS operations), and **observability** (Splunk + Prometheus + Grafana).
