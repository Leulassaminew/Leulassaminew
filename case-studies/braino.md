[Leul Assaminew](../README.md) / [Published project on Upwork](https://www.upwork.com/freelancers/leulassaminew?p=2106474750934085632)

# Braino | A multilingual insurance assistant

**Lead AI/LLM Engineer · Fine-tuning, retrieval and deployment**

I built an assistant that insurance teams could use in two ways. They could look up policy details and check the supporting wording, or practice a customer conversation and review the resulting feedback. I delivered the model adaptation, retrieval pipeline and inference service for English, Romanian and German.

## Training and serving

I separated two engineering problems. The model needed practice with insurance questions and terminology. Each answer also needed evidence from the policy a user was asking about. I used curated question-and-answer data for the first problem and document retrieval for the second.

```mermaid
flowchart TD
    Q["Curated insurance Q&A"] --> T["LLaMA 2 70B with 4-bit QLoRA"]
    T --> M["Merge adapters and quantize with GPTQ"]
    M --> V["vLLM in Docker on RunPod"]
    D["Policy documents and FAQs"] --> R["TF-IDF and Chroma retrieval"]
    U["Question and conversation history"] --> R
    R --> P["Relevant passages and question"]
    P --> V
    V --> A["Streamed answer with supporting evidence"]
```

*The model preparation path runs before deployment. The document path supplies evidence for each question.*

| Stage | What I implemented | Why it mattered |
| --- | --- | --- |
| Adaptation | Curated insurance Q&A and fine-tuned LLaMA 2 70B with QLoRA and PEFT. | Low-rank adapters let me specialize the model while keeping the base weights in four-bit form during training. |
| Inference | Merged the adapters, quantized the resulting model with GPTQ and deployed a Dockerized vLLM service on RunPod. | Batching lets the service handle requests together. Streaming lets a user start reading while the answer is still being generated. |
| Retrieval | Combined TF-IDF with Chroma and added conversation memory. | Exact policy terms and questions phrased in everyday language both have a route to relevant passages. Users can check the wording behind an answer. |

## A question that depends on the previous turn

Imagine a user asks whether a particular benefit has a waiting period, then asks, “Does that also apply at renewal?” The follow-up makes sense only if the assistant retains which benefit the user meant. The answer still depends on the renewal language in the policy.

That distinction shaped my design. Conversation memory carries the subject forward. Retrieval brings the relevant policy text back into the conversation for review.

## From assistance to practice

I also built simulated customer personas, sales scoring and feedback reports. An insurance rep could rehearse an explanation and review their performance. This is a separate task from verifying the wording of a policy.

[Explore the buyer simulation in SellArena](sellarena.md) · [Back to the project overview](../README.md#selected-systems)
