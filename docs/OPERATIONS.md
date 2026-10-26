# 校历 operations

Last normalized: 2026-09-27
Owner: suen
Lifecycle: active
Data class: anonymous_aggregate
Documentation status: generated from local source, Git/GitHub audit, project catalog, and live Cloudflare inventory; unresolved facts remain fail-closed.

## Quick start

- Canonical local path: `/Users/ylsuen/CF/sites/tools/calendar` (`/Users/ylsuen/CF/calendar` remains a compatibility symlink)
- Git authority: `ieduer/bdfz-calendar`
- Current production source: `main` / `fc4a1efdfac89e7c84cd72793183c5c06c88667c`
- Runtime config: `calendar/wrangler.toml` (name `bdfz-calendar`)
- Current state: [PROJECT_STATE.md](../PROJECT_STATE.md)
- Workspace resource routing: [project resource index](../../reports/operations/project_resource_index.md)
- Documentation standard: [project operations standard](../../runbooks/project_operations_documentation_standard.md)
- Production mutation is forbidden until exact owner, target, bindings, backup, verification, and rollback have fresh readback.

## Existing project documentation relationship

This `docs/OPERATIONS.md` is the single project-local operations entrypoint.
Existing detailed manuals remain authoritative annexes for their exact scope;
historical handovers and ledgers are evidence, not current state.

- [docs/MAINTENANCE_MANUAL.md](MAINTENANCE_MANUAL.md)

## Project and runtime inventory

| Project ID | Runtime type | Resource | Domains |
| --- | --- | --- | --- |
| `cal-bdfz-net` | `pages` | `bdfz-calendar` | cal.bdfz.net |

Live Cloudflare matching is metadata-only and does not prove application health:

| Resource | Live type | Readback | Detail |
| --- | --- | --- | --- |
| `bdfz-calendar` | Pages | verified 2026-09-27 | production branch `main`; canonical deployment `a2c20fd9-45fb-4359-9ba5-842c96d0bbd1`; source `fc4a1ef` |

## Authority and dependencies

- Project names: 校历
- Catalog owner: suen
- Data classes: anonymous_aggregate
- Identity modes: anonymous
- User Center required: false
- Pulse measurement: zone_host
- Runtime bindings: 0 names cataloged; names are intentionally omitted from this general handbook. Inspect the exact project config and live binding types under task-scoped authority.
- Shared User Center, APIS, nav, image, Pulse, App, clone-family, and VPS effects must be checked through workspace topic runbooks; this file does not weaken those gates.

## Resource location and restore

- Source authority: `/Users/ylsuen/CF/calendar`; Git/GitHub authority above.
- External/local build inputs, archived paths, receipts, retention, and hydrate commands not stated below are `review_required` and block deletion.

Current backup/restore authority: production `a2c20fd9-45fb-4359-9ba5-842c96d0bbd1`, immediate rollback `9252e04e-9c6c-41ad-9232-d392eb50d925` / `60f0a07` (preserves prep data). Refresh live baseline and use the registered release transaction for rollback. The 2026-09-27 release report below supersedes historical deployment references.

Historical catalog backup evidence:
- Cloudflare immutable Pages deployments: current=`7d53cf5e-1a2d-4145-8a7d-634f7ac854b3`, immediate previous accepted=`2c6c2d44-fb10-48ab-896f-c3a752af3a63`, secondary previous accepted=`82770eea-a79a-4d18-9b0e-ca5cb61b1044`

Historical catalog restore evidence (not current release authority):
- restore the immediately previous accepted code/assets by promoting production deployment `2c6c2d44-fb10-48ab-896f-c3a752af3a63`, then verify the custom domain and prior feed; `82770eea-a79a-4d18-9b0e-ca5cb61b1044` remains the secondary rollback anchor

Before deleting any local resource, satisfy the workspace path-preserving archive, remote readback, isolated restore, receipt, handbook, and project-state gates.

