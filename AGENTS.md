# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Module Overview

**ak-claude** (v0.3.0) is a modular wrapper around Anthropic's `@anthropic-ai/sdk`. It provides 7 class exports for different AI interaction patterns (6 extending a shared `BaseClaude` base class) plus a standalone `AgentQuery` class that wraps the Claude Agent SDK.

## Architecture

### File Structure

```
ak-claude/
  index.js              <- Package entry point: re-exports all classes + helpers
  base.js               <- BaseClaude class (shared logic for all classes)
  transformer.js        <- Transformer class (JSON transformation, few-shot)
  chat.js               <- Chat class (multi-turn text conversation)
  message.js            <- Message class (stateless one-off messages)
  tool-agent.js         <- ToolAgent class (agent with user-provided tools)
  code-agent.js         <- CodeAgent class (agent that writes and executes code)
  rag-agent.js          <- RagAgent class (document Q&A via local files, media files, and in-memory data)
  agent-query.js        <- AgentQuery class (autonomous agent via Claude Agent SDK)
  json-helpers.js       <- Pure functions: extractJSON, attemptJSONRecovery, isJSON, isJSONStr
  logger.js             <- Pino-based logging with configurable levels
  types.d.ts            <- TypeScript definitions for all classes and interfaces
  index.cjs             <- Auto-generated CJS bundle via esbuild
  cli.js                <- Dev CLI: streams a Message response to stdout (not published)
  tests/                <- Jest suites, one per class plus offline suites (see Testing Strategy)
```

### Class Hierarchy

All classes except `AgentQuery` extend `BaseClaude` which provides: auth, client init via `@anthropic-ai/sdk`, manual message history management, thinking config, log levels, token estimation via `countTokens()`, cost tracking, usage reporting, `seed()`, web search tool, prompt caching (`cacheSystemPrompt`), and SDK-level 429 retry (`maxRetries`).

`AgentQuery` is standalone — it wraps `@anthropic-ai/claude-agent-sdk`'s `query()` function with its own auth, session, and execution model.

| Class | Base | Primary Method | Description |
|-------|------|---------------|-------------|
| `Transformer` | `BaseClaude` | `send(payload)` | JSON transformation with few-shot, validation, retry |
| `Chat` | `BaseClaude` | `send(message)` | Multi-turn text conversation with history |
| `Message` | `BaseClaude` | `send(payload)` | Stateless one-off messages via `messages.create()` |
| `ToolAgent` | `BaseClaude` | `chat(message)` / `stream(message)` | Agent with user-provided tools |
| `CodeAgent` | `BaseClaude` | `chat(message)` / `stream(message)` | Agent that writes and executes JavaScript |
| `RagAgent` | `BaseClaude` | `chat(message)` / `stream(message)` | Document Q&A via local files, media, and in-memory data |
| `AgentQuery` | *(standalone)* | `run(prompt)` / `resume(sessionId, prompt)` | Autonomous agent via Claude Agent SDK |

### Key Design Decisions

