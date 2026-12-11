# F10 — Seed/Demo Data

> Status: Shipped (development only)
> Owner area: `src/app/api/seed/route.ts`, `src/lib/seed.ts`, `src/lib/seed-utils.ts`, `src/lib/seed-fixtures.ts`

## 1. Problem & User Job

A developer running Lumimail locally needs a ready account with mailboxes and mail in
every state (received, sent, draft, spam, trash, queued, failed) to work on the UI and
API without sending real email.

## 2. User Stories & Acceptance Criteria

- As a developer, I can `POST /api/seed` locally and log in as the demo user.
- Given seeding is enabled, when I call `/api/seed` the first time, then the demo user,
  organization, domain, two mailboxes and 15 messages exist.
- Given the demo data already exists, when I call `/api/seed` again, then no duplicate
  user, domain, mailbox or message is created, and `seeded.messageCount` is `0`.
- Given some seed messages were deleted, when I call `/api/seed`, then only the missing
  ones are recreated, and `seeded.messageCount` counts just those.

## 3. Scope Boundaries

**In scope:** local development seeding of one demo account.

**Out of scope:** production seeding (always refused), staging fixtures (F67,
`scripts/seed-staging.mjs`), and refreshing seed messages whose content changed.

## 4. Data Model

| Table | Columns touched | Notes |
|-------|------------------|-------|
| `users`, `organizations`, `organization_members` | all | created once, found by email afterwards |
| `domains`, `mailboxes` | all | created once, found by hostname / local part |
| `messages` | all | id is `msg_seed_<key>`; an existing id is skipped |
| `message_bodies`, `outbound_jobs` | all | written only alongside a newly inserted message |
| `contacts` | upsert | written only alongside a newly inserted message |

No migration.

## 5. API Contract

| Method | Route | Auth | Request | Response | Errors |
|--------|-------|------|---------|----------|--------|
| POST | `/api/seed` | none (dev only) | none | `{ ok, credentials, seeded: { messageCount } }`, where `messageCount` is the number of messages inserted by this call | 403 in production builds or when `SEED_ENABLED` is not `"true"` |

## 6. UI/UX

None. The seeded data is visible through the normal inbox and settings pages.

## 7. Test Plan

| Layer | File | What it covers |
|-------|------|-----------------|
| Unit | `tests/unit/lib/seed-utils.test.ts` | ensure-or-create helpers; message inserts; stable unique ids; skip-all and skip-some re-runs |
| Unit | `tests/unit/lib/seed.test.ts` | orchestration |
| Unit | `tests/unit/app/api/seed/route.test.ts` | production and `SEED_ENABLED` guards |

## 8. Current Behavior

Seeding is refused in production builds and unless `SEED_ENABLED="true"`. The user,
organization, domain and mailboxes are found-or-created. Messages use fixed ids, so a
re-run inserts only the ones that are missing.

## 9. Error States

| Condition | User-visible message | HTTP status | Logged? |
|-----------|----------------------|--------------|---------|
| Production build | "Not available in production" | 403 | No |
| `SEED_ENABLED` unset | "Seeding is disabled…" | 403 | No |

## 10. Edge Cases

- Re-run: no duplicates (message ids are fixed per seed definition).
- Partial data: only missing messages are recreated.
- A seed message whose fixture text changed is not updated, because its id already exists.
  Delete it (or reset the local database) to get the new version.

## 11. Permissions & Security

- Never available in production builds; requires an explicit `SEED_ENABLED` binding
  elsewhere. Returns the demo credentials, so it must stay off on any public deployment.
- No secrets are returned.

## 12. Open Questions / Decisions

- Idempotency via fixed message ids, not by giving drafts and queued mail synthetic
  `providerMessageId`s (the approach proposed in PR #49), so seed rows keep the same
  meaning as real ones → 2026-12-11.

## 13. Bug / Change Log

### 2026-12-11 — Re-seeding no longer duplicates demo messages

Type: Bug Fix

Summary:
- Each seed message has a `key`; its row id is `msg_seed_<key>`. Existing ids are skipped.
- `seeded.messageCount` now reports messages inserted by this call, not the fixture count.

Reason:
- Every repeat `POST /api/seed` inserted the 15 messages again. Ported from PR #49
  by beatwiz (Gustavo Silva).

Impact:
- Local development only.

Tests:
- `tests/unit/lib/seed-utils.test.ts`: stable unique ids; re-run inserts nothing;
  partial re-run inserts only the missing message.
