# ⚡ Workers AI Boilerplate

Minimal, production-grade **Cloudflare Workers + Hono + OpenAI** starter with SSE streaming, typed routes, and edge-native middleware.

![Cloudflare](https://img.shields.io/badge/Cloudflare_Workers-F38020?logo=cloudflare&logoColor=white)
![Hono](https://img.shields.io/badge/Hono-E36002?logo=hono&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-6366F1)

## ✨ Features

- 🚀 **Hono router** — ultra-fast, typed, edge-native
- 🔄 **SSE streaming** — token-by-token OpenAI responses
- 🛡 **Zod validation** — request/response schemas
- 🔑 **Auth middleware** — API key + HMAC signature verification
- 🌍 **CORS + rate-limit** — built-in edge middleware
- 🧪 **Vitest** — unit + integration tests
- 📦 **Wrangler ready** — one-command deploy

## 🏗 Architecture

```
Client ──► Hono Route ──► Zod Validate ──► OpenAI (stream)
                     └──► Auth Middleware
                     └──► Rate Limit (KV)
```

## 🚀 Quick Start

```bash
git clone https://github.com/danyorllc-stack/workers-ai-boilerplate
cd workers-ai-boilerplate
npm install
cp .dev.vars.example .dev.vars   # OPENAI_API_KEY
npm run dev                       # wrangler dev
npm run deploy                    # ship to edge
```

## 📁 Structure

- `src/index.ts` — Hono app + routes
- `src/middleware/` — auth, cors, rate-limit
- `src/lib/openai.ts` — streaming client
- `src/schemas/` — Zod request/response types

## 💼 Built by

[Muhammad Daniyal](https://agenticcore.tech) — AI Solutions Architect.
Need a custom edge AI backend? 📩 danyorllc@gmail.com