- **Dual auth: API key or Vertex AI** — `vertexai: true` uses `@anthropic-ai/vertex-sdk` + Application Default Credentials (no API key needed). Optional `vertexProjectId` / `vertexRegion` from constructor or `GOOGLE_CLOUD_PROJECT` / `GOOGLE_CLOUD_LOCATION` env vars. Client is created lazily via `_ensureClient()` on first API call. Direct API key auth is also supported via `apiKey` option or `ANTHROPIC_API_KEY` / `CLAUDE_API_KEY` env vars. **Vertex AI limitation:** Vertex AI doesn't allow both `temperature` and `topP` to be specified together; when using Vertex AI, the module automatically uses only `temperature` if both are set
- **Manual history management** — Claude's Messages API is stateless; `BaseClaude` maintains `this.history[]` as a plain array and passes the full history on every `messages.create()` call (unlike Gemini's SDK which has built-in chat sessions)
- **Content blocks** — Claude responses use content block arrays (`[{ type: 'text', text: '...' }]`), not plain strings. `_extractText()` filters for `type: 'text'` blocks and joins them
- **`input_schema` aliasing** — ToolAgent accepts tools in Claude format (`input_schema`), Gemini format (`inputSchema`, `parametersJsonSchema`), and auto-maps them to Claude's `input_schema`
- **Web search tool** — `enableWebSearch` / `webSearchConfig` adds Claude's server-managed `web_search_20250305` tool, merged with any user-provided tools via `_buildTools()`
- **`cacheSystemPrompt`** — When true, wraps the system prompt in `[{ type: 'text', text: ..., cache_control: { type: 'ephemeral' } }]` for Anthropic's prompt caching
- **SDK-level retry** — 429 rate-limit retry is handled natively by the `@anthropic-ai/sdk` client via `maxRetries` (default: 5), not custom retry logic
- **`toolChoice`** — Supports Claude's tool choice types: `auto`, `any`, `tool` (with `name`), `none`, plus `disableParallelToolUse` flag
- **Citations** — RagAgent supports Claude's native citations feature via `enableCitations`, which wraps documents in `{ type: 'document', citations: { enabled: true } }` content blocks
- **Native structured output** — Message class supports `responseSchema` which uses Claude's `output_config.format.json_schema` for guaranteed valid JSON, with fallback to system prompt hacking via `responseFormat: 'json'`
- **Extended thinking** — current API is `thinking: { type: 'adaptive' }` + `output_config: { effort }`, driven by the `effort` option (`low`/`medium`/`high`/`xhigh`/`max`). The legacy `thinking: { type: 'enabled', budget_tokens: N }` shape is translated automatically on the Claude 5 family (which 400s on it) and passes through unchanged on 4.6 unless `adaptiveThinking: true`. `xhigh` clamps to `high` on the 4.6 family. When thinking is active, temperature/top_p/top_k are not sent
- **Claude 5 family param gating** — Fable 5, Mythos 5, Opus 5, Opus 4.8, Opus 4.7, and Sonnet 5 reject `temperature`/`top_p`/`top_k` with a 400. `CLAUDE5_FAMILY_REGEX` in [base.js](base.js) gates them off. **When adding a model id to `MODEL_PRICING`, check whether the regex also needs to match it** — a miss means silent 400s
- **Two shared param builders** — `_applySamplingParams(params, model)` and `_applyThinkingParams(params, model)` on `BaseClaude` are the ONLY places sampling/thinking params are constructed. Five call sites use them: `_sendMessage`, `_streamMessage`, `Message.send`, `Transformer._statelessSend`, `cli.js`. Do not inline a sixth. `_applyThinkingParams` **merges** into `params.output_config` — `Message` writes `output_config.format` there for native structured output, so order matters (format first, then the helpers)
- Default export is a namespace object: `{ Transformer, Chat, Message, ToolAgent, CodeAgent, RagAgent, AgentQuery }`

## Key Classes & APIs

### BaseClaude (`base.js`)
Shared foundation. Not typically instantiated directly.
- `init(force?)` — Validates connectivity; runs a tiny `messages.create()` health check only if `healthCheck: true`
- `seed(examples, opts?)` — Add example pairs to chat history for few-shot learning
- `getHistory(curated?)` / `clearHistory()` — Manage chat history. `curated: true` returns text-only simplified history
- `getLastUsage()` — Structured usage data after API calls (includes `cacheCreationTokens`, `cacheReadTokens`, and `estimatedCost` from MODEL_PRICING — `null` if unpriced). Reflects the instance's LAST call; unsafe under concurrent `send()`s — prefer the per-call `result.usage` (computed synchronously from that response via `_usageFromResponse()`)
- `resolvePricing(modelId, { at? })` / `computeCost(modelId, in, out, cacheWrite?, cacheRead?, { at?, cacheTtl? })` — pricing helpers; handle Vertex dated snapshots (`model@YYYYMMDD`), return `null` for unknown models (exported from index)
- `_resetUsage()` / `_accumulateUsage(response)` — **the only correct way to record usage.** Call `_resetUsage()` once at the top of any method making API calls, then `_accumulateUsage()` after EVERY round-trip. Assigning `_cumulativeUsage` from the final response reports one round of a multi-round turn; omitting it entirely in a `stream()` makes `getLastUsage()` return the *previous* call's numbers, because it prefers the cumulative whenever `attempts > 0`
- `estimate(payload)` / `estimateCost(payload)` — Token/cost estimation via `messages.countTokens()`
- `listModels()` — List all available models from the Anthropic API (direct API only, not Vertex AI)
- `getModel(modelId)` — Get detailed information about a specific model (direct API only, not Vertex AI)
- `clients` — Namespace exposing raw SDK clients: `clients.anthropic`, `clients.vertex`, `clients.raw` (for advanced use)
- `enableWebSearch` / `webSearchConfig` — Claude's server-managed web search tool (available on all classes)
- `cacheSystemPrompt` — Prompt caching via `cache_control: { type: 'ephemeral' }` (default: `false`)
- `maxRetries` — SDK-level retry for 429 errors (default: 5), handled by `@anthropic-ai/sdk` with exponential backoff
- `healthCheck` — opt-in API connectivity check during `init()` (default: `false`)
- `thinking` — Extended thinking configuration: `{ type: 'enabled', budget_tokens: N }`

