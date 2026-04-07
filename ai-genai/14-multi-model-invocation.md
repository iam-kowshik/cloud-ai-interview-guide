# GenAI Multi-Model Invocation

> How to call multiple LLMs, implement fallback strategies, and route between models in production.

---

## Why Multi-Model?

No single model is best at everything:

| Model | Best at | Weakest at | Cost |
|-------|---------|-----------|------|
| **Claude 3.5 Sonnet** | Complex reasoning, long context, code | Cheapest? No. | $$$ |
| **Claude 3 Haiku** | Fast responses, simple tasks | Deep reasoning | $ |
| **Titan Text Premier** | AWS-native, summarization | Complex multi-step reasoning | $$ |
| **Llama 3.1 70B** | Open-source, customizable | Needs self-hosting for best perf | $$ |
| **Mistral Large** | Multilingual, European compliance | Smaller community | $$ |

Production systems use **multiple models** for: cost optimization, resilience, latency, and task specialization.

---

## Interview Questions & Answers

### Q1: How do you implement multi-model invocation with Bedrock?

**Answer:**

**Pattern 1: Fallback Chain**
```python
import boto3
import json

bedrock = boto3.client('bedrock-runtime', region_name='us-east-1')

MODEL_CHAIN = [
    {
        "id": "anthropic.claude-3-5-sonnet-20241022-v2:0",
        "name": "Claude 3.5 Sonnet",
        "format": "anthropic",
        "timeout": 30
    },
    {
        "id": "amazon.titan-text-premier-v1:0",
        "name": "Titan Premier",
        "format": "titan",
        "timeout": 20
    },
    {
        "id": "anthropic.claude-3-haiku-20240307-v1:0",
        "name": "Claude 3 Haiku",
        "format": "anthropic",
        "timeout": 15
    }
]

def invoke_with_fallback(prompt, max_tokens=1024):
    """Try each model in chain until one succeeds."""
    for model in MODEL_CHAIN:
        try:
            if model["format"] == "anthropic":
                body = json.dumps({
                    "anthropic_version": "bedrock-2023-05-31",
                    "messages": [{"role": "user", "content": prompt}],
                    "max_tokens": max_tokens,
                    "temperature": 0.1
                })
            elif model["format"] == "titan":
                body = json.dumps({
                    "inputText": prompt,
                    "textGenerationConfig": {
                        "maxTokenCount": max_tokens,
                        "temperature": 0.1
                    }
                })

            response = bedrock.invoke_model(
                modelId=model["id"],
                body=body
            )

            result = json.loads(response['body'].read())
            print(f"Success with {model['name']}")
            return parse_result(result, model["format"])

        except Exception as e:
            print(f"Failed with {model['name']}: {e}")
            continue

    raise Exception("All models in chain failed")
```

**Pattern 2: Task-Based Router**
```python
TASK_MODEL_MAP = {
    "classification": "anthropic.claude-3-haiku-20240307-v1:0",      # fast + cheap
    "triage":         "anthropic.claude-3-5-sonnet-20241022-v2:0",   # best reasoning
    "summarize":      "amazon.titan-text-premier-v1:0",               # good + cheap
    "embed":          "amazon.titan-embed-text-v2:0",                 # embeddings only
}

def invoke_by_task(task_type, prompt, max_tokens=1024):
    """Route to the best model for the task."""
    model_id = TASK_MODEL_MAP.get(task_type)
    if not model_id:
        raise ValueError(f"Unknown task type: {task_type}")

    return bedrock.invoke_model(modelId=model_id, body=build_body(model_id, prompt, max_tokens))
```

**Pattern 3: Cost-Aware Router**
```python
def invoke_cost_aware(prompt, budget_per_call=0.01):
    """Choose model based on cost budget."""
    input_tokens = len(prompt.split()) * 1.3  # rough estimate

    # Cost per 1K input tokens
    COSTS = {
        "anthropic.claude-3-haiku-20240307-v1:0": 0.00025,
        "amazon.titan-text-premier-v1:0": 0.0005,
        "anthropic.claude-3-5-sonnet-20241022-v2:0": 0.003,
    }

    for model_id, cost_per_1k in sorted(COSTS.items(), key=lambda x: x[1]):
        estimated_cost = (input_tokens / 1000) * cost_per_1k
        if estimated_cost <= budget_per_call:
            return bedrock.invoke_model(modelId=model_id, body=build_body(model_id, prompt))

    # If all exceed budget, use cheapest anyway
    cheapest = min(COSTS, key=COSTS.get)
    return bedrock.invoke_model(modelId=cheapest, body=build_body(cheapest, prompt))
```

---

### Q2: How does the CloudOps Agent use multi-model invocation?

**Answer:**

