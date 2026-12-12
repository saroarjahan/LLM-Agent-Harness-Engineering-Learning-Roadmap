# LLM & Agent Harness Engineering – Learning Roadmap

**Objective:** Develop practical expertise in modern LLM engineering, agent harness architecture, RAG, multi-agent orchestration, and production-grade AI systems through structured learning and hands-on implementation.

**Learning period:** December 2026 – January 2027

**Approach:** Learn → Implement → Evaluate → Document

---

# 1. Learning Roadmap – Courses & Lectures

**Status:** ⬜ Not Started | 🟡 In Progress | ✅ Completed

## A. Agentic AI & Agent Fundamentals

| # | Course / Resource | Learning objectives | Status | Completion date | Personal Comments |
|---|---|---|---|---|---|
| 1 | [Claude code 101](https://youtu.be/fl1DSmwQKKY?si=01XV9JFb2VnTxG7X) | calude code use | ✅ | 11.12.2026 | its basic of how calude could be used |
| 2| [what is agent harness enginering](https://youtu.be/IqQFaj3oO0Q?si=e7EMMrN4HQMfAT2A) | Easy explanation | ✅ | 11.12.2026 | layman defination of what is agent harnessing |
| 3 | [Claude Platform 101](https://anthropic.skilljar.com/) | LLM APIs, tool calling, agent loops and context management | ✅ | 11.12.2026 | its helpful to build agent using claude sdk, short lecture |
| 4 | [Agentic AI – Andrew Ng](https://www.deeplearning.ai/courses/agentic-ai/) | Reflection, planning, tool use and multi-agent systems | ⬜ | — | — |
| 5 | [Hugging Face AI Agents Course](https://huggingface.co/learn/agents-course/) | Agent fundamentals, tools and frameworks | ⬜ | — | — |
| 6 | [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/) | Agents, handoffs, tools, guardrails and orchestration | ⬜ | — | — |

## B. Modern Agent Harness Engineering

| # | Course / Resource | Learning objectives | Status | Completion date | Personal Comments |
|---|---|---|---|---|---|
| 5 | [AWS Strands Agents](https://strandsagents.com/) | Agent loops, tools, hooks, state and multi-agent orchestration | ⬜ | — | — |
| 6 | [LangChain Academy](https://academy.langchain.com/) | LangGraph, state management and workflows | ⬜ | — | — |
| 7 | [LangGraph Documentation](https://docs.langchain.com/oss/python/langgraph/overview) | Graph execution, checkpoints, routing and human-in-the-loop | ⬜ | — | — |
| 8 | [Deep Agents](https://github.com/langchain-ai/deepagents) | Planning, subagents and context management | ⬜ | — | — |
| 9 | Agent Harness Engineering – Practical Study | Execution loops, context engineering, tool management and reliability | ⬜ | — | — |

## C. Retrieval-Augmented Generation (RAG)

| # | Course / Resource | Learning objectives | Status | Completion date | Personal Comments |
|---|---|---|---|---|---|
| 10 | [RAG – DeepLearning.AI](https://www.deeplearning.ai/short-courses/retrieval-augmented-generation-rag/) | RAG architecture, embeddings, indexing and retrieval | ⬜ | — | — |
| 11 | [LangChain – Chat With Your Data](https://www.deeplearning.ai/short-courses/langchain-chat-with-your-data/) | Document loading, chunking and vector databases | ⬜ | — | — |
| 12 | [Advanced RAG](https://www.deeplearning.ai/short-courses/building-evaluating-advanced-rag/) | Hybrid search, reranking and retrieval evaluation | ⬜ | — | — |

## D. MCP & Tool Integration

| # | Course / Resource | Learning objectives | Status | Completion date | Personal Comments |
|---|---|---|---|---|---|
| 13 | [Model Context Protocol](https://modelcontextprotocol.io/) | MCP clients, servers, tools and resources | ⬜ | — | — |
| 14 | [Claude Agent SDK](https://docs.anthropic.com/en/docs/claude-code/sdk) | Agent execution, tools, permissions and subagents | ⬜ | — | — |

## E. Evaluation & Production Engineering

| # | Course / Resource | Learning objectives | Status | Completion date | Personal Comments |
|---|---|---|---|---|---|
| 15 | [Evaluating AI Agents – DeepLearning.AI](https://www.deeplearning.ai/short-courses/evaluating-ai-agents/) | Agent evaluation, tracing and reliability | ⬜ | — | — |
| 16 | [LangSmith Documentation](https://docs.smith.langchain.com/) | Observability, tracing, debugging and evaluation | ⬜ | — | — |
| 17 | [Building Effective Agents – Anthropic](https://www.anthropic.com/research/building-effective-agents) | Agent architecture, workflows and design patterns | ⬜ | — | — |

---

# 2. Research Papers & Publications

**Objective:** Maintain a collection of research papers, technical publications and relevant articles reviewed during the learning period. Record personal observations, useful concepts and practical takeaways from each publication.

| # | Paper / Publication | Authors / Year | Publication Link | Personal Comments |
|---|---|---|---|---|
| 1 | Attention Is All You Need | Vaswani et al., 2017 | [Read Paper](https://arxiv.org/abs/1706.03762) | Fundamental paper for understanding the Transformer architecture |
| 2 | Building Effective Agents | Anthropic, 2024 | [Read Article](https://www.anthropic.com/research/building-effective-agents) | Useful insights into agent architecture and workflow design |
| 3 | Add paper title | — | Add publication link | Add personal observations and takeaways |
| 4 | Add paper title | — | Add publication link | Add personal observations and takeaways |

**What to capture in personal comments:**
- Was the paper helpful or not particularly useful?
- What were the most interesting or important concepts?
- What new ideas or technical approaches did I learn?
- Can the proposed approach be applied to my projects?
- What are the limitations or weaknesses of the proposed method?
- Is this paper worth revisiting or implementing?

---

# 3. Project Implementation Roadmap

The projects are organized progressively, from fundamental LLM harness development to advanced multi-agent systems and a practical consumer-facing application.

## Project 1 – Custom LLM Agent Harness

| Project description and implementation tasks | Project tracking |
|---|---|
| **Objective:** Build a reusable agent harness from scratch using Python and direct LLM API calls.<br/><br/>**Implementation tasks:**<br/>- [ ] Design the basic agent execution loop.<br/>- [ ] Integrate OpenAI and Anthropic APIs.<br/>- [ ] Implement model registry and model selection.<br/>- [ ] Implement structured outputs using Pydantic.<br/>- [ ] Implement tool calling and execution.<br/>- [ ] Implement context and conversation state management.<br/>- [ ] Add retry mechanisms and error handling.<br/>- [ ] Add logging, token tracking and cost monitoring.<br/>- [ ] Implement a multi-model classification workflow.<br/>- [ ] Document architecture and design decisions.<br/><br/>**Expected outcome:** A reusable Python-based LLM harness managing models, tools, context, state and execution. | **Status:** ⬜ Not Started<br/><br/>**Completion Date:** —<br/><br/>**Project Repository:**<br/>`projects/01-custom-llm-agent-harness/` |

## Project 2 – RAG-Based Knowledge Retrieval System for Content Moderation

| Project description and implementation tasks | Project tracking |
|---|---|
| **Objective:** Develop a RAG pipeline that retrieves moderation policies, label definitions and historical examples to support contextual LLM-based moderation.<br/><br/>**Implementation tasks:**<br/>- [ ] Design the RAG architecture.<br/>- [ ] Implement document ingestion and preprocessing.<br/>- [ ] Implement document chunking and metadata extraction.<br/>- [ ] Generate embeddings using a suitable embedding model.<br/>- [ ] Integrate PostgreSQL with pgvector.<br/>- [ ] Implement semantic search.<br/>- [ ] Implement hybrid retrieval using keyword and vector search.<br/>- [ ] Implement metadata filtering.<br/>- [ ] Add reranking.<br/>- [ ] Integrate retrieved context into LLM prompts.<br/>- [ ] Evaluate retrieval quality using Recall@K and MRR.<br/>- [ ] Evaluate the effect of RAG on moderation performance.<br/>- [ ] Document architecture and experimental results.<br/><br/>**Knowledge sources:**<br/>- Moderation policies.<br/>- Hate speech and discrimination definitions.<br/>- Violence and terrorism guidelines.<br/>- Multilingual labeled examples.<br/>- Historical human-reviewed decisions.<br/><br/>**Expected outcome:** A reusable RAG engine providing policy-aware contextual information for content moderation. | **Status:** ⬜ Not Started<br/><br/>**Completion Date:** —<br/><br/>**Project Repository:**<br/>`projects/02-rag-content-moderation/` |

## Project 3 – Multi-Agent Moderation Harness Using LangGraph

| Project description and implementation tasks | Project tracking |
|---|---|
| **Objective:** Develop an advanced, stateful multi-agent content moderation framework integrating the custom harness, RAG engine and multiple LLM providers.<br/><br/>**Implementation tasks:**<br/>- [ ] Implement the workflow using LangGraph.<br/>- [ ] Design shared agent state and execution context.<br/>- [ ] Develop specialized moderation agents:<br/>  - Hate Speech Agent<br/>  - Discrimination Agent<br/>  - Violence & Terrorism Agent<br/>  - Offensive Content Agent<br/>- [ ] Integrate the RAG engine with specialist agents.<br/>- [ ] Implement dynamic model routing.<br/>- [ ] Implement independent multi-model predictions.<br/>- [ ] Develop a judge agent for conflicting predictions.<br/>- [ ] Implement conditional routing and decision workflows.<br/>- [ ] Integrate MCP tools where appropriate.<br/>- [ ] Implement human-in-the-loop review.<br/>- [ ] Add checkpointing and failure recovery.<br/>- [ ] Implement agent tracing and observability.<br/>- [ ] Implement evaluation and benchmarking.<br/>- [ ] Measure latency, token consumption and API costs.<br/>- [ ] Compare different orchestration approaches.<br/>- [ ] Document the final architecture and experimental findings.<br/><br/>**Expected outcome:** A modular, extensible, RAG-powered multi-agent moderation harness with orchestration, evaluation and reliable execution. | **Status:** ⬜ Not Started<br/><br/>**Completion Date:** —<br/><br/>**Project Repository:**<br/>`projects/03-multi-agent-moderation-harness/` |

## Project 4 – AI Health & Nutrition Assistant (Hobby Project)

| Project description and implementation tasks | Project tracking |
|---|---|
| **Objective:** Build an AI-powered health and nutrition assistant that provides personalized nutrition feedback using food image analysis, dietary information and LLM-powered reasoning.<br/><br/>**Implementation tasks:**<br/>- [ ] Design the AI health and nutrition assistant architecture.<br/>- [ ] Integrate food image analysis using multimodal LLMs.<br/>- [ ] Implement structured food and nutrition extraction.<br/>- [ ] Develop a nutrition knowledge retrieval system using RAG.<br/>- [ ] Build an AI nutrition feedback agent.<br/>- [ ] Implement personalized dietary recommendations based on user-provided goals and food logs.<br/>- [ ] Add nutritional context, calorie and macronutrient analysis.<br/>- [ ] Implement structured outputs and validation.<br/>- [ ] Add safety guardrails to prevent unsupported medical claims.<br/>- [ ] Implement conversation context and user preferences.<br/>- [ ] Optimize API usage, latency and operating costs.<br/>- [ ] Integrate the AI backend with the mobile application.<br/>- [ ] Perform end-to-end testing.<br/>- [ ] Prepare the application for public release.<br/>- [ ] Publish the application through the Apple App Store, Google Play or other suitable distribution channels.<br/><br/>**Expected outcome:** A publicly available AI-powered nutrition application demonstrating practical applications of LLMs, multimodal AI, RAG, structured outputs and agent-based workflows.<br/><br/>**Application:** Calora<br/>**App release link:** To be added. | **Status:** ⬜ Not Started<br/><br/>**Completion Date:** —<br/><br/>**Project Repository:**<br/>`projects/04-ai-health-nutrition-assistant/` |

---

# 4. Technical Competencies

| Technical area | Expected competency |
|---|---|
| LLM Engineering | API integration, structured outputs and prompt engineering |
| Agent Architecture | Agent loops, execution and orchestration |
| Harness Engineering | State, context, routing, tools and reliability |
| RAG Engineering | Embeddings, vector search, hybrid retrieval and reranking |
| Multi-Agent Systems | Specialist agents, collaboration and judge workflows |
| Frameworks | LangChain, LangGraph and OpenAI Agents SDK |
| Tool Integration | Function calling and MCP |
| Evaluation | Model evaluation, retrieval evaluation and agent benchmarking |
| Observability | Tracing, logging, debugging and monitoring |
| Production Engineering | Error recovery, latency, cost optimization and deployment |

---

# 5. Weekly Learning & Implementation Progress

| Week | Learning focus | Implementation milestone | Status |
|---|---|---|---|
| Week 1 | Agent fundamentals and execution loops | Build a basic custom agent | ⬜ |
| Week 2 | Harness architecture and tool calling | Implement the custom LLM harness | ⬜ |
| Week 3 | RAG fundamentals and retrieval | Build the initial RAG pipeline | ⬜ |
| Week 4 | Advanced RAG and evaluation | Integrate RAG with moderation | ⬜ |
| Week 5 | LangGraph and multi-agent systems | Build specialist moderation agents | ⬜ |
| Week 6 | MCP, observability and evaluation | Complete and benchmark the advanced harness | ⬜ |
| Week 7–8 | Multimodal AI and applied agent engineering | Extend the health and nutrition assistant | ⬜ |

---

# 6. Main GitHub Repository Structure

All learning resources, research notes, project implementations and documentation will be maintained in one main repository.

```text
llm-agent-harness-learning/
│
├── README.md
│
├── learning-roadmap/
│   ├── courses.md
│   ├── technical-notes.md
│   ├── research-papers.md
│   └── weekly-progress.md
│
├── projects/
│   ├── 01-custom-llm-agent-harness/
│   │   └── README.md
│   │
│   ├── 02-rag-content-moderation/
│   │   └── README.md
│   │
│   ├── 03-multi-agent-moderation-harness/
│   │   └── README.md
│   │
│   └── 04-ai-health-nutrition-assistant/
│       └── README.md
│
├── diagrams/
│   ├── agent-harness-architecture.png
│   ├── rag-architecture.png
│   └── multi-agent-architecture.png
│
└── experiments/
    ├── model-comparison/
    ├── rag-evaluation/
    └── agent-benchmarking/
```

---

# 7. Overall Progress

| Category | Total | Completed |
|---|---:|---:|
| Learning resources | 17 | 0 |
| Research papers | 2 initial examples | 0 reviewed |
| Core engineering projects | 3 | 0 |
| Hobby application projects | 1 | 0 |

**Final goal:** Develop the ability to independently design, implement, evaluate and deploy modern LLM-powered agent systems.

**Learning philosophy: Understand the architecture. Build it from scratch. Reimplement it using frameworks. Evaluate it in practice.**
