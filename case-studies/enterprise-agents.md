[Leul Assaminew](../README.md) / [the COOL Co](https://cool.co/cool-ai/)

# CoolAI Chip | Conversational AI for advertising teams

**Senior AI Engineer · the COOL Co**

I led delivery of a production AI platform that helps teams investigate campaign performance, check live settings and turn findings into reports and sales audits. I designed the knowledge graph and shared metric definitions, built agent workflows and mentored engineers. Sales teams used verified findings in proposals that helped win new clients.

> **Engineering example** · The capabilities are real. The accounts, figures and conversations below are invented. The diagrams illustrate business relationships and user interactions. They omit the production architecture.

## One question, several specialists

> “Our cost per lead went up. Did either channel get more expensive? Check the current settings and update just the executive summary.”

I designed the agents to carry the advertiser and reporting period through follow-up questions. In this example, the analytics agent supplies the comparison, the live agent checks current settings and the reporting agent has to keep the two kinds of evidence distinct. A setting observed **today** cannot, by itself, explain what happened **last week**.

```mermaid
flowchart TD
    Q["What changed for this advertiser?"] --> A["Analytics agent compares two weeks"]
    Q --> L["Live agent checks current campaign settings"]
    A --> F["Finding with supporting figures"]
    L --> S["Current settings and any gaps"]
    F --> R["Reporting agent drafts a revision"]
    S --> R
    R --> U["Reviewer checks the evidence and requests edits"]
```

*Illustrative agent roles and the evidence they contribute to the report.*

| Capability | What I enabled |
| --- | --- |
| Cross-channel reporting | Compare performance across advertising platforms, narrow the comparison in a follow-up and inspect the figures behind the explanation. |
| Live settings review | Check current campaign details such as budgets and objectives where available. Flag anything the team could not verify. |
| Sales audits | Automate repetitive checks and turn supported findings into material a sales team can use in a proposal. |
| Report editing | Revise one section through conversation while preserving the rest of the report. |

## How I used a knowledge graph

Two accounts can use different names for the same advertiser. Two unrelated advertisers can also run campaigns with the same name. I treated matching records across platforms as a separate engineering problem from calculating performance.

**Which records belong together?** I built a knowledge graph to connect an advertiser’s records across platforms. In the example below, each box represents a distinct business entity. The links establish which campaigns belong to the advertiser, even when the names overlap.

```mermaid
flowchart LR
    A["Example advertiser"] --- B["Search account"]
    A --- C["Social account"]
    B --- D["Spring campaign"]
    C --- E["Spring campaign"]
    F["Unrelated advertiser"] --- G["Another Spring campaign"]
```

*An invented example of the matching problem. A shared campaign name alone gives no reason to include the third campaign.*

**What does the metric mean?** I defined shared calculations in a semantic layer so a dashboard and a conversational report could use the same definition. Keeping identity and calculation separate meant I could test the selection of accounts independently from the arithmetic.

## Why the blended cost rose

| Channel | Week 1 spend | Week 1 leads | Week 2 spend | Week 2 leads | Cost per lead |
| --- | ---: | ---: | ---: | ---: | ---: |
| Search | $800 | 80 | $400 | 40 | $10 both weeks |
| Social | $600 | 20 | $1,800 | 60 | $30 both weeks |
| **Combined** | **$1,400** | **100** | **$2,200** | **100** | **$14 → $22** |

Dividing total spend by total leads gives the blended cost. Averaging the two channel rates would give $20 in both weeks and hide the change.

### Example executive summary

> Cost per lead rose from $14 to $22. Both channels held their individual rates, but the higher-cost channel accounted for 60% of leads, up from 20%. The figures explain the increase. We would need historical settings to establish whether a budget change drove the shift.

## What I tested and improved

- **Accuracy.** I built an evaluation tool to investigate disagreements between a dashboard and a conversational answer. It helped me distinguish a difference in the records being compared from a discrepancy in a tool result or an incorrect explanation.
- **Speed and completeness.** I reduced waiting time by running independent checks in parallel. When a source was unavailable, users could still see the completed findings and which questions remained open.
- **Regression testing.** I turned recurring discrepancies into regression tests so engineers could detect a familiar failure before releasing a change.

[Back to selected systems](../README.md#selected-systems)
