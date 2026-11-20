## Symptoms

Bull jobs fail and the middle-layer logs show:

```
ReplyError: ERR Error running script (call to <sha1>): @user_script:122: -ERR Out of memory
    at parseError (/impresso-middle-layer/node_modules/redis-parser/lib/parser.js:179:12)
```

The sha1 is a Bull Lua script, and the queue name (e.g. `bull:removeAllCollectionItems:active`) appears in the trace. The queue is a **victim**, not the cause: Dragonfly is full and, with `maxmemory_policy: noeviction`, rejects every write.

## Root cause (incident of Nov 2026)

The `cache:solr:*` keys (cached Solr responses written by impresso-middle-layer) filled the instance.

- ~497k string keys, 7.78 GB, 99.97% of all keys
- Average ~15 KB per key, largest single key ~8 MB
- TTLs of ~25-30 days (observed 2,197,001 s and 1,819,894 s remaining), far too long for this volume
- Bull data was negligible (70 hashes, 5 zsets, 4 streams)

## 1. Diagnose

Open a shell in the container:

```bash
docker exec -it <container_name> redis-cli
```

### Confirm memory is full

```
INFO memory
```

Compare `used_memory` to `maxmemory`. If they are nearly equal, that's the problem. Also note `maxmemory_policy` (`noeviction` means writes are rejected, not evicted).

### Find what is using the memory

Look at the `type_used_memory_*` lines in `INFO memory`. In this incident `type_used_memory_string` was ~98% of the total.

Then find the big keys. **This is a flag of `redis-cli`, not a command inside the prompt** (typing `bigkeys` in the prompt gives `unknown command`). Run it from the host:

```bash
docker exec -it <container_name> redis-cli --bigkeys -i 0.01
docker exec -it <container_name> redis-cli --memkeys -i 0.01
```

`--memkeys` ranks by actual memory and is better for large strings. `-i 0.01` sleeps between scan steps to go easy on the instance.

### Check TTLs on the suspect keys

```
SCAN 0 MATCH cache:solr:* COUNT 20
TTL "<one of the keys>"
```

`-1` means no expiry. A very large positive number (millions of seconds) means a very long TTL.

## 2. Fix now: free memory

The cache can be deleted safely, since it repopulates on demand. Run from the **host**, not inside `redis-cli`.

Test batch first (50k keys, ~10% of the cache):

```bash
docker exec <container_name> redis-cli --scan --pattern 'cache:solr:*' | head -n 50000 \
  | xargs -r -n 500 docker exec -i <container_name> redis-cli UNLINK
```

Check `INFO memory`. In the incident this took `used_memory` from 8.33 GB to 6.79 GB. Then delete more, or everything, until usage is comfortably low (under ~50% of `maxmemory`):

```bash
docker exec <container_name> redis-cli --scan --pattern 'cache:solr:*' \
  | xargs -r -n 500 docker exec -i <container_name> redis-cli UNLINK
```

Notes:

- Use `UNLINK`, not `DEL`: it frees memory without blocking the server.
- Prefer deleting the namespace over `FLUSHALL`. `FLUSHALL` also wipes Bull's repeatable job definitions (e.g. `downstreamServiceHealthCheck`), which the app would need to re-register.
- `used_memory_rss` can stay higher than `used_memory` after deletes. Dragonfly reuses freed memory internally, so this does not block writes.

## 3. Verify recovery

```
SET healthcheck:test 1 EX 60
GET healthcheck:test
```

Expect `OK` and `"1"`. Then check the queues and failed sets:

```
LLEN bull:<queue>:active
LLEN bull:<queue>:wait
ZCARD bull:<queue>:failed
```

- Empty `active`/`wait` means nothing is stuck. This does not by itself prove writes work, hence the `SET` test above.
- Jobs in `failed` are not retried automatically unless `attempts` is configured. Retry them or re-trigger them from the app.
- Stalled jobs left in `active` are retried by Bull on its own.
- Watch the app logs for a few minutes to confirm the `Out of memory` errors have stopped.

## 4. Prevent recurrence

Clearing the cache is a stopgap. Without these changes it will fill again.

1. **Shorter TTL** on `cache:solr:*` writes in impresso-middle-layer (hours to a day or two instead of ~30 days).
2. **Size cap:** do not cache responses above a threshold (e.g. 256 KB). An 8 MB entry is a sign of queries that should not be cached.
3. **Compress values** (gzip/brotli) before storing. Solr JSON typically compresses very well.
4. **Separate instances:**
   - Queue instance: small, `noeviction`, holds Bull.
   - Cache instance: `--cache_mode=true` (evicts old entries instead of failing), holds `cache:*`.

   This way a full cache can never take down the job queue.
5. **Alert at 80% of `maxmemory`** on every Dragonfly instance (see below).

To find the code that writes the cache:

```bash
grep -rn "cache:solr" --include=*.js --include=*.ts .
# if the prefix is built dynamically:
grep -rniE "cache:|setex|\.set\(.*EX|ttl" --include=*.js --include=*.ts src | grep -i solr
```

## Monitoring

Print memory usage as a percentage of `maxmemory` (suitable for cron/alerting):

```bash
docker exec <container_name> redis-cli INFO memory \
  | awk -F: '/^used_memory:/{u=$2} /^maxmemory:/{m=$2} END{printf "%.0f%%\n", u/m*100}'
```

Without awk, just compare the two values by hand:

```bash
docker exec <container_name> redis-cli INFO memory | grep -E "^(used_memory|maxmemory):"
```

Also check growth: note `used_memory` now, check again in a day, and extrapolate to `maxmemory` to see how many days of headroom remain.

## Quick reference

| Step | Command |
|---|---|
| Memory state | `INFO memory` |
| Biggest keys (by memory) | `redis-cli --memkeys -i 0.01` (from host) |
| Key TTL / type / size | `TTL key`, `TYPE key`, `MEMORY USAGE key` |
| Free memory | `--scan --pattern 'cache:solr:*' \| xargs -r -n 500 ... UNLINK` |
| Write test | `SET healthcheck:test 1 EX 60` |
| Failed jobs | `ZCARD bull:<queue>:failed` |

## Status of follow-ups

- [ ] TTL reduced in impresso-middle-layer
- [ ] Size cap added for cached Solr responses
- [ ] Cache moved to its own instance with `--cache_mode=true`
- [ ] 80% memory alert in place on all Dragonfly instances
- [ ] Sibling instance (2.77 GiB limit, `noeviction`) checked for the same `cache:solr:*` pattern