### Transformer (`transformer.js`)
JSON transformation via few-shot learning. Extends BaseClaude.
- `send(payload, opts?, validatorFn?)` — Transform with validation + retry
- `rawSend(payload)` — Direct send, extract JSON
- `rebuild(payload, error)` — AI-powered error correction
- `seed(examples)` — Override with key mapping + file loading (`examplesFile`, `exampleData`)
- `clearHistory()` — Preserves seeded examples
- `reset()` — Full reset including examples
- `updateSystemPrompt(newPrompt)` — Change system prompt
- Supports `stateless` option in `send()` for one-off transforms without affecting history

### Chat (`chat.js`)
Multi-turn text conversation. Extends BaseClaude.
- `send(message, opts?)` -> `{ text, usage }`

### Message (`message.js`)
Stateless one-off messages. Uses `messages.create()` directly. Extends BaseClaude.
- `send(payload, opts?)` -> `{ text, data?, usage, validationErrors? }`
- Supports native structured output via `responseSchema` (uses `output_config.format.json_schema`) on the direct API
- On **Vertex AI**, `responseSchema` falls back to system-prompt injection (native `output_config` is org-policy-gated), then **validates the parsed object against the schema** and retries with error feedback (`validationRetries`, default 2). Invalid output returns `data: null` + `result.validationErrors` — never a schema-invalid object as success
- Supports fallback JSON mode via `responseFormat: 'json'` (system prompt hacking)
- `getHistory()`, `clearHistory()`, `seed()` are no-ops

### ToolAgent (`tool-agent.js`)
Agent with user-provided tools. Extends BaseClaude.
- `chat(message)` -> `{ text, toolCalls, usage }`
- `stream(message)` -> AsyncGenerator yielding `{ type, text?, toolName?, args?, result? }`
- `stop()` — Cancel the agent before the next tool execution round
- Constructor requires: `tools` (ToolDeclaration[]) + `toolExecutor` (async fn)
- Optional: `maxToolRounds`, `onToolCall`, `onBeforeExecution`, `toolChoice`, `disableParallelToolUse`, `parallelToolCalls`

### CodeAgent (`code-agent.js`)
Multi-tool coding agent. Extends BaseClaude.
- `chat(message)` -> `{ text, codeExecutions, toolCalls, usage }`
- `stream(message)` -> AsyncGenerator yielding `{ type: 'text'|'code'|'output'|'write'|'fix'|'bash'|'skill'|'done', ... }`
- `stop()` — Cancel the agent and kill any running child process via SIGTERM
- `dump()` — Returns all executed scripts/commands with tool name, filenames, and purposes
- `init()` loads skills, gathers codebase context, builds system prompt
- **6 tools**: `write_code` (output only), `execute_code` (run given code), `write_and_run_code` (autonomous), `fix_code` (structured fix, optional execute), `run_bash` (shell commands), `use_skill` (load skill by name)
- `use_skill` tool only present when `skills` option is set
- `onBeforeExecution(content, toolName)` — callback receives content + tool name (breaking change from `(code)`)
- `toolCalls` array in response tracks all tool invocations with `tool` discriminator; `codeExecutions` kept for backward compat
- Optional: `workingDirectory`, `maxRounds`, `timeout`, `onBeforeExecution`, `onCodeExecution`, `importantFiles`, `writeDir`, `keepArtifacts`, `comments`, `maxRetries`, `skills`, `tools`, `toolExecutor`
- `tools` + `toolExecutor` — add custom tools alongside the built-in 6; dispatched via `toolExecutor(toolName, args)` in the tool loop; stream emits `{ type: 'tool', toolName, args, result, error }`

