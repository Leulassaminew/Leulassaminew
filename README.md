# Leul Assaminew

**Senior AI Engineer · Multi-agent systems, enterprise automation and LLM evaluation**

I lead teams building AI agents for business workflows. I design how agents share context, choose tools and recover from failures. I also build the Python services and React interfaces that let people inspect the evidence and decide when to act.

7+ years of professional experience · Addis Ababa, Ethiopia (UTC+3) · Open to remote work and relocation

[LinkedIn](https://www.linkedin.com/in/leul-assaminew/) · [Upwork](https://www.upwork.com/freelancers/leulassaminew) · [Email](mailto:leulassaminew98@gmail.com) · [Public code and tests](#public-projects)

<a name="production-work"></a>

## Selected systems

Choose a project to explore the engineering decisions behind it. The Chip walkthrough uses fictional data to illustrate real capabilities.

| Project | What I built | What changed for users |
| --- | --- | --- |
| **[CoolAI Chip](https://github.com/Leulassaminew/Leulassaminew/blob/main/case-studies/enterprise-agents.md)** | Led delivery of a production multi-agent platform. Designed a knowledge graph and shared metric definitions for cross-channel reporting. | Teams could check live campaign settings, investigate performance and turn verified findings into sales audits and proposals. |
| **[Morpheus AI](https://github.com/Leulassaminew/Leulassaminew/blob/main/case-studies/morpheus-ai.md)** | Built the PDF agent on the Atchai team. Integrated local retrieval with FAISS and Ollama and contributed to specialist routing. | Windows and Mac users could search local documents, check live markets and review swap quotes in one conversation. |
| **[TraceDesk](https://github.com/Leulassaminew/Leulassaminew/blob/main/case-studies/tracedesk.md)** | Built a trace evaluator and React review interface. FastAPI checks the stored verdict before saving a decision in SQLite. | In a controlled test, the evaluator caught a prohibited payment call even though **all seven answers were correct**. [Inspect the test](https://github.com/Leulassaminew/trace-desk/blob/main/tests/test_workflow.py) |
| **[SellArena](https://github.com/Leulassaminew/Leulassaminew/blob/main/case-studies/sellarena.md)** | Led AI engineering for a multilingual sales simulator. Designed a **32-factor model** separating buyer identity from changing emotions and pressure. | Reps could practice with adaptive buyers. Trainers could review each conversation against learning objectives. |
| **[Braino](https://github.com/Leulassaminew/Leulassaminew/blob/main/case-studies/braino.md)** | Fine-tuned **LLaMA 2 70B** with 4-bit QLoRA, integrated policy retrieval and deployed a Dockerized vLLM service. | Insurance teams could check answers against policy wording and practice customer conversations in English, Romanian and German. |

## Four engineering decisions

**Why did cost per lead rise if each channel’s rate stayed flat?** In [Chip’s reporting example](https://github.com/Leulassaminew/Leulassaminew/blob/main/case-studies/enterprise-agents.md#why-the-blended-cost-rose), the mix of leads changes. I designed the [knowledge graph and semantic layer](https://github.com/Leulassaminew/Leulassaminew/blob/main/case-studies/enterprise-agents.md#how-i-used-a-knowledge-graph) so agents could agree on both the accounts to include and how to calculate the result.

**Can a correct answer hide an unauthorized action?** In [TraceDesk](https://github.com/Leulassaminew/Leulassaminew/blob/main/case-studies/tracedesk.md#follow-the-failure), I replayed a synthetic invoice review with one extra payment call. The answer stayed the same. Checking the agent’s actions caught the violation and blocked approval.

**What should an agent remember?** A market follow-up needs the previous asset. A failed balance check can make an old amount unsafe to reuse. I handled these cases separately in [Morpheus](https://github.com/Leulassaminew/Leulassaminew/blob/main/case-studies/morpheus-ai.md#market-data-and-conversational-memory). In [SellArena](https://github.com/Leulassaminew/Leulassaminew/blob/main/case-studies/sellarena.md#buyer-identity-and-session-state), a buyer can become more receptive while keeping the same priorities.

**What should the model learn, and what should it look up?** For [Braino](https://github.com/Leulassaminew/Leulassaminew/blob/main/case-studies/braino.md#training-and-serving), I used fine-tuning for insurance conversations and retrieval for the actual policy language. A reviewer could check which passage supported an answer.

## Public projects

I built these projects independently using synthetic data. [TraceDesk](https://github.com/Leulassaminew/trace-desk) connects the invoice workflow to the evaluator. PolicyGraph uses the same evaluator to check whether answers cite the right policy.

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
