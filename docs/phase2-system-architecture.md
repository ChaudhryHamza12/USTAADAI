# 1. System Architecture — USTAAD AI

**Status:** Phase II design draft; implementation and testing have not yet begun.  
**Baseline:** Approved Phase I SRS (v1.0). The team decided on 29 December 2026 to retain the approved technology, features and sprint sequence. This design elaborates the existing requirements rather than changing them.

## 1.1 High-Level Architecture

USTAAD AI adopts a client–server architecture with a modular layered backend. The presentation layer is a React web application that accepts educational topics, displays generation progress, plays and downloads completed videos, and presents lesson-based quizzes. Timestamp-based text questions remain conditional; animated clarification and online deployment remain stretch features.

The application layer is a Python FastAPI backend. It validates requests, creates generation jobs, exposes REST endpoints and returns job status and results. The generation workflow runs asynchronously so the frontend can remain responsive while long-running rendering takes place. Generation modules are separated according to responsibility: script generation, documentation retrieval, Manim code generation, validation, rendering, narration, video assembly and quiz generation. A configurable model interface keeps the general-purpose script model (planned Gemini) distinct from the specialized Manim code generator (planned fine-tuned Phi-3 Mini).

The data layer persists job state, script and scene metadata, quiz data and result references; generated media is stored as files rather than embedded in database records. Chroma is the vector store for Manim documentation retrieval. The job/metadata database engine is to be finalized within the approved requirements during detailed database design; MongoDB was proposed in Phase I but is not yet selected. The queue implementation and TTS engine also remain open implementation choices.

Generated Manim code is statically validated before it is passed to a Docker-isolated execution environment. The rendering container is separated from external model APIs, the metadata store and host secrets; it receives only the permitted temporary job inputs and writes outputs to its isolated job directory. The rendering process runs without network access and under the approved resource and time constraints. If code generation or execution fails, the workflow supplies error feedback and may regenerate and retry, with a maximum of three total attempts (one initial attempt and up to two corrections). On exhaustion, the job reaches a terminal failed state and the frontend presents a meaningful failure message.

The research workflow is separate from the learner-facing runtime: permitted Manim examples are sourced, cleaned, adapted or rejected, converted into instruction–code JSONL pairs and divided into non-overlapping training, validation and test sets. Phi-3 Mini is fine-tuned using LoRA/QLoRA, then evaluated against the baseline on held-out Mathematics and Physics prompts. The selected trained checkpoint is integrated into the code-generation adapter. No third-party material is included until training-use permission is documented.

This architecture is appropriate because it separates UI, orchestration, AI providers, data storage and unsafe code execution. It supports incremental implementation over the existing sprints and allows individual modules to be tested independently. Modular layering is preferable to separate deployed microservices at this stage because the project is an academic prototype, while a distinct isolated renderer is necessary for safe execution. A local demonstrable deployment is required by the Phase I release criteria.

## 1.2 Architecture Diagram

The following diagram represents the proposed design, not a claim of completed implementation. Solid arrows represent the primary runtime workflow, and dashed arrows identify supporting or conditional interactions. The offline research process supplies the fine-tuned checkpoint to the code-generation adapter.

```mermaid
flowchart TB
    Learner["Learner / Educator"]
    subgraph Presentation["Presentation layer"]
        UI["React web interface: topic, progress, player, quiz"]
    end
    subgraph Application["Application layer — FastAPI backend"]
        API["REST API and topic validation"]
        Job["Asynchronous generation job orchestration"]
        Script["Scene-wise script generator"]
        RAG["Manim documentation retrieval"]
        Code["Configurable Manim code generator"]
        Validate["Static validation"]
        Correct["Error-feedback correction"]
        Audio["TTS narration and FFmpeg assembly"]
        Quiz["Lesson-based quiz generation and scoring"]
        QnA["Conditional timestamp text Q&A"]
    end
    subgraph Providers["AI and media services"]
        Gemini["General-purpose LLM: Gemini (planned)"]
        Phi["Phi-3 Mini: baseline, then fine-tuned checkpoint"]
        TTS["Configurable TTS engine"]
    end
    subgraph Sandbox["Isolated execution boundary"]
        Render["Docker + Manim CE renderer"]
    end
    subgraph Data["Data layer"]
        Jobs["Persistent job state and scene / quiz metadata"]
        Chroma["Chroma: indexed official Manim docs"]
        Media["Generated video and audio files"]
    end
    subgraph Research["Offline research workflow"]
        Sources["Permitted Manim sources"]
        Dataset["Cleaned and verified JSONL splits"]
        Train["LoRA/QLoRA fine-tuning and evaluation"]
    end

    Learner <--> UI
    UI <-->|"HTTPS / REST in hosted setup; local HTTP for demo"| API
    API --> Job
    API <-->|"status / metadata"| Jobs
    Job --> Script
    Script <--> Gemini
    Script --> RAG
    RAG <--> Chroma
    RAG --> Code
    Code <--> Phi
    Code --> Validate
    Validate -->|"valid code"| Render
    Validate -->|"validation failure"| Correct
    Render -->|"render failure"| Correct
    Correct -->|"retry within three total attempts"| Code
    Correct -->|"attempts exhausted"| Job
    Render -->|"approved scene output"| Audio
    Audio <--> TTS
    Audio --> Media
    Audio --> Jobs
    Job --> Jobs
    Script -.-> Quiz
    Quiz <--> Gemini
    Quiz --> Jobs
    API <-->|"retrieve result"| Media
    API <-->|"quiz requests / scoring"| Quiz
    API -.-> QnA
    QnA -.-> Jobs
    QnA -.-> Gemini

    Sources --> Dataset
    Dataset --> Train
    Train -.->|"evaluated trained checkpoint"| Phi
```

