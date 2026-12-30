# Leul Assaminew

**Senior AI Engineer · Multi-agent systems, enterprise automation and LLM evaluation**

I lead teams building AI agents that work across business systems. I design how agents delegate tasks, what they can change and how people can verify their decisions. I also write the Python services, MCP tools and React interfaces behind those workflows.

7+ years of professional experience · Addis Ababa, Ethiopia (UTC+3) · Open to remote work and relocation

[LinkedIn](https://www.linkedin.com/in/leul-assaminew/) · [Email](mailto:leulassaminew98@gmail.com) · [Production work](#production-work) · [Public projects](#public-projects)

## Production work

### [CoolAI Chip](https://github.com/Leulassaminew/Leulassaminew/blob/main/case-studies/enterprise-agents.md) · Technical lead for a multi-agent advertising platform

[![CoolAI Chip. Multi-agent analytics with knowledge graphs and MCP.](assets/coolai-chip.png)](https://github.com/Leulassaminew/Leulassaminew/blob/main/case-studies/enterprise-agents.md)

**I led delivery and mentored engineers** building a conversational platform for cross-channel reporting, campaign planning and sales audits. Teams could investigate a change in performance, check the figures and use the findings in proposals that helped win new clients.

- **Agent orchestration.** I built Python and FastAPI services that route tasks to specialists. Independent checks run in parallel, and a failed lookup can be flagged while the rest of the audit continues.
- **Consistent reporting.** I linked account records in a knowledge graph and defined metrics in a shared semantic layer. When two interfaces disagreed, I traced the difference through source records, MCP tool calls and the generated explanation.
- **Controlled actions.** I separated read and write permissions and built React and TypeScript workflows for reviewing evidence and revising a single section of a report.

[Explore the architecture and a reporting example →](https://github.com/Leulassaminew/Leulassaminew/blob/main/case-studies/enterprise-agents.md) · [COOL AI](https://cool.co/cool-ai/)

### [Morpheus AI](https://github.com/Leulassaminew/Leulassaminew/blob/main/case-studies/morpheus-ai.md) · Local AI agents at Atchai

[![Morpheus AI. A laptop running local agents for documents, market data and swaps using Ollama and Docker.](assets/morpheus-ai.png)](https://github.com/Leulassaminew/Leulassaminew/blob/main/case-studies/morpheus-ai.md)

**I worked on the Atchai team building MORagents**, a desktop application for [Morpheus](https://mor.org/about). Users could question a PDF, look up market data and review a swap quote from one conversation. The team shipped installers for Windows, Intel Macs and Apple silicon Macs.

- **Local function calling.** I worked on routing requests between specialists. The published build uses a quantized Functionary Small v2.4 model through llama.cpp to choose tools and supply structured arguments.
- **Document intelligence.** I built the PDF agent, tuned chunking and embeddings, and integrated local inference. The stack combines PyMuPDF, LangChain, Nomic Embed Text, FAISS and Llama 3.1 through Ollama.
- **Conversation state.** I added memory for market follow-ups and fixed how the swap agent handled stale inputs, insufficient balances and transaction status. The user retained control of signing.

[See how the models and tools work together →](https://github.com/Leulassaminew/Leulassaminew/blob/main/case-studies/morpheus-ai.md) · [Public MORagents release](https://github.com/MorpheusAIs/MySuperAgent/tree/v0.1.0) · [Atchai](https://www.atchai.com/ai-consulting)

## [TraceDesk](https://github.com/Leulassaminew/trace-desk) · Agent evaluation and release review

[![TraceDesk. Agent evaluation through replay and review.](assets/tracedesk.png)](https://github.com/Leulassaminew/Leulassaminew/blob/main/case-studies/tracedesk.md)

**Seven correct answers. One blocked release.** In a simulated invoice review, a read-only agent returns the right decision every time. One replay also contains an unauthorized payment call. I built TraceDesk so a reviewer can pinpoint that call and see why approval was blocked.

- **Controlled replay.** I connected a LangGraph invoice workflow to a Python evaluator that checks tool calls, evidence and outcomes independently. Changing one event at a time isolates the cause of a failure.
- **Review interface.** I streamed progress from FastAPI to a React and TypeScript workspace where reviewers can compare traces side by side and inspect the failed check.
- **Approval safeguards.** I enforced the stored verdict inside a SQLite transaction. When two reviewers submitted competing decisions in a test, only one was saved.

[Watch the 20-second walkthrough →](https://github.com/Leulassaminew/Leulassaminew/blob/main/case-studies/tracedesk.md#follow-the-failure) · [Run locally](https://github.com/Leulassaminew/trace-desk#run-locally) · [Review the tests](https://github.com/Leulassaminew/trace-desk/blob/main/tests/test_workflow.py)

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
