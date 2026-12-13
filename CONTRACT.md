# VibeMail Engine — Contract

This document is the binding contract for the VibeMail Engine backend. If code and this document disagree, the code is wrong until the contract is changed in a reviewed pull request.

- **Stack:** TypeScript on Node.js, Express, Supabase (Postgres) for storage.
- **Gmail access:** Google OAuth 2.0 authorization-code flow, handled by this backend.
- **Scopes requested:** `https://www.googleapis.com/auth/gmail.readonly`, `https://www.googleapis.com/auth/gmail.send`, `https://www.googleapis.com/auth/gmail.modify`.

---

## 1. Acceptance criteria

The project is **complete** when every item below is true on `main`.

### 1.1 Endpoints
- [ ] `GET /auth/google/callback` behaves exactly as specified in §3.2.
- [ ] `GET /messages` behaves exactly as specified in §3.3.
- [ ] `POST /messages/send` behaves exactly as specified in §3.4.
- [ ] `POST /messages/:id/read` behaves exactly as specified in §3.5.
- [ ] Every error response uses the envelope in §2.2, and every endpoint returns only the error codes listed for it.

### 1.2 Data
- [ ] A stored message carries every field in §4, filled from the source listed there.
- [ ] `GET /messages` upserts every returned message (insert or update by `(user_id, gmail_id)`), so calling it twice leaves no duplicates.
- [ ] Refresh tokens are encrypted at rest (AES-256-GCM with `TOKEN_ENCRYPTION_KEY`) and never appear in logs or responses.

### 1.3 Quality gates (all must pass in CI)
- [ ] `tsc --noEmit` passes with `strict: true`.
- [ ] Lint passes with zero errors.
- [ ] The full test suite passes (Vitest or Jest, with Supertest against the Express app).
- [ ] **Every typed error case in §3 has at least one test** that asserts both the HTTP status and the `error.code`.
- [ ] Each endpoint has at least one happy-path test asserting the full response shape.
- [ ] Gmail and Supabase are reached only through the `GmailClient`, `MessageRepository` and `AccountRepository` interfaces (§5); the tests replace them with in-memory fakes, and no test makes a network call.
- [ ] The MIME builder for send has unit tests covering: plain send, cc/bcc, reply headers (`In-Reply-To`, `References`), non-ASCII subject (RFC 2047 encoding), and CR/LF injection rejection.
- [ ] The body decoder has unit tests covering: a single-part `text/plain` payload, nested `multipart/alternative`, a message with no `text/plain` part (`body_text = null`), and non-ASCII UTF-8.

### 1.4 Process
- [ ] The two-session sequencing rule in §6 was followed.

### 1.5 Out of scope (not needed for "done")
Deployment, HTML bodies, attachments, push notifications/webhooks, background sync, multiple Gmail accounts per user, and a token-refresh endpoint for the app's own JWT.

---

## 2. Conventions

### 2.1 Authentication
- Every endpoint except the OAuth callback requires `Authorization: Bearer <jwt>`.
- The JWT is signed HS256 with `JWT_SECRET`. Claims: `sub` (VibeMail user UUID), `email` (the Gmail address), `iat`, `exp` (`iat` + 24h).
- The server gets a Gmail access token from the stored refresh token. It may cache access tokens in memory until they expire.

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
| `UNAUTHENTICATED` | 401 | Missing, malformed, expired, or badly signed JWT. |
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

OAuth-only codes are listed in §3.2.

```ts
type ErrorCode =
  | 'VALIDATION_ERROR' | 'UNAUTHENTICATED' | 'GMAIL_TOKEN_REVOKED'
  | 'GMAIL_INSUFFICIENT_SCOPE' | 'MESSAGE_NOT_FOUND' | 'REPLY_TARGET_NOT_FOUND'
  | 'REPLY_THREAD_MISMATCH' | 'PAYLOAD_TOO_LARGE' | 'GMAIL_RATE_LIMITED'
  | 'STORAGE_ERROR' | 'INTERNAL_ERROR' | 'GMAIL_UPSTREAM_ERROR'
  | 'OAUTH_ACCESS_DENIED' | 'OAUTH_STATE_INVALID' | 'OAUTH_CODE_MISSING'
  | 'OAUTH_EXCHANGE_FAILED' | 'OAUTH_SCOPE_INSUFFICIENT' | 'OAUTH_NO_REFRESH_TOKEN';
```

**Shared errors.** Every authenticated endpoint (§3.3–3.5) can return `UNAUTHENTICATED`, `GMAIL_TOKEN_REVOKED`, `GMAIL_INSUFFICIENT_SCOPE`, `GMAIL_RATE_LIMITED`, `GMAIL_UPSTREAM_ERROR`, `STORAGE_ERROR` and `INTERNAL_ERROR`. The per-endpoint tables below list only the extra codes.

### 2.4 Environment variables
`PORT`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REDIRECT_URI`, `FRONTEND_URL`, `JWT_SECRET`, `TOKEN_ENCRYPTION_KEY` (32 bytes, base64), `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`. The server refuses to start if any of these is missing.

---

## 3. Endpoint contracts

### 3.1 Supporting endpoint: `GET /auth/google` (start)
This isn't one of the four core endpoints, but the callback depends on it. It generates a random `state` (32 bytes, base64url) and sets it in an `HttpOnly; Secure; SameSite=Lax` cookie named `vm_oauth_state` (max-age 10 min). It then responds `302` to Google's consent URL with `access_type=offline`, `prompt=consent`, `include_granted_scopes=true`, and the three scopes above.

### 3.2 `GET /auth/google/callback`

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
4. Exchange `code` at `https://oauth2.googleapis.com/token`.
5. Check that the granted scopes include all three required scopes.
6. Read the user's email from the ID token (`openid email` is also requested) or from `users.getProfile`.
7. Upsert the account by Google subject/email: encrypt and store the refresh token, then create or reuse the VibeMail user UUID.
8. Sign the JWT (§2.1).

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
| `STORAGE_ERROR` | Saving the account to Supabase failed. |
| `INTERNAL_ERROR` | Unhandled error. |

