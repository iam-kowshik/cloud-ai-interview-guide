# MetaLink Scout — AI Supply Chain Agent

> An AI-powered procurement assistant that combines RAG over internal data with real-time external API calls via MCP to answer supply chain queries instantly.

This is the second running scenario in the interview guide. While CloudOps Agent focuses on DevOps/SRE, MetaLink Scout demonstrates AI + Cloud in a **business-critical supply chain context** — the kind of project that makes executives pay attention.

---

## What It Does

MetaLink Scout is an intelligent procurement assistant that:

1. **Receives** natural language queries from engineers/buyers ("Is part X available? What's the lead time?")
2. **Searches** internal supplier/BOM databases using RAG
3. **Calls** external APIs in real-time via MCP (DigiKey, Mouser, Arrow, Octopart)
4. **Combines** internal + external data through the LLM
5. **Responds** with actionable procurement intelligence — stock, pricing, lead times, alternates
6. **Learns** from procurement decisions to improve future recommendations

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         User Interface                              │
│                                                                     │
│  ┌──────────┐   ┌──────────────┐   ┌──────────────────────────┐   │
│  │  Slack   │   │  Web Portal  │   │  API (for ERP systems)   │   │
│  │  Bot     │   │  (React)     │   │  (REST + webhooks)       │   │
│  └────┬─────┘   └──────┬───────┘   └────────────┬─────────────┘   │
│       └────────────────┬┘                        │                  │
│                        ▼                         │                  │
│               ┌────────────────┐                 │                  │
│               │  API Gateway   │◄────────────────┘                  │
│               │  (ALB/Kong)    │                                    │
│               └───────┬────────┘                                    │
│                       │                                             │
└───────────────────────┼─────────────────────────────────────────────┘
                        │
┌───────────────────────┼─────────────────────────────────────────────┐
│                  EKS Cluster                                        │
│                       │                                             │
│              ┌────────▼────────┐                                    │
│              │  Scout Service  │  (Python FastAPI)                   │
│              │                 │                                     │
│              │  ┌───────────┐  │                                    │
│              │  │  Query    │  │  Step 1: Parse user intent         │
│              │  │  Parser   │  │                                    │
│              │  └─────┬─────┘  │                                    │
│              │        │        │                                    │
│              │  ┌─────▼─────┐  │                                    │
│              │  │  RAG      │  │  Step 2: Search internal data      │
│              │  │  Engine   │──┼──────────► S3 (BOM/supplier docs)  │
│              │  │           │  │            FAISS (vector index)     │
│              │  └─────┬─────┘  │                                    │
│              │        │        │                                    │
│              │  ┌─────▼─────┐  │                                    │
│              │  │  MCP      │  │  Step 3: Call external APIs        │
│              │  │  Gateway  │──┼──────────► DigiKey API             │
│              │  │           │  │            Mouser API              │
│              │  │           │  │            Arrow API               │
│              │  │           │  │            Octopart API            │
│              │  └─────┬─────┘  │                                    │
│              │        │        │                                    │
│              │  ┌─────▼─────┐  │                                    │
│              │  │  LLM      │  │  Step 4: Combine + reason          │
│              │  │  Router   │──┼──────────► Amazon Bedrock          │
│              │  │           │  │            (Claude 3.5 Sonnet)     │
│              │  └─────┬─────┘  │                                    │
│              │        │        │                                    │
│              │  ┌─────▼─────┐  │                                    │
│              │  │  Response  │  │  Step 5: Format + deliver         │
│              │  │  Builder   │  │                                    │
│              │  └───────────┘  │                                    │
│              └────────────────┘                                     │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  Supporting Services                                         │  │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────────────────┐ │  │
│  │  │ Redis      │  │ PostgreSQL │  │ Prometheus + Grafana   │ │  │
│  │  │ (cache)    │  │ (history)  │  │ (monitoring)           │ │  │
│  │  └────────────┘  └────────────┘  └────────────────────────┘ │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
                        │
