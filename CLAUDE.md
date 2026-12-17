# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this project is

VibeMail Engine is a data liberation sync engine. It extracts a user's Gmail data through OAuth into Supabase and exposes it through a REST API under the `/api/v1` base path. It is deployed as Vercel serverless functions.

- `CONTRACT.md` is binding: endpoints, error codes, the data model and the interfaces are defined there. If the code and the contract disagree, the code is wrong until the contract is changed in a reviewed pull request.
- `BUILD_SEQUENCE.md` lists seven atomic units, built strictly in order. A unit isn't started until the previous one meets its "Verified when" check.

## Stack

- **Node.js:** the latest LTS release, currently Node 26.
- **TypeScript:** `strict: true`, **pinned to 6.x (`~6.0.3`)**. TypeScript 7 breaks ts-jest (peer `typescript <7`), ts-node and Vercel's TypeScript builder. Don't upgrade it, and don't install with `--force` / `--legacy-peer-deps`.
- **Gmail:** `googleapis`, using its OAuth2 client.
- **Storage:** Supabase through `@supabase/supabase-js`.
- **Tests:** Jest with ts-jest, and Supertest against the Express app.
- **Hosting:** Vercel serverless functions. `vercel dev` runs the local preview.

## Two-session architecture

The work is split between two sessions, and each one owns its own folders:

| Session | Branch | Owns |
|---|---|---|
| **Server logic** | `main` | `src/`, `api/` |
| **Schema** | `schema` | `supabase/migrations/`, `types/` |

Neither session edits the other session's folders. If the schema needs a server change, the server logic session makes it on `main`, after `CONTRACT.md` is updated.

## Sequencing rules

- The schema session's branch can't be merged until the server logic tests pass: `npm test` must exit 0 on `main`.
- Server logic ships first and the schema follows it. The schema never drives the server logic.
- The integration suite (build unit 7) runs against a live Supabase instance after the schema is merged, with zero skipped tests.

## Never

- Never use the TypeScript `any` type. Use `unknown` and narrow it, or write a real type.
- Never poll the Gmail API for new messages. New mail arrives through Pub/Sub push webhooks.
- Never store OAuth tokens in plaintext. Encrypt them at rest with AES-256-GCM.
- Never call the Gmail API without the `googleapis` OAuth2 client. It handles token refresh automatically, and its `tokens` listener saves refreshed tokens.
- Never write to `src/` or `api/` from the schema session.
- Never merge the schema branch before `npm test` exits 0.
- Never hardcode credentials. Read them from the environment variables in `CONTRACT.md` §2.4.

## Coding conventions

- **Errors:** every error response uses the `CONTRACT.md` error envelope: `{ error: { code, message, details? } }`. Throw typed errors (`GmailError`, `StorageError`), and let the single Express error middleware map them to codes.
- **Pagination:** every list endpoint uses cursor-based pagination. A request takes an opaque cursor (`pageToken`) and the response returns the next one (`nextPageToken`, or `null` on the last page). Never use offsets or page numbers.
- **Base path:** every client-facing endpoint lives under `/api/v1` (`CONTRACT.md` §2.0).
  - The **Pub/Sub webhook is the exception.** It lives at `/webhook/gmail`, not under `/api/v1`.
- **Auth:** JWT Bearer authentication (`Authorization: Bearer <jwt>`) on every endpoint except the OAuth callback.
  - The OAuth start redirect is also open, because it starts the login.
  - `/webhook/gmail` authenticates with Pub/Sub's OIDC push token instead of the app's JWT.

## Commands

Until `package.json` defines scripts, run the tools directly:

```bash
npx tsc --noEmit                      # type-check
npm test                              # full mocked suite; must exit 0
npx jest path/to/file.test.ts         # one test file
npx jest -t "name of test"            # one test by name
npx vercel dev                        # local preview of all endpoints
```

## Architecture

- **Provider abstraction.** Route and service logic depend only on `MailProvider`, `MessageRepository` and `AccountRepository` (`CONTRACT.md` §5). The real implementations wrap `googleapis` and Supabase. The unit and route tests use in-memory fakes and make no network calls.
- **Entry points.** `src/app.ts` builds and exports the Express app and never calls `listen()`. Files in `api/` re-export it for Vercel. Tests import `src/app.ts` directly.
- **How messages get written.** Every write is an upsert on `(user_id, gmail_id)`, from one of three paths:
  1. The OAuth callback's initial sync: 50 messages, and it records `accounts.history_id`.
  2. The message list endpoint: a live Gmail fetch that saves what it returns.
  3. `/webhook/gmail`: a Pub/Sub delta fetched with `history.list`. The stored `history_id` moves forward only once all writes succeed.

  All three paths share one parser from the Gmail `format=full` response to the stored row, including the `body_text` decoding rule.
- **Watch renewal.** A Vercel Cron job re-calls `users.watch` before the 7-day expiry.