### RagAgent (`rag-agent.js`)
Document Q&A agent with three context input types. Extends BaseClaude.
- `chat(message)` -> `{ text, citations?, usage }`
- `stream(message)` -> AsyncGenerator yielding `{ type: 'text'|'done', text?, fullText?, usage? }`
- `init()` reads local files from disk, encodes media as base64, serializes local data, seeds all into chat history
- `addLocalFiles(paths)` — Add local text files read from disk (triggers reinit)
- `addLocalData(entries)` — Add in-memory data entries (triggers reinit)
- `addMediaFiles(paths)` — Add media files: images/PDFs encoded as base64 (triggers reinit)
- `getContext()` — Returns metadata about all context sources: `{ localFiles, localData, mediaFiles }`
- `enableCitations` — Enables Claude's native citation feature on document content blocks

### AgentQuery (`agent-query.js`)
Autonomous agent via Claude Agent SDK. Does NOT extend BaseClaude.
- `run(prompt, opts?)` -> AsyncGenerator yielding messages (system, assistant, tool_progress, result)
- `resume(sessionId, prompt, opts?)` — Resume a previous session
- `lastSessionId` — Getter for the session ID from the last run
- Lazily imports `@anthropic-ai/claude-agent-sdk` (optional peer dependency)
- Options: `model`, `allowedTools`, `disallowedTools`, `cwd`, `maxTurns`, `maxBudgetUsd`, `systemPrompt`, `permissionMode`, `mcpServers`, `hooks`

## Publishing Checklist

- **When adding new `.js` files**, always add them to the `files` array in `package.json`. This controls what gets published to npm — missing entries cause `ERR_MODULE_NOT_FOUND` for consumers.

## Development Commands

```bash
npm test                   # Run all Jest tests
npm run build:cjs          # Build CommonJS version using esbuild
npm run release            # Version bump and publish to npm
npm run typecheck          # Verify TypeScript definitions
```

## Memory

**[MEMORY.md](MEMORY.md)** at the repo root is the running log of
shipped work and decisions. Newest first. Read it before you change
behavior that a past decision set, or when a task refers to earlier
work. Update it every time you ship: what shipped, what was decided,
what broke and how it was fixed. Open `memory-archive/` only when a
task needs history older than the live file.

**MEMORY.md is capped at 5,000 words, and an entry is an index, not a
record** — date, what shipped or was decided, and a link to the spec,
deliverable, or plan carrying the real detail. Every agent that reads
it pays for its size, so a long entry means something didn't get
written into the right file. When the file passes 5,000 words, sweep
it: promote anything durable out of the entries about to leave, then
move whole entries verbatim, oldest first, into
`memory-archive/YYYY-MM.md`. Archived entries are never edited or
rewritten — history moves, it doesn't get summarised.

`scripts/check-memory-cap.mjs` enforces the cap; it runs in `npm run typecheck` (`npm run check:memory` alone). `scripts/` is not in the `files` array and is not published.

## Configuration & Environment

### Environment Variables
- `ANTHROPIC_API_KEY` — Anthropic API key (primary, for direct API auth)
- `CLAUDE_API_KEY` — Anthropic API key (fallback)
- `GOOGLE_CLOUD_PROJECT` — GCP project ID (for Vertex AI auth)
- `GOOGLE_CLOUD_LOCATION` — GCP region (for Vertex AI auth, default: `global`). Precedence: `vertexRegion` option > this env var > `global`. Use `global`/`us`/`eu` for Claude 5-family models; specific regions (e.g. `us-east5`) only serve Sonnet 4.6 and earlier
- `NODE_ENV` — Environment (dev/test/prod affects log levels)
- `LOG_LEVEL` — Override log level (debug/info/warn/error)

### Authentication

```javascript
// Vertex AI via Application Default Credentials (recommended for GCP deployments)
new Transformer({ vertexai: true });

// Vertex AI with explicit project/region
new Transformer({ vertexai: true, vertexProjectId: 'my-project', vertexRegion: 'us-central1' });

// API key via constructor
new Transformer({ apiKey: 'your-key' });

// API key via environment variable (ANTHROPIC_API_KEY or CLAUDE_API_KEY)
new Transformer(); // auto-detects from env
```

