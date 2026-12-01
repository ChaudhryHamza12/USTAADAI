# Planned system architecture

React frontend → FastAPI workflow → topic validation → Gemini scene script → Manim documentation retrieval (Chroma) → Phi-3 Mini code generator → static validation and isolated rendering → TTS and FFmpeg assembly → video player and quiz.

Each scene records narration, visual instructions and timing. Failed code generation or rendering may trigger correction, capped at three total attempts. Report failure if the cap is exhausted. Timestamp questions use scene metadata and script context, not video frame analysis, and are conditional.

All components are planned; implementation and security verification remain pending.
