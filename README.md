# Leul Assaminew

**Senior AI Engineer · Multi-agent systems, knowledge graphs and AI evaluation**

I build AI agents that automate work across business systems. I work with the people who own a process to decide where agents can use judgment, where code must verify the facts and where a person needs to approve an action.

I have **7+ years in software engineering and machine learning** and have worked with distributed teams in the US and Europe. I’m based in Addis Ababa, Ethiopia (UTC+3) and open to remote roles or relocation.

[LinkedIn](https://www.linkedin.com/in/leul-assaminew/) · [Email](mailto:leulassaminew98@gmail.com) · [Explore the code](#three-projects-you-can-run)

## Selected engineering work

**Morpheus AI · Team project at [Atchai](https://www.atchai.com/ai-consulting)**

I helped build and test how specialist agents retrieve information, call tools and hand off tasks. My contributions included embedding-based retrieval and model integration. A key design challenge was passing enough context for the next agent to verify a result while keeping its permissions limited to the task.

**Enterprise AI · Current work in private repositories**

- **Workflow automation.** I automated sales audits by coordinating specialist agents across business systems. This gave the team a repeatable way to turn findings into proposals for new clients.
- **Shared business definitions.** I designed a semantic layer and knowledge graph so agents can recognize the same entity across sources and calculate metrics consistently.
- **Reliability and speed.** I traced conflicting answers back to tool calls and source records, then turned recurring failures into regression tests. I reduced latency by batching searches and running independent requests in parallel.

## Three projects you can run

These independent projects use fictional data. The invoice and policy workflows both produce traces that the same evaluator can check.

| Project | Engineering decision | Start here |
| :--- | :--- | :--- |
| [Invoice Review Agents](https://github.com/Leulassaminew/invoice-review-agents) | Two LangGraph agents read records in parallel through read-only MCP tools. A Python rule flags a $1,200 discrepancy when the warehouse receives 90 of the 100 units billed. | [Decision policy](https://github.com/Leulassaminew/invoice-review-agents/blob/main/review/policy.py) |
| [Agent Trace Evals](https://github.com/Leulassaminew/agent-trace-evals) | A correct final answer can hide a forbidden tool call. Independent checks compare the actions, evidence and outcome against a written contract. | [Trace checks](https://github.com/Leulassaminew/agent-trace-evals/blob/main/trace_evals/checks.py) |
| [PolicyGraph](https://github.com/Leulassaminew/knowledge-graph-rag) | In a RAG benchmark, filtering hybrid search by the policy in effect at purchase improved first-place retrieval from **7/20 to 17/20**. Direct lookup got **20/20** on this structured fixture set, so I made it the default. | [Five-method benchmark](https://github.com/Leulassaminew/knowledge-graph-rag/blob/main/benchmarks/results.md) |

<details>
<summary><strong>Python example · How can two agents agree and both be wrong?</strong></summary>

Two agents report $12,750 in completed orders. Both included a cancelled order. A test that only compares the two answers passes. Here’s a small Python example using fictional records and an independent check.

```python
orders = [
    ("A", "completed", 6200),
    ("B", "completed", 4000),
    ("C", "cancelled", 2550),
]
expected = sum(usd for _, status, usd in orders if status == "completed")

def discrepancies(reports):
    return {name: total - expected for name, total in reports.items()
            if total != expected}

assert discrepancies({"agent_a": 12750, "agent_b": 12750}) == {
    "agent_a": 2550, "agent_b": 2550
}
assert discrepancies({"agent_a": 10200, "agent_b": 10200}) == {}
```

The $2,550 difference points to order C. I’d check whether each tool call applied the status filter and which rows came back before changing the prompt.

</details>

<details>
<summary><strong>Earlier work in retrieval, fine-tuning and forecasting</strong></summary>

| Project | Where to start |
| :--- | :--- |
| [Conversational document search](https://github.com/Leulassaminew/RAG-q-and-a-bot-with-Streamlit-UI) | Follow `rag.py` from document splitting and MiniLM embeddings to Chroma retrieval and a Streamlit chat interface. |
| [4-bit Llama 2 fine-tuning](https://github.com/Leulassaminew/gptq-finetune) | See how `finetune.py` trains LoRA adapters on a GPTQ-quantized 13B model, then explore the inference notebooks. |
| [Document indexing with LlamaIndex](https://github.com/Leulassaminew/RAG-q-and-a-bot-using-llama_index-and-openAI) | Compare `store_vector_index.py` and `load_llama_index.py` to see how indexing is separated from chat. |
| [Sales prediction API](https://github.com/Leulassaminew/xgboost-regressor-sales-prediction-api) | Trace a Flask `POST /predict` request through feature scaling and XGBoost inference in `main.py`. |

</details>
