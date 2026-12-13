# Knowledge — how does the model learn facts?

- **Memory** = *agent notes*: written by the agent, kept across sessions.
- **RAG** = *library*: looked up from documents at request time.
- **Web** = *internet*: searched/fetched live on demand.
- **Fine-tune** = *training*: baked into model weights.

| | Source | Delivered | Update | Trustworthiness | Example |
|---|---|---|---|---|---|
| **Memory** | agent | recalled into context when relevant | automatic | unverified | ChatGPT memory, Claude `MEMORY.md` |
| **RAG** | document corpus | retrieved per request | re-index | source-dependent | NotebookLM, pgvector index |
| **Web** | internet | searched/fetched on demand | live | varies by source | ChatGPT Search, Perplexity |
| **Fine-tune** | training pairs | baked into weights | retrain | frozen at train time | Custom GPTs, OpenAI fine-tune jobs |
