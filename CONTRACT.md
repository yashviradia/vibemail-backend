# VibeMail Engine — Contract

This document is the binding contract for the VibeMail Engine backend. If code and this document disagree, the code is wrong until the contract is changed in a reviewed pull request. The build order is in [`BUILD_SEQUENCE.md`](./BUILD_SEQUENCE.md).

- **Stack:** TypeScript on Node.js. Express handles routing, served through Vercel serverless function entry points (§2.5). Supabase (Postgres) handles storage.
- **Gmail access:** Google OAuth 2.0 authorization-code flow, handled by this backend. Gmail push notifications arrive through Google Cloud Pub/Sub.
- **Scopes requested:** `openid`, `email`, `https://www.googleapis.com/auth/gmail.readonly`, `https://www.googleapis.com/auth/gmail.send`, `https://www.googleapis.com/auth/gmail.modify`.

---

## 1. Acceptance criteria

The project is **complete** when every item below is true on `main`. Each build unit's own check is in `BUILD_SEQUENCE.md`. These are the project-level criteria.

### 1.1 Endpoints
- [ ] `GET /api/v1/auth/google/callback` behaves exactly as specified in §3.2, including the initial sync.
- [ ] `GET /api/v1/messages` behaves exactly as specified in §3.3.
- [ ] `POST /api/v1/messages/send` behaves exactly as specified in §3.4.
- [ ] `POST /api/v1/messages/:id/read` behaves exactly as specified in §3.5.
- [ ] `POST /webhook/gmail` behaves exactly as specified in §3.6.
- [ ] Every error response uses the envelope in §2.2, and every endpoint returns only the error codes listed for it.
- [ ] All endpoints respond correctly under `vercel dev` (local preview).

### 1.2 Data
- [ ] A stored message carries every field in §4.1, filled from the source listed there.
- [ ] Every write of a message is an upsert on `(user_id, gmail_id)`, so repeated syncs, list calls and webhook deltas leave no duplicates.
- [ ] The initial sync stores the 50 most recent messages and records a `history_id` for the account.
- [ ] A webhook notification applies exactly the delta between the stored `history_id` and the notified one, then moves the stored `history_id` forward.
- [ ] Refresh and access tokens are encrypted at rest (AES-256-GCM with `TOKEN_ENCRYPTION_KEY`) and never appear in logs or responses.
- [ ] Token refresh goes through the token persistence listener (§5.2), so the stored tokens always match the ones the Google client is using.

### 1.3 Quality gates (all must pass in CI)
- [ ] `tsc --noEmit` passes with `strict: true`.
- [ ] Lint passes with zero errors.
- [ ] The unit and route test suite passes (Vitest or Jest, with Supertest against the Express app), with Gmail and Supabase replaced by in-memory fakes of the §5 interfaces and no network calls.
- [ ] **Every typed error case in §3 has at least one test** that asserts both the HTTP status and the `error.code`.
- [ ] Each endpoint has at least one happy-path test asserting the full response shape.
- [ ] The MIME builder has unit tests covering: plain send, cc/bcc, reply headers (`In-Reply-To`, `References`), non-ASCII subject (RFC 2047 encoding), and CR/LF injection rejection.
- [ ] The body decoder has unit tests covering: a single-part `text/plain` payload, nested `multipart/alternative`, a message with no `text/plain` part (`body_text = null`), and non-ASCII UTF-8.
- [ ] The history delta applier has unit tests covering `messagesAdded`, `messagesDeleted`, `labelsAdded`/`labelsRemoved` (including `UNREAD`), a stale notification (notified `historyId` ≤ stored), and the history-expired fallback.
- [ ] **The integration suite passes against a live Supabase instance with zero skipped tests** (`.skip`, `.todo`, conditional skips and `xit` are all forbidden in that suite).

### 1.4 Process
- [ ] The units in `BUILD_SEQUENCE.md` were built in order, each verified before the next began.
- [ ] The schema sequencing rule in §6 was followed.

### 1.5 Out of scope (not needed for "done")
Production deployment (local preview is enough), HTML bodies, attachments, multiple Gmail accounts per user, a refresh endpoint for the app's own JWT, and syncing more than the initial 50 messages in the background (older mail is reached through `GET /api/v1/messages` paging).

