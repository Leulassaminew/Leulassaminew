# Leul Assaminew

**Senior AI Engineer · Multi-agent systems, enterprise automation and LLM evaluation**

I lead teams building AI agents that work across business systems. I design how agents delegate tasks, what they can change and how people can verify their decisions. I also write the Python services, MCP tools and React interfaces behind those workflows.

7+ years of professional experience · Addis Ababa, Ethiopia (UTC+3) · Open to remote work and relocation

[LinkedIn](https://www.linkedin.com/in/leul-assaminew/) · [Email](mailto:leulassaminew98@gmail.com) · [Production work](#production-work) · [Public projects](#public-projects)

## Production work

### [CoolAI Chip](https://github.com/Leulassaminew/Leulassaminew/blob/main/case-studies/enterprise-agents.md) · Multi-agent reporting and sales automation

**I led engineering delivery** for a conversational platform that brings search, social and display advertising data into one workflow. A team can ask why performance changed, check the figures and revise a report without rebuilding it.

- I built the Python and FastAPI orchestration layer, MCP tools and a knowledge graph that connects records across platforms. Shared metric definitions keep comparisons consistent.
- I automated sales audits with parallel specialist agents. Teams used the findings to prepare proposals faster and win new clients.
- When two interfaces disagreed, I built an evaluator that traced the difference to source records, tool results or generated text.

[See the architecture and follow a reporting request](https://github.com/Leulassaminew/Leulassaminew/blob/main/case-studies/enterprise-agents.md) · [COOL AI](https://cool.co/cool-ai/)

### [Morpheus AI](https://github.com/Leulassaminew/Leulassaminew/blob/main/case-studies/morpheus-ai.md) · Specialist agents for decentralized AI at Atchai

[Morpheus](https://mor.org/about) connects users with independent AI compute providers. **On the Atchai team, I worked on the application people interact with.** I built a PDF retrieval agent using embeddings and local inference, added conversational memory for market questions and improved the way a swap agent handles balances, quotes and transaction status.

One engineering challenge tied those features together. An agent should remember the asset in a follow-up question and clear a stale amount after a failed balance check. I worked on both behaviors and integrated the agents in Docker.

[Explore the three agents and my contribution](https://github.com/Leulassaminew/Leulassaminew/blob/main/case-studies/morpheus-ai.md) · [Atchai’s work with Morpheus](https://www.atchai.com/ai-consulting)

## [TraceDesk](https://github.com/Leulassaminew/trace-desk) · Reviewing an AI agent before release

**Seven correct answers. One blocked release.** In this simulated invoice review, the agent returns the right decision every time. One replay also shows a payment call that a read-only agent should never make.

I built TraceDesk to make that failure easy to investigate. Reviewers can compare tool calls side by side, inspect the evidence and record a decision. The FastAPI service blocks approval when a check fails and prevents a second decision from overwriting the first.

[![Twenty-second TraceDesk walkthrough showing how a payment call, missing receipt and incorrect decision each block a release.](assets/tracedesk.gif)](https://github.com/Leulassaminew/trace-desk)

[Run locally](https://github.com/Leulassaminew/trace-desk#run-locally) · [Architecture](https://github.com/Leulassaminew/trace-desk#architecture) · [Review the tests](https://github.com/Leulassaminew/trace-desk/blob/main/tests/test_workflow.py)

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
