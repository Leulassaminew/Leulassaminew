[Leul Assaminew](../README.md) / [Atchai](https://www.atchai.com/ai-consulting)

# Morpheus AI | Running specialist agents on a personal computer

![Morpheus AI. A laptop running local agents for documents, market data and swaps using Ollama and Docker.](../assets/morpheus-ai.png)

**Senior AI/ML Engineer · Atchai team contribution**

At [Atchai](https://www.atchai.com/ai-consulting), I worked on MORagents, a local application for the [Morpheus AI](https://mor.org/about) ecosystem. A person could ask a question about a PDF, look up a live market metric or request a swap quote from one chat interface.

I built the document retrieval agent, integrated it with the other agents in Docker, and worked on routing, market data conversations and the swap workflow. Two design questions came up repeatedly. Which model should handle each step? What information should survive into the next turn?

## Different models for different jobs

The [public v0.1.0 implementation](https://github.com/MorpheusAIs/MySuperAgent/tree/v0.1.0/submodules/moragents_dockers) shows how the team divided the work across local models.

| Task | Model and runtime | Why the separation matters |
| --- | --- | --- |
| Choose a specialist and call a function | **MeetKai Functionary Small v2.4**, quantized to four bits in GGUF format and loaded with **llama.cpp** | A compact model could select a function and return structured arguments. The application could inspect the selected operation before calling a tool. |
| Find evidence in a PDF | **Nomic Embed Text** via **Ollama**, with a local **FAISS** index | The agent could search by meaning and retrieve a small set of passages for each question. |
| Answer from the retrieved text | **Llama 3.1** via **Ollama**, integrated with **LangChain** | The language model received the question with relevant passages, keeping the amount of document text sent to the model manageable. |

[Model configuration](https://github.com/MorpheusAIs/MySuperAgent/blob/v0.1.0/submodules/moragents_dockers/agents/src/config.py) · [Model loading and sharing](https://github.com/MorpheusAIs/MySuperAgent/blob/v0.1.0/submodules/moragents_dockers/agents/src/app.py) · [Delegation logic](https://github.com/MorpheusAIs/MySuperAgent/blob/v0.1.0/submodules/moragents_dockers/agents/src/delegator.py)

## From a chat message to a tool result

```mermaid
flowchart TD
    C["Chat on the user's computer"] --> D["Delegator and Functionary"]
    D --> P["PDF agent"]
    D --> M["Market data agent"]
    D --> S["Swap agent"]
    P --> V["Nomic embeddings and FAISS"]
    V --> L["Llama 3.1 answers from passages"]
    M --> A["Live data from external APIs"]
    S --> B["Check inputs and request a quote"]
    B --> U["User reviews and signs in wallet"]
    U --> T["Display transaction status"]
```

*Three workflows I contributed to. The models run locally. Market data, quotes and blockchain operations require network connections.*

### Document retrieval

I worked on extraction, chunking, embedding selection and local model integration. The [released PDF agent](https://github.com/MorpheusAIs/MySuperAgent/blob/v0.1.0/submodules/moragents_dockers/agents/src/rag_agent/src/agent.py) parses a PDF with PyMuPDF, splits it into overlapping passages and indexes the embeddings. For each question it retrieves up to seven passages before generating the answer.

The engineering trade-off was how much text to retain. Long passages consume model context. Very short ones can separate a condition from the sentence it qualifies. Adjusting chunk size and overlap gave me control over that boundary without changing the generation model.

### Market data and conversational memory

I added conversation history and corrected how the agent handled queries about total value locked. The application could use tools backed by CoinGecko and DefiLlama for current figures. If a user followed “What is the price of this asset?” with “And its market cap?”, the agent needed to keep the asset and change the metric.

### Quote handling and user control

A swap calls for a different memory policy. After a failed balance check, reusing a previous amount could produce the wrong quote. I corrected how the agent cleared stale state, handled missing inputs and reported unavailable quotes. I also added transaction status updates and exposed the transaction hash so users could verify the outcome after signing.

## Making local inference practical

The team packaged the web interface and agent services with Docker. The application shared model instances across specialists, avoiding a separate model load for every agent. I contributed to container integration and platform-specific setup for the document service.

The [MORagents v0.1.0 installation guide](https://github.com/MorpheusAIs/MySuperAgent/blob/v0.1.0/README.md) documents **Windows x86-64**, **Intel Macs** and **Apple silicon Macs**. Hardware support varied across releases. The [broader Morpheus desktop project](https://mor.org/download) also published a Linux build.

## How this relates to decentralized AI

[Morpheus compute nodes](https://github.com/MorpheusAIs/Docs/blob/main/%21KEYDOCS%20README%20FIRST%21/Compute%20Providers/Compute%20Node/Intro%20to%20Morpheus%20Compute%20Node.md) connect users to independent inference providers. My contribution was at the application layer, where local models, documents, live data and user-approved actions come together.
