# Leul Assaminew

**Senior AI Engineer · Multi-agent systems, knowledge graphs and LLM evaluation**

I build AI agents that automate workflows across business applications. I design how they share context and when they need human approval. My tests catch unauthorized actions even when the final answer looks right.

**7+ years in software engineering and machine learning**, including work with distributed teams in the US and Europe. Based in Addis Ababa, Ethiopia (UTC+3). Open to remote roles and relocation.

[LinkedIn](https://www.linkedin.com/in/leul-assaminew/) · [Email](mailto:leulassaminew98@gmail.com) · [Explore the projects](#public-projects)

## Selected professional work

**Morpheus AI · Team project at [Atchai](https://www.atchai.com/ai-consulting)**

I helped integrate language models and embedding-based retrieval into a multi-agent workflow. I tested tool calls and handoffs so each agent could verify the previous step with limited permissions.

**Enterprise AI · Current work in private repositories**

- **Workflow automation.** I automated sales audits by coordinating specialist agents across multiple platforms. The team used the findings to build proposals and win new clients.
- **Knowledge architecture.** I designed a knowledge graph to connect records across systems and a semantic layer so agents calculate the same metric consistently.
- **Reliability and performance.** I traced conflicting answers back to tool calls and source records, then turned recurring errors into regression tests. I reduced latency by batching searches and running independent calls in parallel.

## Public projects

I built two workflows and an independent evaluator that checks tool calls, evidence and decisions. These are local experiments with fictional data.

![Agent Trace Evals passes all seven invoice and thirty policy cases, then blocks an invoice replay containing an extra simulated payment call.](assets/agent-evaluation.svg)

### [Invoice Review Agents](https://github.com/Leulassaminew/invoice-review-agents)

Two LangGraph agents check invoices against receipts using read-only MCP tools. Parallel execution cut median time by **44.5%** in [40 paired trials](https://github.com/Leulassaminew/invoice-review-agents/blob/main/benchmarks/fixture/summary.json) with simulated 25 ms reads. In a [restart test](https://github.com/Leulassaminew/invoice-review-agents/blob/main/scripts/check_restart.py), the FastAPI service recorded a single approval in SQLite despite repeated requests.

### [Agent Trace Evals](https://github.com/Leulassaminew/agent-trace-evals)

All seven invoice decisions stayed correct after I added a simulated payment call to one trace. The [Python release check](https://github.com/Leulassaminew/agent-trace-evals/blob/main/trace_evals/gate.py) **blocked the run** and identified the unexpected action.

<details>
<summary>Reproduce the blocked release with Python 3.12</summary>

Run this in a new directory. The example uses recorded traces and requires no model or API key.

```sh
git clone https://github.com/Leulassaminew/agent-trace-evals.git
cd agent-trace-evals
python3.12 examples/replay.py > candidate.jsonl
python3.12 -m trace_evals.gate examples/invoices.json examples/invoices.jsonl candidate.jsonl
```

Exit code `1` is expected. Look for `tools.release_payment.count` in the `match` case. No payment occurs.

</details>

### [PolicyGraph](https://github.com/Leulassaminew/knowledge-graph-rag) · Permission-aware RAG

Using a knowledge graph to filter hybrid search by policy date improved [first-place retrieval from **7/20 to 17/20**](https://github.com/Leulassaminew/knowledge-graph-rag/blob/main/benchmarks/results.md). Direct lookup scored **20/20** on these structured records, so I made it the default. A separate [PostgreSQL and pgvector test](https://github.com/Leulassaminew/knowledge-graph-rag/blob/main/benchmarks/access-results.md) returned zero unauthorized candidates across **180 access checks**.

<details>
<summary>Earlier work in retrieval, fine-tuning and forecasting</summary>

- [Conversational document search with LangChain and Chroma](https://github.com/Leulassaminew/RAG-q-and-a-bot-with-Streamlit-UI)
- [LoRA fine-tuning for a 4-bit Llama 2 model](https://github.com/Leulassaminew/gptq-finetune)
- [Document indexing with LlamaIndex](https://github.com/Leulassaminew/RAG-q-and-a-bot-using-llama_index-and-openAI)
- [Sales forecasting with XGBoost and Flask](https://github.com/Leulassaminew/xgboost-regressor-sales-prediction-api)

</details>
