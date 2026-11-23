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
