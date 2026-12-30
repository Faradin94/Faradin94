![Fardin Awati — Applied AI engineering. Generative AI, RAG, AI agents, LLM evaluation and automation.](overview-card.svg)

I build software that lets people **inspect the evidence behind an AI decision**. My projects cover document search, prompt evaluation, supervised workflows, local video editing and claim verification.

**India** · Open to engineering roles, freelance work and technical collaborations · [LinkedIn](https://www.linkedin.com/in/mr-fardin-a-47b167175) · [Contact me](mailto:fardinawati82@gmail.com?subject=Fardin%20Awati%20walkthrough)

[Projects](#selected-projects) · [Results](#engineering-results) · [Skills](#technical-skills) · [How I build](#engineering-approach) · [Contact](#contact)

## Selected projects

[KnowledgeOS](#knowledgeos--document-intelligence) · [PromptBench](#promptbench--prompt-evaluation) · [AgentFlow AI](#agentflow-ai--workflow-automation) · [ReelPilot AI](#reelpilot-ai--local-video-editing) · [GroundedCheck](#groundedcheck--ai-answer-verification)

### [KnowledgeOS](https://github.com/Faradin94/KnowledgeOS) · Document intelligence

![FastAPI](https://img.shields.io/badge/FastAPI-00796B?style=flat&logo=fastapi&logoColor=white) ![React](https://img.shields.io/badge/React-15253E?style=flat&logo=react&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-345779?style=flat&logo=postgresql&logoColor=white) ![pgvector](https://img.shields.io/badge/pgvector-5C4BA4?style=flat)

Search internal documents and open the **exact version and passage** behind an answer. KnowledgeOS combines keyword and vector search, reranks matches and checks access permissions.

[![KnowledgeOS dashboard with document search, recent uploads and document categories](https://raw.githubusercontent.com/Faradin94/KnowledgeOS/main/docs/screenshots/dashboard-light.webp)](https://github.com/Faradin94/KnowledgeOS)

On eight difficult development questions, hybrid retrieval with reranking answered **5 of 8** correctly, up from **1 of 8** with semantic search alone.

[See a cited answer](https://github.com/Faradin94/KnowledgeOS#document-grounded-ai-assistant) · [Explore the evaluation](https://github.com/Faradin94/KnowledgeOS/blob/main/EVALUATION.md) · [Architecture](https://github.com/Faradin94/KnowledgeOS#architecture)

---

### [PromptBench](https://github.com/Faradin94/PromptBench) · Prompt evaluation

![Python](https://img.shields.io/badge/Python-244C78?style=flat&logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-245ECB?style=flat&logo=typescript&logoColor=white) ![React](https://img.shields.io/badge/React-15253E?style=flat&logo=react&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-13597D?style=flat&logo=sqlite&logoColor=white)

Compare prompt versions on the same examples and inspect **which answers changed**. One routing error came from treating the list of allowed labels as part of a customer’s message.

[![PromptBench dashboard showing task performance, pass rate and failure categories](https://raw.githubusercontent.com/Faradin94/PromptBench/main/PromptBench-Dashboard.jpg)](https://github.com/Faradin94/PromptBench)

In a scripted offline comparison, the revised prompt passed **72 of 81 cases**, up from **53 of 81**, with no new failures.

[Compare the runs](https://github.com/Faradin94/PromptBench#offline-benchmark) · [Inspect a case](https://github.com/Faradin94/PromptBench#case-inspector) · [Architecture](https://github.com/Faradin94/PromptBench#architecture)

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

[View the studio](https://github.com/Faradin94/ReelPilot-AI#visual-showcase) · [Compare the source and clips](https://github.com/Faradin94/ReelPilot-AI#product-walkthrough) · [Architecture](https://github.com/Faradin94/ReelPilot-AI#architecture)

---

### [GroundedCheck](https://github.com/Faradin94/GroundedCheck) · AI answer verification

![Python](https://img.shields.io/badge/Python-244C78?style=flat&logo=python&logoColor=white) ![unittest](https://img.shields.io/badge/unittest-00796B?style=flat) ![JavaScript](https://img.shields.io/badge/JavaScript-725319?style=flat&logo=javascript&logoColor=white) ![CSS](https://img.shields.io/badge/CSS-5C4BA4?style=flat&logo=css&logoColor=white)

Check AI answers **one claim at a time**. If a policy allows 30 days for returns and 14 for exchanges, GroundedCheck flags a 30-day exchange promise and shows the conflicting sentence.

[![GroundedCheck premium interface reviewing four claims against a return policy, with two supported claims, one contradiction and one unsupported claim](https://raw.githubusercontent.com/Faradin94/GroundedCheck/main/docs/light.jpg)](https://github.com/Faradin94/GroundedCheck)

The public Python checker passed **18 of 18 automated tests**. The screenshot shows the private premium interface for desktop and mobile review.

[See the policy example](https://github.com/Faradin94/GroundedCheck#see-it-in-action) · [Explore the premium interface](https://github.com/Faradin94/GroundedCheck#premium-product-gallery) · [Architecture](https://github.com/Faradin94/GroundedCheck#architecture-and-engineering-decisions) · [Presentation](https://github.com/Faradin94/GroundedCheck/blob/main/docs/GroundedCheck-Manager.pptx)

## Engineering results

Each row measures a different task. The links open the experiment details, including what the tests could miss.

| Project | What I checked | Recorded result |
| --- | --- | --- |
| KnowledgeOS | Difficult document questions | [1 → 5 correct out of 8](https://github.com/Faradin94/KnowledgeOS/blob/main/EVALUATION.md) with hybrid retrieval and reranking |
| PromptBench | Same cases, two prompts | [19 more passes](https://github.com/Faradin94/PromptBench#offline-benchmark) across 81 scripted cases, no regressions |
| AgentFlow AI | Expected workflow outcomes | [60 of 60 matched](https://github.com/Faradin94/AgentFlow-AI#offline-evaluation), including 27 expected failures and 3 rejections |
| ReelPilot AI | Local speech, selection and rendering | [35.55 seconds](https://github.com/Faradin94/ReelPilot-AI#verified-development-results) to process a 67.917-second synthetic video |
| GroundedCheck | Private premium evaluation | [28 of 30 classifications correct](https://github.com/Faradin94/GroundedCheck/blob/main/docs/results.md) on a small synthetic set |

I used AI coding tools during development. These projects use fictional examples and controlled tests. Production performance and commercial impact remain unmeasured.

## Technical skills

| Engineering area | Tools and techniques | Example |
| --- | --- | --- |
| Document AI | RAG, hybrid search, ONNX, OCR, pgvector | [Opening a cited passage](https://github.com/Faradin94/KnowledgeOS#document-grounded-ai-assistant) |
| LLM evaluation | Prompt versioning, JSON Schema, regression tests | [Inspecting case failures](https://github.com/Faradin94/PromptBench#case-inspector) |
| Agent workflows | LangGraph, MCP, SQL checkpoints, human approval | [Validating an action](https://github.com/Faradin94/AgentFlow-AI#architecture) |
| Local inference | Faster-Whisper, Qwen2.5, FFmpeg | [Editing captioned video](https://github.com/Faradin94/ReelPilot-AI#product-walkthrough) |
| Backend and data | Python, FastAPI, Pydantic, PostgreSQL, SQLite | [Experiment execution](https://github.com/Faradin94/PromptBench#architecture) |
| Interfaces and testing | React, TypeScript, pytest, Playwright | [Testing document review](https://github.com/Faradin94/KnowledgeOS#development-and-checks) |
| AI reliability | Evidence matching, numerical checks, unittest | [Detecting a policy contradiction](https://github.com/Faradin94/GroundedCheck#see-it-in-action) |

## Engineering approach

1. **Define the decision.** Identify who uses the result, what can go wrong and how to measure a useful outcome.
2. **Build the smallest complete workflow.** Connect the interface, storage and model or rules. Keep the evidence available for review.
3. **Test the boundaries.** Compare against a baseline, trace failures and rerun the cases that passed before.
4. **Document the trade-offs.** Publish the test conditions, known failure cases and next experiment.

## Contact

For a technical interview or project walkthrough, send me the project name and the workflow you want to explore. I can walk through a test case, an architecture choice or a failure and how I investigated it.

[LinkedIn](https://www.linkedin.com/in/mr-fardin-a-47b167175) · [Email Fardin](mailto:fardinawati82@gmail.com?subject=AI%20engineering%20portfolio) · [Trading software portfolio](https://github.com/Faradin94/Mr-FardinAlgo)
