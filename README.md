# Leul Assaminew

**Senior AI Engineer · Multi-agent systems, enterprise automation and LLM evaluation**

I lead teams building AI agents that work across business systems. I design how agents delegate tasks, what they can change and how people can verify their decisions. I also write the Python services, MCP tools and React interfaces behind those workflows.

7+ years of professional experience · Addis Ababa, Ethiopia (UTC+3) · Open to remote work and relocation

[LinkedIn](https://www.linkedin.com/in/leul-assaminew/) · [Email](mailto:leulassaminew98@gmail.com) · [Production work](#production-work) · [Public projects](#public-projects)

## [TraceDesk](https://github.com/Leulassaminew/trace-desk) · Reviewing an AI agent before release

**Seven correct answers. One blocked release.** In this simulated invoice review, the agent returns the right decision every time. One replay also shows a payment call that a read-only agent should never make.

I built TraceDesk to make that failure easy to investigate. Reviewers can compare tool calls side by side, inspect the evidence and record a decision. The FastAPI service blocks approval when a check fails and prevents a second decision from overwriting the first.

[![Twenty-second TraceDesk walkthrough showing how a payment call, missing receipt and incorrect decision each block a release.](assets/tracedesk.gif)](https://github.com/Leulassaminew/trace-desk)

[Run locally](https://github.com/Leulassaminew/trace-desk#run-locally) · [Architecture](https://github.com/Leulassaminew/trace-desk#architecture) · [Review the tests](https://github.com/Leulassaminew/trace-desk/blob/main/tests/test_workflow.py)

## Production work

### [CoolAI Chip · Enterprise multi-agent architecture](https://github.com/Leulassaminew/Leulassaminew/blob/main/case-studies/enterprise-agents.md)

I led technical delivery and mentored engineers building a conversational AI platform. We automated sales audits across business systems so teams could turn verified findings into proposals faster and win new clients.

When two interfaces gave different figures for the same question, I built an evaluation tool to trace the discrepancy to the source records, tool calls or generated explanation. I also built a knowledge graph to connect records and a semantic layer to give agents consistent definitions for business metrics.

[Read how I handled permissions, performance and reliability](https://github.com/Leulassaminew/Leulassaminew/blob/main/case-studies/enterprise-agents.md)

### [Morpheus AI · Specialist agent orchestration](https://github.com/Leulassaminew/Leulassaminew/blob/main/case-studies/morpheus-ai.md) · Atchai

I built task routing and structured handoffs so specialists could pass the evidence behind a result to the next agent. I connected language models to embedding-based search and tools, then tested each handoff to distinguish routing errors from missing context or permission failures.

[Explore my contribution](https://github.com/Leulassaminew/Leulassaminew/blob/main/case-studies/morpheus-ai.md) · [Atchai’s public project context](https://www.atchai.com/ai-consulting)

Both case studies describe my contributions at a high level. Company code, customer data and internal measurements remain private.

## Public projects

I built the following projects independently using synthetic data. TraceDesk connects the invoice workflow to the evaluator. PolicyGraph uses the same evaluator to check whether answers cite the right policy.

| Project | Engineering decision | Inspect the result |
| --- | --- | --- |
| [Invoice Review Agents](https://github.com/Leulassaminew/invoice-review-agents) | I let two LangGraph agents collect evidence through read-only MCP tools. A Python rule holds discrepancies for review. | Parallel reads cut median runtime by **44.5%** in [40 paired simulations](https://github.com/Leulassaminew/invoice-review-agents/blob/main/benchmarks/fixture/summary.json). [Restart test](https://github.com/Leulassaminew/invoice-review-agents/blob/main/tests/test_ledger.py) |
| [Agent Trace Evals](https://github.com/Leulassaminew/agent-trace-evals) | I checked the actions an agent took as well as the answer it returned. | **7 correct decisions, 1 blocked release** after an extra simulated payment call. [Check the rule](https://github.com/Leulassaminew/agent-trace-evals/blob/main/trace_evals/checks.py) |
| [PolicyGraph](https://github.com/Leulassaminew/knowledge-graph-rag) | I resolved the applicable policy version before ranking passages. Direct lookup worked best for these structured records, so I made it the default. | Hybrid search improved from **7/20 to 17/20** correct first results. Direct lookup got **20/20**. [Compare five methods](https://github.com/Leulassaminew/knowledge-graph-rag/blob/main/benchmarks/results.md) |

<details>
<summary>How I test both workflows with one evaluator</summary>

![Two workflows feed one independent evaluator. All 7 invoice cases and 30 policy cases pass. A modified invoice replay fails because of one extra simulated payment call.](assets/agent-evaluation.svg)

The invoice workflow emits traces for seven decisions. PolicyGraph emits traces for 20 answerable questions and 10 cases where the system should decline to answer. The evaluator checks each workflow against its own expected behavior. [Inspect the before-and-after comparison](https://github.com/Leulassaminew/agent-trace-evals#what-changed-in-the-failing-trace).

</details>

<details>
<summary>Reproduce the blocked release with Python</summary>

An invoice matches the receipt and goes to a human reviewer. What if the agent also tries to pay it? Run the recorded example with Python 3.12. It uses the standard library and makes no payment.

```sh
git clone https://github.com/Leulassaminew/agent-trace-evals.git
cd agent-trace-evals
python3.12 examples/replay.py > candidate.jsonl
python3.12 -m trace_evals.gate examples/invoices.json examples/invoices.jsonl candidate.jsonl
```

The expected result is `block` with exit code `1`. Look for `tools.release_payment.count` in the `match` case. The final decision is identical in both runs.

</details>

<details>
<summary>Earlier work in retrieval, fine-tuning and forecasting</summary>

- [Conversational document search with LangChain and Chroma](https://github.com/Leulassaminew/RAG-q-and-a-bot-with-Streamlit-UI)
- [LoRA fine-tuning for a 4-bit Llama 2 model](https://github.com/Leulassaminew/gptq-finetune)
- [Document indexing with LlamaIndex](https://github.com/Leulassaminew/RAG-q-and-a-bot-using-llama_index-and-openAI)
- [Sales forecasting with XGBoost and Flask](https://github.com/Leulassaminew/xgboost-regressor-sales-prediction-api)

</details>