## Module Exports

```javascript
// Named exports
import { Transformer, Chat, Message, ToolAgent, CodeAgent, RagAgent, AgentQuery, BaseClaude, log } from 'ak-claude';
import { extractJSON, attemptJSONRecovery, validateSchema } from 'ak-claude';
import { MODEL_PRICING, MODEL_PRICING_AS_OF, EFFORT_LEVELS, resolvePricing, computeCost, budgetTokensToEffort } from 'ak-claude';

// Default export (namespace object)
import AI from 'ak-claude';
new AI.Transformer({ ... });

// CommonJS
const { Transformer, Chat } = require('ak-claude');
```

## Raw SDK Client Access

All `ak-claude` classes expose the underlying SDK clients via the `clients` namespace for advanced use cases:

```javascript
import { Chat } from 'ak-claude';

const chat = new Chat({ apiKey: process.env.ANTHROPIC_API_KEY });
await chat.init();

// Access raw SDK clients
console.log(chat.clients.anthropic);  // @anthropic-ai/sdk client (or null if using Vertex)
console.log(chat.clients.vertex);     // @anthropic-ai/vertex-sdk client (or null if using direct API)
console.log(chat.clients.raw);        // Convenience pointer to whichever is active

// Use raw client for SDK features not yet wrapped by ak-claude
for await (const model of chat.clients.raw.beta.models.list()) {
  console.log(model.id, model.display_name);
}

// Access message batches API
const batch = await chat.clients.anthropic.messages.batches.create({
  requests: [
    { custom_id: 'req1', params: { model: 'claude-haiku-4-5-20251001', max_tokens: 1024, messages: [...] } },
    { custom_id: 'req2', params: { model: 'claude-haiku-4-5-20251001', max_tokens: 1024, messages: [...] } }
  ]
});

// Count tokens directly
const tokenCount = await chat.clients.raw.messages.countTokens({
  model: 'claude-sonnet-4-6',
  messages: chat.history
});
```

The `clients` namespace provides:
- `clients.anthropic` — Direct Anthropic API client (null when using Vertex AI)
- `clients.vertex` — Vertex AI client (null when using direct API)
- `clients.raw` — Convenience pointer to whichever client is active (never null)

Use this for:
- Accessing new SDK features before they're wrapped
- Beta APIs and experimental features
- Low-level operations (message batches, etc.)
- SDK-specific functionality

The original `client` property remains available for backward compatibility (`client === clients.raw`).

### Common Raw Client Use Cases

**Check which client is active:**
```javascript
const chat = new Chat({ vertexai: true });
await chat.init();
console.log('Using Anthropic:', chat.clients.anthropic !== null); // false
console.log('Using Vertex:', chat.clients.vertex !== null);       // true
console.log('Active client:', chat.clients.raw !== null);         // true
```

**Advanced streaming with SDK events:**
```javascript
const stream = chat.clients.raw.messages.stream({
  model: 'claude-sonnet-4-6',
  max_tokens: 1024,
  messages: [{ role: 'user', content: 'Write a story' }]
});

stream.on('text', (delta) => process.stdout.write(delta));
stream.on('message', (message) => console.log('Final:', message));
await stream.finalMessage();
```

**Access beta features not yet wrapped:**
```javascript
// Assuming a new beta feature exists
if (chat.clients.anthropic) {
  const betaResult = await chat.clients.anthropic.beta.someNewFeature();
}
```

## Model Discovery

All classes (except AgentQuery) inherit model discovery helpers from `BaseClaude`. These methods allow you to list and inspect available Claude models.

**Important:** Model discovery only works with direct Anthropic API authentication, NOT with Vertex AI. When using Vertex AI, these methods will throw an error.

### List Available Models

```javascript
import { Chat } from 'ak-claude';

const chat = new Chat({ apiKey: process.env.ANTHROPIC_API_KEY });

for await (const model of chat.listModels()) {
  console.log(model.id);          // "claude-sonnet-4-6"
  console.log(model.display_name); // "Claude 4.6 Sonnet"
  console.log(model.created_at);   // RFC 3339 datetime string
  console.log(model.type);         // "model"
}
```

