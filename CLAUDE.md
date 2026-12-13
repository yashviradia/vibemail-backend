# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Source of truth

- `CONTRACT.md` is binding. If the code and the contract disagree, the code is wrong until the contract is changed in a reviewed pull request. Read the relevant section before touching an endpoint, the data model or an interface.
- `BUILD_SEQUENCE.md` lists seven atomic units, built strictly in order. A unit isn't started until the previous one meets its "Verified when" check. Find out which unit is in progress before adding code that belongs to a later unit.

So far the repo holds only these two documents. Code and `package.json` will arrive unit by unit.

## Stack and tooling

- TypeScript (`strict: true`) on Node.js, with Express for routing, served through Vercel function entry points. Supabase (Postgres) handles storage, and `googleapis` provides Gmail access.
- **TypeScript is pinned to 6.x (`~6.0.3`).** TypeScript 7 breaks ts-jest (peer `typescript <7`), and ts-node and Vercel's TypeScript builder also depend on the TypeScript 6 compiler. Don't upgrade TypeScript or install with `--force` / `--legacy-peer-deps`.
- Tests use Jest with ts-jest, plus Supertest against the Express app.

Until `package.json` defines scripts, run the tools directly:

```bash
npx tsc --noEmit                      # type-check (a CI gate)
npx jest                              # mocked unit + route suite
npx jest path/to/file.test.ts         # one test file
npx jest -t "name of test"            # one test by name
npx vercel dev                        # local preview of all endpoints
```

Lint must also pass with zero errors in CI; the linter isn't set up yet.

## Architecture (from CONTRACT.md)

- **Provider abstraction (§5).** Route and service logic depend only on `MailProvider`, `MessageRepository` and `AccountRepository`.
  - The real implementations wrap `googleapis` and Supabase.
  - The unit and route tests use in-memory fakes and make **no network calls**.
  - Implementations throw typed errors (`GmailError`, `StorageError`), and one Express error middleware maps them to the error codes and envelope in §2.2–2.3.
- **Entry points (§2.5).** `src/app.ts` builds and exports the Express app and never calls `listen()`. Files in `api/` re-export it for Vercel, and `vercel.json` rewrites the public paths so clients see no `/api` prefix. Tests import `src/app.ts` directly.
- **Token persistence listener (§5.2).** Every Gmail call goes through an OAuth2 client built from stored tokens, with a `tokens` listener that saves refreshed tokens. It saves `refresh_token` only when Google sends one, so a refresh never overwrites a valid token with `undefined`. Tokens are encrypted at rest with AES-256-GCM.
- **Data flow into `messages`.** Every write is an upsert on `(user_id, gmail_id)`, coming from one of three paths:
  1. The OAuth callback's initial sync: 50 messages, and it records `accounts.history_id`.
  2. `GET /messages`: a live Gmail fetch that saves what it returns.
  3. `POST /webhooks/gmail`: a Pub/Sub delta fetched with `history.list`, after which the stored `history_id` moves forward only once all writes succeed.

  All three paths share one parser from the Gmail `format=full` response to the §4.1 row, including the `body_text` decoding rule.
- **Watch renewal.** `GET /cron/renew-watch` (Vercel Cron) re-calls `users.watch` before the 7-day expiry.
- **Auth.** The app issues its own HS256 JWT after the OAuth callback. The webhook authenticates with Pub/Sub's OIDC token, and the cron endpoint with `CRON_SECRET`. Required env vars are listed in §2.4.

## Schema sequencing rule (§6)

Server logic ships, and its tests pass, before the schema is reviewed or merged.
- **Phase A (units 1–6):** nothing merged to `main` contains SQL or migration files. A draft migration lives only on the `schema/draft` branch and is applied to a dev Supabase project for checking units 2–3.
- **Phase B:** the migration pull request (`supabase/migrations/*`) opens only after units 1–6 are on `main` with green CI. If review needs a schema change, `CONTRACT.md` and the server code change first.
- **Phase C (unit 7):** the integration suite runs against a live Supabase instance with zero skipped tests (no `.skip`, `.todo`, `xit` or conditional skips).
