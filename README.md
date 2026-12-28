# Leul Assaminew

**Senior AI Engineer · Multi-agent systems · Enterprise automation**

I build AI agents that work across business systems. My starting point is to sit with the people doing the work and find out where they use judgment, which decisions follow rules, and what needs approval. Those answers shape how I design the system.

I have **7+ years in software engineering and machine learning**. I’m based in Addis Ababa, Ethiopia (UTC+3), and have worked with distributed teams in the US and Europe.

## Recent engineering work

- **Orchestration.** I built a Claude Code plugin with **45 reusable skills** that coordinate tool calls through the Model Context Protocol (MCP). I also turned specialist decision rules into automated sales audits that helped the team win new clients.
- **Shared business definitions.** I designed a semantic layer and knowledge graph so agents can identify the same entity across systems and use the same definition of a metric.
- **Performance.** I profiled model and tool calls, batched searches and ran independent requests concurrently. Median latency fell **48%, from 20.7 to 10.7 seconds**, in one agent benchmark.
- **Evaluation.** I trace discrepancies from an answer back to tool arguments, permissions and source records, then turn recurring failures into regression tests.

<details>
<summary><strong>Example · How can two agents agree and both be wrong?</strong></summary>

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

## Public projects

The first two projects work together. One produces a trace of each decision. The other tests it against an independent set of expectations. Both use fictional data.

| Project | Where to start |
| :--- | :--- |
| [Invoice Review Agents](https://github.com/Leulassaminew/invoice-review-agents) | See how two LangGraph specialists use read-only MCP tools to flag a $1,200 discrepancy. Start with [the decision policy](https://github.com/Leulassaminew/invoice-review-agents/blob/main/review/policy.py). |
| [Agent Trace Evals](https://github.com/Leulassaminew/agent-trace-evals) | Check whether a correct answer came from permitted actions and the right evidence. Inspect [the contract checks](https://github.com/Leulassaminew/agent-trace-evals/blob/main/trace_evals/checks.py) or run a deliberately failing example. |
| [Conversational document search](https://github.com/Leulassaminew/RAG-q-and-a-bot-with-Streamlit-UI) | Follow `rag.py` from document splitting and MiniLM embeddings to Chroma retrieval and a Streamlit chat interface. |
| [4-bit Llama 2 fine-tuning](https://github.com/Leulassaminew/gptq-finetune) | See how `finetune.py` trains LoRA adapters on a GPTQ-quantized 13B model, then explore the inference notebooks. |
| [Document indexing with LlamaIndex](https://github.com/Leulassaminew/RAG-q-and-a-bot-using-llama_index-and-openAI) | Compare `store_vector_index.py` and `load_llama_index.py` to see how indexing is separated from chat. |
| [Sales prediction API](https://github.com/Leulassaminew/xgboost-regressor-sales-prediction-api) | Trace a Flask `POST /predict` request through feature scaling and XGBoost inference in `main.py`. |

**Open to senior AI engineering roles** with remote teams or relocation.

[LinkedIn](https://www.linkedin.com/in/leul-assaminew/) · [leulassaminew98@gmail.com](mailto:leulassaminew98@gmail.com)