---

## 2. Conventions

### 2.0 Paths, pagination and polling
- **Base path:** every client-facing endpoint lives under `/api/v1`.
- **Exceptions:** the Pub/Sub webhook lives at `/webhook/gmail`, and the cron endpoint at `/cron/renew-watch`. Neither is under `/api/v1`, because neither is called by clients.
- `GOOGLE_REDIRECT_URI` must point to `/api/v1/auth/google/callback`.
- **Pagination:** every list endpoint is cursor-based. A request takes an opaque `pageToken` and the response returns `nextPageToken`, which is `null` on the last page. Offsets and page numbers are never used.
- **No polling:** the backend never polls Gmail for new messages. New mail arrives only through Pub/Sub push to `/webhook/gmail` (§3.6).

### 2.1 Authentication
- Every `/api/v1` endpoint requires `Authorization: Bearer <jwt>`, except the OAuth callback and the OAuth start redirect, which begins the login.
- The JWT is signed HS256 with `JWT_SECRET`. Claims: `sub` (VibeMail user UUID), `email` (the Gmail address), `iat`, `exp` (`iat` + 24h).
- The webhook is authenticated with Pub/Sub's OIDC push token instead (§3.6).
- The cron endpoint is authenticated with `Authorization: Bearer ${CRON_SECRET}` (§3.7).

### 2.2 Error envelope

Every non-2xx JSON response has this shape:

```ts
interface ApiError {
  error: {
    code: ErrorCode;
    message: string;                    // human-readable; not for program logic
    details?: Record<string, unknown>;  // e.g. field-level validation issues
  };
}
```

### 2.3 Error codes

| Code | HTTP | Meaning |
|---|---|---|
| `VALIDATION_ERROR` | 400 | Request failed schema validation. `details.issues` lists `{ path, message }`. |
| `UNAUTHENTICATED` | 401 | Missing, malformed, expired, or badly signed JWT or cron secret. |
| `GMAIL_TOKEN_REVOKED` | 401 | The stored refresh token was rejected by Google (`invalid_grant`), or no account row exists for the user. The client must restart OAuth. |
| `GMAIL_INSUFFICIENT_SCOPE` | 403 | Google returned 403 `insufficientPermissions`. |
| `MESSAGE_NOT_FOUND` | 404 | Gmail returned 404 for the message id. |
| `REPLY_TARGET_NOT_FOUND` | 404 | `inReplyToMessageId` doesn't exist in the user's mailbox. |
| `REPLY_THREAD_MISMATCH` | 409 | `threadId` and `inReplyToMessageId` were both given but the target message is in a different thread. |
| `PAYLOAD_TOO_LARGE` | 413 | The encoded outgoing message exceeds 25 MB. |
| `GMAIL_RATE_LIMITED` | 429 | Google returned 429, or 403 with reason `rateLimitExceeded` / `userRateLimitExceeded`. The `Retry-After` header is passed on when Google sends it. |
| `STORAGE_ERROR` | 500 | A Supabase read or write failed. |
| `INTERNAL_ERROR` | 500 | Any unhandled error. The message must not leak internals. |
| `GMAIL_UPSTREAM_ERROR` | 502 | Google returned 5xx, an unexpected 4xx, or the network call failed or timed out (10s). |

OAuth-only codes are listed in §3.2 and webhook-only codes in §3.6.

```ts
type ErrorCode =
  | 'VALIDATION_ERROR' | 'UNAUTHENTICATED' | 'GMAIL_TOKEN_REVOKED'
  | 'GMAIL_INSUFFICIENT_SCOPE' | 'MESSAGE_NOT_FOUND' | 'REPLY_TARGET_NOT_FOUND'
  | 'REPLY_THREAD_MISMATCH' | 'PAYLOAD_TOO_LARGE' | 'GMAIL_RATE_LIMITED'
  | 'STORAGE_ERROR' | 'INTERNAL_ERROR' | 'GMAIL_UPSTREAM_ERROR'
  | 'OAUTH_ACCESS_DENIED' | 'OAUTH_STATE_INVALID' | 'OAUTH_CODE_MISSING'
  | 'OAUTH_EXCHANGE_FAILED' | 'OAUTH_SCOPE_INSUFFICIENT' | 'OAUTH_NO_REFRESH_TOKEN'
  | 'INITIAL_SYNC_FAILED'
  | 'WEBHOOK_UNAUTHENTICATED' | 'WEBHOOK_PAYLOAD_INVALID';
```