## Preflight and AI ownership

1. Read `/Users/ylsuen/CF/AGENTS.md`, this file, `PROJECT_STATE.md`, and linked annexes.
2. Inspect `git -C "/Users/ylsuen/CF/calendar" status --short` when Git-backed.
3. Inspect recent `reports/agent_action_log.jsonl` ownership.
4. Resolve the exact source, Worker/Pages/VPS/App target, domains, bindings, data, and rollback live.
5. Append a scoped `start` row before the first mutation.
6. Preserve unrelated dirty work; never reset, clean, broad-checkout, or stash another task's changes.

## Build, test, and local verification entrypoints

Detected package entrypoints (presence is not proof they currently pass):

- `npm --prefix "/Users/ylsuen/CF/calendar" run build`
- `npm --prefix "/Users/ylsuen/CF/calendar" run deploy`
- `npm --prefix "/Users/ylsuen/CF/calendar" run dev`
- `npm --prefix "/Users/ylsuen/CF/calendar" run prebuild`
- `npm --prefix "/Users/ylsuen/CF/calendar" run preview`

Run only commands supported by the current project toolchain and verify expected outputs in the project before using them as release evidence.

## Health and business-path verification

Catalog health probes:
- curl -sS -o /dev/null -w '%{http_code}\n' https://cal.bdfz.net/ # expected 2xx/3xx

Catalog contract checks:
- jq '.projects[] | select(.project_id=="cal-bdfz-net")' platform/project_verification_evidence.json

Also verify authentication boundaries, data read/write behavior, browser/device path, monitoring, clone-family and shared-hub regressions as applicable. HTTP 200 or a build alone is insufficient.

## Preview, deployment, and rollback

Catalog deploy commands (not authorization; fresh preflight remains mandatory):
- npm --prefix "/Users/ylsuen/CF/calendar" run deploy

Rollback/failback authorities:
- Cloudflare Pages deployment `2c6c2d44-fb10-48ab-896f-c3a752af3a63` is the immediate immutable rollback anchor; `82770eea-a79a-4d18-9b0e-ca5cb61b1044` is the secondary anchor. Use the authenticated Pages rollback/promotion workflow; never put credentials in this file.

For data-backed projects, immutable code rollback does not restore D1/KV/R2/DO/Queue state. Use backup/restore or backward-compatible forward-fix procedures verified for the exact resource.

## Monitoring, privacy, cost, and incidents

- Monitoring coverage: required
- Measurement: zone_host
- Never record secret values, cookies, sessions, private keys, raw student content, or sensitive payloads.
- Verify current logs, errors, cost/usage, limits, owner, stop condition, and incident runbook before representing runtime health.

## Verification standard

1. Source of truth: local/Git/GitHub authority above, refreshed before mutation.
2. Health probe: catalog probes above plus expected response semantics.
3. Contract/business path: catalog checks plus auth/data/UI/device behavior.
4. Deploy and forbidden actions: catalog command above; no deploy from dirty, duplicate, reconstruction, archive, or unverified source.
5. Dependency regression: matrix fan-out, shared hubs, clone family, App/VPS as applicable.
6. Backup/restore: catalog evidence above; missing exact evidence is blocking for writes/deletion.
7. Rollback/failback: catalog authority above, refreshed live before release.
8. Last verified: 2026-09-01 PDT against `https://cal.bdfz.net/` on production deployment `7d53cf5e-1a2d-4145-8a7d-634f7ac854b3`; Browser acceptance covered 360/390/430px tab hit-testing, the 390×844 day sheet, 1440×900 desktop, light/dark modes, console errors, asset hashes, and horizontal overflow.

## 2026-2027 first-semester release receipt

