# Google Gemini (`gemini`)

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](./provider.json)
[![Version](https://img.shields.io/badge/version-v1.0.0-green.svg)](./CHANGELOG.md)
[![Type](https://img.shields.io/badge/type-providers-purple.svg)](https://marketplace.ostrojs.com/providers/gemini)
[![Category](https://img.shields.io/badge/category-cloud--llm-orange.svg)](https://marketplace.ostrojs.com/providers/gemini)
[![Marketplace](https://img.shields.io/badge/Marketplace-providers%2Fgemini-0ea5e9.svg)](https://marketplace.ostrojs.com/providers/gemini)
[![Team](https://img.shields.io/badge/team-%40OstroCowork%2Fproviders-181717.svg)](https://github.com/OstroCowork)

> Official Google Gemini OpenAI-compatible provider supporting Gemini 2.5 Pro, Gemini 2.5 Flash, and Gemini 2.5 Flash-Lite with long-context coding.

- **Marketplace**: [https://marketplace.ostrojs.com/providers/gemini](https://marketplace.ostrojs.com/providers/gemini)
- **Maintainer Team**: `@OstroCowork/providers`

## Endpoint & Protocol

| Field | Value |
| :--- | :--- |
| **Default Base URL** | `https://generativelanguage.googleapis.com/v1beta/openai` |
| **Provider Type / Protocol** | `gemini` (OpenAI-compatible REST / SSE) |
| **Auth Type** | `bearer` |
| **Entry Point** | `adapter.cjs` |
| **Publisher Tier** | `official_default` |
| **Audience** | `system_only` |
| **Removable** | `true` |

## Adapter Implementation (`adapter.cjs`)

Exports `id: 'gemini'` along with `buildRequest`, `parseStreamLine`, `parseResponse`, `buildModelsRequest`, and `parseModelsResponse`:

- **Request Formatting (`buildRequest`)**:
  - Normalizes `baseUrl` (default `https://generativelanguage.googleapis.com/v1beta/openai`) and detects versioned suffixes (`/v\d+(?:beta\d*)?|openai|gateway/`) via `hasVersionSuffix`, targeting `${root}/chat/completions` (or `${root}/v1/chat/completions` if unversioned, or `root` if already ending in `/chat/completions`).
  - Sets `Content-Type: application/json` and `Authorization: Bearer <apiKey>` when `apiKey` is provided.
  - Sends `{ model, stream: input.stream !== false, messages }` and attaches `tools` with `tool_choice: 'auto'` when tools are supplied.
- **Streaming & SSE Parsing (`parseStreamLine`)**:
  - Parses `data:` SSE lines (`[DONE]` or empty payload returns `{ done: true }`).
  - Extracts `choices[0].delta.content` as `delta`, `reasoning_content || reasoning || thinking` as `reasoningDelta`, incremental `tool_calls` (`index`, `id`, `function.name`, `function.arguments`), and `parsed.usage` when present.
- **Non-Streaming Parsing (`parseResponse`)**:
  - Reads `choices[0].message` (`content`, `reasoning_content`, `tool_calls`) and returns `rawJson.usage`.
- **Model Discovery (`buildModelsRequest` / `parseModelsResponse`)**:
  - Queries `GET` `${root}/models` (or `${root}/v1/models` when unversioned) with optional `Authorization: Bearer <apiKey>`.
  - Maps `rawJson.data` entries to `{ id, name: m.name || m.id }`.

## Efforts & Capabilities

- **Supported Efforts**: `low`, `medium`, `high`
- **Tier Defaults**:
  - `reasoning`: `gemini-2.5-pro` (`effort: "high"`)
  - `coding`: `gemini-2.5-pro` (`effort: "medium"`)
  - `fast`: `gemini-2.5-flash` (`effort: "low"`)

## Supported Models

| Model ID | Display Name | Default |
| :--- | :--- | :---: |
| `gemini-2.5-pro` | Gemini 2.5 Pro | Yes |
| `gemini-2.5-flash` | Gemini 2.5 Flash | No |
| `gemini-2.5-flash-lite` | Gemini 2.5 Flash-Lite | No |

## Package Files

| File | Purpose |
| :--- | :--- |
| `provider.json` | Extension manifest, default models, tier defaults, and repository metadata |
| `adapter.cjs` | Gemini OpenAI-compatible request builder, SSE/response parser, and model discovery adapter |
| `README.md` | Package documentation |
| `CHANGELOG.md` | Version release history |

## Install

```text
ostro-cowork://install?type=providers&slug=gemini&repo=https://github.com/OstroCowork/gemini
```

---

© 2026 Amar Kumar Singh (OstroJS / Ostro Cowork) — Apache-2.0