---

### 3.3 `GET /messages`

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
3. Parse each message into `StoredMessage` (§4).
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
| `VALIDATION_ERROR` | `maxResults` isn't an integer in 1–100, or `pageToken`/`q` is over its length limit. |
| *(shared)* | See §2.3. An invalid `pageToken` that Gmail rejects with 400 maps to `VALIDATION_ERROR`. |

---

### 3.4 `POST /messages/send`

Sends a plain-text email, optionally as a reply in an existing thread.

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
   - If `subject` doesn't already start with `Re:` (case-insensitive), the server does **not** add one. The client controls the subject.
2. Build an RFC 5322 message: `Content-Type: text/plain; charset=UTF-8`, `Content-Transfer-Encoding: base64`, with the subject RFC 2047-encoded if it has non-ASCII characters. `From` is the account's email.
3. If the base64url-encoded raw message is over 25 MB: `PAYLOAD_TOO_LARGE`.
4. Call `users.messages.send` with `{ raw, threadId? }`.
5. The sent message isn't upserted. It will show up the next time `GET /messages` runs.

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

### 3.5 `POST /messages/:id/read`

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

## 4. Data model: stored message

**Table:** `messages` (the actual DDL is written in Session 2; see §6).
**Unique key:** `(user_id, gmail_id)`.
**Source:** the Gmail API [`users.messages.get`](https://developers.google.com/gmail/api/reference/rest/v1/users.messages) response with `format=full`, called `msg` below. `header(X)` means the `value` of the first entry in `msg.payload.headers` whose `name` equals `X`, compared case-insensitively.

| Column | Postgres type | TS type | Nullable | Source in Gmail response |
|---|---|---|---|---|
| `id` | `uuid` (PK, default `gen_random_uuid()`) | `string` | no | Generated by the database, not from Gmail. |
| `user_id` | `uuid` (FK → users) | `string` | no | JWT `sub`, not from Gmail. |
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

**Related storage (not the message model):** the callback's account store needs `user_id`, `email`, `google_sub`, `refresh_token_ciphertext`, `refresh_token_iv`, `refresh_token_tag`, `scopes text[]`, `created_at`, `updated_at`. It is defined by `AccountRepository` (§5) and created in the same Session 2 migration.

---

## 5. Interfaces (the seam between Session 1 and Session 2)

Server logic depends only on these interfaces. Session 1 provides in-memory fakes for tests. Session 2 provides the Supabase implementations and the SQL schema to back them.

```ts
interface GmailClient {
  listMessages(userId: string, p: { maxResults: number; pageToken?: string; q?: string }):
    Promise<{ ids: string[]; nextPageToken: string | null; resultSizeEstimate: number }>;
  getMessage(userId: string, id: string, format: 'full' | 'metadata'): Promise<gmail_v1.Schema$Message>;
  sendMessage(userId: string, p: { raw: string; threadId?: string }):
    Promise<{ id: string; threadId: string; labelIds: string[] }>;
  modifyMessage(userId: string, id: string, p: { removeLabelIds?: string[]; addLabelIds?: string[] }):
    Promise<{ id: string; threadId: string; labelIds: string[] }>;
}

interface MessageRepository {
  upsertMany(messages: StoredMessageInput[]): Promise<void>;       // conflict on (user_id, gmail_id)
  findByGmailId(userId: string, gmailId: string): Promise<StoredMessage | null>;
  markRead(userId: string, gmailId: string, labelIds: string[]): Promise<boolean>; // false if no row
}

interface AccountRepository {
  upsertAccount(a: { googleSub: string; email: string; refreshToken: string; scopes: string[] }):
    Promise<{ userId: string }>;
  getRefreshToken(userId: string): Promise<string | null>;  // decrypted
}
```

Errors from implementations are thrown as typed errors (`GmailError` with an HTTP status and reason, `StorageError`). A single Express error middleware maps them to the codes in §2.3.

---

## 6. Sequencing rule: two-session build

The build happens in two separate sessions, and they run **strictly in order**:

**Session 1: server logic**
- Delivers: the Express app, all four endpoints and the start endpoint, the interfaces in §5, in-memory fakes, the MIME builder, the body decoder, the error middleware, and the full test suite.
- Includes **no** SQL, migrations or Supabase schema files. The Supabase repository classes may exist as stubs, but they aren't wired into the tests.
- **Done when:** every quality gate in §1.3 passes in CI and the work is merged to `main`.

**Session 2: schema**
- Delivers: the Supabase SQL migration(s) for `messages` and the account table, matching §4 and the §5 interfaces exactly. This includes the unique index on `(user_id, gmail_id)`, the `updated_at` trigger, and RLS enabled with service-role-only access. It also delivers the real `SupabaseMessageRepository` / `SupabaseAccountRepository`.
- **Gate:** the schema pull request may not be opened for review, reviewed or merged until Session 1 is merged and its tests are green on `main`.
- If the schema needs a change in the §5 interfaces or the §4 fields, that change is made first as a contract update and a Session 1 code change with passing tests. The schema is never allowed to drive the server logic.

**Rule in one line:** server logic ships and its tests pass before the schema is reviewed or merged.
