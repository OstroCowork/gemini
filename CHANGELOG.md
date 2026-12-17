# Changelog

## 1.0.0
- Initial baseline release of the official `gemini` provider package (`provider.json` + `adapter.cjs`).
- Implemented Google Gemini OpenAI-compatible adapter (`/v1beta/openai/chat/completions` and `/models`) with Bearer authentication, tool calling (`tool_choice: 'auto'`), SSE stream parsing, and non-streaming response parsing.
- Configured default Gemini 2.5 models (`gemini-2.5-pro`, `gemini-2.5-flash`, `gemini-2.5-flash-lite`) and `tierDefaults` (`reasoning`, `coding`, `fast`).
