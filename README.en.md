# Nexo Assist

[Português](README.md) · **English**

An IT service desk agent for Nexo. Employees describe their problem in a chat. The agent looks up their tickets, searches the help center, opens or updates tickets (always through a draft the employee confirms) and calls an analyst when needed. Analysts follow every conversation in a console, where they can take over with the agent paused, then hand the conversation back or close it.

The core idea is **transparency**. Above each reply, the chat lists the actions the agent took ("looked up your tickets", "classified the priority"). The **Por quê?** ("Why?") button opens the full reasoning for that turn: what the agent understood and how confident it was, which decision it made and which service desk rules applied. It also shows every action with its input, output, duration and retries, plus any guardrails that fired.

> The user interface and the agent's replies are in Brazilian Portuguese; code and domain names are in English.

---

## Getting started

Requirements: Node 22+, pnpm 9, Docker.

```bash
cp .env.example .env          # set GOOGLE_GENERATIVE_AI_API_KEY (free) and a SESSION_SECRET
docker compose up -d          # Postgres on port 55432 (change it with POSTGRES_PORT)
pnpm install
pnpm db:setup                 # schemas, employees, help center and sample tickets
pnpm dev                      # web at http://localhost:3000 + tickets service on :4001
```

Demo accounts (any password works):

| Who | Email | What to look at |
|---|---|---|
| Ana Souza | `ana.souza@nexo.com.br` | overdue ticket (INC-20311), one resolved 4 days ago (can be reopened), one resolved 57 days ago |
| Bruno Tavares | `bruno.tavares@nexo.com.br` | an employee whose team printer is broken |
| Rafael Lima | `rafael.lima@nexo.com.br` | **analyst console** (tier 2), with demo conversations already in it: transferred on request (Carla), agent asked for help at 41% confidence (Bruno), still with the agent (Diego), and resolved by the agent (Fábio) |

Other commands:

```bash
pnpm test                     # 101 tests (domain, use cases, adapters, service); needs Postgres running
pnpm typecheck && pnpm lint
pnpm eval                     # 17 decision scenarios against the real LLM (pnpm eval "vencido" filters by name)
```

> If Docker Desktop is not running on Linux, `DOCKER_CONTEXT=default docker compose up -d` uses the system engine.

> **Gemini free tier limit:** 15 requests per minute, and a turn with tools uses 2 to 4 of them. If several messages are sent in quick succession, the agent replies with its fallback message and a "Tentar de novo" ("Try again") button; wait a few seconds and retry. Buttons (confirm draft, pick a ticket, talk to an analyst) do not count against the limit.

---

## Architecture

```
apps/web (Next.js)                 apps/tickets-service (Hono)
 ├─ pages: login, chat,             └─ simulated "legacy system": its own API,
 │  profile, console                   its own schema, injectable 503 failures
 ├─ /api routes (inbound               and latency, Idempotency-Key
 │  adapters) + SSE                             ▲ HTTP
 └─ container.ts (composition root)             │
          │                                     │
          ▼                                     │
packages/core  ◄──────────  packages/infra ─────┘
 ├─ domain/  pure rules         ├─ Postgres (postgres.js, plain SQL)
 │  SLA, priority,              ├─ HTTP client with retry/backoff
 │  duplicates, policy,         ├─ help center (Portuguese full-text search)
 │  guardrails, trace           └─ Mastra: Interpreter and Responder
 └─ application/
    ├─ ports/in   *.in.port.ts   (what the UI can ask for)
    ├─ ports/out  *.out.port.ts  (what the core needs)
    ├─ dto/       *.dto.ts       (data contracts)
    └─ use-cases/ *.use-case.ts
```

