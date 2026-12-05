# Events contract, v1

Status: proposed, 2026-11-25. Owner of this file: Lane A (Data). The wire models are in `apps/api/app/events/schemas.py` and `apps/api/app/identity/schemas.py`; `apps/api/openapi.json` is generated from them. Nothing here is implemented yet: the server files named above are not in this repository, and the client side is `src/sync/` (PR #6).

## Endpoints

| Method and path | Purpose | Auth |
| --- | --- | --- |
| `POST /v1/learners` | Create an anonymous learner, start a session, show the recovery code once | none |
| `POST /v1/sessions/recover` | Start a session from a recovery code | none |
| `POST /v1/events` | Send a batch of events | session |
| `GET /v1/events?after=<cursor>&limit=<n>` | Pull this learner's events | session |

A learner is created lazily, on the first completed drill that needs a sync, so a first visit makes no request and sets no cookie.

## Sending a batch

Request: `{"events": [EventIn, ...]}`, 1 to 50 events, body at most 1 MiB.

Response: **HTTP 200 for any readable batch**, with one result per event, in order:

| Item status | Meaning | Client action |
| --- | --- | --- |
| `accepted` | Stored now | remove from the queue |
| `duplicate` | This learner already stored this key with identical content | remove from the queue |
| `conflict` | Same key, different content. The first event is kept | quarantine, never retry |
| `invalid` | The event cannot ever be stored (not a JSON object, bad shape, banned key, unsupported `schema_version`, unknown `content_id` later) | quarantine, never retry |

Any JSON value is accepted as an item of `events`, so a corrupt queue record (a number, a string, `null`) gets its own `invalid` result and never turns the batch into a 422. Item codes: `not_an_object` and `invalid_event`. `detail` names the field and the rule (`payload: value_error`), never the submitted value, and is at most 500 characters. `idempotency_key` in the result is null when the key could not be read. A key repeated inside one batch is not specified yet: TODO(question).

`invalid` is the one addition to the three statuses in the task brief. Without it a poisoned queue record has no terminal answer, and the offline spec `E2E-2c` (a tampered record must be quarantined, not retried forever) cannot pass. TODO(question): confirm this fourth status.

### Why per-item status beats a whole-batch 409

1. Delivery is at least once. After a lost acknowledgement the client resends a batch that already contains stored events. A batch-level 409 would answer "conflict" for a batch that is mostly fine.
2. One bad event would block every event queued behind it, forever. The client would have to bisect the batch to find the culprit.
3. Per-item results let each queue entry reach a final state by itself: delete, or quarantine. Only transport failures are retried.
4. HTTP keeps one meaning: 200 means the batch was processed and the answers are in the body. 4xx and 5xx mean it was not processed, so retrying or fixing the whole request is right.

### Idempotency and conflict

- `idempotency_key` is made by the client and is unique **per learner**: `UNIQUE (learner_id, idempotency_key)`, never global. A global key lets one learner probe or squat another learner's keys.
- `payload_sha256` is the SHA-256 of the canonical JSON (sorted keys, no spaces, UTF-8, timestamp in UTC) of an **explicit, versioned list** of fields: `type`, `schema_version`, `client_created_at`, `content_id`, `content_version`, `skill_ids`, `payload`. It is not a dump of the model: adding an optional field to the model later must not change the hash of stored events, or their retries would become false `conflict`s. A new recipe gets a new `HASH_VERSION`, stored next to the hash. Today it is 1.
- Same learner, same key, same hash: `duplicate`. Same key, different hash: `conflict`.
- `event_id` is a different thing: the server-assigned row id. The client never sends it. TODO(question): the brief lists both fields; this reads them as a client key and a server row id. Confirm.

## Pulling

`GET /v1/events?after=<cursor>&limit=<n>`: `limit` defaults to 100, maximum 200. Results are filtered by the session learner inside the repository function. `next_cursor` is opaque, per learner and server-assigned from a sequence, never a timestamp. A device must never re-send an event it pulled; it tracks keys it has seen.

## Time

`occurred_at = clamp(client_created_at, server_received_at - 30 days, server_received_at)`. A clamped event is accepted, flagged `clamped: true`, and still stored with its original `client_created_at`. It is not dropped and not silently rewritten.

TODO(question): an honest learner offline for more than 30 days has all events collapsed onto one instant, which breaks "passes on at least 2 different days". Decide whether clamped events count toward "learned" or only toward streaks and ranking. The upper bound has no skew tolerance, as in the brief; a small tolerance (for example 5 minutes) would avoid flagging honest clocks that run slightly fast.

## Identity

### Creating a learner

`POST /v1/learners`, no body. Response 201 with `learner_id`, `recovery_code`, `created_at`, and a `Set-Cookie` session.

### The recovery code

- 160 bits from a CSPRNG, written as 8 groups of 4 Crockford base32 characters (`ABCD-...`). The floor is 128 bits.
- Shown once, in the creation response. There is no endpoint that reads it back.
- Stored as HMAC-SHA256 with a server-side secret (pepper), looked up by that value. A slow password hash is unnecessary for a 160-bit random secret, and a stolen database cannot be used without the pepper.
- Never in a URL, a log line, an error report, or a `Referer`. It travels only in a request body.

### Recovering

`POST /v1/sessions/recover` with `{"recovery_code": "..."}` (any string up to 64 characters). Success starts a session. Wrong, unknown, revoked and expired codes all return the **same** 401 `invalid_recovery_code`, with the same body and no timing hint. The request schema accepts any short string so a format error cannot show an attacker what a valid code looks like.

### Rate limits (defaults, tunable)

| Route | Limit |
| --- | --- |
| `POST /v1/learners` | 5 per hour per address |
| `POST /v1/sessions/recover` | 10 per minute per address |
| `POST /v1/events` | 30 batches per minute per learner |

Limits return 429 with `Retry-After`. The client honours it with one retry layer only.

## Auth transport: cookie or bearer

| | Cookie (`HttpOnly; Secure; SameSite=Lax`) | Bearer token |
| --- | --- | --- |
| Reachable by XSS | No | Yes if stored in script-readable storage |
| CSRF | Needs a defence | Not applicable |
| Same site (same registrable domain) | Works | Works |
| Cross site (for example `github.io` page, API on another domain) | `Lax` cookies are not sent on cross-site fetches; `SameSite=None` is blocked or restricted by modern browsers | Works |
| Fits the planned e2e specs (`E2E-1b`) | Yes | No |

**Decision (default): cookie.** Name `ct_session`, an opaque 256-bit random id, stored hashed, lifetime 30 days, rotated on recover, `Path=/v1`.

This only works if the web app and the API share a registrable domain, or are one origin behind a reverse proxy. CSRF defence for the cookie: JSON only (`Content-Type: application/json`, otherwise 415), and an `Origin` allow-list on every write (otherwise 403 `csrf_rejected`).

TODO(question): will the app and the API share a domain? If not, the choice flips to a bearer token held in memory plus a short-lived refresh, and `E2E-1b` changes.

## Reading the body

The body is read as bytes and checked before any model sees it: at most 1 MiB (413 `payload_too_large`), JSON nested at most 32 deep, and no `NaN` or `Infinity` (422 `invalid_batch`). The depth check is an iterative scan, because a recursive parser turns a deeply nested body into a 500. `apps/api/app/events/body.py` has the function; the routes do not call it yet (see `tests/test_route_guards_pending.py`).

## Errors

Whole-request failures use RFC 7807 (`application/problem+json`) with a stable `code`.

| Status | `code` | When |
| --- | --- | --- |
| 401 | `unauthenticated` | no valid session |
| 401 | `invalid_recovery_code` | any recover failure |
| 403 | `csrf_rejected` | write from a disallowed origin |
| 410 | `learner_deleted` | the learner was deleted (later task) |
| 413 | `payload_too_large` | body over 1 MiB |
| 415 | `unsupported_media_type` | not JSON |
| 422 | `invalid_batch`, `invalid_query` | the envelope cannot be read |
| 429 | `rate_limited` | see the table above |

The framework's default 422 body must be replaced by this one in the implementation task.

## Field table

Who sets it, how it is checked, and its size cap. "Client" fields arrive in `EventIn`; the server rejects any other field.

| Field | Set by | Validation | Cap |
| --- | --- | --- | --- |
| `idempotency_key` | client | UUID | 36 chars |
| `type` | client | `attempt`, `review` or `session` | |
| `schema_version` | client | integer from 1 to the server's version (1) | |
| `client_created_at` | client | timezone-aware, stored in UTC | |
| `content_id` | client | slug `[a-z0-9][a-z0-9._-]*`; required for `attempt` and `review` | 128 chars |
| `content_version` | client | integer at least 1; required with `content_id` | |
| `skill_ids` | client | list of slugs | 16 items |
| `payload` | client | object of raw facts; the keys `passed`, `was_correct`, `correct`, `xp`, `score` are refused; nesting at most 8 | 24 KiB as UTF-8 JSON |
| `event_id` | server | UUID, assigned on insert | |
| `learner_id` | server | from the session only; never read from the body | |
| `server_received_at` | server | server clock | |
| `occurred_at` | server | the clamp above | |
| `clamped` | server | derived: `occurred_at` differs from `client_created_at` | |
| `payload_sha256` | server | canonical hash above | 64 chars |
| `verification` | server | `verified`, `unverified` or `rejected` | |
| `was_correct` | server | recomputed from the content repository where possible, else null | |
| batch | client | 1 to 50 events | 1 MiB body |

Learner fields: `learner_id` (server UUID), `recovery_code` (server, 160 bits, shown once), `created_at` (server), `expires_at` (server, 30 days).

## Not in this contract

The migration, the real handlers, server recomputation of fill-in-the-blank answers, account deletion as an exception to append-only, the concurrency test against Postgres 16, and the final rate-limit implementation. These are the next tasks.