### Get Model Details

```javascript
const modelInfo = await chat.getModel('claude-sonnet-4-6');
console.log(modelInfo);
/*
{
  id: "claude-sonnet-4-6",
  display_name: "Claude 4.6 Sonnet",
  created_at: "2025-05-14T00:00:00Z",
  type: "model"
}
*/
```

### Using Raw Client (Alternative)

You can also access the models API directly via the raw client:

```javascript
// List models
for await (const model of chat.clients.raw.beta.models.list()) {
  console.log(model.id, model.display_name);
}

// Get specific model
const info = await chat.clients.raw.beta.models.retrieve('claude-haiku-4-5-20251001');
```

### Common Patterns

**Find the newest model:**
```javascript
let newestModel = null;
let newestDate = new Date(0);

for await (const model of chat.listModels()) {
  const createdAt = new Date(model.created_at);
  if (createdAt > newestDate) {
    newestDate = createdAt;
    newestModel = model;
  }
}

console.log('Newest:', newestModel.id);
```

**Check if a model exists:**
```javascript
async function modelExists(chat, modelId) {
  try {
    await chat.getModel(modelId);
    return true;
  } catch (err) {
    return err.status !== 404;
  }
}

if (await modelExists(chat, 'claude-opus-4-6')) {
  console.log('Opus is available!');
}
```

## Testing Strategy

- **Two test tiers:** (1) live-API suites (`*.test.js`) use real Anthropic API calls — no mocks; (2) offline suites, safe to run anytime: `consumer-fixes.test.js` (mocked; stubs the client on the instance) for the 0.1.0 fix logic, `seed-format.test.js` (no API calls) for the `seed()` model-turn format, and `json-helpers.test.js` (pure functions)
- **Do NOT run tests during development** — they are slow (real API calls) and expensive. Use `npm run typecheck` and `npm run build:cjs` to verify changes.
- Test timeout: 30 seconds (AI calls take 5-15 seconds)
- Rate limiting (429 errors) can cause flaky failures — retry after waiting
- Test model: use `claude-haiku-4-5-20251001` for tests (cheapest, fastest)
- Test files: see `tests/` (one `<class>.test.js` per class, plus the offline suites above)

## Key Design Patterns

### Few-Shot Learning (Transformer)
Configurable key mappings: `promptKey` (default: 'PROMPT'), `answerKey` (default: 'ANSWER'), `contextKey` (default: 'CONTEXT'), `explanationKey` (default: 'EXPLANATION'). Supports `examplesFile` (path to JSON file) and `exampleData` (inline array) as fallback sources.

### Validation & Self-Healing (Transformer)
- Custom async validator functions that throw on failure
- Automatic retry with exponential backoff (`maxRetries`/`validationRetries`, `retryDelay`)
- AI-powered payload reconstruction via `rebuild()` — sends the bad payload + error message back to Claude for correction
- `_cumulativeUsage` tracks total tokens across all retry attempts

### Multi-Tool Code Agent (CodeAgent)
- **6 tools**: `write_code`, `execute_code`, `write_and_run_code`, `fix_code`, `run_bash`, `use_skill`
- `write_code` — model outputs code without executing (returned as text)
- `execute_code` — run given code (e.g., from a previous write_code call)
- `write_and_run_code` — autonomous: write fresh solution and execute in one step
- `fix_code` — structured fix with original/fixed/explanation; optional `execute: true` to run the fix
- `run_bash` — shell commands via `bash -c`; prefer for simple operations (ls, grep, git, npm)
- `use_skill` — load a skill by name (only present when `skills` option is set)
- `skills: ['./skills/pattern.md']` — paths to markdown skill files loaded during `init()`; skill names from YAML frontmatter or filename
- `onBeforeExecution(content, toolName)` — receives content string + tool name (BREAKING: was `(code)`)
- `toolCalls` array in response: each entry has `tool` discriminator + tool-specific fields
- `codeExecutions` kept for backward compat (filtered from toolCalls)
- Scripts written to `writeDir` (default: `{workingDirectory}/tmp`) as `.mjs` files
- `keepArtifacts: true` preserves scripts on disk; `false` (default) deletes after execution
- `importantFiles` — reads file contents into system prompt; supports partial path matching
- `dump()` returns `[{ fileName, purpose, script, filePath, tool }]` across all executions
- `stop()` kills running child processes via SIGTERM

