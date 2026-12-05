---

name: swagger-drift-triage
description: Unattended daily handling of eToro Swagger drift — detect upstream OpenAPI changes, apply the update, verify, commit to main and cut a release with no human approval. Use when the Swagger drift workflow failed or when asked to run the daily drift triage.
---

# Swagger drift triage (fully automatic)

Runs unattended. The repository owner has authorized this skill to commit and
push to `main`, push release tags and let the Release workflow publish to npm
without asking. Never stop to ask a question: either finish the release or end
with a report that says exactly why nothing was released. Never weaken checks
(skip tests, `--no-verify`, delete assertions you do not understand, force-push,
rewrite tags) to get a release out.

Repository: `C:\Nikolay\WORK\repo\etoro-trading-mcp`. Work from there in Bash
(Git Bash). The playbook this automates is `MAINTAINERS.md` ("Daily Swagger
drift check", "Cutting a release", "Release failure handling") and `AGENTS.md`;
read both at the start of every run — they win over this file if they disagree.

## 1. Preconditions

1. `git status --porcelain --untracked-files=no` must be empty; untracked files
   are fine but are never staged. If tracked changes exist, stop and report.
2. `git checkout main && git pull --ff-only`. If that fails, stop and report.
3. `npm ci` when `package-lock.json` changed since the last install or
   `node_modules` is missing.

## 2. Decide whether there is drift

1. Record the latest scheduled run for the report:
   `gh run list --workflow swagger-drift.yml --limit 1 --json databaseId,status,conclusion,createdAt`.
   If it failed, `gh run view <id> --log-failed` shows the changed sources.
   GitHub often starts this job hours late or skips a day, so the run state is
   only context.
2. The authoritative check is local: `npm run check:swagger`.
   - Exit 0 (`"unchanged": true`): no drift. Also check that `package.json`'s
     version is tagged (`git tag -l v<version>`); if it is, report "no drift,
     nothing to do" and stop. If it is not (a prepared but unreleased version),
     go to step 6 to release it.
   - Exit 1: drift. Keep the JSON (sources, from/to versions).
   - Any other failure (network, 403 from the portal): retry once after a
     minute, then stop and report it as an infrastructure problem.

## 3. Apply the update and understand the change

1. Snapshot the baseline: copy `openapi/etoro.swagger.json`,
   `openapi/etoro.core.json`, `openapi/etoro.deprecated.json` to a temp dir.
2. `npm run acquire`, then `npm run generate`.
3. `npm run swagger:diff -- <old-swagger> openapi/etoro.swagger.json <old-core> openapi/etoro.core.json <old-deprecated> openapi/etoro.deprecated.json`
   and read the whole output. Classify the delta:
   - **metadata-only**: version bump, regenerated `x-request-id` examples,
     wording;
   - **additive**: new operations, toolsets, optional parameters, response
     codes, schema fields;
   - **breaking/withdrawal**: removed operations or toolsets, newly required
     parameters, removed fields;
   - **real-money classification change**: any operation whose real-money /
     mutation classification changed. Name every one in the changelog.

## 4. Announcement gate (AGENTS.md)

Fetch eToro's changelogs (use Node `fetch` or a browser-like User-Agent; curl's
default UA gets 403):
- https://api-portal.etoro.com/core/changelog.md
- https://api-portal.etoro.com/partners/changelog.md
- https://api-portal.etoro.com/llms.txt if those moved.

Missing changelog entries for new Swagger versions are normal; on their own they
do not block a release. Apply this rule:
- metadata-only or additive: proceed.
- breaking/withdrawal **with** a matching announcement (deprecation/withdrawal
  notice): proceed and cite the notice in the changelog.
