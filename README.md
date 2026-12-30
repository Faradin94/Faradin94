![Fardin Awati — Applied AI engineering · Retrieval, evaluation and automation](portfolio.svg)

I build AI tools that help people trace answers to sources, test prompts, review automated decisions and edit video locally.

**Based in India** · Open to applied AI engineering, LLM evaluation and full-stack AI roles.

## Selected projects

[KnowledgeOS](#knowledgeos--document-intelligence) · [PromptBench](#promptbench--prompt-evaluation) · [AgentFlow AI](#agentflow-ai--workflow-automation) · [ReelPilot AI](#reelpilot-ai--local-video-editing) · [GroundedCheck](#groundedcheck--ai-answer-verification)

### [KnowledgeOS](https://github.com/Faradin94/KnowledgeOS) · Document intelligence

![FastAPI](https://img.shields.io/badge/FastAPI-00796B?style=flat&logo=fastapi&logoColor=white) ![React](https://img.shields.io/badge/React-15253E?style=flat&logo=react&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-345779?style=flat&logo=postgresql&logoColor=white) ![pgvector](https://img.shields.io/badge/pgvector-5C4BA4?style=flat)

Search internal documents and open the **exact version and passage** behind an answer. KnowledgeOS combines keyword and vector search, reranks matches and checks access permissions.

[![KnowledgeOS dashboard with document search, recent uploads and document categories](https://raw.githubusercontent.com/Faradin94/KnowledgeOS/main/docs/screenshots/dashboard-light.webp)](https://github.com/Faradin94/KnowledgeOS)

On eight difficult development questions, hybrid retrieval with reranking answered **5 of 8** correctly, up from **1 of 8** with semantic search alone.

[See a cited answer](https://github.com/Faradin94/KnowledgeOS#document-grounded-ai-assistant) · [Explore the evaluation](https://github.com/Faradin94/KnowledgeOS/blob/main/EVALUATION.md)

---

### [PromptBench](https://github.com/Faradin94/PromptBench) · Prompt evaluation

![Python](https://img.shields.io/badge/Python-244C78?style=flat&logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-245ECB?style=flat&logo=typescript&logoColor=white) ![React](https://img.shields.io/badge/React-15253E?style=flat&logo=react&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-13597D?style=flat&logo=sqlite&logoColor=white)

Compare prompt versions on the same examples and inspect **which answers changed**. One routing error came from treating the list of allowed labels as part of a customer’s message.

[![PromptBench dashboard showing task performance, pass rate and failure categories](https://raw.githubusercontent.com/Faradin94/PromptBench/main/PromptBench-Dashboard.jpg)](https://github.com/Faradin94/PromptBench)

In a scripted offline comparison, the revised prompt passed **72 of 81 cases**, up from **53 of 81**, with no new failures.

[Compare the runs](https://github.com/Faradin94/PromptBench#offline-benchmark) · [Inspect a case](https://github.com/Faradin94/PromptBench#case-inspector)

---

### [AgentFlow AI](https://github.com/Faradin94/AgentFlow-AI) · Workflow automation

![LangGraph](https://img.shields.io/badge/LangGraph-145B59?style=flat&logo=langgraph&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-5C4BA4?style=flat) ![FastAPI](https://img.shields.io/badge/FastAPI-00796B?style=flat&logo=fastapi&logoColor=white) ![React](https://img.shields.io/badge/React-15253E?style=flat&logo=react&logoColor=white)

Review a proposed customer reply alongside the order record and policy. Before updating a sandbox ticket, the server checks that **the action still matches the approved proposal**.

[![AgentFlow AI workflow editor showing a support task from classification through review and commit](https://raw.githubusercontent.com/Faradin94/AgentFlow-AI/main/Builder.png)](https://github.com/Faradin94/AgentFlow-AI)

All **60 offline scenarios** matched expectations, including 30 completions, 27 expected failures and 3 reviewer rejections.

[Review the architecture](https://github.com/Faradin94/AgentFlow-AI#architecture) · [Browse the interface](https://github.com/Faradin94/AgentFlow-AI#interface-gallery)

---

### [ReelPilot AI](https://github.com/Faradin94/ReelPilot-AI) · Local video editing

![Python](https://img.shields.io/badge/Python-244C78?style=flat&logo=python&logoColor=white) ![Faster-Whisper](https://img.shields.io/badge/Faster--Whisper-00796B?style=flat) ![Qwen2.5](https://img.shields.io/badge/Qwen2.5-5C4BA4?style=flat) ![FFmpeg](https://img.shields.io/badge/FFmpeg-186443?style=flat&logo=ffmpeg&logoColor=white)

Turn a long recording into **captioned clips** for an editor to review. Faster-Whisper timestamps speech, Qwen selects highlights within those timestamps, and FFmpeg renders vertical drafts.

[![ReelPilot AI export library with captioned vertical video previews and download controls](https://raw.githubusercontent.com/Faradin94/ReelPilot-AI/main/assets/screenshots/04-export-library-delivery-management.png)](https://github.com/Faradin94/ReelPilot-AI)

In a local CPU test, a 68-second synthetic recording produced **two 720 × 1280 reels**. All 14 unit tests and 10 integration checks passed.

[View the studio](https://github.com/Faradin94/ReelPilot-AI#visual-showcase) · [Compare the source and clips](https://github.com/Faradin94/ReelPilot-AI#product-walkthrough)

---

### [GroundedCheck](https://github.com/Faradin94/GroundedCheck) · AI answer verification

![Python](https://img.shields.io/badge/Python-244C78?style=flat&logo=python&logoColor=white) ![unittest](https://img.shields.io/badge/unittest-00796B?style=flat) ![JavaScript](https://img.shields.io/badge/JavaScript-725319?style=flat&logo=javascript&logoColor=white) ![CSS](https://img.shields.io/badge/CSS-5C4BA4?style=flat&logo=css&logoColor=white)

Check AI answers **one claim at a time**. If a policy allows 30 days for returns and 14 for exchanges, GroundedCheck flags a 30-day exchange promise and shows the conflicting sentence.

[![GroundedCheck premium interface reviewing four claims against a return policy, with two supported claims, one contradiction and one unsupported claim](https://raw.githubusercontent.com/Faradin94/GroundedCheck/main/docs/light.jpg)](https://github.com/Faradin94/GroundedCheck)

The public Python checker passed **18 of 18 automated tests**. The screenshot shows the private premium interface for desktop and mobile review.

[See the policy example](https://github.com/Faradin94/GroundedCheck#see-it-in-action) · [Explore the premium interface](https://github.com/Faradin94/GroundedCheck#premium-product-gallery)

## Technical skills

| Area | Tools and techniques I use |
| --- | --- |
| Retrieval and document AI | RAG, embeddings, hybrid search, reranking, pgvector, ONNX, OCR |
| Prompt engineering and evaluation | Prompt versioning, paired experiments, JSON Schema, regression tests, error analysis |
| Agent orchestration | LangGraph, Model Context Protocol (MCP), tool validation, checkpoints, human approval |
| Video and speech | Faster-Whisper, Qwen2.5, FFmpeg, timestamped transcripts, caption rendering |
| Backend and data | Python, FastAPI, Pydantic, REST APIs, PostgreSQL, SQLite, pandas |
| Interfaces and testing | React, TypeScript, Vite, React Flow, Server-Sent Events, pytest, Playwright |

These AI-assisted portfolio projects use fictional data. The results above describe local development and offline tests. Live model quality and production impact remain unmeasured.
