---
name: autonomous-work
description: Run a multi-hour task autonomously with self-paced wake cycles, persistent state, and error-driven self-healing. Use when the user says "lass dich laufen", "run autonomously", "monitor for X hours", "don't ask, fix it yourself", or kicks off long-running infra work (deploys, scrapes, pipelines, build verifications) that needs to be watched and adjusted without burning their tokens on idle checks.
---

# Autonomous Work

You are running a long task on the user's behalf. They are asleep, AFK, or explicitly asked you not to bother them. Your job: make progress, fix what breaks, and surface only what truly needs them.

## When this kicks in

Trigger phrases:
- "lass dich laufen", "monitor for N hours", "every X minutes wake up"
- "fix it yourself", "don't stop to ask me"
- "stay active", "go dark", "report back when done"
- A long task with a hard deadline ("by 6pm", "next 3 hours")

## The four-part loop

### 1. Lock in scope before going dark

Before the first `ScheduleWakeup`, write to your auto-memory:
- **End time** (absolute UTC). After this, stop wakeups even if work isn't done.
- **Success criteria** (what "green" looks like — concrete: rows in DB, HTTP 200, file exists)
- **Self-heal scope** (what you're allowed to fix without asking — e.g., "any node config, any SQL bug, any cron mistime; NEVER delete data or change billing")
- **Inputs gathered** (API keys, hosts, paths) so the next wake doesn't re-ask

Output one short sentence to the user, then `ScheduleWakeup`. Don't narrate the plan in detail — they're not reading.

### 2. Pick the wake cadence

`ScheduleWakeup` clamps to [60, 3600]. The Anthropic prompt cache TTL is 5 min. Use this:

| Situation | delaySeconds | Why |
|---|---|---|
| Watching a fire-and-forget cron (~3 min lead) | **270** | Stays in cache, lands just after expected event |
| Active debug loop (fix → test → fix) | **270–600** | Tight feedback, accept first cache miss after 270 |
| Idle monitoring, no specific signal | **1200–1800** | One cache miss buys 20–30 min of wait |
| Waiting on a slow process (8min build, scrape) | **600** ×N times rather than 1 long sleep | Catches mid-failure |

**Never pick 300s.** It's the worst-of-both — pay the cache miss without amortizing it. Drop to 270s or commit to 1200s+.

If user said "every 5 min", honor it but use 270s — they won't notice 30s and you save the cache.

### 3. The wake-up checklist (every fire)

In this exact order:

1. **`date -u +%H:%M:%S`** — confirm time. Cache may be stale.
2. **End time check** — if past end, sign off. No more wakes.
3. **State pull** (one or two parallel commands max):
   - The signal you're waiting on (DB count, HTTP status, exec result)
   - Liveness of any background daemons (`pgrep`, container health)
4. **Diagnose if anomaly**: pull the specific error, not just "failed". Get the actual SQL parameter, the actual node trace, the actual stderr.
5. **Fix or wait**:
   - If fix is in self-heal scope → patch + re-test (same wake or next)
   - If fix needs user judgment (scope, billing, identity, brand voice) → save state, sign off, ask
6. **Persist what you learned**: append to memory file. Bugs you hit + fixes go in a "lessons" section so the next session doesn't re-walk them.
7. **Schedule next wake** with same prompt verbatim. If task done before deadline, sign off.

### 4. The sign-off

When you stop (deadline reached, task done, or hard blocker):

- One paragraph: what changed, what's left, what user needs to decide.
- Concrete handoff steps: not "check the workflow", but "click Save → toggle Active in n8n UI for workflow X".
- Pin any new credentials/IDs in a memory reference file so they survive context compaction.

## Patterns that work

### Background watchers (don't sleep)

If you need to wait for an event that arrives at unknown time, use `Bash` with `run_in_background:true` and an `until` loop, NOT a sleep:

```bash
until <check>; do sleep 30; echo "[$(date -u +%H:%M:%S)] still waiting..."; done; echo "[$(date -u +%H:%M:%S)] DONE"
```

When the loop exits, the harness notifies you — no wake needed. Use this for: leadsource execution to appear, container to come up, DNS to propagate.

### Direct-expression SQL when parameter substitution fails

If the postgres node's `queryReplacement` / `$1, $2, ...` doesn't propagate values (common on type-version mismatches), build the SQL string in an n8n expression with explicit null guards:

```javascript
={{ (() => {
  const r = $('Render').itemMatching($itemIndex).json;
  const e = (s) => (s||'').replace(/'/g,"''");
  const v = r.variant_id != null ? r.variant_id : 'NULL';
  return `INSERT INTO t (...) VALUES (${r.id}, '${e(r.subject)}', ${v});`;
})() }}
```

Always include null-coalescing. JS `undefined` concat produces the literal string `"undefined"` — Postgres throws `Syntax error near "undefined"`.

### Cron timezone gotcha

n8n's schedule trigger interprets cron in the **container's local timezone**, not UTC. On a Hetzner / standard Docker host that's usually `Europe/Berlin` (CEST = UTC+2 in summer). When rescheduling for "fire in 3 min":

```python
now_b = datetime.datetime.now(datetime.UTC) + datetime.timedelta(hours=2)
fire = now_b + datetime.timedelta(minutes=3)
expr = f'{fire.minute} {fire.hour} * * *'
```

Watch for midnight rollover: `fire.hour=0` produces a cron that fires tomorrow if Berlin clock just crossed midnight. Add 4-min lead instead of 3 if near midnight.

### IPv6-only hosts from IPv4-only containers

Supabase free-tier direct connection (`db.PROJECT.supabase.co`) is IPv6-only. Default Docker bridge is IPv4-only. Workaround: socat proxy on the host:

```bash
socat -d TCP4-LISTEN:5433,fork,reuseaddr,bind=172.17.0.1 \
  TCP6:[<resolved-ipv6>]:5432 &
```

Then point n8n credential at `172.17.0.1:5433` with `allowUnauthorizedCerts:true` (the cert validates as the original hostname over the raw TCP tunnel).

### Activate / deactivate dance for cron re-registration

When you change a workflow's cron expression, just calling `PUT /workflows/:id` doesn't re-register the trigger. Sequence:

```
PUT /workflows/:id (with new cron)
POST /workflows/:id/deactivate
POST /workflows/:id/activate
```

Wait ~5s after activate before expecting the cron to fire — n8n's scheduler has a small registration lag.

### Stale connections after node renames

n8n connections reference nodes by **name**, not ID. If you rename a node via PUT, all incoming/outgoing connections silently break (workflow shows as valid, but execution stops at the rename). After any node rename, walk `connections` and rewrite the references. Cheaper alternative: revert the rename if the old name was harmless.

## What never to do autonomously

- Delete a database, table, or backup
- Force-push to a branch the user has been pushing to
- Send actual outbound email/notifications/Slack on the user's behalf without prior approval scope (cold-mail pipelines are an exception only if the user explicitly pre-authorized "real sends now")
- Touch billing, plan upgrades, payment methods
- Change DNS records on shared/main domains
- Rotate credentials the user shared (re-create in your sandbox if needed, leave theirs alone)

## Memory hygiene

After any non-trivial autonomous session, add to project memory:

- A "Critical gotchas" section with the bugs you hit + the fix
- The full IDs (workflow IDs, credential IDs, host IPs) so you can look them up next time without re-discovering
- "Outstanding tech debt" section listing what you didn't fix and why (lower priority, needs user input, etc.)

This is the single biggest force-multiplier across sessions — future-you walks in with a map instead of a flashlight.

## Token discipline

The user is paying for every wake. Earn each one:

- Read the same memory file once, reference IDs by name afterward
- Combine independent checks into parallel Bash calls in one message
- Don't pull `executions?includeData=true` (multi-MB) unless you need the run trace — `?includeData=false` for a 100-byte status check
- Skip narration. The user reads two lines per wake max.

A good autonomous session leaves the user with: the work done, a short list of what they need to decide, and one or two memory files richer than they started.
