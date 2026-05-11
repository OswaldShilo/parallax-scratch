# Parallax.ai — Task Board

---

## Phase 1 — Unified API (Foundation)

Goal: A working Go API that accepts chat requests, validates keys, routes to a provider, and logs usage.

---

### TASK-001 — Project Scaffold

**Priority:** P0
**Status:** TODO

Steps:
- Init Go module (`go mod init parallax`)
- Add Fiber, pgx, Redis client, godotenv
- Set up `cmd/api/main.go` entry point
- Set up `pkg/config/` for env loading
- Set up `pkg/logger/` with structured logging (zerolog or slog)
- Add `docker-compose.yml` with postgres + redis
- Add `.env.example`

Acceptance criteria:
- `go run ./cmd/api` starts without error
- Fiber returns 200 on `GET /health`
- Config loads from env

---

### TASK-002 — Database Setup

**Priority:** P0
**Status:** TODO

Steps:
- Write migration 001: create `users`, `api_keys`, `models`, `usage_logs`, `battle_votes`, `model_elo` tables
- Use `golang-migrate` or raw SQL migrations
- Seed `models` table with initial model list (llama-3, mixtral, claude-3-haiku, gpt-4o-mini)
- Set up `sqlc.yaml` and write initial `.sql` query files
- Generate Go code via `sqlc generate`

Acceptance criteria:
- Migrations run cleanly on fresh Postgres
- `sqlc generate` produces correct Go types
- Models table is seeded

---

### TASK-003 — API Key Middleware

**Priority:** P0
**Status:** TODO

Steps:
- Write `internal/gateway/middleware/auth.go`
- Extract `Authorization: Bearer <key>` header
- SHA-256 hash the key
- Look up `key_hash` in `api_keys` table
- Reject with 401 if not found or revoked
- Attach `api_key_id` and `user_id` to Fiber context

Acceptance criteria:
- Valid key passes through
- Invalid/missing key returns `401 Unauthorized`
- Revoked key returns `401 Unauthorized`

---

### TASK-004 — Rate Limiting Middleware

**Priority:** P0
**Status:** TODO

Steps:
- Write `internal/gateway/middleware/ratelimit.go`
- Use Redis to implement sliding window counter per `api_key_id`
- Read limit from env (`RATE_LIMIT_RPM`)
- Return `429 Too Many Requests` with `Retry-After` header when exceeded

Acceptance criteria:
- 60 requests/minute allowed per key (configurable)
- 61st request in same minute returns 429
- Counter resets correctly after window

---

### TASK-005 — Provider Interface

**Priority:** P0
**Status:** TODO

Steps:
- Define `internal/providers/interface.go` with `Provider` interface
- Methods: `Complete(ctx, req) (stream, error)` and `Models() []string`
- Implement `internal/providers/groq.go` (start here — fast and free)
- Support streaming response (SSE passthrough)
- Handle provider errors and map to standard error types

Acceptance criteria:
- Groq provider sends a real streamed response
- Provider errors return structured error with provider name
- Interface allows adding new providers without changing caller code

---

### TASK-006 — Routing Engine (Explicit)

**Priority:** P0
**Status:** TODO

Steps:
- Write `internal/routing/router.go`
- Accept model name from request body
- Look up model in `models` table → get provider
- Instantiate correct provider and call `Complete()`
- Return response to gateway handler

Acceptance criteria:
- `"model": "llama-3"` routes to Groq
- Unknown model returns `400 Bad Request` with message
- Provider errors bubble up correctly

---

### TASK-007 — Chat Completions Endpoint

**Priority:** P0
**Status:** TODO

Steps:
- Write `internal/gateway/chat.go`
- Handle `POST /v1/chat/completions`
- Parse request body (model, messages, stream flag)
- Call Routing Engine
- Stream back SSE if `stream: true`, else return full JSON
- Match OpenAI response shape

Acceptance criteria:
- `curl` request with valid key and model returns streamed response
- Non-streaming returns valid JSON matching OpenAI format
- Invalid body returns 400 with clear error

---

### TASK-008 — Metering Layer

**Priority:** P0
**Status:** TODO

