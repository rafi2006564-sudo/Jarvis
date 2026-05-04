# Building a Jarvis-Style Desktop Assistant — Plan & Decision Guide

This document is structured as a sequence of **decisions you need to make**, followed by a **phased build plan**. Read top-to-bottom, mark your choices in the `[ ]` boxes, and the rest of the plan adjusts naturally to those choices.

---

## 0. Define what "Jarvis" means to you

Before any code, pin down scope. Pick the row that matches your ambition. Each later section is gated by this.

| Tier | What it can do | Realistic effort | Good for |
|------|----------------|------------------|----------|
| **T1 — Voice chatbot** | Wake word → STT → LLM → TTS. Answers questions, tells time/weather. | 1–2 weekends | Learning, demo |
| **T2 — Agent w/ tools** | T1 + opens apps, controls media, reads files, web search, calendar/email. | 2–4 weeks | Daily driver |
| **T3 — System co-pilot** | T2 + screen awareness, automation scripts, multi-step task execution, memory. | 1–3 months | Power user |
| **T4 — Full Jarvis** | T3 + smart home, computer-use agent, custom GUI/HUD, always-on context. | 3–12 months | Big project |

**Decide:**
- [ ] My target tier is: ______
- [ ] My hard constraint is: privacy / cost / latency / accuracy (pick top 1)
- [ ] Will I use it daily, or is it a learning project? ______

---

## 1. Core architectural decisions

These shape every later choice. Don't skip.

### 1.1 Cloud LLM vs local LLM

| | Cloud (Claude/GPT/Gemini) | Local (Llama 3, Qwen, Mistral via Ollama) |
|---|---|---|
| Quality | Excellent | Good for 70B+, mediocre for 7B |
| Latency | 300–800ms first token | 50–200ms on a good GPU |
| Privacy | Data leaves machine | Fully private |
| Cost | $5–50/month typical | $0 after hardware |
| Hardware | Any laptop | Needs ≥16GB VRAM for serious models |

**Recommendation:** Start cloud (Claude Sonnet 4.6 or Haiku 4.5 for speed). Add a local fallback later if privacy matters. Don't try to run 70B locally unless you have a 4090/5090 or M-series Mac with 32GB+.

- [ ] LLM choice: ______

### 1.2 Voice vs text-first

Voice is cool but adds three failure points (wake word, STT, TTS). Text-first ships faster and is more reliable; voice can be bolted on.

- [ ] Primary input: voice / text / both
- [ ] Push-to-talk or always-listening wake word? ______

### 1.3 Platform

Pick one to start. Cross-platform later.

- [ ] Windows / macOS / Linux (primary)
- Cross-platform later? Y/N

### 1.4 UI surface

| Option | Pros | Cons |
|--------|------|------|
| **Headless / system tray** | Minimal, fast | No visual feedback |
| **Overlay HUD** (Electron/Tauri) | Looks like Jarvis | More work |
| **Chat window** (Tauri/Flutter) | Familiar UX | Less "assistant" feeling |
| **Terminal TUI** | Trivial to build | Nerdy only |

**Recommendation:** Tray + chat window, add HUD overlay only if you want the aesthetic.

- [ ] UI: ______

---

## 2. Recommended tech stack (by tier)

Pick the row matching your tier from §0. These are battle-tested combos — don't mix and match unless you have reason.

### Tier 1 (voice chatbot)
- **Language:** Python 3.11+
- **STT:** `faster-whisper` (local, fast) or Deepgram API (lowest latency)
- **LLM:** Anthropic Claude API (`anthropic` SDK) — Haiku 4.5 for speed, Sonnet 4.6 for quality
- **TTS:** ElevenLabs (best quality), Piper (local, free), or OS-native (`pyttsx3`)
- **Wake word:** `openwakeword` (free) or Picovoice Porcupine (better, free for personal)
- **Glue:** plain Python, `sounddevice` for audio I/O

### Tier 2 (agent with tools)
- Everything in T1, plus:
- **Agent loop:** Claude tool use (native), or **Claude Agent SDK** (`@anthropic-ai/claude-agent-sdk`) which handles the loop, tool registration, and permissions for you
- **Tool execution:** Python subprocess + `pyautogui` (cross-plat GUI), `osascript` (mac), PowerShell (win)
- **Web search:** Brave Search API or Tavily
- **Calendar/email:** Google APIs or Microsoft Graph
- **Memory:** SQLite + a JSON scratchpad to start. Don't reach for a vector DB yet.

### Tier 3 (system co-pilot)
- Everything in T2, plus:
- **Screen awareness:** screenshot → Claude with vision (Sonnet 4.6 supports images natively)
- **Memory:** SQLite for episodic + Chroma/LanceDB for semantic recall
- **Long-running tasks:** background worker process + job queue (`apscheduler` or simple asyncio)
- **Speech interruption / barge-in:** VAD (`silero-vad`) so you can interrupt the TTS

### Tier 4 (full Jarvis)
- Everything in T3, plus:
- **Computer use:** Claude's computer-use tool (Sonnet 4.6) for actually clicking/typing on the screen
- **Smart home:** Home Assistant REST API
- **Always-on context:** privacy-respecting screen/audio capture pipeline (this is the hardest piece — design carefully)
- **HUD:** Tauri (Rust + web frontend) — lighter than Electron

---

## 3. Reference architecture

