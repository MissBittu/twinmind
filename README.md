# TwinMind — Live Suggestions

> AI-powered meeting copilot that listens to live audio and surfaces 3 contextual suggestions every 30 seconds.

**Live demo:** https://classy-marshmallow-65532e.netlify.app  
**Stack:** Vanilla HTML/CSS/JS · Groq Whisper Large V3 · Llama 4 Maverick (via Groq)

---

## What it does

Three-column layout — matching the TwinMind reference prototype:

| Column | What happens |
|--------|-------------|
| **Mic & Transcript** | Records mic in 30s chunks, transcribes via Whisper Large V3, appends timestamped chunks |
| **Live Suggestions** | Auto-refreshes every 30s with 3 fresh suggestions — question, answer, talking point, fact-check, clarify, or insight |
| **Chat** | Clicking a suggestion or typing opens a streaming detailed answer with full session context |

---

## Setup

1. Open the [live app](https://classy-marshmallow-65532e.netlify.app)
2. Click **⚙ Settings** and paste your [Groq API key](https://console.groq.com/keys)
3. Click the mic button and start talking
4. Suggestions appear automatically every ~30s — or hit **Reload suggestions** manually
5. Click any suggestion card for a detailed answer, or type in the chat
6. Hit **↓ Export** to download the full session as JSON

---

## Running locally

No build step needed — it's a single HTML file.

```bash
git clone https://github.com/MissBittu/twinmind.git
cd twinmind
open index.html   # or serve with: npx serve .
```

---

## Stack choices

**Single HTML file — no framework, no bundler**  
The assignment says "do not over-engineer." A single file deploys anywhere in 30 seconds (Netlify Drop), has zero build pipeline, and lets the evaluator read the full code in one scroll. Every abstraction is justified by the feature it enables.

**Groq for everything**  
As required by the spec. Groq's hardware gives the lowest latency for both Whisper transcription and LLM completions — critical for a real-time copilot. First chat token typically arrives in under 1 second.

**Whisper Large V3 for transcription**  
Best open-source transcription model available. Used with 30-second audio chunks — long enough to get coherent sentences, short enough to stay responsive.

**Llama 4 Maverick (meta-llama/llama-4-maverick-17b-128e-instruct)**  
Best available open-weight model on Groq at time of submission. Used for both suggestion generation and chat. Streaming is enabled for chat so the first token renders immediately.

**MediaRecorder API for audio**  
Native browser API — no dependencies. Chunks are flushed every 30 seconds via `setInterval → mediaRecorder.stop()`, which triggers `onstop → transcribe → restart` automatically.

---

## Prompt strategy

### Suggestion prompt (the most important part)

The suggestion prompt does three things:

**1. Forces type-awareness based on context**  
Rather than cycling through types mechanically, the prompt instructs the model to read what *just happened* and pick accordingly:
- Someone asked a question → prioritize `answer`
- A statistic or claim was made → prioritize `fact_check`  
- Topic is broad or drifting → use `question` or `talking_point`

**2. Demands standalone value in the preview**  
The prompt explicitly says: *"the preview alone should deliver value even if not clicked."* This forces the model to put the actual insight in the card, not just a teaser.

**3. Structured JSON output with strict schema**  
Output is `{"suggestions":[{type, title, preview}]}` — no markdown, no prose. Fails gracefully if parsing breaks.

**Context window:** Last 4,000 characters of transcript for suggestions (recent context only — older transcript dilutes recency signal). Full transcript (up to 12,000 chars) for detailed chat answers.

### Chat prompt

The chat prompt includes the **full timestamped transcript** as context, so detailed answers can reference anything said earlier in the meeting — not just the last 30 seconds. Temperature is lower (0.4 vs 0.65) for more precise, factual answers.

---

## Tradeoffs

| Decision | Tradeoff |
|----------|----------|
| 30s audio chunks | Longer = better transcription quality; shorter = more responsive. 30s is Whisper's sweet spot. |
| Recent 4k chars for suggestions | More context = better suggestions but slower and risks stale context dominating. 4k ≈ last 2–3 minutes of speech. |
| Full transcript for chat | Chat needs full history to answer "what did they say earlier about X?" — worth the extra tokens. |
| No backend | Zero infra to maintain. API key stays in browser localStorage. Fine for a demo; production would proxy the key server-side. |
| Single file | Easy to read, deploy, and submit. Would split into components at production scale. |
| Streaming chat | First token in ~0.8s feels instant. Non-streaming would show a blank panel for 3–5s. |

---

## Settings (all editable in-app)

| Setting | Default | Notes |
|---------|---------|-------|
| Suggestion context window | 4,000 chars | Recent transcript fed to suggestion model |
| Chat context window | 12,000 chars | Full transcript fed to chat model |
| Auto-refresh interval | 30s | How often suggestions regenerate |
| Suggestion prompt | See app | Full prompt editable live |
| Chat prompt | See app | Full prompt editable live |
| Transcription language | `en` | ISO language code for Whisper |

---

## Export format

Clicking **↓ Export** downloads a JSON file:

```json
{
  "exported_at": "2025-01-01T12:00:00.000Z",
  "transcript": [
    { "timestamp": "...", "text": "..." }
  ],
  "suggestion_batches": [
    {
      "timestamp": "...",
      "suggestions": [
        { "type": "fact_check", "title": "...", "preview": "..." }
      ]
    }
  ],
  "chat_history": [
    { "role": "user", "timestamp": "...", "content": "..." },
    { "role": "assistant", "timestamp": "...", "content": "..." }
  ]
}
```

---

## File structure

```
index.html     # Everything — mic, transcription, suggestions, chat, settings, export
README.md      # This file
```