### Document Q&A (RagAgent)
- Three context input types combined into a single seeded chat history during `init()`:
  - `localFiles` — read from disk as UTF-8 text, seeded as labeled text parts (`--- File: name ---`)
  - `localData` — in-memory objects serialized as JSON, seeded as labeled text parts (`--- Data: name ---`)
  - `mediaFiles` — images and PDFs encoded as base64, seeded as native `image`/`document` content blocks
- When `enableCitations: true`, documents are wrapped in `{ type: 'document', citations: { enabled: true } }` blocks for Claude's native citation feature
- `addLocalFiles()`, `addLocalData()`, `addMediaFiles()` each append and call `init(true)` to reinitialize
- No tool loops — simple send/stream pattern like Chat, but with document/data context

### Agent Stop API (ToolAgent + CodeAgent)
- `agent.stop()` — sets `_stopped` flag, breaks loop before next execution
- Can be called from `onBeforeExecution` or `onToolCall` callbacks
- CodeAgent also kills any running child process on stop

### Token Management
- `estimate()` — INPUT token counts before sending, via `messages.countTokens()` API
- `getLastUsage()` — actual consumption AFTER the call (includes `cacheCreationTokens`, `cacheReadTokens`)
- `estimateCost()` — cost estimate using `MODEL_PRICING` table in `base.js`
- MODEL_PRICING covers the Claude 5 family (fable/mythos/opus-5/sonnet-5/opus-4-8/opus-4-7), 4.6, 4.5, and Haiku 4.5 (plus dated variants). `MODEL_PRICING_AS_OF` records when the table was last verified
- **`null` cost means UNKNOWN, not free.** `resolvePricing()` / `usage.estimatedCost` return `null` for unpriced models
- Sonnet 5 bills at a flat $2/$10 per M. The launch rate was announced as introductory through 2026-08-31, but Anthropic made it permanent and cancelled the rise to $3/$15 — do NOT re-add an `intro` block for it. The `intro: { input, output, until }` mechanism itself is retained (no model uses it today); `resolvePricing(id, { at })` / `computeCost(..., { at })` accept an explicit date
- Anthropic **excludes** cache tokens from `input_tokens` — they are billed on top (write 1.25× input at 5m TTL, **2× at 1h** via `cacheTtl: '1h'`; read 0.1×). ak-gemini is the opposite (its `promptTokenCount` includes cached tokens and they are subtracted). Do not "unify" the two
- **Sonnet 5's tokenizer produces ~30% more tokens than Sonnet 4.6** for the same text. `estimate()` uses `countTokens()` and stays accurate; local character heuristics do not

### Web Search (BaseClaude)
- `enableWebSearch: true` + `webSearchConfig: {}` on any class constructor
- Uses Claude's server-managed tool: `type: 'web_search_20250305'`
- Web search tool merges with existing tools (ToolAgent/CodeAgent function declarations coexist) via `_buildTools()`
- Config options: `max_uses`, `allowed_domains`, `blocked_domains`

### Prompt Caching (BaseClaude)
- `cacheSystemPrompt: true` wraps system prompt in `cache_control: { type: 'ephemeral' }` block
- `cacheTtl: '1h'` adds `ttl: '1h'` to that block and switches the cost model to the 2× write multiplier (default `'5m'` = 1.25×)
- Cache token metrics available in `getLastUsage()`: `cacheCreationTokens`, `cacheReadTokens`
- No explicit cache CRUD (unlike Gemini) — Anthropic manages cache lifecycle server-side

### Autonomous Agent (AgentQuery)
- Wraps `@anthropic-ai/claude-agent-sdk`'s `query()` function
- Launches a full Claude Code agent process with built-in tools (Read, Write, Edit, Bash, Glob, Grep)
- Supports session resumption via `resume(sessionId, prompt)`
- Lazy-imports the Agent SDK — only needed when `AgentQuery` is actually used
- Options: `allowedTools`, `disallowedTools`, `maxTurns`, `maxBudgetUsd`, `permissionMode`, `mcpServers`, `hooks`
