---
title: Voice Mode Architecture
created: 2026-04-10
updated: 2026-06-19
type: concept
tags: [voice, stt, tts, architecture]
sources: [tools/voice_mode.py, tools/tts_tool.py, tools/transcription_tools.py, cli.py]
confidence: high

---

# Voice Mode Architecture

## Overview

Hermes supports push-to-talk voice interaction: user presses key to record → STT converts to text → LLM handles → TTS speaks the reply. The entire pipeline runs in the CLI, relying on optional audio libraries.

## Dependencies

```bash
pip install sounddevice numpy   # or
pip install hermes-agent[voice]
```

Audio libraries are **lazily loaded on demand**; not installing them doesn't affect text mode. Automatically detected and disabled in environments without audio devices (SSH, Docker, WSL).

## Process

```text
User presses Ctrl+B to start recording
    ↓
sounddevice captures audio → WAV temp file
    ↓
Press Ctrl+B again to stop recording
    ↓
STT transcription (3 optional Providers):
  - local: faster-whisper (local, no API Key needed)
  - groq: Whisper via Groq (free tier)
  - openai: Whisper via OpenAI
    ↓
Transcribed text sent to LLM as user message
    ↓
LLM reply (auto-injected conciseness instruction: "respond concisely, 2-3 sentences max")
    ↓
TTS voice playback (5 optional Providers):
  - ElevenLabs (streaming, plays as it generates)
  - OpenAI TTS
  - Google TTS
  - macOS say command
  - NeuTTS (self-hosted)
```

## STT Configuration

```yaml
# config.yaml
stt:
  provider: local   # local | groq | openai (priority: local > groq > openai)
  model: base       # faster-whisper model size (base ~150MB, auto-downloaded on first use)
```

```bash
# .env
GROQ_API_KEY=...              # Groq Whisper (free)
VOICE_TOOLS_OPENAI_KEY=...    # OpenAI Whisper
```

## TTS Configuration

TTS Provider selection and voice settings are managed through `tools/tts_tool.py`, supporting ElevenLabs streaming playback—plays sentence by sentence as the LLM generates, without waiting for the complete reply.

### New TTS Providers (v0.10.0)

| Provider | Source |
|----------|------|
| ElevenLabs | Original |
| OpenAI | Original |
| **Google Gemini TTS** | Added in v0.10.0, via Gemini API |
- **xAI TTS** | Introduced with xAI Responses API upgrade in v0.10.0, speed 0.7–1.5 + optimize_streaming_latency 0–2 (v2026.6.19+) |
| **KittenTTS (local)** | Introduced in v2026.4.18+, runs locally on CPU, no GPU or API key needed, default model `KittenML/kitten-tts-nano-0.8-int8` (25MB), default voice `Jasper`, other voices provided by KittenTTS package (25-80MB model range) |

These providers can also be accessed uniformly through the Nous Tool Gateway (no personal API key required).

### STT Provider Extended (v2026.4.18+)

| Provider | Description |
|----------|------|
| Groq Whisper (free) | Original |
| OpenAI Whisper | Original |
| Deepgram | Original |
| **xAI Grok STT** | New, POST `/v1/stt`, supports ITN (Inverse Text Normalization) + optional diarization |

## Voice Mode Special Behaviors

- When LLM receives voice input, the system auto-injects a prefix instruction requesting brief replies
- This prefix is only used for API calls, **not persisted to session history** (original transcription text saved via `persist_user_message` parameter)
- In continuous voice mode, persistent errors (e.g., 429) automatically stop recording, preventing error → record → error death loops

## xAI TTS Enhancements (v2026.6.19+)

- **Speed control**: `tts.xai.speed` accepts 0.7–1.5 (1.0 = normal). Overrides global `tts.speed`. Out-of-range values are clamped.
- **Streaming latency optimization**: `tts.xai.optimize_streaming_latency` accepts 0, 1, or 2. Higher values trade quality for time-to-first-audio.
- **Rich speech tag rewrite**: After conservative local [pause] insertion, an auxiliary LLM rewrites the transcript with expressive xAI tags (laughs, sighs, whispers, soft/loud, slow/fast). Falls back to local result on failure.

```yaml
# config.yaml
tts:
  xai:
    speed: 1.0                    # 0.7–1.5
    optimize_streaming_latency: 0  # 0 (best quality) to 2 (fastest)
```

## Related Pages

- [[cli-architecture]] — Voice mode integration in CLI
- [[auxiliary-client-architecture]] — STT/TTS uses auxiliary model configuration

## Key Source Code

| File | Responsibility |
|------|------|
| `tools/voice_mode.py` (812 lines) | Recording, STT dispatch, audio playback |
| `tools/tts_tool.py` (983 lines) | TTS Provider routing, streaming playback |
| `tools/transcription_tools.py` | STT Provider unified interface |
| `cli.py` | Push-to-talk key binding (Ctrl+B) |
