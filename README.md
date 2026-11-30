# WebScrapAPI

<p align="center">
  <b>A curated collection of public, unauthenticated HTTP endpoints for AI chat, text rewriting, summarization, grammar checking, and translation.</b>
</p>

<p align="center">
  <a href="https://github.com/Scrap-api/webscrapapi/stargazers"><img src="https://img.shields.io/github/stars/Scrap-api/webscrapapi?style=for-the-badge" alt="Stars"></a>
  <a href="https://github.com/Scrap-api/webscrapapi/network/members"><img src="https://img.shields.io/github/forks/Scrap-api/webscrapapi?style=for-the-badge" alt="Forks"></a>
  <img src="https://img.shields.io/badge/curl-ready-073551?style=for-the-badge&logo=curl" alt="curl">
  <img src="https://img.shields.io/badge/python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
</p>

<p align="center">
  <a href="#features">Features</a> •
  <a href="#endpoint-index">Endpoint Index</a> •
  <a href="#quick-start">Quick Start</a> •
  <a href="#conventions">Conventions</a> •
  <a href="#disclaimer">Disclaimer</a>
</p>

---

`webscrapapi` is a dependency-light reference of undocumented public HTTP endpoints
used by popular web AI tools. Every recipe lives in one place —
[`webscrapapi.txt`](./webscrapapi.txt) — and can be run with nothing more than
`curl` and `python3`.

> **No SDK. No API keys. No build step.** Copy a block, run it, get output.

## Features

- **30+ endpoints** across **25+ providers**
- **Zero-auth or guest-token flows** for most services
- **Plain JSON, SSE, and multipart** response styles
- **Session bootstrap recipes** for CSRF- and cookie-protected APIs
- **Search, chat, writing, humanizing, summarizing, grammar, and translation** coverage
- **Portable shell snippets** — no vendor lock-in

## Repository Layout

```
webscrapapi/
├── README.md         # this file
└── webscrapapi.txt   # raw, runnable endpoint recipes
```

## Endpoint Index

### Chat & Completions

| Provider | Endpoint | Mode | Notes |
| --- | --- | --- | --- |
| Binjie | `POST api.binjie.fun/api/generateStream` | JSON | `userId`, `network`, `withoutContext` |
| IFM | `POST chat.ifm.ai/api/guest/chat/completions` | JSON | `IFM/K2-Horizon-375B-A23B` |
| NoteGPT | `POST notegpt.io/api/v2/llm/completions` | SSE | Config fetched from `get-prod-config` first |
| Netwrck | `POST netwrck.com/api/chatpred_or` | JSON | Character chat schema |
| ToolBaz | `POST data.toolbaz.com/writing.php` | Text | Token + session bootstrap |
| GPTFree | `POST us-central1-gptfree-2.cloudfunctions.net/agent_stream` | SSE | Firebase guest identity |
| Typli | `POST typli.ai/api/chat2` | SSE | CSRF cookie required |
| IBM Granite | `POST d1eh1ubv87xmm5.cloudfront.net/granite/playground/api/v1/acp/runs` | SSE | Playground bearer token |
| ChatbotChatApp | `POST chatbotchatapp.com/api` | SSE | CSRF + `ypp` + MD5 request signing |
| TheTurboChat | `POST theturbochat.com/api/chat/message` | JSON | Runtime selector |
| Olabiba | `POST olabiba.com/php/message.php` → `GET /php/stream.php` | SSE | Two-step stream |
| Carpathian | `POST api.carpathian.ai/public/ai/chat/stream` | SSE | CSRF + agreement acceptance |
| Ask-Me-AI | `POST ask-me-ai.app/api/chat/stream` | SSE | Guest `deviceId` token |
| K2Think | `POST www.k2think.ai/api/guest/chat/completions` | SSE | Chat-completions compatible |
| Koala | `POST koala.sh/api/gpt/` | SSE | `gpt-4o-mini` |
| Free AI Online | `POST free-ai-online.com/wp-json/mwai-ui/v1/chats/submit` | JSON | WordPress REST nonce |
| LLMChat | `POST llmchat.in/inference/stream?model=...` | SSE | Llama 3.1 8B Instruct |
| AskAI | `POST askai.free/api/chat/stream` | SSE | Chat payload with history |
| Monica | `POST monica.so/api/search_v1/search` | SSE | Session and task IDs |
| WebPilot | `POST api.webpilotai.com/rupee/v1/search` | SSE | Search-oriented |
| Jadve | `POST ai-api.jadve.com/api/chat` | JSON | `gpt-5-mini` |