**Shared errors.** Every Bearer-authenticated endpoint (§3.3–3.5) can return `UNAUTHENTICATED`, `GMAIL_TOKEN_REVOKED`, `GMAIL_INSUFFICIENT_SCOPE`, `GMAIL_RATE_LIMITED`, `GMAIL_UPSTREAM_ERROR`, `STORAGE_ERROR` and `INTERNAL_ERROR`. The per-endpoint tables below list only the extra codes.

### 2.4 Environment variables
`GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REDIRECT_URI`, `FRONTEND_URL`, `JWT_SECRET`, `TOKEN_ENCRYPTION_KEY` (32 bytes, base64), `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `GMAIL_PUBSUB_TOPIC` (`projects/<project>/topics/<topic>`), `PUBSUB_PUSH_AUDIENCE`, `PUBSUB_PUSH_SERVICE_ACCOUNT`, `CRON_SECRET`. The app refuses to handle requests if any of these is missing.

### 2.5 Runtime and entry points
- `src/app.ts` builds and exports the Express app. It never calls `listen()`.
- The Express app mounts the client routes under `/api/v1`, plus `/webhook/gmail` and `/cron/renew-watch`.
- A single Vercel function entry point, `api/index.ts`, imports the app and exports it as the handler. `vercel.json` rewrites `/api/v1/(.*)`, `/webhook/(.*)` and `/cron/(.*)` to that function, so the public paths in §3 are served unchanged.
- Functions run on the Node.js runtime (not Edge), with `maxDuration` of at least 30s so the callback's initial sync fits.
- **Local preview** is `vercel dev`. Tests import `src/app.ts` directly and don't need Vercel.

---

## 3. Endpoint contracts

The four core endpoints are §3.2–3.5. The webhook (§3.6) and the supporting endpoints (§3.1, §3.7) are also contractual.

### 3.1 Supporting endpoint: `GET /api/v1/auth/google` (start)
This endpoint starts the OAuth flow. It generates a random `state` (32 bytes, base64url) and sets it in an `HttpOnly; Secure; SameSite=Lax` cookie named `vm_oauth_state` (max-age 10 min). It then responds `302` to Google's consent URL with `access_type=offline`, `prompt=consent`, `include_granted_scopes=true`, and the scopes above.

### 3.2 `GET /api/v1/auth/google/callback`

**Request** (sent by Google's redirect)

```ts
interface OAuthCallbackQuery {
  code?: string;   // authorization code (present on success)
  state?: string;  // must equal the vm_oauth_state cookie
  scope?: string;  // space-separated granted scopes
  error?: string;  // e.g. "access_denied" (present on failure)
}
```

**Behaviour**
1. If `error` is present: fail with `OAUTH_ACCESS_DENIED`.
2. If `state` is missing or not equal to the cookie: fail with `OAUTH_STATE_INVALID`. The cookie is cleared in every outcome.
3. If `code` is missing: fail with `OAUTH_CODE_MISSING`.
4. Exchange `code` at Google's token endpoint.
5. Check that the granted scopes include every required Gmail scope.
6. Read `sub` and `email` from the ID token.
7. Upsert the account (§4.2): encrypt and store the refresh token, access token and expiry, then create or reuse the VibeMail user UUID. If Google returns no `refresh_token` and none is stored, fail with `OAUTH_NO_REFRESH_TOKEN`. From this point on, the token persistence listener (§5.2) handles every later token change.
8. **Initial sync:**
   1. Call `users.getProfile` and keep its `historyId` as the starting point.
   2. Call `users.messages.list` with `maxResults=50`.
   3. Fetch each message with `users.messages.get` and `format=full`, with a concurrency limit of 10.
   4. Upsert all 50 messages (§4.1).
   5. Set `accounts.history_id` to the `historyId` from step i. Taking it before listing means no change between the two calls is lost: replaying it is harmless because writes are upserts.
   6. If any part of this step fails, fail with `INITIAL_SYNC_FAILED`. The tokens stay stored, so signing in again retries the sync.
9. **Start the watch:** call `users.watch` with `topicName = GMAIL_PUBSUB_TOPIC` and `labelIds = ["INBOX"]`, then store the returned `expiration` in `accounts.watch_expiration`. If this fails, sign-in still succeeds: the failure is logged and the cron (§3.7) retries the watch.
10. Sign the JWT (§2.1).

**Success response:** `302 Found`
```
Location: {FRONTEND_URL}/auth/complete#token=<jwt>
```
The token goes in the URL fragment so it never reaches server logs or `Referer` headers.

**Error response:** `302 Found`
```
Location: {FRONTEND_URL}/auth/error?code=<ErrorCode>
```
Because this is a browser redirect, errors are sent as a `code` query parameter instead of a JSON body. Tests assert on the `Location` header.

| Code | Trigger |
|---|---|
| `OAUTH_ACCESS_DENIED` | Google sent `error` (the user declined, or something else). |
| `OAUTH_STATE_INVALID` | `state` is missing, or doesn't match the cookie or cookie is absent. |
| `OAUTH_CODE_MISSING` | No `code` and no `error`. |
| `OAUTH_EXCHANGE_FAILED` | The token endpoint returned non-2xx or the network failed. |
| `OAUTH_SCOPE_INSUFFICIENT` | One or more required scopes were not granted. |
| `OAUTH_NO_REFRESH_TOKEN` | Google returned no `refresh_token` and none is stored for this account. |
| `INITIAL_SYNC_FAILED` | Any Gmail or storage failure during step 8. |
| `STORAGE_ERROR` | Saving the account to Supabase failed. |
| `INTERNAL_ERROR` | Unhandled error. |

---

### 3.3 `GET /api/v1/messages`

Fetches a page of messages live from Gmail, upserts each one into Supabase, and returns them.

**Request**

```ts
// Headers: Authorization: Bearer <jwt>
interface ListMessagesQuery {
  maxResults?: number;  // integer 1–100, default 25
  pageToken?: string;   // nextPageToken from a previous response, max 512 chars
  q?: string;           // Gmail search query, max 500 chars (e.g. "is:unread")
}
```

**Behaviour**
1. Call `users.messages.list` with `maxResults`, `pageToken`, `q`.
2. For each id, call `users.messages.get` with `format=full`. Run these with a concurrency limit of 10.
3. Parse each message into `StoredMessage` (§4.1).
4. Upsert all of them into Supabase in one batch, on the conflict key `(user_id, gmail_id)`.
5. If any Gmail call or the upsert fails, the request fails. Partial pages are never returned.
6. Return the messages in the order `users.messages.list` gave them.

**Success response:** `200 OK`

```ts
interface ListMessagesResponse {
  messages: MessageDTO[];
  nextPageToken: string | null;
  resultSizeEstimate: number;
}

