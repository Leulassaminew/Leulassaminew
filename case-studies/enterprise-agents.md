[Leul Assaminew](../README.md) / Production engineering

# Leading a multi-agent platform in production

**My role** · Senior AI Engineer, technical delivery and mentoring

I led development of a conversational platform that lets people ask questions across business systems, check the evidence behind an answer and act within their permissions. One of the most useful applications was automating sales audits. The team could build proposals from verified findings without reconciling records by hand. Those proposals helped win new clients.

## When two interfaces give different answers

A user asking the same question in two places should be able to understand why the figures differ. I needed to tell whether the problem came from the records, the calculation or the model’s explanation.

| Question I needed to answer | What I built |
| --- | --- |
| Are both agents looking at the same thing? | A knowledge graph that connects records for the same entity across sources. |
| Are they calculating the same metric? | A semantic layer that gives agents shared business definitions. |
| Did the answer preserve the underlying figures? | An evaluation harness that compares answers across interfaces and traces differences back through tool calls to source data. |

This gave me a way to isolate a failure before changing a prompt. When a problem recurred, I turned it into a regression test at the step that failed.

## Giving users control

I built the orchestration layer in Python and FastAPI and connected specialists to business systems through Model Context Protocol (MCP) tools. I separated permission to inspect a result from permission to change the record behind it.

On the frontend, I built React and TypeScript workflows that let users review evidence and ask follow-up questions in the same dashboard. For document editing, users could revise a single section while keeping the rest of their work intact.

## Making the platform faster to use and easier to change

I profiled the time spent waiting on tools, batched searches and ran independent calls in parallel to reduce response time. I also added recovery logic for long conversations when tool output exceeded the model’s context window.

I led technical delivery and mentored engineers. I built reusable Claude Code skills, supervised multiple coding agents in parallel and reviewed their code. Regression tests covered permission boundaries and changes in agent behavior.

## Related code you can inspect

These are independent projects using synthetic data. The production code, customer records and internal measurements remain private.

- [Invoice Review Agents](https://github.com/Leulassaminew/invoice-review-agents/blob/main/review/flow.py) shows parallel evidence collection followed by a single decision in code.
- [Agent Trace Evals](https://github.com/Leulassaminew/agent-trace-evals/blob/main/tests/test_gate.py) shows how an apparently correct answer can conceal a tool-use regression.
- [PolicyGraph](https://github.com/Leulassaminew/knowledge-graph-rag/blob/main/docs/design.md) shows how the identity and effective date of a record change which evidence applies.