┌───────────────────────┼─────────────────────────────────────────────┐
│                  AWS Services                                       │
│                       │                                             │
│  ┌────────────────────┴──────────────────────┐                     │
│  │  Amazon Bedrock                           │                     │
│  │  ├── Claude 3.5 Sonnet (reasoning)        │                     │
│  │  ├── Claude 3 Haiku (simple lookups)      │                     │
│  │  └── Titan Embeddings (RAG indexing)       │                     │
│  └───────────────────────────────────────────┘                     │
│                                                                     │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐               │
│  │ S3          │  │ DynamoDB    │  │ Secrets Mgr │               │
│  │ (BOM docs,  │  │ (query log, │  │ (API keys   │               │
│  │  supplier   │  │  feedback)  │  │  for DigiKey │               │
│  │  data)      │  │             │  │  Mouser etc) │               │
│  └─────────────┘  └─────────────┘  └─────────────┘               │
│                                                                     │
│  ┌─────────────┐  ┌─────────────┐                                  │
│  │ ElastiCache │  │ RDS         │                                  │
│  │ (Redis)     │  │ (PostgreSQL)│                                  │
│  └─────────────┘  └─────────────┘                                  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## The MCP Pattern (Model Context Protocol)

MCP is what makes Scout different from basic RAG chatbots. Instead of just searching stored documents, Scout can **take actions** — call external APIs, query databases, and use tools in real-time.

```
Traditional RAG:
  Query → Search docs → Generate answer (from stored knowledge only)

RAG + MCP:
  Query → Search docs (internal) + Call APIs (live external data) → Generate answer
```

### MCP Tools Registered with Scout

```python
from typing import Any

class MCPToolRegistry:
    """Register external tools the LLM can call via MCP."""

    def __init__(self):
        self.tools = {}

    def register(self, name, description, parameters, handler):
        self.tools[name] = {
            "name": name,
            "description": description,
            "parameters": parameters,
            "handler": handler
        }

    def get_tool_definitions(self):
        """Return tool definitions for the LLM prompt."""
        return [
            {
                "name": t["name"],
                "description": t["description"],
                "input_schema": t["parameters"]
            }
            for t in self.tools.values()
        ]

    async def execute(self, tool_name: str, arguments: dict) -> Any:
        handler = self.tools[tool_name]["handler"]
        return await handler(**arguments)


registry = MCPToolRegistry()

# Tool 1: DigiKey Search
registry.register(
    name="search_digikey",
    description="Search DigiKey for electronic component availability, pricing, and lead times",
    parameters={
        "type": "object",
        "properties": {
            "part_number": {"type": "string", "description": "Manufacturer part number"},
            "quantity": {"type": "integer", "description": "Desired quantity", "default": 1}
        },
        "required": ["part_number"]
    },
    handler=digikey_search_handler
)

# Tool 2: Mouser Search
registry.register(
    name="search_mouser",
    description="Search Mouser for component availability and pricing",
    parameters={
        "type": "object",
        "properties": {
            "part_number": {"type": "string"},
            "quantity": {"type": "integer", "default": 1}
        },
        "required": ["part_number"]
    },
    handler=mouser_search_handler
)

# Tool 3: Internal BOM Lookup
registry.register(
    name="lookup_bom",
    description="Search internal Bill of Materials database for part usage across products",
    parameters={
        "type": "object",
        "properties": {
            "part_number": {"type": "string"},
            "product_line": {"type": "string", "description": "Filter by product line"}
        },
        "required": ["part_number"]
    },
    handler=internal_bom_handler
)

# Tool 4: Find Alternate Parts
registry.register(
    name="find_alternates",
    description="Find cross-reference alternate parts from internal approved vendor list",
    parameters={
        "type": "object",
        "properties": {
            "part_number": {"type": "string"},
            "specs": {"type": "object", "description": "Required specifications to match"}
        },
        "required": ["part_number"]
    },
    handler=find_alternates_handler
)
```

---

## The Full Flow — Step by Step

### Step 1: User Query
```
User asks Scout: "Is part TPS54302 available? What's the lead time? 
                  We need 500 units for the Q3 production run."
```

### Step 2: Query Parsing + RAG (Internal Data)
```python
async def handle_query(user_query: str, user_context: dict):
    # RAG: Search internal supplier/BOM database
    query_embedding = await create_embedding(user_query)
    internal_docs = faiss_index.search(query_embedding, k=5)

    internal_context = {
        "bom_records": [doc for doc in internal_docs if doc.type == "bom"],
        "supplier_agreements": [doc for doc in internal_docs if doc.type == "supplier"],
        "past_orders": [doc for doc in internal_docs if doc.type == "order_history"],
    }
    # Internal data found:
    #   - TPS54302 used in ProductLine-A (BOM rev 4.2)
    #   - Preferred supplier: Texas Instruments (direct)
    #   - Last order: 1,200 units @ $1.95, 8 weeks ago
    #   - Contract price: $1.85 for 500+ units
```

