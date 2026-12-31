[Leul Assaminew](../README.md) / [Published project on Upwork](https://www.upwork.com/freelancers/leulassaminew?p=2106488077231943680)

# SellArena | Designing a buyer who can change their mind

**Lead AI Engineer · Behavioral simulation and LLM systems**

A sales rep needs to practice with a buyer who responds to what they say. A trainer needs the same exercise to remain comparable across attempts. I built a multilingual simulation platform with FastAPI that lets a buyer react to a conversation while keeping the underlying persona consistent.

## Buyer identity and session state

I designed a **32-factor behavioral model** that separates stable identity from session-level emotion and pressure. A scenario sets the context and level of difficulty. Retrieval supplies relevant background for the conversation. The buyer can react to a new turn without losing the traits that define the exercise.

```mermaid
flowchart TD
    P["Buyer persona and stable traits"] --> B["Buyer behavior"]
    S["Session emotion and pressure"] --> B
    D["Scenario and difficulty"] --> C["Retrieved context"]
    C --> R["Multilingual buyer response"]
    B --> R
    T["Sales rep's turn"] --> R
    R --> H["Practice conversation"]
    H --> S
    H --> E["Skill scoring and feedback"]
    O["Learning objectives"] --> E
```

*Conceptual view of a practice session. The feedback loop changes session state while the buyer profile stays fixed.*

### An illustrative practice round

Imagine a cost-conscious buyer who has little time before a meeting. The rep starts with a long product pitch, then changes course and asks which cost is hardest to predict.

| Part of the simulation | Expected behavior |
| --- | --- |
| Identity | The buyer still cares about cost predictability after the rep changes approach. |
| Session state | The buyer can become more willing to engage when the question addresses their concern. |
| Learning objective | The trainer can assess whether the rep uncovered the concern, even if the buyer declines to proceed. |

This example illustrates the design using an invented scenario. It contains no customer transcript or measured training result.

## Making practice repeatable

I implemented persona creation, scenario controls and reproducible variation in buyer behavior. I also added safeguards against persona drift and built synthetic and adversarial data pipelines. These gave me a way to explore difficult conversations, including turns that pull the buyer away from the original scenario.

For learners and trainers, I built objective-based skill scoring and explainable feedback. A rep could see what to practice next. A trainer could review the same interaction against the skill being taught.

[Compare Braino’s insurance training workflow](braino.md) · [Back to the project overview](../README.md#selected-systems)
