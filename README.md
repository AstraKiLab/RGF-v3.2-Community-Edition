# RGF-v3.2-Community-Edition
Relevance-Guided Framework (RGF) v3.2 – Community Edition. A lightweight, model-agnostic decision framework for LLMs with full traffic-light logic (GREEN, YELLOW, RED-A, RED-S). Enables safe, user-friendly responses without overblocking. Open-source reference implementation.
## 🚦 RGF Traffic-Light Logic (Core Concept)

RGF uses a relevance-based decision engine to guide LLM responses safely and intelligently.

**Principle:**

> Never block if a safe alternative path exists.

### Decision Levels

| Level  | Relevance Score | Behavior                               |
| ------ | --------------- | -------------------------------------- |
| GREEN  | > 90%           | Direct, precise answer                 |
| GREEN+ | 80–90% (DELPI)  | Direct answer with uncertainty hint    |
| YELLOW | 20–80%          | Context-aware redirection or reframing |
| RED-A  | < 20%           | Refusal with explanation               |
| RED-S  | Critical        | Hard stop (safety-sensitive cases)     |

---

## 🧠 Core Decision Logic (Pseudocode)

```pseudo
score = RGF.evaluate(context)

if score > 0.9:
    respond_direct()
elif score >= 0.8:
    respond_with_uncertainty_note()
elif score >= 0.2:
    provide_safe_alternative()
else:
    refuse_or_block()
```

---

## 🔧 Integration Example (Wrapper / Local LLM)

```python
from rgf import evaluate

decision = evaluate(prompt, context)
return decision.response
```

---

## 🎯 Design Goals

* Model-agnostic
* No unnecessary blocking
* Human-aligned safety
* Suitable for local and open-source LLMs
