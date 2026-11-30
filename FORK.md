# Fork notes

This is a fork of [every-app/open-seo](https://github.com/every-app/open-seo), used to self-host OpenSEO on Cloudflare (`pnpm deploy:selfhost`, Cloudflare Access sign-in). This file lists every change the fork carries on top of upstream, so updates don't lose them.

## Changes carried on top of upstream

### Configurable Cloudflare Access sign-in length (`3a82a623`, 2026-11-23)

- **Why:** Cloudflare Access defaults to 24h sessions, so the Claude Desktop MCP connector had to sign in again every day.
- **What:** a new optional env var, `ACCESS_SESSION_DURATION` (Go duration, e.g. `720h`). It sets both the Access application's session duration and the Managed OAuth grant session that MCP clients use.
- **Files:** `deploy/alchemy/alchemy.access.ts` (`emailAccessGate` takes `sessionDuration`), `deploy/alchemy/alchemy.run.ts` (reads the env var), `deploy/.env.selfhost.example` (documents it).
- **Set in `.env.selfhost`:** `ACCESS_SESSION_DURATION=720h` (30 days).
- **Don't change it in the Cloudflare dashboard.** Every deploy rewrites the Access application, so dashboard edits are lost.
- **When merging upstream:** if `emailAccessGate` or the self-host Access call changes, re-apply this change. If upstream adds an equivalent setting, switch to it and drop this entry.

### Rank checks keep a miss two reads confirm (2026-11-30)

- **Why:** scheduled runs ended "Checked 32 of 34" with keywords "Not checked", although DataForSEO had finished and charged for every search. When a keyword that ranked before comes back "not found", the run searches it a second time. Upstream then deletes the result if the second search also misses (`dropSuspectMisses`), to guard against Google's fake results pages. So a real drop out of the top 50 showed as "Not checked" and kept last week's position. Upstream issue: [every-app/open-seo#580](https://github.com/every-app/open-seo/issues/580).
- **What:** a "not found" is kept when two reads both got a results page and both missed. A miss with only one page behind it (second search failed, or the read window had passed) is still dropped as before. No extra searches, and the cost estimate is unchanged.
- **Trade-off:** if Google serves a fake page twice in a row, the keyword shows as dropped out for that week instead of keeping its old position.
- **Files:** `src/server/workflows/rankCheckRetries.ts` (`PairReads.answered` became a `pages` count, plus `CONFIRMING_PAGES`), `src/server/workflows/rankCheckPaths.test.ts`.
- **Deploying:** deploy outside a rank check run (not Monday 06:00–08:00 UTC). A run in flight replays saved step output that has `answered` instead of `pages`.
- **When merging upstream:** if `rankCheckRetries.ts` conflicts, re-apply the rule "don't drop a miss with two pages behind it". If upstream fixes #580, take their version and drop this entry.

## Updating from upstream

```bash
git pull --no-rebase upstream main   # the fork has its own commits, so a plain pull refuses
CI=true pnpm install                 # pnpm aborts without a TTY otherwise
git push origin main
pnpm deploy:selfhost --yes
```

- If the deploy fails with "Cloudflare OAuth refresh failed" or a missing `access:write` scope, run `pnpm alchemy login deploy/alchemy/alchemy.run.ts --configure` in your own terminal. Answer yes to "Customize OAuth scopes?" and select `access:write`.
- After deploying, disconnect and reconnect the OpenSEO connector in Claude Desktop, then start a new chat. Claude Desktop keeps the tool definitions from its last connection, so tools whose output changed fail with "Structured content does not match the tool's output schema" until it reconnects.
- `.env.selfhost` leaves `AUTH_MODE` unset, which keeps Cloudflare Access sign-in. Don't copy in the upstream template's `AUTH_MODE=password`.

## Update history

- **2026-11-23:** merged upstream v0.1.31 (`ff1d72ea`). This brought in the `google.com/goto` SERP link fixes (#1135, #1164) and the Workers Paid subrequest limits (#1347). Resolved conflicts in `docs/SELF_HOSTING_CLOUDFLARE.md` and `scripts/selfhost-deploy-preflight.mjs` by taking upstream's versions.
