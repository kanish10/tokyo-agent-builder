# 継 TSUGI

**Live:** [tokyo-agent-builder.vercel.app](https://tokyo-agent-builder.vercel.app) · [Marketplace](https://tokyo-agent-builder.vercel.app/market)

A Japanese craftsperson photographs one piece and records a short voice memo. TSUGI turns that into a live storefront in four languages, with a provenance story in the maker's own voice and a price benchmarked against real listings.

Built at the Agent Forge AI Hackathon (Tokyo, July 2026) by a team of four in about four hours of build time, then extended afterwards.

## Why

Japan has about 240 traditional crafts officially designated by METI, and many workshops are a single maker with no website, no English and no idea what their work sells for abroad. TSUGI is the missing distribution layer: one photo in, a shareable storefront out.

## How it works

`/forge` is the craftsperson's console. `/api/forge` runs a staged pipeline and streams every event to the page as newline-delimited JSON, so you watch each step happen live. Steps in the same wave run in parallel (`Promise.allSettled`), and a failed step degrades instead of stopping the run.

| Step | Provider | What it does |
|---|---|---|
| `see` 見る | Qwen Cloud | Describes only what is visible: glaze, grain, joinery, marks. It is not allowed to name a tradition. |
| identify | Embeddings + craft index | Matches those features against an index of designated crafts and returns the top candidates. Close calls are shown as uncertain, not guessed. |
| `mark` 銘 | Nosana (self-hosted vLLM) | Reads the seal or box inscription |
| `comps` 相場 | Daytona | The model writes a Python scraper, which runs in a sandbox and returns comparable listings and a price band |
| `story` 語り | ai& | Writes the Japanese story, box inscription and care notes on Japanese infrastructure |
| `localize` 翻訳 | GMI Cloud | Localizes into English, Chinese, French and Korean in parallel |
| `ship` 出荷 | Vercel Blob | Saves the piece and returns its storefront URL and QR code |

Every step reports its latency, call count and cost, and the final event carries the totals for the whole run. `/api/health` pings all providers and shows how many are live.

- [`ARCHITECTURE.md`](ARCHITECTURE.md): full system diagram
- [`INTEGRATIONS.md`](INTEGRATIONS.md): each provider's role, with file and line references

## Stack

Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS, Vercel and Vercel Blob, Daytona SDK. All LLM providers go through one OpenAI-compatible adapter (`lib/llm.ts`). Groq is a disclosed fallback for transcription and JSON repair.

## Run locally

```bash
npm install
npm run dev   # http://localhost:3000
```

Set these in `.env.local`. A missing provider makes its step degrade rather than crash.

```
AIAND_BASE_URL  AIAND_API_KEY  AIAND_MODEL  AIAND_CODE_MODEL
QWEN_BASE_URL   QWEN_API_KEY   QWEN_MODEL   QWEN_EMBED_MODEL
GMI_BASE_URL    GMI_API_KEY    GMI_MODEL    GMI_EMBED_MODEL
NOSANA_BASE_URL NOSANA_API_KEY NOSANA_MODEL NOSANA_EMBED_MODEL
DAYTONA_API_KEY BLOB_READ_WRITE_TOKEN
GROQ_BASE_URL   GROQ_API_KEY   GROQ_MODEL   GROQ_WHISPER_MODEL   ENABLE_FALLBACK
```

## Team

Four people. Kanish Khanna ([@kanish10](https://github.com/kanish10)) built the orchestrator, all six provider integrations, the streaming API and the Vercel deploy. Teammates owned the storefront design, the craft-identification model and the Japanese content.