```
Incident detected
    │
    ▼
┌─────────────────────┐
│ Severity Classifier  │ ← Claude 3 Haiku (fast, cheap)
│ "Is this P1 or P4?" │   Cost: $0.0001 per call
└──────────┬──────────┘
           │
     ┌─────┴─────┐
     │           │
   P1/P2       P3/P4
     │           │
     ▼           ▼
┌──────────┐  ┌──────────┐
│ Claude   │  │ Titan    │  ← Cheap model for low-severity
│ 3.5      │  │ Premier  │
│ Sonnet   │  └──────────┘
│ (deep    │
│ analysis)│  Cost: $0.0005/call
└──────────┘
Cost: $0.003/call

Result: P1 incidents get the best model. P4 incidents use cheap models.
        Saves ~60% on LLM costs with no quality loss on critical incidents.
```

---

### Q3: How do you handle model versioning and A/B testing?

**Answer:**

```python
import random

AB_TEST_CONFIG = {
    "triage": {
        "control": {
            "model": "anthropic.claude-3-5-sonnet-20241022-v2:0",
            "weight": 0.8  # 80% of traffic
        },
        "variant": {
            "model": "anthropic.claude-3-opus-20240229-v1:0",
            "weight": 0.2  # 20% of traffic
        }
    }
}

def invoke_ab_test(task_type, prompt):
    config = AB_TEST_CONFIG[task_type]
    roll = random.random()

    if roll < config["control"]["weight"]:
        model_id = config["control"]["model"]
        variant = "control"
    else:
        model_id = config["variant"]["model"]
        variant = "variant"

    response = bedrock.invoke_model(modelId=model_id, body=build_body(model_id, prompt))

    # Log for analysis
    log_ab_result(task_type, variant, model_id, response)

    return response
```

Track metrics per variant:
- **Quality:** Feedback score (helpful / not helpful)
- **Latency:** Time-to-first-token, total response time
- **Cost:** Tokens consumed per call
- **Accuracy:** For classification tasks, compare against ground truth

---

### Q4: What about calling models outside Bedrock (OpenAI, self-hosted)?

**Answer:**

```python
import openai

class MultiProviderRouter:
    def __init__(self):
        self.bedrock = boto3.client('bedrock-runtime')
        self.openai = openai.OpenAI(api_key=os.environ['OPENAI_API_KEY'])

    def invoke(self, prompt, provider="bedrock", model=None):
        if provider == "bedrock":
            return self._invoke_bedrock(prompt, model or "anthropic.claude-3-5-sonnet-20241022-v2:0")
        elif provider == "openai":
            return self._invoke_openai(prompt, model or "gpt-4o")
        elif provider == "local":
            return self._invoke_local(prompt, model or "llama-3.1-70b")

    def _invoke_bedrock(self, prompt, model_id):
        response = self.bedrock.invoke_model(
            modelId=model_id,
            body=build_body(model_id, prompt)
        )
        return parse_result(response)

    def _invoke_openai(self, prompt, model):
        response = self.openai.chat.completions.create(
            model=model,
            messages=[{"role": "user", "content": prompt}],
            temperature=0.1
        )
        return response.choices[0].message.content

    def _invoke_local(self, prompt, model):
        # vLLM running on EKS with GPU nodes
        response = requests.post(
            "http://vllm-service.ai-inference:8000/v1/completions",
            json={"model": model, "prompt": prompt, "max_tokens": 1024}
        )
        return response.json()["choices"][0]["text"]
```

When to go multi-provider:
- **Bedrock down?** → Fallback to OpenAI
- **Cost optimization?** → Use local vLLM for high-volume, low-complexity tasks
- **Compliance?** → Bedrock for production (data stays in your AWS account), OpenAI for internal tools
- **Best model for task?** → GPT-4o for code, Claude for reasoning, Titan for summarization

---

### Q5: How do you monitor multi-model systems?

**Answer:**

Key metrics per model:

| Metric | What to track | Alert threshold |
|--------|--------------|----------------|
| **Latency P50/P99** | Response time per model | P99 > 10s → page |
| **Error rate** | Failed invocations per model | > 5% → switch to fallback |
| **Token usage** | Input + output tokens per call | Track for cost forecasting |
| **Fallback rate** | How often primary fails | > 10% → investigate |
| **Quality score** | Human feedback per model | Drops > 20% → A/B test alternative |

```python
# Prometheus metrics for multi-model
from prometheus_client import Histogram, Counter

llm_latency = Histogram(
    'llm_invoke_duration_seconds',
    'LLM invocation latency',
    ['model', 'task_type', 'status']
)

llm_tokens = Counter(
    'llm_tokens_total',
    'Total tokens consumed',
    ['model', 'direction']  # direction: input/output
)

llm_fallback = Counter(
    'llm_fallback_total',
    'Number of fallbacks triggered',
    ['primary_model', 'fallback_model']
)
```

---

## Interviewer Tips

- Multi-model is a **senior-level topic** — most candidates only know single-model calls
- Always mention the **why**: cost, resilience, task specialization — not just "because we can"
- If they ask about Bedrock specifically, know the model IDs and body format differences
- The fallback chain pattern is the most common production pattern — lead with that
- Cost-aware routing shows you think about business impact, not just technical correctness