### Step 3: MCP — Real-Time External API Calls
```python
    # MCP: Call DigiKey API in real-time
    digikey_result = await registry.execute("search_digikey", {
        "part_number": "TPS54302",
        "quantity": 500
    })
    # DigiKey returns:
    #   - Current stock: 4,200 units
    #   - Lead time: 14 weeks (if out of stock)
    #   - Price: $2.10 (100+), $1.85 (500+), $1.72 (1000+)
    #   - Alternates: TPS54308, LM2596

    # MCP: Also check Mouser for price comparison
    mouser_result = await registry.execute("search_mouser", {
        "part_number": "TPS54302",
        "quantity": 500
    })
    # Mouser returns:
    #   - Current stock: 1,850 units
    #   - Price: $1.90 (500+)
    #   - Lead time: 12 weeks

    # MCP: Check internal alternate parts list
    alternates = await registry.execute("find_alternates", {
        "part_number": "TPS54302",
        "specs": {"type": "buck_converter", "voltage": "4.5-28V", "current": "3A"}
    })
```

### Step 4: LLM Combines All Data
```python
    prompt = f"""You are MetaLink Scout, a procurement intelligence assistant.

Answer the user's question using ALL available data below.
Always include: availability, pricing (with price breaks), lead times, and alternates.
If internal contract pricing is better than distributor pricing, recommend the contract.

USER QUERY: {user_query}
USER CONTEXT: Needs {user_context.get('quantity', 'unknown')} units for {user_context.get('timeline', 'unknown')}

INTERNAL DATA (from company BOM/supplier database):
{json.dumps(internal_context, indent=2)}

DIGIKEY (live data):
{json.dumps(digikey_result, indent=2)}

MOUSER (live data):
{json.dumps(mouser_result, indent=2)}

ALTERNATE PARTS (internal approved list):
{json.dumps(alternates, indent=2)}

Provide a clear, actionable recommendation."""

    response = bedrock.invoke_model(
        modelId="anthropic.claude-3-5-sonnet-20241022-v2:0",
        body=json.dumps({
            "anthropic_version": "bedrock-2023-05-31",
            "messages": [{"role": "user", "content": prompt}],
            "max_tokens": 1024,
            "temperature": 0.1
        })
    )
```

### Step 5: Scout Responds
```
Scout: "Here's what I found for TPS54302 (500 units, Q3 production):

📦 AVAILABILITY:
  • DigiKey: 4,200 units in stock ✅
  • Mouser: 1,850 units in stock ✅
  • Both can fulfill your 500-unit order immediately

💰 PRICING (500 units):
  • Your TI contract: $1.85/unit (best price — use this)
  • Mouser: $1.90/unit
  • DigiKey: $1.85/unit (matches contract at 500+)

⏱ LEAD TIME:
  • In stock now — ship within 2–3 business days
  • If stock depletes: 12–14 weeks from TI

🔄 ALTERNATES (approved):
  • TPS54308: pin-compatible, $1.72/unit at DigiKey (2,100 in stock)
  • LM2596: functional alternate, $0.95/unit but larger footprint

💡 RECOMMENDATION:
  Order through your TI contract at $1.85/unit — best price and
  relationship continuity. DigiKey as backup if TI direct has delays.
  Consider TPS54308 for future cost reduction (save $0.13/unit = $65 on 500)."
```

---

## Tech Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| **API** | FastAPI (Python) | Async, fast, OpenAPI docs auto-generated |
| **Compute** | EKS (Kubernetes) | Scalable, same platform as CloudOps Agent |
| **LLM** | Bedrock Claude 3.5 Sonnet | Best reasoning for multi-source synthesis |
| **Quick lookups** | Bedrock Claude 3 Haiku | Simple "is part X in our BOM?" queries |
| **Embeddings** | Bedrock Titan Embeddings | Vector index for internal documents |
| **Vector Store** | FAISS (in-pod) / OpenSearch | Internal BOM + supplier doc search |
| **Cache** | ElastiCache (Redis) | Cache DigiKey/Mouser results (TTL: 1 hour) |
| **Database** | RDS PostgreSQL | Query history, user preferences, feedback |
| **Secrets** | AWS Secrets Manager | DigiKey/Mouser API keys |
| **External APIs** | DigiKey, Mouser, Arrow, Octopart | Real-time pricing and availability |
| **Notifications** | Slack Bot (Bolt framework) | Primary user interface |
| **Deployment** | ArgoCD + Helm | GitOps, same as all our services |
| **IaC** | Terraform | All AWS resources |
| **Monitoring** | Prometheus + Grafana | Latency, error rates, API call counts |