**Primary workflow:** Topic submission → validation → queued generation job → structured script → documentation retrieval → Manim code → validation → Docker render → narration → synchronized MP4 → video result and lesson quiz. The job state is persisted through queued, scripting, coding, rendering, narrating, assembling, completed or failed. Quiz generation uses the lesson script and has a separate request/response path; it is not required to block video publication. Conditional timestamp questions use the script and scene metadata. Short animated clarification generation is a stretch feature and is not depicted as a mandatory runtime dependency.

**Security boundary:** the Docker renderer receives job-specific code and approved local assets, has no network and no access to host or application secrets, and is constrained by CPU, memory, execution time and process limits. It is not directly exposed to users. Model API requests and media assembly occur outside the generated-code sandbox.

## 1.3 Component Overview

| Component | Responsibility |
|---|---|
| React web interface | Accepts a topic, displays job status, provides video playback/download and quiz interaction, and exposes conditional timestamp questions if implemented. |
| FastAPI REST API | Validates incoming requests, creates jobs, and exposes status, result, quiz and conditional question contracts. |
| Generation orchestrator | Runs the asynchronous generation workflow, maintains state, coordinates modules and reports terminal errors. |
| General-purpose script LLM adapter | Uses the configured provider (planned Gemini) to generate scene-wise script, narration and visual instructions; supports quiz and conditional textual queries. |
| Manim documentation retrieval | Retrieves relevant Manim API documentation from Chroma for code generation; supports the planned RAG on/off comparison. |
| Specialized code-generation adapter | Uses the configured Phi-3 Mini baseline during early integration and the fine-tuned model after training to produce executable Manim Python. |
| Static code validator | Checks generated code before it enters the renderer and routes validation errors to bounded correction. |
| Docker / Manim rendering engine | Executes validated Manim code in an isolated, resource-limited environment and generates per-scene video output or structured failure details. |
| Error-feedback correction | Passes validation or execution errors back to the code generator and enforces a maximum of three total attempts. |
| TTS narration module | Generates audio from scene narration using a configurable TTS engine and provides timing information. |
| FFmpeg assembly | Synchronizes narration and rendered scenes, producing an MP4 with H.264 video and AAC audio. |
| Job and metadata store | Persists job state, script/scene timing and result references; database engine selection remains open. |
| Media storage | Stores generated audio and video files separately from metadata records. |
| Quiz module | Generates a lesson-based quiz and scores submitted answers. |
| Conditional timestamp question module | Uses scene metadata and script context to answer timestamp-based text questions if implemented; no mandatory frame-analysis addition. |
| Dataset preparation and fine-tuning workflow | Documents sourcing and training permission, prepares verified instruction–code pairs, fine-tunes Phi-3 Mini and evaluates it against the baseline. |

## Design handoff (not part of the SDS Section 1 text)

- Next: map all 38 Phase I user stories to these components, then define module internals, API contracts and database schemas.
- Sprint 1 implementation starts with US-01 (SCRUM-15), US-15 (SCRUM-30), US-31 (SCRUM-33) and US-38 (SCRUM-34). Use job creation and status contracts as the first integrated frontend/backend milestone.
- Database engine, queue mechanism and TTS engine are design decisions within the existing SRS, not approved changes to scope. No new authentication requirement, hybrid RAG, visual-review loop or alternative production model is introduced.
- This is AI-assisted technical drafting. Team review and real implementation/test evidence are still required. No coding, test success, sprint completion or individual contribution is claimed by this design document.
