# ArgoCD & GitOps Patterns

> Multi-tenant ArgoCD, deployment strategies, and production patterns.

---

## Interview Questions & Answers

### Q1: "What is GitOps and how is it different from traditional CI/CD?"

**Answer:**

```
Traditional CI/CD:
  Code push → CI builds → CD tool PUSHES to cluster
  (Jenkins/GitHub Actions pushes kubectl apply)

GitOps:
  Code push → Git is the source of truth → Agent PULLS from Git
  (ArgoCD watches Git repo → syncs cluster to match)
```

| | Traditional CI/CD | GitOps |
|---|---|---|
| **Direction** | Push (CI pushes to cluster) | Pull (agent pulls from Git) |
| **Source of truth** | CI pipeline state | Git repository |
| **Drift detection** | None (manual kubectl get) | Automatic (ArgoCD detects and alerts) |
| **Rollback** | Re-run pipeline or manual | `git revert` → auto-sync |
| **Audit trail** | CI logs (can be lost) | Git history (permanent) |
| **Cluster access** | CI needs cluster credentials | Only ArgoCD needs cluster access |
| **Security** | CI server = attack surface | Reduced surface (pull-based) |

**CloudOps Agent tie-in:** "We deploy the CloudOps Agent via ArgoCD. Every config change — model selection, prompt templates, alert thresholds — is a Git commit. We can see exactly who changed what, when, and roll back by reverting a commit."

---

### Q2: "How do you set up multi-tenant ArgoCD?"

**Answer:**

```yaml
# AppProject — isolates team resources
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: platform-team
  namespace: argocd
spec:
  description: Platform team applications
  sourceRepos:
    - 'https://github.com/iam-kowshik/*'
  destinations:
    - namespace: 'cloudops'
      server: 'https://kubernetes.default.svc'
    - namespace: 'monitoring'
      server: 'https://kubernetes.default.svc'
  # RBAC: what this project CAN'T do
  namespaceResourceBlacklist:
    - group: ''
      kind: 'ResourceQuota'
    - group: ''
      kind: 'LimitRange'
  clusterResourceWhitelist:
    - group: ''
      kind: 'Namespace'
```

Key multi-tenant patterns:
1. **AppProjects** — each team gets a project with scoped repos + namespaces
2. **RBAC** — ArgoCD RBAC policies per team (read-only for dev, sync for platform)
3. **ApplicationSets** — auto-generate apps per team/env from a template
4. **Resource quotas** — K8s limits per namespace prevent noisy neighbors
5. **SSO integration** — Okta/Entra ID groups map to ArgoCD roles

---

### Q3: "Explain the three ArgoCD deployment patterns."

**Answer:**

**Pattern 1: Image Updater (Automated)**
```
Developer pushes code → CI builds image → pushes to ECR
  → ArgoCD Image Updater detects new tag
  → Updates values.yaml in Git automatically
  → ArgoCD syncs new image to cluster
```
- Pros: Fully automated, no manual Git commits for image updates
- Cons: Less control, harder to audit "who approved this image?"

**Pattern 2: CI Writes to Git (Semi-Automated)**
```
Developer pushes code → CI builds image → pushes to ECR
  → CI pipeline updates values.yaml in Git (2 commits: code + manifest)
  → ArgoCD detects Git change → syncs to cluster
```
- Pros: Clear audit trail (every deploy is a Git commit from CI)
- Cons: CI needs write access to GitOps repo

**Pattern 3: Kargo Promotion (Production-Grade)**
```
Developer pushes code → CI builds image → pushes to ECR
  → Kargo detects new image in ECR
  → Promotes through stages: dev → staging → prod
  → Each promotion is a verified, auditable step
  → ArgoCD syncs each environment
```
- Pros: Built-in promotion logic, verification gates, rollback
- Cons: Newer tool, smaller community

**CloudOps Agent tie-in:** "We use Pattern 2 for the agent itself — GitHub Actions builds the container, updates the Helm values in our GitOps repo, and ArgoCD picks it up. For the ML model configs (prompt templates, RAG parameters), we use Pattern 1 with a config repo that data scientists can update directly."

---

### Q4: "How do you handle secrets in GitOps?"

**Answer:**

You can't store secrets in Git (even encrypted is risky). Options:

| Approach | How it works | CloudOps Agent usage |
|----------|-------------|---------------------|
| **External Secrets Operator** | K8s operator syncs secrets from AWS Secrets Manager → K8s Secrets | Bedrock API config, Slack webhook |
| **Sealed Secrets** | Encrypt secrets with cluster public key, store in Git | Not used (prefer ESO) |
| **Vault + CSI** | HashiCorp Vault injects secrets via CSI driver | Used at org level for shared secrets |
| **IRSA** | No secret at all — pod assumes IAM role | Bedrock access (no API key needed) |

"Best practice: use IRSA where possible (no secrets to manage), External Secrets Operator for everything else. Never store secrets in Git, even encrypted."

---

### Q5: "ArgoCD vs Flux — why ArgoCD?"

**Answer:**

| | ArgoCD | Flux |
|---|---|---|
| **UI** | Full web UI + CLI | CLI only (no UI) |
| **Multi-tenancy** | AppProjects + RBAC built-in | Requires manual setup |
| **ApplicationSets** | Yes — auto-generate apps from templates | Kustomize controllers (similar) |
| **SSO** | Native (OIDC, SAML, Okta, Entra ID) | Limited |
| **Community** | Larger (CNCF graduated) | Smaller but solid (CNCF graduated) |
| **Image updates** | ArgoCD Image Updater (separate) | Built-in image automation |
| **Learning curve** | Lower (UI helps) | Higher (YAML-everything) |

"I chose ArgoCD because the platform serves 8 teams. The web UI is essential for developer self-service — teams can see their deployments, sync status, and logs without kubectl access. Flux would require building a custom dashboard."
