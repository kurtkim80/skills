---
name: gemini-skill
description: Integrate or use Google Gemini models through the official @google/genai SDK or an explicitly selected compatible provider (such as OpenRouter). Use when implementing Gemini text, vision, structured output, tool calling, or large-context workflows; verify current model IDs and SDK APIs before coding.
---

# Gemini Skill

Implement Google Gemini integrations safely behind server-side boundaries using current official SDKs.

## 1. Establish the Integration

- Check `package.json` first: prefer the official `@google/genai` SDK for new integrations (note: `@google/generative-ai` is the legacy SDK; migrate or match existing codebase conventions intentionally).
- If the project routes Gemini through a multi-provider gateway (e.g. OpenRouter), follow that project's adapter instead of adding a competing SDK.
- Keep `GEMINI_API_KEY` strictly on the server; never expose it via `NEXT_PUBLIC_*`.

## 2. Model Selection & Structured Outputs

- Verify current non-deprecated model IDs via official docs or the project's model-discovery endpoint before hardcoding model names.
- Match model tier to task: fast/flash models for extraction, classification, and low-latency UI flows; pro/reasoning models for complex synthesis.
- Use `responseSchema` / JSON schema mode + server-side Zod validation for structured outputs rather than regex-parsing free text.

## 3. Implementation & Reliability Checklist

- [ ] Provider calls live inside a server service/adapter with explicit timeouts
- [ ] Multimodal inputs (images/PDFs) validate MIME type and file size before encoding
- [ ] Rate limits (`429`), safety blocks, and malformed JSON map to typed application errors
- [ ] Usage metadata (tokens, latency, model ID) logged without leaking sensitive user content
