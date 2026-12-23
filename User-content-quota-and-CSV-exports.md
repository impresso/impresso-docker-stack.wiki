Check this page whenever a user reports that transcripts are missing, an export is refused, or `/quota` shows unexpected numbers. For each symptom it says how to check what is happening, where it is configured, and how it is tested.

How things are enforced, and the design decisions, are in the spec:
[docs/specs/quota-checker-200k-limit.md](https://github.com/impresso/impresso-middle-layer/blob/master/docs/specs/quota-checker-200k-limit.md)

## The three limits in one minute

| Limit | What it does | Where it is configured | Status |
| --- | --- | --- | --- |
| **Quota** | A user can read the transcripts of at most N *unique* content items per rolling window (default 200,000 per 30 days). Over the limit, transcripts are redacted. The metadata is still returned. | `quotaChecker` in `config/*.json` | Live |
| **Export throttle** | limited CSV exports per hour per user. | `rateLimiter.resources.search-exporter` | Planned |
| **Running-export guard** | A user cannot start an export while another one is running (HTTP 409). | Code constant `RunningExportTimeoutMs` (12 h) in `src/services/search-exporter/runningExportGuard.ts` | Live |
| **Export size cap** | An export above the cap is rejected up front. | `media.exportMaxItems` (default 100,000) | Planned |

"Planned" means it is designed in the spec but not yet in the code. Do not look for it in production.

---

## 1. "A user sees redacted transcripts"

### Check what is going on

1. Ask the user to call `GET /quota` with their token (or call it yourself with their token):
   ```json
   { "enabled": true, "quota": 200000, "used": 200000, "remaining": 0,
     "percentageUsed": 100, "windowDays": 30, "secondsUntilReset": 1200000 }
   ```
   - `remaining: 0` means the quota is used up, so the redaction is expected. It resets in `secondsUntilReset`.
   - `enabled: false` means the quota is **not** enforced, so the redaction has another cause (permissions, plan). The quota is not the problem.
   - An error or empty response, see "The quota check is not working" below.
2. Check the same thing directly in Dragonfly (section "Checking Dragonfly").

### Why it happens
- Quota is counted per user, across the API and across exports. An export of N items uses up to N quota.
- Items already read in the window do not count again, so re-reading is free.
- The redaction depends on two things: the user has the `getTranscript` permission **and** is within the quota (`unlessHasPermissionAndWithinQuota` in `src/hooks/redaction.ts`). A user without the permission is always redacted, whatever the quota says.

### Grant a user a fresh quota
Delete their three keys (see "Reset a user"). The next access starts a new window.

---

## 2. "How is the quota configured / how do I change it?"

`config/default.json`:

```json
"quotaChecker": {
  "enabled": true,
  "quotaLimit": 200000,
  "windowDays": 30
}
```

Override per environment in the git-ignored `config/production.json` or `config/development.json`. All three keys are required by the schema, even when `enabled` is false.

| Change | How |
| --- | --- |
| Raise or lower the limit | Edit `quotaLimit`, restart the API. |
| Change the window | Edit `windowDays`, restart the API. |
| Turn it off | `"enabled": false`, restart. `/quota` then returns `{ "enabled": false }`. |

Things to know before changing:
- **Active windows keep the old bloom filter.** Each user's filter is sized with the `quotaLimit` in force when their window started. Lowering the limit applies immediately, because the counter is compared with the new value. Raising it works too, but the filter's false-positive rate degrades past its original size. For a clean switch, delete the affected users' keys (see "Reset a user") or wait for the windows to expire.
- The limit is global. There is no per-user or per-plan limit.
- **Confirm what is active** in the startup log:
  - `Quota checker is enabled with a limit of 200000 requests per 30 days.`
  - `Quota checker is disabled.`
  - `Quota checker is disabled because Redis is disabled.`

---

## 3. "An export is refused or stuck"

| Symptom | Likely cause | Check / fix |
| --- | --- | --- |
| HTTP **409 Conflict**, "You already have an export in progress" | The running-export guard found an `EXP` job of the user in status `REA`, `RUN` or `STO`. The error data has the `jobId`. | Look at the job row (below). If it is genuinely stuck, set its status to `ERR`. |
| HTTP **429** on export | The hourly export throttle (when enabled). | Wait, or reset the bucket in Dragonfly (`RL:<uid>:search-exporter`). |
| Export finishes but full text is missing for many rows | The user ran out of quota during the export. Redaction still applies row by row. | Check `GET /quota`, see section 1. |
| Export never finishes | The job crashed. The job handler does not mark failed jobs as `ERR`. | See "A stuck export" below. |

### A stuck export
```sql
SELECT id, status, creator_id, date_created
FROM jobs WHERE type = 'EXP' AND creator_id = <userId> ORDER BY id DESC LIMIT 5;
```
Check the table and column names against your schema. They follow the Sequelize model in `src/models/jobs.model.ts`.
- A `RUN` job older than 12 hours is **ignored** by the guard on its own, so the user is unblocked automatically after 12 hours.
- To unblock now, set the row's status to `ERR` (or `RIP`).
- Look for the job in the API logs: `Processing job <id> exportSearchResults` and `Export job ... completed`.

### Export size cap (planned)
The cap is not implemented yet. When it is, it will be `media.exportMaxItems` (default 100,000), next to `media.exportFolder`. To raise or lower it you will edit the value in the environment config and restart. Exports above it will be rejected with a 400 that includes `total` and `maxItems`. Until then, an export has no size limit except the user's quota (and only for the transcripts).

### Export throttle (planned)
It will be a rate-limit resource, `search-exporter`, with `capacity: 1` and `refillRate: ~0.000278` (1/3600 per second). Giving the resource its own `enabled: true` turns it on without enabling the rate limiter globally. Change the refill rate to change the interval.

---

## Checking Dragonfly

The quota and the rate limiter both live in Dragonfly (a Redis-compatible server, run with docker compose). Quota keys are in the default database (db 0). Celery uses db 4 and 5.

```bash
docker compose ps                                    # find the service name
docker compose exec <dragonfly-service> redis-cli    # open a shell
```

The local `docker-compose.yml` in the repo defines a plain `redis:alpine` service. Plain Redis has no bloom-filter commands (`BF.*`), which the quota check needs. Dragonfly has them. If you test locally against plain Redis, the quota check fails and the API **allows access** (see "fails open" below).

### Keys per user

The quota keys use the numeric user **id** (the database id, the same as `creator_id` in `jobs`). Rate-limit keys use the user **uid** instead.

| Key | Content |
| --- | --- |
| `user:<id>:count` | Unique items counted in this window |
| `user:<id>:first_access` | Window start (unix seconds) |
| `user:<id>:bloom` | Bloom filter of items already seen |
| `RL:<uid>:<resource>` | Rate-limit bucket for that user and resource |

All quota keys expire together at the end of the window.

### Common commands

```bash
GET user:42:count                 # items used
GET user:42:first_access          # window start
TTL user:42:count                 # seconds until the window resets (-2 = no window yet)
BF.EXISTS user:42:bloom <contentItemId>   # 1 = already counted, 0 = new
SCAN 0 MATCH user:*:count COUNT 1000      # who is tracked (do not use KEYS in production)
TTL RL:<uid>:search-exporter              # state of the export throttle (when enabled)
```

Reading a key that does not exist (`nil`, TTL `-2`) means the user has no active window. It starts at their next transcript access.

### Reset a user
```bash
DEL user:42:bloom user:42:count user:42:first_access
```

### The quota check is not working
The check **fails open**: any error talking to Dragonfly is logged and access is allowed. So "everything is readable" can mean the check is broken.
- API log: `Error checking quota:` means the check errored, so users are not limited.
- Startup log: `Quota checker is disabled because Redis is disabled.`, so check the `redis` config (`host`) and that Dragonfly is reachable.
- `Quota checker not initialized`: the Lua script did not load at startup. Look for an earlier error from `Error setting up quota checker`.
- Dragonfly restarting shows up as `LOADING` errors. The checker retries for a few seconds, then fails open.

---

## How it is tested

| What | Where | Run |
| --- | --- | --- |
| `/quota` service response (enabled, disabled, no negative remaining, unauthenticated) | `test/unit/services/quota/quota.class.test.ts` | `npx mocha test/unit/services/quota` |
| Running-export guard (statuses, other users and types, 12 h timeout) | `test/unit/services/search-exporter/runningExportGuard.test.ts` | `npx mocha test/unit/services/search-exporter` |
| Quota checker (script parsing, `LOADING` retries, state) | `test/unit/services/internal/quotaChecker.test.ts` | `npx mocha test/unit/services/internal` |
| Redaction when the quota is exhausted | `test/unit/services/content-items/content-items.hooks.test.ts` | `npx mocha test/unit/services/content-items` |
| The real Lua script against a live server (small quota, short window) | `test/integration/services/quotaChecker.test.ts` | `NODE_ENV=default npm run integration-test -- test/integration/services/quotaChecker.test.ts` (needs a Dragonfly/Redis with `BF.*`) |

All unit tests: `npm test`. Integration tests need a running server and are run separately with `npm run integration-test`.

To reproduce a quota problem by hand: set a tiny `quotaLimit` (for example `3`) in `config/development.json`, restart, read a few different content items with a test user, and watch `GET /quota` and `user:<id>:count` change.

## Related

- Spec (enforcement, the Lua algorithm, design decisions, planned work): [docs/specs/quota-checker-200k-limit.md](https://github.com/impresso/impresso-middle-layer/blob/master/docs/specs/quota-checker-200k-limit.md)
- Quota check implementation: [src/services/internal/quotaChecker/redis.ts](https://github.com/impresso/impresso-middle-layer/blob/master/src/services/internal/quotaChecker/redis.ts) and [lua/quotaCheck.lua](https://github.com/impresso/impresso-middle-layer/blob/master/src/services/internal/quotaChecker/lua/quotaCheck.lua)
- Redaction hook: [src/hooks/redaction.ts](https://github.com/impresso/impresso-middle-layer/blob/master/src/hooks/redaction.ts)
- Export job: [src/jobs/searchResults/exportSearchResults.ts](https://github.com/impresso/impresso-middle-layer/blob/master/src/jobs/searchResults/exportSearchResults.ts)
- Config schema: [src/schema/app/configuration/config.json](https://github.com/impresso/impresso-middle-layer/blob/master/src/schema/app/configuration/config.json)