- breaking/withdrawal **without** a matching announcement, or contradicting
  one: this may be transient churn (Clubs disappeared and returned the same day,
  see AGENTS.md). Use the state file
  `C:\Users\nkkos\.claude\swagger-drift-triage\state.json`
  (`{"pending": {"<toVersion>|<summary>": "<first-seen ISO date>"}}`). If this
  exact removal was first seen at least one day earlier and is still present,
  proceed; otherwise record it, discard the working-tree changes
  (`git checkout -- . `), report "waiting one day for confirmation" and stop.
  Remove entries once released or once the removal is gone upstream.

## 5. Fix, verify, commit the sync

1. Run `npm run verify`. Typical failures and fixes:
   - pinned catalog baselines (operation/toolset counts, deprecated counts,
     per-toolset counts, warnings) in `tests/unit/generated-catalog.test.ts`,
     `tests/unit/compile-tool-catalog.test.ts`, `tests/unit/cli-inspection.test.ts`,
     `tests/integration/stdio-contract.test.ts`: update them to the values the
     regenerated catalog really has, and only where the diff explains the change;
   - `compile-tool-catalog` toolset mapping mismatch (`stale=<tag>` /
     `missing=<tag>`): update the tag-to-toolset mapping per the diff;
   - `format:check`: `npm run format`; `docs:check`: fix docs / add real words to
     `cspell.json`.
     Re-run `npm run verify` until it passes. If after a genuine attempt it still
     fails for reasons the upstream change does not explain, discard the changes
     and stop with a report including the failing output.
2. Stage only the files you changed (`git add <paths>`; never `git add -A`).
   Commit as `chore: sync eToro Swagger v<to>` with a body describing the delta
   in the style of earlier sync commits (`git log --grep "sync eToro Swagger"`).

## 6. Prepare the release commit

Version: if the current `package.json` version is not tagged yet, fold into it
(as in `git log --grep "fold Swagger"`), raising the bump only if the new delta
needs a bigger one. Otherwise bump from the last tag:
- metadata-only → patch;
- additive, or breaking/withdrawal → minor (project convention, see 1.1.0–1.6.0);
- never major automatically — if the change would warrant a major version
  (fundamental redesign of the catalog), stop and report.

Edit, matching the previous release commits (`git show affe3ad`):
- `package.json` version, then `npm install --package-lock-only`;
- `server.json` versions;
- every `etoro-trading-mcp@<old>` in `README.md` and `INSTALL.md`, and the
  "Current release" line in `README.md`;
- `CHANGELOG.md`: a new `## [X.Y.Z] - <today>` section in Keep a Changelog
  style, written like the existing entries (Swagger from/to, tool and toolset
  counts, every user-visible change, real-money mutations named). No `TBD`.

Run `npm run verify` again, commit `Release vX.Y.Z: Swagger v<to>` (or
`chore(release): fold Swagger v<to> into X.Y.Z`).

## 7. Ship

1. `git push origin main`.
2. Wait for CI on that commit: find the run with
   `gh run list --workflow ci.yml --branch main --limit 1 --json databaseId,headSha`
   (headSha must equal `git rev-parse HEAD`), then `gh run watch <id> --exit-status`.
   If CI fails, fix on `main` with a new commit and repeat; after two failed
   fix attempts stop and report (nothing is tagged yet, so nothing is published).
3. `git tag -a vX.Y.Z -m "vX.Y.Z" && git push origin vX.Y.Z`.
4. Watch the Release workflow for that tag (`gh run list --workflow release.yml --limit 1`,
   `gh run watch <id> --exit-status`). If it waits on the `production`
   environment's required reviewers, report that a human approval is pending —
   that gate is the owner's setting; do not try to get around it.
5. On failure follow "Release failure handling" in `MAINTAINERS.md` exactly
   (never `npm publish` locally, never rewrite a pushed tag; prefer a new
   commit and a new patch version).
6. Confirm: `npm view etoro-trading-mcp@X.Y.Z version` and
   `gh release view vX.Y.Z`.

## 8. Report

End with a short report: drift found or not, source versions from → to, delta
class, announcement result, files changed, version released (or why not), links
to the CI and Release runs, and anything left for the owner.
