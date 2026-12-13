# VibeMail Engine — Build Sequence

Units are built in order, and each one is atomic. Don't start a unit until the previous one is verified. The specs are in [`CONTRACT.md`](./CONTRACT.md). Units 1–6 are Phase A (server logic); unit 7 is Phase C and runs after the schema is merged (CONTRACT.md §6).

| # | Unit | Verified when | Contract |
|---|---|---|---|
| 1 | **Provider abstraction layer** | TypeScript compiles clean and the interface defines all required methods. | §5.1 |
| 2 | **Gmail OAuth layer with token persistence listener** | The auth flow completes, tokens are stored in Supabase, and refresh works without a token mismatch. | §3.1, §3.2 steps 1–7, §4.2, §5.2 |
| 3 | **Sync and read layer** | The initial sync fetches 50 messages, and the message objects match the `CONTRACT.md` data model exactly. | §3.2 step 8, §3.3, §3.5, §4.1 |
| 4 | **Pub/Sub webhook receiver** | The webhook receives a notification and fetches the correct delta via `historyId`. | §3.2 step 9, §3.6, §3.7 |
| 5 | **Send layer** | A message sends successfully through the Gmail API on behalf of an authenticated user. | §3.4 |
| 6 | **Vercel API function entry points** | All four endpoints respond correctly in local preview. | §2.5 |
| 7 | **Integration tests** | The full suite passes, with no skipped tests, against a live Supabase instance. | §1.3, §6 Phase C |
