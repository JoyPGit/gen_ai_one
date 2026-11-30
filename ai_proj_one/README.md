# Enterprise Java GenAI Platform (`gen_ai_one`)

A modular, production-oriented **Java & Spring Boot Generative AI** reference architecture demonstrating multi-model orchestration (OpenAI & local Ollama/Gemma), advanced **RAG 2.1** pipelines with PostgreSQL/PGvector, multimodal diagram extraction, and agentic tool calling.

---

## Architecture Overview

```mermaid
flowchart TD
    Client[REST Client / UI] --> API[Spring Boot API Controllers]
    
    subgraph Orchestration & Guardrails
        API --> Advisors[Spring AI Advisors & Token Telemetry]
        Advisors --> Memory[Chat Memory Management]
        Advisors --> Agent[Agentic Workflow Orchestrator]
    end

    subgraph Agentic Tools & Multimodal
        Agent --> RagTool[RAG Retrieval Tool]
        Agent --> DiaTool[Diagram Extraction Tool]
        Agent --> PostureTool[Domain / Posture Tools]
    end

    subgraph Advanced RAG 2.1 Pipeline
        RagTool --> QT[Query Transformer]
        QT --> PGV[(PostgreSQL + PGvector)]
        PGV --> Stitch[Neighbor-Stitch Post-Processor]
    end

    subgraph Model Providers
        Advisors --> OpenAI[OpenAI API]
        Advisors --> Ollama[Local Ollama / Docker Gemma]
    end
```

---

## Key Capabilities & Modules

### 1. Multi-Model Integration & Observability
* **Hybrid LLM Support:** Seamless integration with cloud models (**OpenAI**) and self-hosted local models (**Ollama / Docker Gemma** via `OllamaChatController`).
* **Spring AI Advisors & Telemetry:** Custom `Advisor` chains for cross-cutting concerns, paired with real-time **token counting** and usage tracking.
* **Structured Outputs:** Type-safe mapping of LLM responses directly into Java POJOs/records (e.g., `DiagramExtractResult`).
* **Conversational State:** Stateful multi-turn conversation handling via in-memory chat buffers.

### 2. Advanced RAG 2.1 Pipeline (`PostgreSQL` + `PGvector`)
* **Document Ingestion & Storage:** Automated ingestion pipeline backed by a dedicated file storage service and **PostgreSQL / PGvector** vector persistence.
* **Query Transformation:** Pre-retrieval query rewriting/expansion (`RAG 2.1 Query Transformer`) to improve semantic recall on complex user prompts.
* **Neighbor-Stitch Post-Processing:** Context enrichment post-processor that stitches adjacent document chunks together after vector retrieval to preserve surrounding context and prevent fragmented answers.

### 3. Agentic Workflows & Domain Tools
* **Modular Sub-Module Architecture:** Clean separation of concerns across `repository`, `service`, and `controller` layers for scalable tool and agent extensions.
* **Multimodal Diagram Extraction:** Specialized diagram analysis tool capable of parsing visual diagrams into structured `DiagramExtractResult` schemas.
* **Domain Tooling:** Callable agent tools bridging RAG knowledge retrieval (`rag tools`) and domain-specific logic (`posture tools`, `dia tools`).

### 4. Roadmap (In Progress)
* **Human-in-the-Loop (HITL):** Asynchronous approval gates for high-impact/mutating agent actions.
* **Model Context Protocol (MCP):** Exposing internal domain services as standardized MCP servers and integrating external MCP tool providers.

---

## Tech Stack

* **Core:** Java 21+, Spring Boot, Gradle
* **AI Framework:** Spring AI (ChatClient, Advisors, Structured Output, Tool Calling, VectorStore)
* **Models:** OpenAI, Ollama (Gemma via Docker)
* **Database & Vector Store:** PostgreSQL, PGvector

---

## Getting Started

### Prerequisites
* Java 21+
* Docker & Docker Compose (for PostgreSQL/PGvector and local Ollama/Gemma)
* OpenAI API Key (optional if running purely on local Ollama)

### Configuration
Set the required environment variables in your shell or `application.yml`:

```bash
export SPRING_AI_OPENAI_API_KEY=your_openai_api_key
export SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/genai_db
export SPRING_DATASOURCE_USERNAME=postgres
export SPRING_DATASOURCE_PASSWORD=postgres
```

### Build & Run
```bash
./gradlew clean build
./gradlew bootRun
```

---

## Repository Structure

```text
gen_ai_one/
├── ai_proj_one/      # Core Spring Boot GenAI application (RAG, Advisors, Tools, Agents)
├── rag-files/        # Sample knowledge base documents for ingestion pipelines
└── README.md         # Project architecture and setup documentation
```
