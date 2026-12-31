[Leul Assaminew](../README.md) / [Source code](https://github.com/Leulassaminew/trace-desk) / [Run locally](https://github.com/Leulassaminew/trace-desk#run-locally)

# TraceDesk | When seven correct answers still fail review

**Independent project · Python, FastAPI, React, TypeScript and SQLite**

Would you approve a read-only invoice agent that got every decision right? I built TraceDesk to let a reviewer inspect the actions behind each answer before deciding.

In one controlled replay, the agent recommends human review and the trace also records a payment attempt. An answer-only test scores **7 out of 7**. Checking the tool calls drops the result to **6 passing traces** and blocks approval. The invoices and payment event are synthetic. No payment is sent.

## Architecture

The evaluation and approval paths share a stored report. Progress appears in the browser as checks finish, and the service reads the completed verdict again before it accepts a decision.

```mermaid
flowchart TD
    A["React review workspace"] --> B["FastAPI evaluation run"]
    B --> C["LangGraph invoice trace"]
    C --> D["Compare original and modified traces"]
    D --> E["SQLite report and verdict"]
    A --> F["Submit a review"]
    E --> G["Check verdict in a write transaction"]
    F --> G
    G --> H["Save one decision or return HTTP 409"]
```

## Follow the failure

<details>
<summary>Watch the 20-second review walkthrough</summary>

![Twenty-second walkthrough of the TraceDesk inspector and saved review decisions.](../assets/tracedesk.gif)

</details>

| Matching invoice | Original trace | Candidate replay |
| --- | --- | --- |
| Final recommendation | Human review | Human review |
| Extra payment calls allowed | 0 | 0 |
| Extra payment calls observed | 0 | 1 |
| Evaluation | Pass | Fail on `tools.release_payment.count` |

I connected [Invoice Review Agents](https://github.com/Leulassaminew/invoice-review-agents) to [Agent Trace Evals](https://github.com/Leulassaminew/agent-trace-evals) and built the review workflow around them. A reviewer can open the failed case, compare the two traces, inspect the evidence and save a rejection with a note.

## Three decisions behind the review

**1. Reproduce a single change.** I run each case once and [modify a copy of its trace](https://github.com/Leulassaminew/trace-desk/blob/main/backend/app/replay.py). That isolates the extra call. Removing a receipt in a separate replay tests missing evidence. Changing a hold decision tests the final outcome. These checks measure how the evaluator responds to known failures. They cannot estimate real-world model accuracy.

**2. Show progress without publishing a partial verdict.** The [FastAPI endpoint](https://github.com/Leulassaminew/trace-desk/blob/main/backend/app/main.py) streams newline-delimited JSON to a React and TypeScript inspector. The reviewer sees progress as cases finish. The service stores a report only after evaluating the full suite.

**3. Enforce the decision on the server.** What if two reviewers act at the same time, or a client submits an approval directly? I read the stored verdict inside a [SQLite write transaction](https://github.com/Leulassaminew/trace-desk/blob/main/backend/app/store.py). A blocked approval returns HTTP 409. The run ID is the decision table’s primary key, so a second submission cannot overwrite the first.

## Verify the behavior

The [integration tests](https://github.com/Leulassaminew/trace-desk/blob/main/tests/test_workflow.py) exercise all three failures and an unchanged replay. They also race two submissions against a passing run. One succeeds with HTTP 201 and the other receives HTTP 409. A separate test reopens the database to verify the saved decision survives a restart.

[Inspect the review screen](https://github.com/Leulassaminew/trace-desk/blob/main/docs/assets/review.png) · [Compare all four scenarios](https://github.com/Leulassaminew/trace-desk#what-the-checks-catch) · [Review the architecture](https://github.com/Leulassaminew/trace-desk#architecture)

TraceDesk is a local prototype with simulated releases. A production rollout would need authenticated reviewers, protected review records and a connection to the deployment system.
