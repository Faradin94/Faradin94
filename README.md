![Fardin Awati — Applied AI engineering · Retrieval, evaluation and automation](portfolio.svg)

I build AI tools that help people check an answer, compare prompt versions and decide when an automated action should go ahead. I work across the stack, from the retrieval logic behind a response to the interface where a reviewer checks the evidence.

**Based in India** · Interested in applied AI engineering, LLM evaluation and full-stack AI development roles.

## Selected projects

### [KnowledgeOS](https://github.com/Faradin94/KnowledgeOS) · Document intelligence

When a leave policy changes, a convincing answer can still cite an outdated rule. KnowledgeOS lets readers open the **exact document version and passage** behind an answer. It combines keyword and vector search, reranks results and checks access permissions.

On eight challenging questions in the development benchmark, hybrid retrieval with reranking answered **5 of 8** correctly, compared with **1 of 8** for semantic search alone.

[See a cited answer](https://github.com/Faradin94/KnowledgeOS#document-grounded-ai-assistant) · [Explore the evaluation](https://github.com/Faradin94/KnowledgeOS/blob/main/EVALUATION.md)

### [PromptBench](https://github.com/Faradin94/PromptBench) · Prompt evaluation

A prompt revision can fix billing tickets while breaking delivery routing. PromptBench runs both versions against the same cases and shows **which individual answers changed**. One failure came from reading the list of possible labels as part of a customer’s message.

In a scripted offline comparison, the revision passed **72 of 81** development cases, up from **53 of 81**, with no newly failing cases.

[Compare the runs](https://github.com/Faradin94/PromptBench#offline-benchmark) · [Inspect a case](https://github.com/Faradin94/PromptBench#case-inspector)

### [AgentFlow AI](https://github.com/Faradin94/AgentFlow-AI) · Workflow automation

For a damaged order, AgentFlow checks the customer record, retrieves the policy through MCP and pauses for review. The reviewer sees the proposed reply and supporting evidence. Before updating the sandbox ticket, the server checks that **the action still matches the approved proposal**.

All **60 offline scenarios** matched their expected outcomes across support, invoices, sales and email. That included 30 completions, 27 expected failures and 3 reviewer rejections.

[Review the architecture](https://github.com/Faradin94/AgentFlow-AI#architecture) · [Browse the interface](https://github.com/Faradin94/AgentFlow-AI#interface-gallery)

## Technical skills

| Area | Tools and techniques I use |
| --- | --- |
| Retrieval and document AI | RAG, embeddings, hybrid search, reranking, pgvector, ONNX, OCR |
| Prompt engineering and evaluation | Prompt versioning, paired experiments, JSON Schema, regression tests, error analysis |
| Agent orchestration | LangGraph, Model Context Protocol (MCP), tool validation, checkpoints, human approval |
| Backend and data | Python, FastAPI, Pydantic, REST APIs, PostgreSQL, SQLite, pandas |
| Interfaces and testing | React, TypeScript, Vite, React Flow, Server-Sent Events, pytest, Playwright |

These AI-assisted portfolio projects use fictional data. The results above describe local development and offline tests. Live model quality and production impact remain unmeasured.