### Writing, Rewriting & Humanizing

| Provider | Endpoint | Mode | Notes |
| --- | --- | --- | --- |
| AI Text Generator | `POST s.aitextgenerator.io/ai-text/generate/` | JSON | Tool slug driven |
| FlowPrompter | `POST flowprompter.app/api/tools/ai-paragraph-generator` | JSON | Tone and length options |
| EssayPro | `POST api.essaypro.com/api/ai-tools/v1_0/paragraph-generator/generate/stream/` | SSE | Same API on EssayService, DommyEssay, EssayHub, WritePaper, PaperWriter, WriteMyEssay |
| RewriteTool | `POST rewritetool.net/wp-admin/admin-ajax.php` | Text | WordPress action |
| HumanizeThisAI | `POST humanizethisai.com/api/humanize-free` | JSON | 20-word minimum |
| Paraphrasely | `POST paraphrasely.com/multi-sentence` | Text | Form-encoded |
| AI Humanizer | `POST aihumanizer.work/api/v1/text/rewriter` | JSON | Anonymous user cookie |

### Summarization, Grammar & Translation

| Provider | Endpoint | Mode | Notes |
| --- | --- | --- | --- |
| Resoomer | `POST resoomer.com/controllers/AFC.php?action=sendText` | HTML | Multi-part summarization flow |
| LanguageTool | `POST api.languagetool.org/v2/check` | JSON | Grammar checking |
| MyMemory | `GET api.mymemory.translated.net/get?q=...&langpair=en\|es` | JSON | Translation |

## Quick Start

### 1. Basic chat completion

```bash
curl -sS -m 120 -X POST 'https://api.binjie.fun/api/generateStream' \
  -H 'Content-Type: application/json' \
  -H 'Origin: https://chat9.yqcloud.top' \
  -H 'Referer: https://chat9.yqcloud.top/' \
  -d '{
    "prompt": "Hi",
    "userId": "#/chat/1795677000000",
    "network": true,
    "system": "",
    "withoutContext": false,
    "stream": false
  }'
```

### 2. Streaming chat (SSE)

```bash
UA='Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36'
curl -sS -N -m 90 -A "$UA" -X POST \
  'https://llmchat.in/inference/stream?model=%40cf%2Fmeta%2Fllama-3.1-8b-instruct' \
  -H 'content-type: application/json' \
  -H 'accept: text/event-stream' \
  -H 'origin: https://llmchat.in' \
  -H 'referer: https://llmchat.in/' \
  --data '{"messages":[{"role":"user","content":"Hello!"}],"max_tokens":2048,"stream":true}'
```

### 3. Translation utility

```bash
curl -sS -m 30 'https://api.mymemory.translated.net/get?q=Hello%20world&langpair=en%7Ces'
```

## Conventions

- **User-Agent** — several providers reject generic or missing agents; recipes set a browser UA.
- **Origin / Referer** — must match the provider's frontend, otherwise requests are refused.
- **Session bootstrap** — Typli, Carpathian, ChatbotChatApp, Free AI Online, GPTFree, ToolBaz,
  and Resoomer require a preliminary request to obtain cookies, CSRF tokens, or guest identities.
- **Streaming** — endpoints marked `SSE` emit `text/event-stream`; use `curl -N` for live output.
- **Signing** — ChatbotChatApp derives a request ID with MD5 over timestamp, nonce, and messages.
- **Python helper** — `python3` is used for URL encoding, JSON parsing, UUIDs, and token construction.

## Requirements

| Tool | Purpose |
| --- | --- |
| `curl` | Sending requests |
| `python3` | JSON parsing, encoding, and helpers |
| `bash` | Running multi-step recipes |

## Disclaimer

This repository documents publicly reachable HTTP endpoints for educational and
research purposes only. It is **not affiliated with, endorsed by, or supported by**
any of the listed providers. Endpoints, schemas, and tokens may change or disappear
at any time. Respect each provider's terms of service, robots policies, and rate
limits. Use at your own risk.
