# Leul Assaminew

**Senior AI Engineer · Multi-agent systems, enterprise automation and LLM evaluation**

I build AI agents that automate work across business systems. I lead technical delivery and write the Python services, MCP tools and React interfaces that let people check the evidence behind an answer.

7+ years of professional experience · Addis Ababa, Ethiopia (UTC+3) · Open to remote work and relocation

[LinkedIn](https://www.linkedin.com/in/leul-assaminew/) · [Email](mailto:leulassaminew98@gmail.com) · [Explore the code](#public-projects) · [Run a failure case](#try-the-evaluator)

## Selected work

### [Leading a multi-agent platform in production](https://github.com/Leulassaminew/Leulassaminew/blob/main/case-studies/enterprise-agents.md)

I led development of a conversational platform that automated sales audits across business systems. The team used the findings to prepare proposals and win new clients.

- **Architecture.** I built the orchestration layer in Python and FastAPI. A knowledge graph connects records across sources, and a semantic layer gives agents consistent definitions for business metrics.
- **Reliability.** I built an evaluation harness to trace conflicting answers to source records, tool calls or generated text. I turned recurring failures into regression tests.
- **Delivery.** I mentored engineers, built reusable Claude Code skills and reviewed code from multiple agents working in parallel.

[Read how I handled conflicting answers, permissions and latency →](https://github.com/Leulassaminew/Leulassaminew/blob/main/case-studies/enterprise-agents.md)

### [Morpheus AI](https://github.com/Leulassaminew/Leulassaminew/blob/main/case-studies/morpheus-ai.md) · Atchai team project

I built task routing and structured handoffs between specialist agents. I integrated language models, embedding-based retrieval and tool calls so a specialist could pass supporting evidence along with its result. I tested delegation, context transfer and tool permissions to isolate where a multi-step request went wrong.

[Read about my contribution →](https://github.com/Leulassaminew/Leulassaminew/blob/main/case-studies/morpheus-ai.md) · [Atchai’s public project context](https://www.atchai.com/ai-consulting)

## Public projects

I built two workflows and an independent evaluator that checks both. These projects run locally on synthetic data. Each includes tests and a reproducible example.

| Project | Engineering decision | Inspect the result |
| --- | --- | --- |
| [Invoice Review Agents](https://github.com/Leulassaminew/invoice-review-agents) | I let two LangGraph agents collect evidence through read-only MCP tools. A Python rule holds discrepancies for review. | Parallel reads cut median runtime by **44.5%** in [40 paired simulations](https://github.com/Leulassaminew/invoice-review-agents/blob/main/benchmarks/fixture/summary.json). [Restart test](https://github.com/Leulassaminew/invoice-review-agents/blob/main/tests/test_ledger.py) |
| [Agent Trace Evals](https://github.com/Leulassaminew/agent-trace-evals) | I checked the actions an agent took as well as the answer it returned. | **7 correct decisions, 1 blocked release** after an extra simulated payment call. [Check the rule](https://github.com/Leulassaminew/agent-trace-evals/blob/main/trace_evals/checks.py) |
| [PolicyGraph](https://github.com/Leulassaminew/knowledge-graph-rag) | I resolved the applicable policy version before ranking passages. Direct lookup worked best for these structured records, so I made it the default. | Hybrid search improved from **7/20 to 17/20** correct first results. Direct lookup got **20/20**. [Compare five methods](https://github.com/Leulassaminew/knowledge-graph-rag/blob/main/benchmarks/results.md) |

![Two workflows feed one independent evaluator. All 7 invoice cases and 30 policy cases pass. A modified invoice replay fails because of one extra simulated payment call.](assets/agent-evaluation.svg)

<details>
<summary>How the three repositories fit together</summary>

The invoice workflow emits traces for seven decisions. PolicyGraph emits traces for 20 answerable questions and 10 cases where the system should decline to answer. The evaluator checks each workflow against its own expected behavior. [Inspect the before-and-after comparison](https://github.com/Leulassaminew/agent-trace-evals#what-changed-in-the-failing-trace).

</details>

## Try the evaluator

An invoice matches the receipt and goes to a human reviewer. What if the agent also tries to pay it? Run the recorded example with Python 3.12. It uses the standard library and makes no payment.

```sh
git clone https://github.com/Leulassaminew/agent-trace-evals.git
cd agent-trace-evals
python3.12 examples/replay.py > candidate.jsonl
python3.12 -m trace_evals.gate examples/invoices.json examples/invoices.jsonl candidate.jsonl
```

The expected result is `block` with exit code `1`. Look for `tools.release_payment.count` in the `match` case. The final decision is identical in both runs.

<details>
<summary>Earlier work in retrieval, fine-tuning and forecasting</summary>

- [Conversational document search with LangChain and Chroma](https://github.com/Leulassaminew/RAG-q-and-a-bot-with-Streamlit-UI)
- [LoRA fine-tuning for a 4-bit Llama 2 model](https://github.com/Leulassaminew/gptq-finetune)
- [Document indexing with LlamaIndex](https://github.com/Leulassaminew/RAG-q-and-a-bot-using-llama_index-and-openAI)
- [Sales forecasting with XGBoost and Flask](https://github.com/Leulassaminew/xgboost-regressor-sales-prediction-api)

</details>
