[Leul Assaminew](../README.md) / Atchai

# Morpheus AI · Routing tasks between specialist agents

**My role** · Senior AI/ML Engineer on the Atchai team

I helped build a multi-agent system in which an orchestrator delegates work to specialists and uses their results to continue a request. My focus was the handoff. Each specialist needed enough context to do its part, a way to return supporting evidence and clear limits on the tools it could use.

## What I implemented

| Capability | My contribution | What it enabled |
| --- | --- | --- |
| Task routing | I built logic to delegate tasks to specialist agents. | The orchestrator could select a specialist for a step and use its result in the next one. |
| Retrieval and model integration | I connected language models to embedding-based search and callable tools. | Agents could retrieve relevant information by meaning and return evidence alongside an answer. |
| Structured communication | I defined schemas for exchanging context and returning results. | The receiving agent could use the previous step’s findings without interpreting an entire conversation. |
| Permission checks | I implemented access controls and tested tool use during delegation. | We could check what each specialist was allowed to do independently of the information it received. |

## How I tested the handoffs

A plausible final answer can hide a routing error. I tested which specialist received the task, what evidence crossed the handoff and which tools the specialist called. That gave the team a way to distinguish a delegation problem from missing context or incorrect tool use.

## Project context and public examples

[Atchai’s public page](https://www.atchai.com/ai-consulting) provides context for the team’s work with Morpheus AI. The project repository is private.

I built two independent examples that make related decisions inspectable using synthetic records.

- [Follow two specialists through a workflow](https://github.com/Leulassaminew/invoice-review-agents/blob/main/review/agents.py) and see how they return evidence for validation.
- [Inspect the trace contracts](https://github.com/Leulassaminew/agent-trace-evals/blob/main/examples/invoices.json) to see how I test allowed actions, retries and expected results separately.
