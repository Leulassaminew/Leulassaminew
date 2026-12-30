[Leul Assaminew](../README.md) / [Atchai](https://www.atchai.com/ai-consulting)

# Morpheus AI | Specialist agents for documents, markets and swaps

**Senior AI/ML Engineer · Atchai team contribution**

I worked on a local application where people could ask questions about a PDF, follow changes in a market and review a swap quote in a chat interface. I built the document retrieval agent and contributed to the market data and swap agents, task routing and the way the application retained context between requests.

## Where this fits in decentralized AI

[Morpheus](https://mor.org/about) is an open-source network where independent compute providers can offer AI model inference. Its [compute node documentation](https://github.com/MorpheusAIs/Docs/blob/main/%21KEYDOCS%20README%20FIRST%21/Compute%20Providers/Compute%20Node/Intro%20to%20Morpheus%20Compute%20Node.md) describes how a request reaches a provider running a model.

My work at [Atchai](https://www.atchai.com/ai-consulting) was at the application layer. We built agents that could use a model, choose tools and return results for a person to review. Our local setup let us run the agents and the web interface together using Docker.

## What I built

| User task | My contribution | Why it matters |
| --- | --- | --- |
| **Ask about an uploaded PDF** | I implemented a retrieval-augmented generation (RAG) agent, worked on PDF extraction, adjusted chunk size and changed the embedding model. I integrated local inference through Ollama. | The agent could retrieve relevant passages for a question while keeping the model input manageable. |
| **Ask a follow-up about market data** | I added conversation history to the data agent and corrected how it handled queries about total value locked in a protocol. | Users could narrow a question without restating all the context. A market metric could come from a data tool instead of model memory. |
| **Prepare a swap for review** | I worked on amount handling, balance checks, unavailable quotes and the state retained between turns. | A missing input or failed quote could be handled before a user reviewed and signed a transaction. |
| **Check the outcome** | I added transaction status updates and surfaced the transaction hash in the interface. | Users could distinguish a quote from a submitted transaction and look up the outcome independently. |

## The hard part was knowing what to remember

If someone asks about an asset and then says “what about last week?”, remembering the asset makes the agent useful. If a swap fails a balance check, carrying the previous amount into the next request can be a mistake.

I worked on both sides of that problem. I added conversational memory for follow-up questions and corrected how the swap agent cleared stale context after an unsuccessful balance check. I also built structured handoffs and tested which specialist received the task, what information it inherited and which tools it could use.

```mermaid
flowchart TD
    Q["User request"] --> R["Route task and pass relevant context"]
    R --> P["Document agent"]
    R --> M["Market data agent"]
    R --> S["Swap agent"]
    P --> E["Retrieve PDF passages"]
    M --> F["Query a market data source"]
    S --> G["Check inputs and request a quote"]
    G --> H["User reviews and signs in wallet"]
    H --> I["Show transaction status"]
```

*Conceptual view of the application. Signing remains with the user.*

## Explore further

- [Morpheus public agent platform](https://github.com/MorpheusAIs/MySuperAgent) gives broader project context. The Atchai team repository remains private.
- [Agent Trace Evals](https://github.com/Leulassaminew/agent-trace-evals) is my independent example of checking tool permissions and agent behavior using synthetic data.
