[Leul Assaminew](../README.md) / [the COOL Co](https://cool.co/cool-ai/)

# CoolAI Chip | From a cross-channel question to a report

**Senior AI Engineer · Technical delivery, architecture and mentoring**

I led development of a conversational platform for advertising teams. A user can ask what changed across channels, drill into the figures and turn the findings into a report. I also helped automate sales audits so teams could prepare proposals faster. Those proposals helped win new clients.

## How a question becomes a report

> Why did the cost per lead rise last month? Break it down by channel and update the summary.

This example shows why I separated the work of finding evidence, interpreting it and changing a document. A user can have access to the figures while another person owns the report.

```mermaid
flowchart TD
    A["Dashboard or assistant plugin"] --> B["Python and FastAPI orchestrator"]
    B --> C["Analytics agent"]
    B --> D["Planning and audit agents"]
    C --> E["Permission checks and MCP tools"]
    D --> E
    E --> F["Shared metrics and linked accounts"]
    F --> G["Search, social and display data"]
    G --> H["Findings with source figures"]
    H --> I["Interactive report"]
    I --> J["Authorized section edit"]
```

*Conceptual view of the user workflow. The production implementation and customer data are private.*

| Engineering decision | What it enables |
| --- | --- |
| **Route by intent.** I built the orchestration layer and reusable plugin skills so specialists can share context across tool calls. | A follow-up like “show just the social channels” keeps the original question in scope. |
| **Resolve identity before calculating.** A knowledge graph connects account and campaign records across sources. A semantic layer gives the agents shared metric definitions. | Users can compare channels using the same definition and inspect which records contributed to a number. |
| **Separate reads from changes.** Model Context Protocol (MCP) tools check access for the requested operation. | A user can inspect performance without gaining permission to change a campaign or edit a report. |
| **Preserve the rest of the document.** I built React and TypeScript interactions for follow-up questions and targeted edits. | An authorized reviewer can update a conclusion without regenerating the sections the team has already approved. |

## Making sales audits faster

I broke a manual audit into independent checks that agents could run in parallel. The team could review the findings together, inspect supporting figures and reuse the analysis in a proposal. That shortened the path from account review to a client conversation.

I profiled tool latency, batched searches and parallelized independent calls. I also added recovery for long conversations when tool results exceeded the model’s context window.

## Diagnosing conflicting answers

When the dashboard and conversational interface gave different figures, I built an evaluation harness that compared the answers at three points.

1. **Source records.** Did both requests refer to the same accounts, dates and metrics?
2. **Tool results.** Did the tools return the same figures for that scope?
3. **Generated text.** Did the explanation preserve the values the tools returned?

That let me isolate where the answers diverged and turn the failure into a regression test. I used those tests when reviewing changes and mentoring engineers on the team.

## Related public code

I built these independent examples with synthetic data so reviewers can inspect the engineering decisions.

- [TraceDesk](https://github.com/Leulassaminew/trace-desk) shows how to compare tool calls and review a release.
- [Invoice Review Agents](https://github.com/Leulassaminew/invoice-review-agents/blob/main/review/flow.py) runs independent evidence checks in parallel.
- [PolicyGraph](https://github.com/Leulassaminew/knowledge-graph-rag/blob/main/docs/design.md) demonstrates why identity and dates matter when selecting evidence.