interface MessageDTO {
  id: string;               // Gmail message id
  threadId: string;
  labelIds: string[];
  isRead: boolean;
  snippet: string;
  from: string | null;
  to: string[];
  cc: string[];
  subject: string | null;
  date: string;             // ISO 8601, from internalDate
  bodyText: string | null;
  rfc822MessageId: string | null;
}
```

An empty mailbox or no matches returns `200` with `messages: []` and `nextPageToken: null`.

**Errors**

| Code | Trigger |
|---|---|
| `VALIDATION_ERROR` | `maxResults` isn't an integer in 1–100, or `pageToken`/`q` is over its length limit. An invalid `pageToken` that Gmail rejects with 400 also maps here. |
| *(shared)* | See §2.3. |

---

### 3.4 `POST /api/v1/messages/send`

Sends a plain-text email on behalf of the authenticated user, optionally as a reply in an existing thread.

**Request**

```ts
// Headers: Authorization: Bearer <jwt>, Content-Type: application/json
interface SendMessageRequest {
  to: string[];                  // 1–100 addresses
  cc?: string[];                 // 0–100
  bcc?: string[];                // 0–100
  subject: string;               // 0–998 chars, no CR/LF
  bodyText: string;              // UTF-8 plain text
  threadId?: string;             // Gmail thread to send into
  inReplyToMessageId?: string;   // Gmail message id being replied to
}
```

**Validation:** every address must be a valid RFC 5322 addr-spec, optionally with a display name. No field may contain CR or LF except `bodyText`. Unknown fields are rejected.

**Behaviour**
1. If `inReplyToMessageId` is given, look up that message's `rfc822_message_id`, `references` and `thread_id`: first in Supabase, then with `users.messages.get` `format=metadata` if it isn't stored.
   - If the message isn't found: `REPLY_TARGET_NOT_FOUND`.
   - If `threadId` is given and differs from the target's thread: `REPLY_THREAD_MISMATCH`.
   - If `threadId` is missing, use the target's `thread_id`.
   - Set `In-Reply-To: <target Message-ID>` and `References: <target References> <target Message-ID>`.
   - The server never adds `Re:` to the subject. The client controls the subject.
2. Build an RFC 5322 message: `Content-Type: text/plain; charset=UTF-8`, `Content-Transfer-Encoding: base64`, with the subject RFC 2047-encoded if it has non-ASCII characters. `From` is the account's email.
3. If the base64url-encoded raw message is over 25 MB: `PAYLOAD_TOO_LARGE`.
4. Call `users.messages.send` with `{ raw, threadId? }`.
5. The sent message isn't upserted here. It arrives through the webhook delta or the next `GET /api/v1/messages` call.

**Success response:** `201 Created`

```ts
interface SendMessageResponse {
  id: string;         // Gmail id of the sent message
  threadId: string;
  labelIds: string[]; // as returned by Gmail, usually ["SENT"]
}
```

**Errors**

| Code | Trigger |
|---|---|
| `VALIDATION_ERROR` | Schema failure, an invalid address, CR/LF in a header field, empty `to`, or unknown fields. |
| `REPLY_TARGET_NOT_FOUND` | `inReplyToMessageId` isn't in the mailbox. |
| `REPLY_THREAD_MISMATCH` | `threadId` ≠ the target message's thread. |
| `PAYLOAD_TOO_LARGE` | The encoded message is over 25 MB. |
| *(shared)* | See §2.3. |

---

### 3.5 `POST /api/v1/messages/:id/read`

Marks one message as read in Gmail and mirrors the change in Supabase. It is idempotent.

**Request**

```ts
// Headers: Authorization: Bearer <jwt>
// Path:    id — Gmail message id, /^[A-Za-z0-9_-]{1,64}$/
// Body:    none (ignored if sent)
```

**Behaviour**
1. Call `users.messages.modify` with `{ removeLabelIds: ["UNREAD"] }`. This works the same whether or not the message is already read.
2. If a row `(user_id, gmail_id = id)` exists, set `is_read = true` and `label_ids` to the returned `labelIds`, and update `updated_at`. If no row exists, nothing is inserted, and this is not an error.

**Success response:** `200 OK`

```ts
interface MarkReadResponse {
  id: string;
  threadId: string;
  isRead: true;
  labelIds: string[];  // labels after the change, from Gmail
}
```

**Errors**

| Code | Trigger |
|---|---|
| `VALIDATION_ERROR` | `id` doesn't match the pattern. |
| `MESSAGE_NOT_FOUND` | Gmail returns 404. |
| *(shared)* | See §2.3. |

---

### 3.6 `POST /webhook/gmail` (Pub/Sub push receiver)

This endpoint receives Gmail change notifications from a Pub/Sub push subscription and applies the delta to Supabase.

**Request**

```ts
// Headers: Authorization: Bearer <Google-signed OIDC token>
interface PubSubPushBody {
  message: {
    data: string;         // base64 of JSON: { "emailAddress": string, "historyId": number | string }
    messageId: string;
    publishTime: string;
    attributes?: Record<string, string>;
  };
  subscription: string;
}
```

**Authentication:** the OIDC token must:
- be signed by Google, checked against Google's public certificates,
- have `aud === PUBSUB_PUSH_AUDIENCE`,
- have `email === PUBSUB_PUSH_SERVICE_ACCOUNT` and `email_verified === true`.

**Behaviour**
1. Verify the token. If it fails: `WEBHOOK_UNAUTHENTICATED`.
2. Decode `message.data`. If it doesn't decode to `{ emailAddress, historyId }`: `WEBHOOK_PAYLOAD_INVALID`.
3. Look up the account by `emailAddress`. If there's no account, acknowledge with `204` and do nothing.
4. If the notified `historyId` is ≤ the stored `history_id`, acknowledge with `204` and do nothing (a stale or duplicate notification).
5. Call `users.history.list` with `startHistoryId = stored history_id` and `historyTypes = [messageAdded, messageDeleted, labelAdded, labelRemoved]`, following `nextPageToken` until it runs out. Then apply the records in order:
   - `messagesAdded`: `users.messages.get` with `format=full`, then upsert (§4.1). A 404 means the message was already deleted, so skip it.
   - `messagesDeleted`: delete the row `(user_id, gmail_id)` if it exists.
   - `labelsAdded` / `labelsRemoved`: set `label_ids` to the record's `message.labelIds` and recompute `is_read`. If the row doesn't exist, fetch the message in full and upsert it.
6. Set `accounts.history_id` to the `historyId` returned by `history.list`. This happens **after** all writes succeed, in the same logical step, so a failure partway through gets retried in full by Pub/Sub.
7. **History expired:** if `history.list` returns 404 because `startHistoryId` is too old, rerun the initial sync (§3.2 step 8) for this account instead, then acknowledge.

**Responses**

| Outcome | Status | Body |
|---|---|---|
| Delta applied, stale or duplicate, or unknown account | `204` | none |
| Bad or missing OIDC token | `401` | `WEBHOOK_UNAUTHENTICATED` |
| `message.data` malformed | `400` | `WEBHOOK_PAYLOAD_INVALID`. Pub/Sub needs a dead-letter topic so these aren't retried forever. |
| Refresh token rejected | `401` | `GMAIL_TOKEN_REVOKED` |
| Gmail rate-limited or unavailable | `429` / `502` | `GMAIL_RATE_LIMITED` / `GMAIL_UPSTREAM_ERROR`. Pub/Sub retries. |
| Storage failure | `500` | `STORAGE_ERROR`. Pub/Sub retries. |
| Unhandled | `500` | `INTERNAL_ERROR` |

### 3.7 Supporting endpoint: `GET /cron/renew-watch`
Gmail watches expire after 7 days, so this endpoint keeps them alive. A Vercel Cron job in `vercel.json` calls it daily with `Authorization: Bearer ${CRON_SECRET}`; anything else gets `401 UNAUTHENTICATED`. For every account whose `watch_expiration` is null or within 48h, it calls `users.watch` again and stores the new `expiration`. A failure for one account is logged and doesn't stop the others.

The response is `200` with `{ renewed: number, failed: number }`.

---

## 4. Data model

The schema (SQL migrations) is written and merged according to §6. Its tables and columns must match this section exactly.

### 4.1 Stored message — table `messages`

**Unique key:** `(user_id, gmail_id)`.
**Source:** the Gmail API [`users.messages.get`](https://developers.google.com/gmail/api/reference/rest/v1/users.messages) response with `format=full`, called `msg` below. `header(X)` means the `value` of the first entry in `msg.payload.headers` whose `name` equals `X`, compared case-insensitively.

| Column | Postgres type | TS type | Nullable | Source in Gmail response |
|---|---|---|---|---|
| `id` | `uuid` (PK, default `gen_random_uuid()`) | `string` | no | Generated by the database, not from Gmail. |
| `user_id` | `uuid` (FK → `accounts.user_id`, on delete cascade) | `string` | no | JWT `sub`, or the account matched by the webhook; not from Gmail. |
| `gmail_id` | `text` | `string` | no | `msg.id` |
| `thread_id` | `text` | `string` | no | `msg.threadId` |
| `label_ids` | `text[]` | `string[]` | no (default `{}`) | `msg.labelIds ?? []` |
| `is_read` | `boolean` | `boolean` | no | Derived: `!msg.labelIds?.includes('UNREAD')` |
| `snippet` | `text` | `string` | no (default `''`) | `msg.snippet ?? ''` (Gmail HTML-escapes it; stored as received) |
| `history_id` | `text` | `string` | no | `msg.historyId` (a uint64 as a string, kept as text to avoid precision loss) |
| `internal_date` | `timestamptz` | `Date` | no | `new Date(Number(msg.internalDate))` (epoch milliseconds as a string) |
| `size_estimate` | `integer` | `number` | no | `msg.sizeEstimate` |
| `from_address` | `text` | `string \| null` | yes | `header('From')`, raw, e.g. `"Ada <ada@x.com>"` |
| `to_addresses` | `text[]` | `string[]` | no (default `{}`) | `header('To')`, split on top-level commas and trimmed |
| `cc_addresses` | `text[]` | `string[]` | no (default `{}`) | `header('Cc')`, split the same way |
| `subject` | `text` | `string \| null` | yes | `header('Subject')` (Gmail returns it already decoded) |
| `date_header` | `text` | `string \| null` | yes | `header('Date')`, raw. Not trusted for sorting; use `internal_date` |
| `rfc822_message_id` | `text` | `string \| null` | yes | `header('Message-ID')` |
| `in_reply_to` | `text` | `string \| null` | yes | `header('In-Reply-To')` |
| `references` | `text` | `string \| null` | yes | `header('References')` |
| `body_text` | `text` | `string \| null` | yes | Decoded `text/plain` body, see the rule below. |
| `created_at` | `timestamptz` (default `now()`) | `Date` | no | Not from Gmail. Set on insert. |
| `updated_at` | `timestamptz` (default `now()`) | `Date` | no | Not from Gmail. Set on every upsert or update. |

**`body_text` rule:** walk `msg.payload` depth-first, taking `parts` in order. The first part whose `mimeType === 'text/plain'` and that has `body.data` is decoded from base64url to UTF-8. If the root `payload` is itself `text/plain`, use `payload.body.data`. Parts whose `filename` is non-empty (attachments) are skipped. If nothing matches, the value is `null`. Bodies are never parsed out of HTML.

**`StoredMessage` → `MessageDTO` mapping:** `id ← gmail_id`, `threadId ← thread_id`, `labelIds ← label_ids`, `isRead ← is_read`, `snippet`, `from ← from_address`, `to ← to_addresses`, `cc ← cc_addresses`, `subject`, `date ← internal_date.toISOString()`, `bodyText ← body_text`, `rfc822MessageId ← rfc822_message_id`.

### 4.2 Account — table `accounts`

| Column | Postgres type | Nullable | Source |
|---|---|---|---|
| `user_id` | `uuid` (PK, default `gen_random_uuid()`) | no | Generated |
| `google_sub` | `text` (unique) | no | ID token `sub` |
| `email` | `text` (unique) | no | ID token `email` |
| `refresh_token_enc` | `bytea` | no | Token response `refresh_token`, encrypted |
| `access_token_enc` | `bytea` | yes | Token response `access_token`, encrypted |
| `access_token_expires_at` | `timestamptz` | yes | Token response `expiry_date` |
| `token_iv` / `token_tag` | `bytea` | no | AES-GCM IV and auth tag (one pair per encrypted value; the implementation may store them inside the `*_enc` blob instead) |
| `scopes` | `text[]` | no | Token response `scope`, split on spaces |
| `history_id` | `text` | yes | `users.getProfile.historyId` at initial sync, then `history.list.historyId` |
| `watch_expiration` | `timestamptz` | yes | `users.watch` response `expiration` (epoch ms) |
| `created_at` / `updated_at` | `timestamptz` (default `now()`) | no | Not from Google |

Row-level security is enabled on both tables, and only the service role can read or write them.

---

## 5. Provider abstraction (build unit 1)

Server logic depends only on these interfaces. Unit 1 is verified when they compile under `strict` and define every method listed here. In-memory fakes back the unit and route tests; the Gmail and Supabase implementations back local preview and the integration suite.

### 5.1 Interfaces

```ts
interface MailProvider {
  getProfile(userId: string): Promise<{ emailAddress: string; historyId: string }>;
  listMessages(userId: string, p: { maxResults: number; pageToken?: string; q?: string }):
    Promise<{ ids: string[]; nextPageToken: string | null; resultSizeEstimate: number }>;
  getMessage(userId: string, id: string, format: 'full' | 'metadata'): Promise<gmail_v1.Schema$Message>;
  sendMessage(userId: string, p: { raw: string; threadId?: string }):
    Promise<{ id: string; threadId: string; labelIds: string[] }>;
  modifyMessage(userId: string, id: string, p: { removeLabelIds?: string[]; addLabelIds?: string[] }):
    Promise<{ id: string; threadId: string; labelIds: string[] }>;
  listHistory(userId: string, p: { startHistoryId: string; pageToken?: string }):
    Promise<{ history: gmail_v1.Schema$History[]; historyId: string; nextPageToken: string | null }>;
  watch(userId: string, p: { topicName: string; labelIds: string[] }):
    Promise<{ historyId: string; expiration: Date }>;
}

