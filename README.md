# Leitstand

A local-first operations dashboard for a fleet of LLM agents that research, write, and produce digital products, with a human approving every output before anything ships.

Solo project, built May–July 2026. Thanks to Tyler for lending GPU time. The source stays private because it runs against live infrastructure. This repo covers the architecture, the decisions behind it, and what building it taught me about LLMs.

## What it does

- Agents research a product niche, draft listings and marketing copy, generate thumbnails and short-form videos, and put everything in an approval queue.
- The operator approves or rejects from one dashboard. Approved listings are published to Etsy **as drafts**, and the final publish is done by hand.
- It runs on local hardware: open-source models through Ollama and LM Studio, across three machines on a private mesh network. The app has no paid APIs in its main path.

## Architecture

```mermaid
flowchart LR
    A[Agent fleet] -->|drafts| DB[(PostgreSQL)]
    A --> MR[Per-agent model router]
    MR --> O[Ollama]
    MR --> L[LM Studio]
    MR --> C[Anthropic API]
    DB -->|LISTEN / NOTIFY| API[Express API]
    API -->|Server-Sent Events| UI[React dashboard]
    UI -->|approve / reject| API
    API -->|approved only| E[Etsy draft listing]
    E -->|published by hand| H[Live listing]
```

- **Frontend:** React, TypeScript, Vite, and Tailwind, with a command palette and lazy-loaded panels. Lazy loading cut the entry bundle from 724 kB to 16 kB.
- **Backend:** Express and PostgreSQL. The database doubles as the message bus: Postgres LISTEN/NOTIFY pushes changes to the browser over Server-Sent Events.
- **Agents:** a separate process. Each agent's machine and model can be changed at runtime from the settings panel, with no code changes.
- **Night shift:** a job queue that runs from midnight to 6am, with a single GPU lock and recovery after crashes.
- **Media pipeline:** local text-to-speech, word-level captions from faster-whisper, and ffmpeg to produce vertical short-form videos.
- **MCP server:** 18 annotated tools so AI assistants can query the system's state.
- About 37,000 lines of TypeScript.

## Working with LLMs: what broke and how I fixed it

Most of the real work went into making model output safe to act on.

- **Malformed output stalled the pipeline.** The research agent marked invalid JSON as "done," and the next agent waited on it forever. Now failures are marked as errors and re-queued.
- **Empty responses got past the retry logic.** An empty string isn't NULL, so failed generations were never retried. Empty output now counts as a failure.
- **Untrusted text sat next to an agent that can take actions.** News headlines feed an LLM summary. That summary runs through a separate model call with no memory and no tools, never through the agent that can act. Inputs are also sanitized and length-capped, so a malicious headline can change the wording and nothing else.
- **A crash loop flooded the human reviewer.** A restart loop generated about 3,100 junk approval items. I fixed it by deduplicating the approval queue and adding a circuit breaker that halts an agent and flags it after 3 failures.
- **Model choice is a budget decision.** On an 8 GB GPU, model size trades against quality and memory. A side-by-side model bench helped pick the right model for each agent.
- **Passing checks isn't proof.** A clean type-check still shipped a server that wouldn't boot. Every change now gets a real startup test before it's pushed.

## Security and reliability

- Several independent reviews, both human and multi-agent, found real problems that I fixed: an unauthenticated file write that allowed code execution, a bypass of the approval gate, server-side request forgery through host settings, and race conditions in token refresh and job claiming.
- Admin checks fail closed, secrets are compared in constant time, related database writes happen in transactions, and migrations are idempotent.
- Agents only draft. A person approves, and nothing publishes automatically.

## Stack

TypeScript · React · Vite · Tailwind · Node/Express · PostgreSQL · Ollama · LM Studio · Anthropic API · MCP · Python (faster-whisper, Kokoro TTS) · ffmpeg · Tauri · Tailscale
