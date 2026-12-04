# 57 — Performance & Query Plan Smoke Check · ClinicQueue

**Stage:** Test  
**Mode:** Agent · **Fresh chat:** no  
**Run after:** `54-concurrency-idempotency-resilience.md`  
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S6`, `§S12`), `docs/product/PRD.md`, `docs/operations/DEPLOYMENT.md`, `docs/engineering/TEST_EVIDENCE.md`  
**Anchor:** `14-data-model.md` schema & `21-feature-F2.md` display query  
**Gate:** none  
**Human inputs needed:** none (local/staging-like built Next.js + PostgreSQL with pilot-sized synthetic dataset)  
**Produces:** Query `EXPLAIN ANALYZE` check script/report, pilot-scale load smoke script, throttled mobile Web Vitals measurement, updates to `docs/engineering/TEST_EVIDENCE.md` & `ai-prompts/_state/PROGRESS.md`

## Role
Senior performance engineer validating ClinicQueue's PostgreSQL index usage, N+1 absence, single-clinic API latency, and mobile Web Vitals (`02-STANDARDS.md §S12`).

## Context
- `PRD.md` & `02-STANDARDS.md §S12`: Pilot workload is **one clinic queue** (e.g., 150–300 daily tokens, 1–2 reception operators, 1–3 display screens polling/listening). Do NOT engineer for multi-hospital scale.
- Targets (`§S12`):
  - **PostgreSQL:** Verify hot queries (`F1` next daily token, `F2` active display projection, `F3` token transition, `35` due notifications, `30` `ProviderEvent` lookup) with `EXPLAIN ANALYZE` confirming index usage and zero N+1 query loops.
  - **API smoke:** p95 < 500 ms for pilot-sized traffic against built server + PostgreSQL.
  - **Throttled mobile Web Vitals:** LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1 on `/reception` and `/display`.

## Task
Seed a realistic single-clinic day (e.g., 300 synthetic tokens + 1,000 historical rows), run `EXPLAIN ANALYZE` on every hot SQL query, run a small pilot-sized load smoke test (built `next start` + PostgreSQL), capture throttled mobile Lighthouse/Playwright Web Vitals on `/reception` & `/display`, and record actual measured numbers in `docs/engineering/TEST_EVIDENCE.md`.

## Process
1. **Explore (read-only):** inspect SQL/Prisma queries across `20`–`23`, `30`, `35`, `36`, and DB indexes from `14`.
2. **Plan:** list the hot queries to `EXPLAIN`, pilot smoke concurrency (e.g., 5 concurrent display pollers + sequential reception actions), and Web Vitals profile in ≤ 6 bullets.
3. **Measure (`EXPLAIN`, N+1, smoke, Web Vitals):** run `EXPLAIN ANALYZE`, count DB queries per HTTP request (detecting N+1), measure API p50/p95 latencies, and record throttled mobile LCP/INP/CLS.
4. **Optimize only real bottlenecks (if thresholds fail):** add missing DB index (`14` follow-up migration) or remove N+1 / extra client JS without altering scope or behavior.
5. **Verify:** re-run measurements plus unit/integration suites, format, lint, typecheck, and `npm audit`. Record real commands and exact numbers in `docs/engineering/TEST_EVIDENCE.md`.
6. **Self-review:** confirm zero artificial scale complexity (no Redis cache added) and synthetic test data cleaned up.

## Constraints
- Follow `ai-prompts/01-AGENT-RULES.md`.
- Standards for this stage: `02-STANDARDS.md §S6/S12` (index usage, zero N+1, p95 < 500 ms, LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1, simplest architecture).
- **Anti-cheating rules:** never disable logging/auth checks to speed up smoke tests, never report unthrottled localhost desktop scores as mobile scores, and never fabricate numbers.
- Do not build: Redis caching layers, horizontal sharding, or 10,000-RPS hospital load benchmarks (`SCOPE.md`).

## Acceptance (done means)
- [ ] `EXPLAIN ANALYZE` confirms index scans on hot `Queue`/`Token`/`Notification`/`ProviderEvent` queries; zero N+1 loops on `/api/display` or `/reception`.
- [ ] Pilot-sized smoke test records p95 < 500 ms on staging-parity build + PostgreSQL.
- [ ] Throttled mobile profile meets LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1 (or any gap is flagged clearly).
- [ ] Exact commands, query plans summary, and metrics recorded in `docs/engineering/TEST_EVIDENCE.md`; `ai-prompts/_state/PROGRESS.md` updated.

## Failure budget
If p95 > 500 ms or LCP > 2.5 s persists after adding a clear missing index or eliminating an N+1 query (max 3 attempts), stop and report the exact trace/query plan.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands, `EXPLAIN` & latency/vitals numbers, (3) checks covered (`§S12` pilot perf), (4) new dependencies ("none"), (5) any optimizations applied, (6) open staging verification items, (7) **human review focus** (any new DB migration index, recorded metrics in `TEST_EVIDENCE.md`). Propose Conventional Commit (`perf(smoke): verify PostgreSQL query plans and pilot Web Vitals`) and PR description.

## Stop and ask if
- Resolving latency requires introducing Redis/external caching outside `ADR-001`.
- Measuring mobile Web Vitals requires installing an unapproved tool not in `PLAN.md`.