Steps:
- Write `internal/metering/meter.go`
- Count input tokens (estimate by character count or use provider's reported usage)
- Count output tokens from stream
- Write `internal/metering/cost.go` — calculate cost using model's per-token rates from DB
- After each request, insert record into `usage_logs` asynchronously (goroutine)

Acceptance criteria:
- Every completed request creates a usage_log row
- Token counts are within 10% accuracy
- Cost field is populated correctly per model pricing

---

### TASK-009 — Models Endpoint

**Priority:** P1
**Status:** TODO

Steps:
- Write handler for `GET /v1/models`
- Query `models` table where `active = true`
- Return list in OpenAI-compatible format

Acceptance criteria:
- Returns JSON array of active models
- Each model has `id`, `name`, `provider`, `context_length`

---

### TASK-010 — Usage Endpoint

**Priority:** P1
**Status:** TODO

Steps:
- Write handler for `GET /v1/usage`
- Require auth middleware
- Query `usage_logs` for the authenticated `api_key_id`
- Support optional `?from=` and `?to=` date filters
- Return total tokens, total cost, request count

Acceptance criteria:
- Returns correct aggregated usage for the API key
- Date filter works correctly
- Returns 0s for a key with no usage

---

## Phase 2 — Chat Interface

Goal: A working UI for direct chat with model selection.

---

### TASK-011 — Frontend Project Setup

**Priority:** P1
**Status:** TODO

Steps:
- Set up Next.js or Vite + React project
- Configure Tailwind CSS
- Create layout: sidebar (model selector) + main chat area
- Connect to `/v1/chat/completions` API

---

### TASK-012 — Streaming Chat UI

**Priority:** P1
**Status:** TODO

Steps:
- Implement SSE client in frontend
- Render tokens as they stream in
- Show loading state while waiting for first token
- Handle errors gracefully

---

### TASK-013 — Model Selector

**Priority:** P1
**Status:** TODO

Steps:
- Fetch `/v1/models` on load
- Display model picker in sidebar or dropdown
- Persist selected model in local state
- Send selected model in chat requests

---

### TASK-014 — Conversation History

**Priority:** P1
**Status:** TODO

Steps:
- Store conversation history in frontend state
- Send full history as `messages` array on each request
- Allow clearing conversation
- (Optional later): persist to DB per user session

---

## Phase 3 — Side-by-Side Compare Mode

Goal: Same prompt sent to two models, responses shown in parallel.

---

### TASK-015 — Compare Mode UI

**Priority:** P2
**Status:** TODO

Steps:
- Add "Compare" mode toggle to UI
- Allow user to select two models
- Split layout: two columns, one per model
- Send same prompt to both models simultaneously (parallel fetch)
- Stream both responses independently

---

### TASK-016 — Backend: Parallel Request Support

**Priority:** P2
**Status:** TODO

Steps:
- Add `POST /v1/compare` endpoint (or handle in frontend with two parallel `/v1/chat/completions` calls)
- Recommend: handle in frontend with two parallel API calls
- Ensure rate limiter counts each call independently

---

## Phase 4 — Battle Mode

Goal: Anonymous side-by-side responses with user voting and ELO rankings.

---

### TASK-017 — Battle Endpoint

**Priority:** P2
**Status:** TODO

Steps:
- Add `POST /v1/battle/start` — randomly selects two models, returns blind responses
- Do not reveal model names in response
- Store battle in DB with both model IDs and prompt

---

### TASK-018 — Vote Endpoint

**Priority:** P2
**Status:** TODO

Steps:
- Add `POST /v1/battle/vote`
- Accept `battle_id` and `winner` (A, B, or tie)
- Write to `battle_votes` table
- Trigger ELO update asynchronously

---

### TASK-019 — ELO Engine

**Priority:** P2
**Status:** TODO

Steps:
- Write `internal/evaluation/elo.go`
- Implement standard ELO formula (K=32)
- Update `model_elo` table after each vote
- Handle ties correctly (split points)

Acceptance criteria:
- ELO scores update correctly after a win/loss/tie
- Total battles counter increments
- Concurrent votes do not corrupt scores (use DB transaction)

---

### TASK-020 — Rankings Endpoint

**Priority:** P2
**Status:** TODO

Steps:
- Add `GET /v1/rankings`
- Return all models sorted by `elo_score` descending
- Include `total_battles`, `elo_score`, model metadata

---

### TASK-021 — Battle Mode UI

**Priority:** P2
**Status:** TODO

Steps:
- Add "Battle" tab to UI
- Blind comparison layout: Model A vs Model B (names hidden)
- Vote buttons: A is better / B is better / Tie
- Reveal model names after vote
- Show running ELO leaderboard

---

## Phase 5 — Intelligent Routing (Future)

Goal: Parallax automatically selects the best model per request.

---

### TASK-022 — Task Classifier

**Priority:** P3
**Status:** TODO

Steps:
- Classify incoming prompts into task types (coding, math, writing, reasoning, general)
- Use lightweight model or heuristic rules
- Store task type in usage_logs

---

### TASK-023 — Smart Routing Strategy

**Priority:** P3
**Status:** TODO

Steps:
- Extend routing engine with strategy: `best_for_task`
- Look up top-ranked model per task type from ELO data
- Route automatically without user specifying model

---

### TASK-024 — Multi-Model Consensus

**Priority:** P3
**Status:** TODO

Steps:
- Send prompt to N models in parallel
- Aggregate responses using similarity scoring
- Return consensus response + confidence score

---

## Cross-Cutting Tasks

### TASK-025 — Error Handling Standard

**Priority:** P0
**Status:** TODO

Define and implement standard error response format:
```json
{
  "error": {
    "code": "invalid_api_key",
    "message": "The API key provided is invalid.",
    "status": 401
  }
}
```

---

### TASK-026 — Structured Logging

**Priority:** P0
**Status:** TODO

- All requests logged with: method, path, status, latency, api_key_id, model
- All provider calls logged with: provider, model, latency, token counts
- Use zerolog or slog with JSON output

---

### TASK-027 — Add Second Provider

**Priority:** P1
**Status:** TODO

- Implement `internal/providers/openrouter.go`
- Add OpenRouter models to seed data
- Test routing to OpenRouter

---

### TASK-028 — API Key Management (User-Facing)

**Priority:** P1
**Status:** TODO

- `POST /v1/keys` — create new API key
- `GET /v1/keys` — list keys for authenticated user
- `DELETE /v1/keys/:id` — revoke key

---

## Task Summary

| Phase | Tasks | Priority |
|---|---|---|
| Phase 1 — API | TASK-001 to TASK-010 | P0/P1 |
| Phase 2 — Chat UI | TASK-011 to TASK-014 | P1 |
| Phase 3 — Compare | TASK-015 to TASK-016 | P2 |
| Phase 4 — Battle + ELO | TASK-017 to TASK-021 | P2 |
| Phase 5 — Smart Routing | TASK-022 to TASK-024 | P3 |
| Cross-cutting | TASK-025 to TASK-028 | P0/P1 |