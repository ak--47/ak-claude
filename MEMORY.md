# MEMORY

Running log of shipped work and decisions. Newest first. An entry is an
index, not a record: date, what shipped or was decided, and a link to
the file that carries the detail. Capped at 5,000 words; see the Memory
section in [AGENTS.md](AGENTS.md).

## decisions

- 2026-12-18 — `MEMORY.md` is read on demand, not at session start. `scripts/check-memory-cap.mjs` enforces the cap from `npm run typecheck`, because `npm test` makes paid API calls.

## shipped

- 2026-12-18 — `MEMORY.md` bootstrapped. AGENTS.md: `cli.js` and `seed-format.test.js` added to the docs, test list replaced by a pointer to `tests/`.
