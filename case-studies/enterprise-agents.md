[Leul Assaminew](../README.md) / [the COOL Co](https://cool.co/cool-ai/)

# CoolAI Chip | From a business question to a verified report

![CoolAI Chip. Multi-agent analytics, knowledge graphs and MCP.](../assets/coolai-chip.png)

**Senior AI Engineer · Technical delivery, architecture and mentoring**

I led development of a conversational platform that helps advertising teams investigate performance across search, social and display channels. I built the services that coordinate specialist agents, the tools they use to gather evidence and the dashboard workflows people use to review their work.

For sales teams, that meant one investigation could support an audit, a presentation and a client proposal. Automating the checks helped the team move faster and win new clients.

## Why two accurate numbers can still produce the wrong report

> Why did our cost per lead rise last month? Show the breakdown by channel and update the summary.

Consider a simplified example. One channel spends $100 for 10 leads. Another spends $900 for 30 leads. Averaging their individual costs per lead gives $20. Dividing total spend by total leads gives **$25 per lead**. Both channel figures were accurate. The aggregation changed the answer.

I designed a shared semantic layer so agents could use a consistent definition for each metric. A knowledge graph connects the underlying records across platforms, helping the system identify which accounts and campaigns belong in the comparison.

*The figures above illustrate the engineering problem. The diagrams are conceptual and contain no customer data or internal service names.*

## How the work is divided

```mermaid
flowchart TD
    U["Dashboard or assistant plugin"] --> O["Python and FastAPI orchestrator"]
    O --> A["Analytics"]
    O --> B["Sales audit"]
    O --> C["Campaign planning"]
    A & B & C --> T["Scoped MCP tools"]
    T --> K["Linked accounts and shared metric definitions"]
    K --> D["Search, social and display data"]
    D --> R["Findings with supporting figures"]
    R --> V["Review in the dashboard"]
    V --> P{"Write permission?"}
    P -->|Yes| E["Apply the requested edit"]
    P -->|No| F["Keep the report read-only"]
```

| Design decision | What I implemented | What the team gains |
| --- | --- | --- |
| Route a conversation across specialists | I built Python orchestration and reusable plugin skills around Model Context Protocol (MCP) tools. I kept relevant context available across calls. | A follow-up such as “just the social channels” can narrow an analysis without restarting it. |
| Make multi-platform data comparable | I connected related records, defined shared business metrics and validated structured inputs before analysis. | Teams can check which records and definitions contributed to a figure. |
| Separate inspection from action | I scoped read and write operations independently and built targeted editing in React and TypeScript. | A reviewer can inspect the evidence. An authorized editor can revise one section without regenerating approved work. |

## Making an audit faster without hiding missing evidence

I profiled how long agents spent waiting for tools. Some checks needed the same source data, while others could run independently. I batched searches, reused common reads and ran independent checks in parallel.

I also worked on failure handling. If a source was unavailable, the team needed to see which check was incomplete and retain the results that did succeed. For lengthy conversations, I added recovery when large tool responses exceeded the model’s context window.

## Finding where an answer first goes wrong

When a dashboard and an assistant returned conflicting figures, I built an evaluation harness to compare them at three points.

| Check | Question |
| --- | --- |
| Input scope | Did both requests refer to the same accounts, time period and metric? |
| Tool behavior | Which calls ran, and did they return the same figures for that scope? |
| Generated answer | Did the written explanation preserve the values returned by the tools? |

I turned recurring discrepancies into regression tests at the step that failed. That gave engineers a concrete way to review changes to prompts, tools and permissions.

## Related public code

I built these independent examples with synthetic data so reviewers can inspect the engineering decisions.

- [TraceDesk](https://github.com/Leulassaminew/trace-desk) shows how to compare tool calls and review a release.
- [Invoice Review Agents](https://github.com/Leulassaminew/invoice-review-agents/blob/main/review/flow.py) runs independent evidence checks in parallel.
- [PolicyGraph](https://github.com/Leulassaminew/knowledge-graph-rag/blob/main/docs/design.md) demonstrates why identity and dates matter when selecting evidence.