---

## How This Connects to Interview Topics

| Interview Topic | MetaLink Scout Tie-In |
|----------------|----------------------|
| **RAG** | Internal BOM/supplier docs indexed with FAISS + Titan Embeddings |
| **MCP (Model Context Protocol)** | External API tools registered and called by the LLM |
| **Multi-Model** | Claude 3.5 for complex queries, Haiku for simple lookups |
| **Prompt Engineering** | Structured prompt combining internal + external data sources |
| **AWS Services** | EKS, Bedrock, S3, RDS, ElastiCache, Secrets Manager |
| **Kubernetes** | Deployment on EKS, HPA for scaling during peak procurement |
| **Caching** | Redis cache for external API results (TTL-based) |
| **API Design** | FastAPI with async handlers, rate limiting for external APIs |
| **Security** | API key rotation, IRSA, VPC endpoints, input sanitization |
| **Cost Optimization** | Cache reduces external API calls by ~70%, model routing saves ~50% on LLM costs |
| **Observability** | Track query latency, API success rates, LLM response quality |

---

## CloudOps Agent vs MetaLink Scout — Two Sides of AI + Cloud

| | CloudOps Agent | MetaLink Scout |
|---|---|---|
| **Domain** | SRE / DevOps | Supply Chain / Procurement |
| **Data source** | Logs + metrics (operational) | BOM + supplier data (business) |
| **External data** | None (all internal) | DigiKey, Mouser APIs (real-time) |
| **Key pattern** | RAG over runbooks | RAG + MCP (tools) |
| **User** | SRE on-call engineer | Procurement buyer / hardware engineer |
| **Business value** | Reduce MTTR by 60% | Reduce procurement cycle from days to seconds |
| **AI complexity** | Anomaly → triage → suggest | Parse → search → call APIs → synthesize → recommend |

**In interviews:** Use CloudOps Agent for DevOps/SRE questions. Use MetaLink Scout for "how would you apply AI to a business problem?" questions. Together, they show you can build AI systems in any domain.

---

## MCP vs Direct API Calls — Why MCP Matters

```
Without MCP (hardcoded):
  if "digikey" in query:
      call_digikey()
  elif "mouser" in query:
      call_mouser()
  # Brittle. Every new API = code change.

With MCP (tool-use):
  LLM decides which tools to call based on the query.
  Register new tools without changing core logic.
  LLM can call multiple tools, chain results, and reason over them.
```

MCP makes the agent **extensible** — add a new supplier API by registering a new tool. No code changes to the core agent. The LLM figures out when to use it.

---

## Kubernetes Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: metalink-scout
  namespace: procurement
spec:
  replicas: 2
  selector:
    matchLabels:
      app: metalink-scout
  template:
    metadata:
      labels:
        app: metalink-scout
    spec:
      serviceAccountName: metalink-scout  # IRSA for Bedrock + S3 + Secrets Manager
      containers:
        - name: scout
          image: 123456789.dkr.ecr.us-east-1.amazonaws.com/metalink-scout:v1.2.0
          ports:
            - containerPort: 8000
          env:
            - name: BEDROCK_REGION
              value: "us-east-1"
            - name: REDIS_HOST
              value: "redis-master.procurement.svc.cluster.local"
            - name: FAISS_INDEX_PATH
              value: "/data/bom-index.faiss"
          resources:
            requests:
              cpu: "500m"
              memory: "2Gi"    # FAISS index lives in memory
            limits:
              cpu: "2"
              memory: "4Gi"
          volumeMounts:
            - name: faiss-data
              mountPath: /data
      volumes:
        - name: faiss-data
          persistentVolumeClaim:
            claimName: scout-faiss-pvc
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: metalink-scout-hpa
  namespace: procurement
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: metalink-scout
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

---

## Business Impact (What Executives Care About)

| Before Scout | After Scout |
|-------------|-------------|
| Buyer emails 3 distributors, waits 24–48 hours | Answer in 5 seconds |
| Manual price comparison in spreadsheets | Automatic across 4 distributors |
| Alternate parts discovered by tribal knowledge | AI finds alternates from approved list |
| No visibility into contract vs market pricing | Recommends contract when cheaper |
| Procurement cycle: 3–5 days | Procurement cycle: minutes |

**ROI:** For a company ordering $10M in components/year, even a 2% cost savings from better price comparison = **$200K/year saved**. Scout pays for itself in month 1.