```
                ┌───────────────────────┐
                │   Wake word / hotkey  │
                └──────────┬────────────┘
                           ▼
                ┌───────────────────────┐
                │   Audio capture +VAD  │
                └──────────┬────────────┘
                           ▼
            ┌──────────────────────────────┐
            │   STT (Whisper / Deepgram)   │
            └──────────────┬───────────────┘
                           ▼
   ┌─────────────────────────────────────────────────┐
   │   Orchestrator (the brain)                      │
   │   - prompt builder (system + memory + tools)    │
   │   - LLM call (Claude API)                       │
   │   - tool dispatcher                             │
   │   - response streamer                           │
   └───────┬─────────────────────────────┬───────────┘
           ▼                             ▼
    ┌────────────┐                 ┌──────────────┐
    │   Tools    │                 │   TTS        │
    │ (plugins)  │                 │ (ElevenLabs) │
    └────────────┘                 └──────┬───────┘
                                          ▼
                                   ┌──────────────┐
                                   │   Speaker    │
                                   └──────────────┘

   Side channels:
   - SQLite memory store
   - Tool registry (each tool = JSON schema + handler fn)
   - Event bus for UI / HUD updates
```

Keep the **orchestrator** the only stateful thing. Everything else is a function.

---

## 4. Phased build plan

Don't try to build it all at once. Each phase ends with something that works.

### Phase 0 — Setup (½ day)
- Pick stack from §2
- Create repo structure: `assistant/{audio,brain,tools,memory,ui}`
- Add `.env` for API keys, `pyproject.toml` or `requirements.txt`
- Wire up logging early (`structlog`) — you'll need it

### Phase 1 — Text loop (1 day)
Goal: type a message, get a streamed Claude response in your terminal.
- One file. ~50 lines. No tools yet.
- This proves your API key works and you understand streaming.

### Phase 2 — Add voice (1–2 days)
- STT: record 5s clip → Whisper → text
- TTS: response → ElevenLabs → play
- Push-to-talk (spacebar) before wake word — debugging is much easier

### Phase 3 — First tool (1 day)
Pick **one** boring tool: `get_current_time` or `get_weather`. Implement it via Claude tool use. This proves the agent loop works end-to-end.

### Phase 4 — Tool expansion (1–2 weeks)
Add tools one at a time, with tests. Suggested order:
1. `open_app(name)` — instant utility win
2. `web_search(query)` — Brave/Tavily
3. `read_file(path)` / `write_file(path, content)` — be careful with permissions
4. `run_shell(cmd)` — gate behind a confirmation prompt
5. `set_timer(seconds, label)`
6. `play_music(query)` — Spotify Web API
7. `calendar_*`, `email_*` — Google/Microsoft Graph

**Critical:** every destructive tool must require user confirmation. Build the confirmation UI once, reuse for all of them.

### Phase 5 — Memory (3–5 days)
- Short-term: rolling buffer of last N turns
- Long-term: SQLite table `facts(id, text, embedding, created_at, source)`
- On each turn, semantic-search top-K facts and inject into system prompt
- Use Claude's **prompt caching** for the system prompt + memory block — huge cost/latency win

### Phase 6 — Wake word + barge-in (3–5 days)
- Porcupine for "Hey Jarvis" wake word
- Silero VAD to detect when you start speaking — interrupt TTS playback immediately

### Phase 7 — UI (optional, 1–2 weeks)
- Start with a tray icon + chat window (Tauri or Electron)
- HUD overlay last; it's mostly aesthetics

### Phase 8 — Polish
- Persona / system prompt tuning (this matters more than people expect)
- Latency: parallelize STT + LLM warmup, stream TTS by sentence not full response
- Error recovery: every tool failure should produce a useful spoken message, not a stack trace

---

## 5. Things people get wrong (read this)

1. **Latency is the user-experience.** A 4-second response feels broken. Stream everything. Speak the first sentence while generating the rest.
2. **Don't build a vector DB on day one.** SQLite + LIKE gets you surprisingly far.
3. **Tool use beats prompt engineering.** If you find yourself parsing the LLM's text output to decide what to do, you should be using tool calls instead.
4. **Wake words are hard.** Budget more time than you think, or skip with push-to-talk.
5. **Prompt caching is free money.** Cache the system prompt + tool schemas; you'll save 70–90% on input tokens.
6. **Confirm destructive actions.** "Delete all files in Downloads" should never just execute.
7. **Persona consistency = system prompt + voice + response length rules.** Don't try to fine-tune a model for this.
8. **Start ugly.** A working terminal version teaches you more than a half-built HUD.

---

## 6. Cost estimate (Tier 2, daily use)

Assuming ~50 interactions/day, average 2k input + 500 output tokens, with prompt caching:

| Item | Monthly |
|------|---------|
| Claude Sonnet 4.6 (cached input ~$0.30/MTok, output $15/MTok) | $5–15 |
| ElevenLabs (Starter) | $5 |
| Deepgram STT (or free Whisper local) | $0–10 |
| Brave Search API | $0 (free tier) |
| **Total** | **~$10–30/mo** |

Tier 3+ with vision and computer-use can push this to $50–150/mo.

---

## 7. What I need from you to refine this plan

Answer these and I'll narrow the plan into a concrete repo scaffold + Phase 1 code:

1. Target tier (1–4)?
2. Primary OS?
3. Cloud LLM or local-only?
4. Voice from day one, or text-first?
5. Top 3 capabilities you want (e.g. "control Spotify, summarize my email, run shell commands")?
6. Budget per month?
7. Comfort with: Python / TypeScript / Rust ?

Once you answer, the next step is a scaffolded repo with Phase 1 working end-to-end.