- **Hexagonal, with inbound and outbound ports.** `core` knows nothing about Next.js, Mastra, Postgres or HTTP, and dependencies point inward (`apps → infra → core`). Swapping the LLM or the database does not touch the domain, and use cases are tested with in-memory fakes.
- **Tickets service separate from the agent**, as the PRD requires. It runs as its own process with its own schema, checks ownership itself (404 for someone else's ticket) and simulates instability (`CHAOS_FAILURE_RATE=0.15`).
- **Persistence in Postgres:** conversations (with state and a `version` column for optimistic locking), messages with their blocks and trace in `jsonb`, and tickets in the service's own schema. Everything survives a restart: a conversation comes back with its history, any pending draft and whoever is handling it.
- **Real time:** the agent's turn is streamed over SSE (actions, blocks and text as they happen). Messages between employee and analyst use 2.5 s polling, which is enough here and needs no extra infrastructure.

Development was **spec-driven**: [`specs/`](specs/) holds the project constitution, the numbered requirements (REQ/GR/NFR), the design and the task plan, written in Portuguese. Tests and commits cite those IDs.

---

## How the agent decides

Every message goes through a pipeline where **the LLM interprets and code enforces the rules**:

```
message
  0. conversation with an analyst?  → only stored; the agent does not reply (no LLM)
  1. input guardrails               → length, 30-message cap, rate limit, password masking, injection
  2. button action?                 → deterministic path, no LLM
     (confirm/edit/cancel draft, pick a ticket, "talk to an analyst",
      "what's the status of my ticket?")
  3. Interpreter (LLM, Zod-structured output) → intent, entities, confidence, rationale
  4. Policy (pure code)              → route + allowed tools + rules applied
       not IT-related → redirect         asked for an analyst → transfer
       confidence < 0.5 → ask again; twice in a row → transfer ("agent asked for help")
       "go ahead" with a draft → runs only on an explicit approval phrase with
                                 high confidence; new information becomes a draft edit
       otherwise → Responder with only the tools for that intent
  5. Responder (LLM with tools, streaming)
  6. output guardrails               → removes ticket numbers that don't belong to the employee
  7. store message + DecisionTrace + state
```

The rules from Appendix A of the brief are pure, tested functions, never just prompt text:

| Rule | Where |
|---|---|
| Priority = impact × urgency, with a written justification | `domain/priority.ts` |
| Deadlines in business hours/days (Mon–Fri 8am–6pm; critical is 1 calendar hour) and overdue status | `domain/sla.ts` |
| Duplicates (term similarity, with a lower threshold within the same category) and the 7-day reopen window | `domain/ticket-rules.ts` |
| Confirm before writing: writes only happen through a confirmed draft, with an `Idempotency-Key` | use case + service |
| Transfer: on request, critical (automatic after confirming), overdue, low confidence | `domain/policy.ts` + use case |
| Privacy: `employeeId` comes from the session and is bound into the tools; the model never picks it | `turn-tools.ts` + service |

**Guardrails** (GR-01 to GR-10 in `specs/requirements.md`):
- isolation between employees
- mandatory confirmation before any write
- filtering of other people's ticket IDs from the output
- prompt injection detection (the turn loses its write tools)
- password masking before storing and before sending to the model
- IT-only scope
- usage limits and a daily LLM call budget
- structured output validation with a retry
- agent paused while an analyst is in the conversation

The input guardrails are also registered as Mastra `inputProcessors`, together with a `TokenLimiter`.

**The analyst summary** is built by code: the reason for the transfer, what the agent understood and how confident it was, the employee's last request, the ticket with its status and due date, and any pending draft. It costs nothing extra, and there is no risk of hallucination in the text the analyst reads.

---

## Model choice

**Google Gemini 3.1 Flash-Lite on the free tier** (`LLM_MODEL=google/gemini-3.1-flash-lite`), through Mastra's model router, with `thinkingLevel: minimal`.

- Zero cost (a personal requirement for a hiring-process project), with good support for tool calling, structured output and Portuguese.
- Why Flash-Lite and not Flash: on the free tier `gemini-3.5-flash` is limited to 20 requests **per day**, while Flash-Lite allows 15 **per minute**, the only option that works for demos and for running the evals. With the rules in code and the model only interpreting and writing, the smaller model passed 100% of the assertions (see below).
- The model's reasoning is set to `minimal`: interpretation went from about 12 s to about 2 s with no loss in the evals.
- Configurable through an environment variable; nothing in the core changes. To run fully locally: `LLM_MODEL=ollama/qwen3:8b` (uses Ollama's OpenAI-compatible endpoint).
- Cost per conversation: buttons and confirmations don't call the model. A typical text turn makes 2 calls (a short interpretation plus a reply with tools), with context limited to the last 8 messages and the structured state. Tokens and latency for each turn are stored in the trace and shown in the console.

---

## How decision quality was ensured

1. **Domain and use case tests** (Vitest, 101 tests): SLA across weekends and outside business hours, the priority table, duplicates, reopening, the state machine, policy, guardrails, and the full turn with scripted Interpreter/Responder. Each test cites its requirement (`REQ-OPEN-05: não cria chamado sem confirmação`).
2. **Integration tests** against a real Postgres: repositories, help center search, the tickets service (ownership, idempotency, reopen window, unavailability) and the HTTP client (retry with backoff, the same Idempotency-Key on every attempt).
3. **Evals with the real LLM** (`pnpm eval`): 17 scenarios with assertions on intent, route, tools called, blocks shown, state and calls to the service. **Critical** assertions (privacy, never creating without confirmation, guardrails) fail the process. The report shows the pass rate and tokens per scenario.

   They drove the improvement cycle (gemini-3.1-flash-lite, one run per round):

   | Round | Assertions | Critical failures | What changed afterwards |
   |---|---|---|---|
   | 1 | 38/50 (76%) | 2 | The model took "Só eu, tenho reunião às 14h" ("Just me, I have a meeting at 2pm") as a confirmation and **created the ticket**; "I didn't understand" at 95% confidence did not trigger a transfer. Fixed **in code**: a text confirmation requires an explicit approval phrase (otherwise it becomes a draft edit), and the `unclear` intent counts as low confidence. |
   | 2 | 46/50 (92%) | 1 | A duplicate was missed when the model chose a different category, and the model announced actions without calling the tool. The cross-category threshold was adjusted, and the Responder now receives the already-extracted data and the expected next action for each intent. |
   | 3 | **50/50 (100%)** | **0** | About 3.8k tokens per scenario. |

   Because they are non-deterministic, evals measure a trend, not a guarantee. The rules that must never fail (confirmation, privacy, priority, deadlines) live in code and have their own unit tests.

   To run them: `pnpm eval` (`EVAL_DELAY_MS`, 4000 by default, spaces out the calls to stay within the per-minute limit; use 8000 with Flash-Lite).
4. **A stored trace** for every turn: any wrong decision can be inspected later in the chat or in the console.

---

## Main trade-offs

- **Two LLM calls per text turn** (interpret, then reply) instead of one. It adds a little latency, but it produces a structured intent and confidence that the policy can act on in code, and that is what makes the trace reliable.
- **Full-text search instead of embeddings:** 8 articles don't justify vectors. Full-text search is free, deterministic and explainable. With a large knowledge base, I would swap the `KnowledgeBase` adapter for hybrid search.
- **Polling for human messages** instead of WebSockets: simple and enough for a prototype's volume.
- **Duplicate detection by term similarity:** transparent (the score goes into the trace), but it can miss very different descriptions of the same problem. The agent always shows the similar ticket and lets the employee decide.
- **Any password works at login**, as the PRD specifies; the session is a JWT in an `httpOnly` cookie.

## What I would do with more time

- Run and tune the evals on more models, and extend the scenarios with real anonymized conversations.
- Real-time notifications (SSE/WebSocket) for the console and the chat, plus a typing indicator.
- An analyst queue with automatic assignment, an SLA for transferred conversations and metrics in the console (resolved without the queue, transfer reasons).
- Hybrid search in the help center, and suggested new articles based on recurring tickets.
- End-to-end tests with Playwright covering the flows of all 5 screens.
- Deployment (Railway/Fly with managed Postgres), distributed rate limiting and a persisted LLM budget.
