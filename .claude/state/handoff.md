# Handoff

Last updated: 2026-12-29

<!-- ของสด: งานถึงไหน คิวอะไรต่อ ติดคำถามอะไร — โหลดเข้า context ทุก session ผ่าน
     CLAUDE.md import · อัปเดตผ่าน /ugt-handoff ตอนจบทุก work chunk แล้ว commit
     ความรู้ถาวรไม่อยู่ไฟล์นี้ → docs/project-context/ · มติ → docs/adr/
     ห้ามใส่ secrets / ค่า .env — ไฟล์นี้ถูก commit -->

## In progress

- Nothing in progress. The 2026-12-24/25 changes below are on prod (build #5, 2026-12-25): https://ugtweb.ube.co.th/ugt-lube-monitoring · https://ugtweb.ube.co.th/ugt-lube-monitoring-dev

## Next

- Not confirmed on prod after the 2026-12-25 dependency update: SSO login/logout, a page with data, PDF export
  (the owner confirmed login/logout and PDF export on dev)
- Admin values are in `.env` / `.env.dev` / `.env.local` (2026-11-19). **`.env.local` still points at the prod DB
  `UGT_LubeMonitoring`** — switch it to `UGT_LubeMonitoring_DEV` before `npm run dev`. Dev live test left BLOCKED:
  a `SiteAccess`-limited second account, lab Excel re-import overwrite prompt, logout · the compose `cron` service (prod only)
- Prod: the first SSO login on an empty DB takes `/admin/setup` and becomes Administrator — the owner should be
  first (not checked whether anyone has logged in yet) · check the compose `cron` service runs the weekly digest (Monday 13:00) · no tests on prod
- Code-review leftovers (not fixed, none breaks the system): permission keys as string literals (~60 call
  sites, `requirePermission(perm: string)` in `lib/actions/guards.ts`) · audit actions `'INSERT'`/`'UPDATE'`
  as literals not `AUDIT_ACTIONS` · `saveReading` audits even when nothing changed · duplicated `authorized()`
  in both cron routes and table-only twins in `lib/actions/attachments.ts` · missing `Id` on 3 tables (see
  architecture.md ⚠ deviation)

## Open Questions

- None

## Done (newest first — keep only ~10; older history lives in git and board.md)

- 2026-12-25 Released to prod (PR #7, `c001cb6`, prod #5 SUCCESS): the two items below; health and login page OK
- 2026-12-25 Dependency advisories (PR #5, `dcffaa4`): `cross-spawn` 7.1.2 (critical), `tedious` 20.6.0, `dompurify`
  3.5.2, overrides `mysql2` ^3.27.0 and `effect` ^3.22.5; Prisma stays 7.9.1 (keep `prisma` and `@prisma/client` on the
  same version: `npm audit fix` moves only the CLI). `npm audit` = 0, 242 tests pass, dev #8 OWASP + Quality Gate pass
- 2026-12-24 Build mail uses `NOTIFY_FROM` instead of `SMTP_FROM` (PR #4, `Jenkinsfile`)
- 2026-11-19 Live test on dev (build #4) vs upstream `theerametViset/UGT-lube-monitoring` (head = our `9a0b9d6`):
  17 PASS · 0 FAIL · 3 BLOCKED (a `SiteAccess`-limited user, lab Excel overwrite prompt, logout). Mail: report +
  digest test sent through the org relay with `dev-mode:enable` on the admin role (both reached the inbox — confirmed by the owner; permission removed after).
  Scoring code (`lib/scoring/*`, `lib/viscosity-limits.ts`) identical to upstream after prettier; a `[TEST]` reading
  scored 45/Warning on dev = upstream `getDeductionBreakdown`. Every upstream page exists; differences = ADR 0001/0004/0005.
  `[TEST]` machine deleted (readings + file cascade). Audit time shows UTC — same as upstream (`created_at.slice`)

- 2026-11-19 OWASP leftovers on `develop`: `package.json` `overrides` pin `mysql2` ^3.24.6 (GHSA-3f6p-5ww8-9rcr,
  GHSA-rgwj-5xj2-c3m3 — pulled in by `better-auth` + `prisma`) and `deepmerge-ts` ^8.0.2 (GHSA-ggr8-5vv4-36mx — used
  by `@prisma/config` to merge `prisma.config.ts`; `prisma validate`/`generate` still work) · Sonar S2245: work-order
  default in `components/drilldown/MaintenanceTab.tsx` uses `crypto.getRandomValues` · drop the overrides once
  prisma/better-auth ship the fixed versions themselves

- 2026-11-19 OWASP fix on `develop`: `nodemailer` 7.0.13 → 10.6.0 (20 advisories, `@types/nodemailer` removed —
  v10 ships its own types; `lib/email.ts` unchanged) · `vite` 8.3.2 → 8.3.8 (test-only, 6 advisories) · checked with
  tsc, lint, full tests, build and a real SMTP send (3 recipients, Thai subject, attachment) to a local SMTP sink
- 2026-11-19 Plugin 4.93.0/4.93.1 env standard: `.env` + `.env.dev` created locally (gitignored, fresh
  `BETTER_AUTH_SECRET`/`CRON_SECRET` per file, URLs on `https://ugtweb.ube.co.th`, DB user/password + Keycloak
  secret `CHANGE_ME`) · `.env.local` + `.env.example`: `KEYCLOAK_ISSUER=…/keycloak/realms/ugt`, client
  `ugt-lube-monitoring-dev`, app name `(DEV)` · `Jenkinsfile`: dev build bakes `NEXT_PUBLIC_APP_NAME … (DEV)`,
  app URL on ugtweb · `docs/admin-handoff.md` table G = 2 Keycloak clients, return table asks 2 secrets
- 2026-11-18 DBA script `docs/admin-db-setup.sql` (ADR 0009): one SQL Server for prod + dev, owner login `db_owner`
  + `dbcreator`, default DB `UGT_LubeMonitoring_DEV`, same shape as `ugt-rd-laboratory` (SQLCMD mode, idempotent,
  `Thai_CI_AS`, RCSI ON, Recovery FULL, compat 150 = SQL Server 2019+, login/password stay `CHANGE_ME`) · table A
  of `docs/admin-handoff.md` links it · dev DB renamed `_DEV` · not run on a SQL Server yet
- 2026-11-18 Owner decisions (ADR 0008): D1 keep — no-role users still see the dashboard · Spec 5 keep — oil-change
  due stays `last_update + oil_change_months` · kit sync 4.89.0 → 4.91.1 (`lib/org-email.ts` + test from the kit,
  `audit-actions.ts`/`admin-setup.ts` restamped, `ORG_EMAIL_DOMAINS=ube.co.th,ube.com` in `.env.example`) —
  plugin PR #70 was merged and released in 4.91.0

- 2026-11-18 `/code-review` of PR #1 (Standards + Spec) → fixed in `c0d0ed8`: deploy runs `prisma db seed`
  (`Jenkinsfile`) · CHECK `Assets_Health_ck` 0–100 (new migration) · `/admin/audit` → 308 `/admin/audit-logs`
  (`next.config.ts`) · download 404 without `attachments:read` (+ `route.test.ts`) · `/admin/notifications`
  shows `SMTP_FROM` read-only, `EmailPayload.from` removed · `saveOilBatch` hides raw DB errors. Re-tested in
  the smoke stack (seed re-run adds 0, real PDF round-trip identical SHA-256)
- 2026-11-18 D2 closed: the owner's role matrix gives Viewer every menu incl. Data Entry (read-only) —
  `DEFAULT_ROLES` in `lib/permissions.ts` matches the matrix row for row
- 2026-11-17 System test, container mode (`docker-compose.smoke.yml`): 33 PASS · 3 FAIL fixed and re-run
  (upload 10–20 MB, standard editor shown as a raw id, `/admin/setup` without audit) · BLOCKED: compose `cron`
  service (not in the smoke stack), Thai sort order
- 2026-11-16 Org infra rules (ADR 0007): no shadow DB, owner login for prod+dev, two Jenkins Pipeline jobs,
  scheduled jobs in the compose `cron` service (busybox crond), nginx described in words · kit sync to 4.89.0