interface MessageRepository {
  upsertMany(messages: StoredMessageInput[]): Promise<void>;     // conflict on (user_id, gmail_id)
  findByGmailId(userId: string, gmailId: string): Promise<StoredMessage | null>;
  updateLabels(userId: string, gmailId: string, labelIds: string[]): Promise<boolean>; // false if no row; recomputes is_read
  deleteByGmailId(userId: string, gmailId: string): Promise<void>;
}

interface AccountRepository {
  upsertAccount(a: { googleSub: string; email: string; tokens: StoredTokens; scopes: string[] }):
    Promise<{ userId: string }>;
  findByEmail(email: string): Promise<Account | null>;
  getTokens(userId: string): Promise<StoredTokens | null>;        // decrypted
  saveTokens(userId: string, tokens: Partial<StoredTokens>): Promise<void>;
  setHistoryId(userId: string, historyId: string): Promise<void>;
  setWatchExpiration(userId: string, expiration: Date): Promise<void>;
  listWatchesExpiringBefore(t: Date): Promise<Account[]>;
}

interface StoredTokens { refreshToken: string; accessToken: string | null; expiresAt: Date | null }
```

Errors from implementations are thrown as typed errors (`GmailError` with an HTTP status and reason, `StorageError`). A single Express error middleware maps them to the codes in §2.3.

### 5.2 Token persistence listener (build unit 2)
- Each Gmail-backed `MailProvider` call uses a `google.auth.OAuth2` client built from `AccountRepository.getTokens(userId)`.
- The client registers `oauth2Client.on('tokens', t => accounts.saveTokens(userId, t))` before its first request.
- The listener saves the new `access_token` and `expiry_date` on every refresh. It saves `refresh_token` **only if Google sent one**, so a refresh never overwrites a valid stored refresh token with `undefined`. That rule is what "no token mismatch" means.
- If refresh returns `invalid_grant`, the call throws `GmailError` mapped to `GMAIL_TOKEN_REVOKED`.

---

## 6. Sequencing rule: two-session build

**Rule:** server logic ships and its tests pass before the schema is reviewed or merged.

The work is split between two sessions, and each owns its own folders. Neither session writes to the other's folders.

| Session | Branch | Owns |
|---|---|---|
| Server logic | `main` | `src/`, `api/` |
| Schema | `schema` | `supabase/migrations/`, `types/` (generated Supabase database types) |

How that works with `BUILD_SEQUENCE.md`:

**Phase A: server logic (build units 1–6)**
- The units are built in order on feature branches and merged to `main` one at a time.
- Each unit merges only when its `BUILD_SEQUENCE.md` check is met and `npm test`, the mocked suite (§1.3), exits 0 in CI.
- Units 2–3 are checked against real Supabase using a **draft migration**. It lives only on the `schema` branch and is applied to a non-production dev Supabase project. It is never merged during Phase A and isn't put up for review. Changing it is free while the server logic settles.
- The code merged to `main` in Phase A contains no SQL, migration or `types/` files.

**Phase B: schema**
- Opens only after units 1–6 are on `main` and `npm test` exits 0 there.
- The `schema` branch becomes the `supabase/migrations/*` and `types/` pull request, which must match §4 and the §5 repositories exactly. It is reviewed and merged.
- If review needs a change to §4 or §5, the contract and the server code change first, with green tests, and the schema follows. The schema never drives the server logic.

**Phase C: integration (build unit 7)**
- Runs after the schema is merged. The merged migration is applied to a live Supabase instance (a dedicated test project, or local `supabase start` in CI).
- The integration suite runs against it with zero skipped tests.
- The project is done when Phase C is green and §1 is satisfied.