- Data source: authenticated Yuque lakesheet draft 71, sheet `26-27学年（高中部）`; private raw response was not persisted.
- Data scope: 34 dated important events, 91 cycle days, and 3 official undated notices; other divisions and the second semester remain absent rather than inferred.
- Data audit: 5 calendars, 511 events, 0 errors, 7 expected warnings.
- UI acceptance: fixed category palette with text labels; every white-on-category color pair is at least 5.37:1; no desktop or 390px horizontal overflow; mobile date sheet opens; browser console has no errors.
- Feed acceptance: new `2026-2027-high-all.ics` returns `200 text/calendar` and contains the 2026-09-01 opening and 2027-01-25 winter-vacation anchors.
- Capability fit: `no-new-capability`. The site remains a static Vite/React Pages direct upload with no new Cloudflare runtime, binding, data store, identity surface, shared-hub contract, or cost class.
- Fan-out: leaf-only; User Center, APIS, nav, Pulse, DNS, Companion, VPS, and other sites are `verified_no_change` by scope and source diff.
- Source/resource disposition: Git-tracked source and public source notes are `retain_hot`; no private Yuque raw extract was created; task-local build and browser-validation derivatives are `remove` at closeout.

## 2026-09-01 frontend clarity release receipt

- Scope: frontend presentation and interaction only. `src/data/schoolYears.ts` remained byte-identical at SHA-256 `0e4199cfd37b37a5f7ee703d630a495e9f6077ad12bf3d561ca87ff6004dddb2`; no shared widget, User Center, APIS, nav, Pulse, DNS, feed source, or other project contract changed.
- Source and deployment: Git/GitHub `main` source `7800031f059006ce0cc5ef89f702e1dce1c03079`; Cloudflare Pages production deployment `7d53cf5e-1a2d-4145-8a7d-634f7ac854b3`; immediate rollback `2c6c2d44-fb10-48ab-896f-c3a752af3a63`.
- P0 browser acceptance on the custom domain: at 360, 390, and 430 CSS px, every mobile tab center returned its own `.mobile-tabbar button` from `elementFromPoint`; at 390×844 the day sheet panel returned `bottom=756 <= innerHeight=844`, and the first list-row center returned a descendant of `.day-sheet-list li:first-child`.
- Readability acceptance: term preview hierarchy returned heading/date/event sizes `24px / 16px / 13px`; legend and footer returned `12.5px`; months are full-width rows, teaching weeks occupy the left column, cycle chips show A–F with accessible explanations, adjusted school days have explicit badges, and exam weeks explain absent cycle schedules.
- Viewport acceptance: 390×844 and 1440×900 both passed light/dark Browser screenshots, zero console errors, and no horizontal overflow. Exact evidence is retained under `docs/evidence/2026-09-01-calendar-ui/`.
- Build/data acceptance: `npm run build` passed; fresh `npm run audit:data` returned 5 calendars, 511 events, 0 errors, and 6 warnings. This preserves the actual 2026-09-01 time-dependent baseline; the user's stale expectation of 5 was not forced by changing calendar data.
- Capability fit: `no-new-capability`. This remains the same static Vite/React Pages direct-upload architecture with no new binding, runtime, datastore, identity, shared-hub contract, or cost class.
- Resource disposition: Git source and the four release screenshots are `retain_hot`; ignored `dist`, generated feeds, and TypeScript build information remain reproducible project-local derivatives; task-local runtime artifacts are removed at closeout.

## Synchronized documentation and handoff

Any change to source authority, architecture, dependencies, runtime resources,
deployment, data, backup/restore, verification, monitoring, incidents, rollback,
or ownership must update this manual in the same task. Accepted version,
objective, blockers, deployment state, rollback anchor, and next action must
update `PROJECT_STATE.md` in the same task.

Every AI closeout must record changed files, generated artifacts, tests, live
version/deployment, rollback, dirty-tree state, unresolved follow-ups, and the
manual/state updates in `reports/agent_action_log.jsonl`. Chat is not a durable handoff.


## 2026-09-27 prep data and usability accepted release

