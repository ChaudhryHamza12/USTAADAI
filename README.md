# USTAAD AI

AI-powered educational animation generation for Mathematics and Physics.

**Status:** Phase I — requirements and planning. Implementation is planned, not yet demonstrated.

## Overview
USTAAD AI aims to turn a learner's topic into a narrated educational animation and lesson-based quiz, without requiring the learner to write animation code.

## Planned workflow
1. Validate the topic and generate a structured scene-wise script using a general-purpose LLM (planned: Gemini).
2. Retrieve relevant Manim documentation using RAG (planned: Chroma).
3. Generate Manim Python code using a specialized model (planned: Phi-3 Mini fine-tuned with LoRA/QLoRA).
4. Validate and execute code in an isolated environment, with at most three total attempts including the initial attempt.
5. Render scenes, generate narration with TTS, and synchronize video and audio using FFmpeg.
6. Preview/download the video and complete a lesson-based quiz.

Timestamp-based text questions are conditional; animated clarifications and online deployment are stretch features.

## Planned technology
React, FastAPI, Python, Manim Community Edition, Gemini, Phi-3 Mini, LoRA/QLoRA, Chroma, TTS and FFmpeg.

## Repository guide
- [Architecture](docs/architecture.md)
- [Development roadmap](docs/roadmap.md)
- [Evaluation plan](docs/evaluation.md)
- [Dataset policy](data/README.md)
- [Frontend](frontend/README.md), [Backend](backend/README.md), [Model development](models/README.md), [Tests](tests/README.md)

## Academic project
BS Computer Science final year project, University of Central Punjab. Three-member team; Scrum-based planning and Jira task tracking.

No runnable application or trained weights are published yet. Setup instructions will be added as implementation progresses.
