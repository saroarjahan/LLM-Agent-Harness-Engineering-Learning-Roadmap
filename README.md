# LLM & Agent Harness Engineering – Learning Roadmap

**Objective:** Develop practical expertise in modern LLM engineering, agent harness architecture, RAG, multi-agent orchestration, and production-grade AI systems through structured learning and hands-on implementation.

**Learning period:** December 2026 – January 2027

**Approach:** Learn → Implement → Evaluate → Document

---

# 1. Learning Roadmap – Courses & Lectures

Track the courses, lectures, and technical documentation that I complete.

**Status:** ⬜ Not Started | 🟡 In Progress | ✅ Completed

## A. Agentic AI & Agent Fundamentals

| # | Course / Lecture | Learning objectives | Status | Completion date |
|---|---|---|---|---|
| 1 | [Claude Platform 101 – Anthropic](https://anthropic.skilljar.com/) | LLM APIs, tool calling, agent loops, context management | ⬜ | |
| 2 | [Agentic AI – Andrew Ng](https://www.deeplearning.ai/courses/agentic-ai/) | Reflection, planning, tool use, multi-agent systems | ⬜ | |
| 3 | [Hugging Face AI Agents Course](https://huggingface.co/learn/agents-course/) | Agent fundamentals, tools, frameworks and practical implementation | ⬜ | |
| 4 | [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/) | Agents, handoffs, tools, guardrails and orchestration | ⬜ | |

## B. Modern Agent Harness Engineering

| # | Course / Resource | Learning objectives | Status | Completion date |
|---|---|---|---|---|
| 5 | [AWS Strands Agents](https://strandsagents.com/) | Agent loops, tools, hooks, state and multi-agent orchestration | ⬜ | |
| 6 | [LangChain Academy](https://academy.langchain.com/) | LangGraph, state management, conditional workflows and persistence | ⬜ | |
| 7 | [LangGraph Documentation](https://docs.langchain.com/oss/python/langgraph/overview) | Graph-based execution, checkpoints, routing and human-in-the-loop | ⬜ | |
| 8 | [Deep Agents](https://github.com/langchain-ai/deepagents) | Planning, subagents, context management and long-running tasks | ⬜ | |
| 9 | Agent Harness Engineering – Practical Study | Agent execution loops, context engineering, tool management, reliability and verification | ⬜ | |

## C. Retrieval-Augmented Generation (RAG)

| # | Course / Resource | Learning objectives | Status | Completion date |
|---|---|---|---|---|
| 10 | [Retrieval-Augmented Generation – DeepLearning.AI](https://www.deeplearning.ai/short-courses/retrieval-augmented-generation-rag/) | RAG architecture, embeddings, indexing and retrieval | ⬜ | |
| 11 | [LangChain – Chat With Your Data](https://www.deeplearning.ai/short-courses/langchain-chat-with-your-data/) | Document loading, chunking, vector databases and retrieval | ⬜ | |
| 12 | [Advanced RAG](https://www.deeplearning.ai/short-courses/building-evaluating-advanced-rag/) | Hybrid search, reranking, retrieval optimization and evaluation | ⬜ | |

## D. MCP & Tool Integration

| # | Course / Resource | Learning objectives | Status | Completion date |
|---|---|---|---|---|
| 13 | [Model Context Protocol](https://modelcontextprotocol.io/) | MCP architecture, clients, servers, tools and resources | ⬜ | |
| 14 | [Claude Agent SDK](https://docs.anthropic.com/en/docs/claude-code/sdk) | Agent execution, tools, permissions and subagents | ⬜ | |

## E. Evaluation & Production Engineering

| # | Course / Resource | Learning objectives | Status | Completion date |
|---|---|---|---|---|
| 15 | [Evaluating AI Agents – DeepLearning.AI](https://www.deeplearning.ai/short-courses/evaluating-ai-agents/) | Agent evaluation, tracing, trajectory analysis and reliability | ⬜ | |
| 16 | [LangSmith Documentation](https://docs.smith.langchain.com/) | Observability, tracing, debugging and evaluation | ⬜ | |
| 17 | [Building Agents – Anthropic](https://www.anthropic.com/research/building-effective-agents) | Agent architecture, workflows, orchestration and design patterns | ⬜ | |

---

# 2. Hands-on Project Implementation

The objective is to implement the concepts learned through three progressive engineering projects.

## Project 1 – Custom LLM Agent Harness

**Objective:** Build an agent harness from scratch using Python and direct LLM API calls, without initially depending on an agent orchestration framework.

**Core implementation tasks:**

- [ ] Design the basic agent execution loop.
- [ ] Implement OpenAI and Anthropic API integrations.
- [ ] Develop a model registry and model selection mechanism.
- [ ] Implement structured outputs using Pydantic.
- [ ] Implement tool calling and execution.
- [ ] Implement context and conversation state management.
- [ ] Add retry mechanisms and error handling.
- [ ] Add logging, token tracking and cost monitoring.
- [ ] Implement a basic multi-model classification workflow.
- [ ] Document the architecture and design decisions.

**Expected outcome:** A reusable Python-based LLM harness that manages model calls, tools, state, execution and structured outputs.

**GitHub Repository:** [Add repository link]

**Status:** ⬜ Not Started

**Completion date:** __________________

---

## Project 2 – RAG-Based Knowledge Retrieval System for Content Moderation

**Objective:** Develop a RAG pipeline that retrieves moderation policies, label definitions and relevant historical examples to provide contextual information to LLM-based moderation agents.

**Core implementation tasks:**

- [ ] Design the RAG architecture.
- [ ] Implement document ingestion and preprocessing.
- [ ] Implement document chunking and metadata extraction.
- [ ] Generate embeddings using a suitable embedding model.
- [ ] Integrate PostgreSQL with pgvector.
- [ ] Implement semantic search.
- [ ] Implement hybrid retrieval using keyword and vector search.
- [ ] Implement metadata filtering.
- [ ] Add reranking for relevant document retrieval.
- [ ] Integrate retrieved context into LLM prompts.
- [ ] Evaluate retrieval quality using Recall@K, MRR and other metrics.
- [ ] Evaluate the effect of RAG on moderation performance.
- [ ] Document architecture and experimental results.

**Knowledge sources:**
- Moderation policies.
- Hate speech and discrimination definitions.
- Violence and terrorism guidelines.
- Multilingual labeled examples.
- Historical human-reviewed decisions.

**Expected outcome:** A reusable RAG engine that provides policy-aware contextual information for content moderation tasks.

**GitHub Repository:** [Add repository link]

**Status:** ⬜ Not Started

**Completion date:** __________________

---

## Project 3 – Multi-Agent Moderation Harness Using LangGraph

**Objective:** Develop an advanced, stateful multi-agent content moderation framework that integrates the custom harness, RAG engine and multiple LLM providers.

**Core implementation tasks:**

- [ ] Implement the workflow using LangGraph.
- [ ] Design shared agent state and execution context.
- [ ] Develop specialized moderation agents:
  - Hate Speech Agent
  - Discrimination Agent
  - Violence & Terrorism Agent
  - Offensive Content Agent
- [ ] Integrate the RAG engine with specialist agents.
- [ ] Implement dynamic model routing.
- [ ] Implement independent multi-model predictions.
- [ ] Develop a judge agent for conflicting predictions.
- [ ] Implement conditional routing and decision workflows.
- [ ] Integrate MCP tools where appropriate.
- [ ] Implement human-in-the-loop review.
- [ ] Add checkpointing and failure recovery.
- [ ] Implement agent tracing and observability.
- [ ] Implement evaluation and benchmarking.
- [ ] Measure latency, token consumption and API costs.
- [ ] Compare different orchestration approaches.
- [ ] Document the final architecture and experimental findings.

**Expected outcome:** A modular, extensible, RAG-powered multi-agent moderation harness with model orchestration, evaluation, monitoring and reliable execution.

**GitHub Repository:** [Add repository link]

**Status:** ⬜ Not Started

**Completion date:** __________________

---

# 3. Technical Competencies to Develop

By completing the learning roadmap and implementation projects, the following competencies should be developed.

| Technical area | Expected competency |
|---|---|
| LLM Engineering | API integration, structured outputs, prompt engineering |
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

# 4. Weekly Learning & Implementation Progress

Use this section to document practical achievements rather than simply listing completed courses.

| Week | Learning focus | Implementation / achievement | Status |
|---|---|---|---|
| Week 1 | Agent fundamentals and execution loops | Build a basic custom agent | ⬜ |
| Week 2 | Harness architecture and tool calling | Implement the custom LLM harness | ⬜ |
| Week 3 | RAG fundamentals and retrieval | Build the initial RAG pipeline | ⬜ |
| Week 4 | Advanced RAG and evaluation | Integrate RAG with moderation | ⬜ |
| Week 5 | LangGraph and multi-agent systems | Build specialist moderation agents | ⬜ |
| Week 6 | MCP, observability and evaluation | Complete and benchmark the advanced harness | ⬜ |

---

# 5. Final Project Portfolio

| Project | GitHub repository | Status |
|---|---|---|
| Custom LLM Agent Harness | [Repository link] | ⬜ |
| RAG-Based Moderation Knowledge System | [Repository link] | ⬜ |
| Multi-Agent Moderation Harness | [Repository link] | ⬜ |

---

# Final Goal

Develop the ability to independently design, implement, evaluate and deploy modern LLM-powered agent systems.

The focus is not only on using existing agent frameworks, but also on understanding the underlying engineering principles behind agent execution, context management, orchestration, retrieval, tool integration, evaluation and production reliability.

**Learning philosophy: Understand the architecture. Build it from scratch. Reimplement it using frameworks. Evaluate it in practice.**