- Source: authenticated Brave Yuque `26-27学年（预科部）`, visually verified rows 1–54; see `source-notes-2026-2027.md`. New calendar `2026-2027-prep`: 119 source-labelled cycle dates, 13 dated events, 3 undated January examinations. Other five calendar objects remain structurally identical to accepted source `7800031`.
- User-facing changes: current division and source coverage visible; division-specific share URL via `?calendar=2026-2027-prep`; explicit search result list including undated notices; mobile division/search/subscription controls precede the calendar; horizontal swipe navigation preserves vertical scrolling; historical date summary and source labels corrected; both detail dialogs support focus containment, Escape and focus restoration; readable dark-mode cycle tags and reduced-motion support.
- Ordinary unnumbered cycles no longer imply adjusted classes. Consultation prefixes remain visible and source blanks are not inferred. Generated feed includes the 13 dated events only.
- Validation: `npm test`; `node --import tsx scripts/audit-calendar-data.ts`; `node --import tsx scripts/generate-feeds.ts`; `node node_modules/typescript/bin/tsc -b`; `node node_modules/vite/bin/vite.js build --config vite.config.ts`. Direct Node invocation avoids tsx CLI IPC restrictions in sandboxed validation.
- Production publisher remains registered `managed_manual`: use the preview-verified receipt and `/Users/ylsuen/CF/scripts/release-pages-transaction.mjs`, not the legacy direct-deploy example above. No bindings, domains, shared navigation, auth, other services, or dependencies changed.
- Baseline was freshly read as `7d53cf5e-1a2d-4145-8a7d-634f7ac854b3` / `7800031`; rebuilding that immutable source reproduced both live JS/CSS SHA-256 values exactly.
- Final deployment and acceptance receipt: `/Users/ylsuen/CF/reports/operations/calendar-prep-ui-20260927/RELEASE.md`.

## Local runtime disk profile

Canonical Git/object store: `/Users/ylsuen/CF/sites/tools/calendar`; dirty unrelated instruction/manual edits are preserved. One isolated task worktree uses the same object store and existing dependency tree only when lockfile SHA-256 matches. Normal update peak: 2 GiB; preflight: `scripts/check_workspace_disk_budget.sh --operation calendar-prep-ui --peak-gib 2` from CF root. Worktree/build/feed/tsbuildinfo are reproducible derivatives; baseline exported source is comparison-only and can never publish. Browser screenshots, source notes and release receipts are retained evidence. Manifest: `/Users/ylsuen/CF/reports/private/runtime-artifact-manifests/calendar-prep-ui-20260927/manifest.json`; owner `codex-calendar-prep-ui`, running and closeout gates use `scripts/check_task_runtime_manifest.mjs`. No new physical dependencies or browser download is needed. ENOSPC invalidates all task-generated outputs; recover reserve before regenerating from pinned Git/lockfile. The pre-existing shared dependency tree is not this task's cleanup target.

Final 2026-09-27 acceptance: production `a2c20fd9-45fb-4359-9ba5-842c96d0bbd1`, source `fc4a1ef`; 12/12 live artifacts matched; focused tests, build, 6-calendar audit (0 errors / 10 expected warnings), mobile/desktop light/dark and final sticky-header hit tests passed. Registry accepted and rollback projections updated. Full evidence and retention authority are in the linked RELEASE.md.

## Shared font slices — 2026-10-26 (task `portal-design-pass-20261026`, batch 2)

The body font no longer hotlinks mx's whole 8.2 MB `HuWenMingChaoTi.woff2`: `index.html` links the shared slice set on mx.bdfz.net, `https://mx.bdfz.net/fonts/huwen/v1/HuWenMingChao.4eeeeaf657.css` (immutable, CORS-open, family `HuWenMingChao`, the same name `--font-main` already uses), and the `@font-face` left `src/styles.css`. Browsers fetch only the slices for characters on screen and share the cache with the other *.bdfz.net sites that use the set. Calendar data, feeds and layout are unchanged.
