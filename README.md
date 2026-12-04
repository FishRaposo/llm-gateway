# LLM Gateway

[![CI](https://github.com/FishRaposo/llm-gateway/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/FishRaposo/llm-gateway/actions/workflows/ci.yml)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript)]()
[![Tests](https://img.shields.io/badge/tests-246%20passing-success)]()

**One endpoint in front of every model: budgets that actually hold, failover that never lies about the stream, and an audit trail you can defend.**

A direct `client.chat.completions.create()` in your app means no spend ceiling, no fallback when a provider degrades, no record of what was sent, and no way to answer "what did this feature cost last month?". LLM Gateway is an OpenAI-compatible proxy that puts auth, policy, budgets, caching, rate limits, routing and audit in one place — provider choice becomes configuration, and cost becomes a number you set.

[**Read the audit**](https://fishraposo.github.io/llm-gateway-audit/) — twelve probes, three exploitable gaps, the fixes and the tests that pin them · [Case study](https://fishraposo.github.io/projects/llm-gateway-case-study.html) · [Engineering record](docs/portfolio-case-study.md)

## Run it with no keys, no Redis, no Docker

```bash
npm ci
npm run build && bash scripts/demo.sh     # builds, starts on :3000, sends one request
```

Node only. Without provider keys the built-in mock provider answers, and `/health` reports `"mock"` so nothing pretends to be real.

Dashboard demo on deterministic fixtures, no backend:

```bash
(cd dashboard && npm run demo:ui)         # :3001 — simulate fallback, outage, budget hit, guardrail block
```

## What it enforces

- **Budgets that survive concurrency** — atomic reserve → settle → release per API key, with idempotent replay, so two parallel requests cannot both spend the last of a budget.
- **Fallback that tells the truth** — the chain moves to the next provider only *before* the first token; once content has streamed, the client gets an explicit partial-stream error instead of a disguised second answer.
- **Policy before spend** — content rules and model allow-lists run before the provider call, so a blocked request costs nothing.
- **Cache, rate limit, circuit breaker** — per key, shared through Redis when present, in-memory when not.
- **Audit and metrics** — every request and response in SQLite, Prometheus at `/metrics`, usage by key and by model.
- **Two storage modes** — portable (degrades to memory, labelled) or `STRICT_STORAGE=true`, where missing Redis/SQLite fails readiness instead of silently degrading.

## The audit

I audited my own gateway and published the result: **twelve probes**, each paired with its pre-fix behaviour and the behaviour expected after the fix.

- **Three exploitable gaps found and closed**, each with a regression test: a default admin credential nothing stopped outside test mode; request fields never validated while tool messages were dropped in silence; budget reservations that priced the prompt but not the output.
- **Five documented and left open**, including the one that matters most — a client declaring a cost above the catalogued ceiling still reserves only the ceiling. A clamp, not a fix.

Source of record: [`docs/audit/REPORT.md`](docs/audit/REPORT.md) with [`eval-set.json`](docs/audit/eval-set.json).

## Proof

| Suite | Count |
|---|---|
| Backend (vitest) | **246 tests**, 29 files |
| Dashboard (vitest) | **41 tests**, 4 files |
| Browser (Playwright) | **10 tests**, desktop + mobile, axe accessibility |
| Audit probes | 12, pre/post behaviour recorded |
| Golden tests | pricing and cost values pinned so a refactor cannot move them |

Coverage includes atomic budget reservation under contention, idempotent settle/release replay, SQLite persistence across restart, Redis outage and reconnect with a fake client, stream termination semantics, and account-identity isolation across budget, audit, cache and rate-limit keys.

## Architecture

```text
client -> auth -> policy -> budget -> cache -> rate limit -> router -> provider adapter
                                                                 |-> fallback (pre-content only)
        <- OpenAI-compatible response <- audit log (SQLite) + metrics (Prometheus)
```

Provider adapters share one interface (OpenAI, Anthropic, Gemini, Ollama): adding a provider is an adapter plus a routing rule, not a rewrite at every call site.

## Configuration

| File | Controls |
|---|---|
| `config/routing.yaml` | model → provider chains, cost-optimised routes |
| `config/policy.yaml` | content rules, model allow-lists, PII gates |
| `config/budgets.yaml` | per-key limits, windows, hard stops |
| `.env` | provider keys, storage mode, `STRICT_STORAGE`, ports |

## Scope

A personal open-source build with no hosted deployment. The audit is an engineering review, not a security certification and not a penetration test; the five open findings are listed rather than implied fixed. Redis is optional — the portable path is in-memory and says so at `/health`.

## Stack

TypeScript · Node · Express · Redis (optional) · SQLite · vitest · Playwright + axe · Prometheus

## Part of the stack

[evalforge](https://github.com/FishRaposo/evalforge) — regression testing for RAG and agents · [agenttrace](https://github.com/FishRaposo/agenttrace) — find the failing step · [aria-agent](https://github.com/FishRaposo/aria-agent) — approval-gated harness · [WCP-Compliance-Agent-V5](https://github.com/FishRaposo/WCP-Compliance-Agent-V5) — compliance decisions

## License

MIT © Vinícius Raposo · [More work](https://fishraposo.github.io)
