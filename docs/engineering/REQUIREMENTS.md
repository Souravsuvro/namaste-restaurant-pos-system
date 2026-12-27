# Requirements completion register — namaste-restaurant-pos-system

| Field | Value |
|---|---|
| Repository | [Souravsuvro/namaste-restaurant-pos-system](https://github.com/Souravsuvro/namaste-restaurant-pos-system) |
| Default branch | `main` |
| Visibility | public |
| Primary language | TypeScript |
| Last push seen | 2026-11-01 |
| Audit date | 2026-12-27 |
| Auditor | Requirements pass under the github-ops rules. Tree, README, and open PRs. Not a runtime test. |
| Source of truth | This file for scope. Existing non-boilerplate `AGENTS.md` / `CLAUDE.md` / `PLANNING.md` still win on contributor mechanics. |

## Purpose

Touch POS for the restaurant: orders, kitchen display, tables. React + Node + Socket.io.

- **Live:** No public URL.
- **Host:** Docker compose is present. Not a Vercel marketing site.
- **Stack evidence:** npm workspaces under `packages/`, `config/`, `business-data.json`, `docs/`, `CLAUDE.md`.
- **GitHub description:** Restaurant POS System — Touch-friendly point-of-sale for restaurants. React + Node.js + Socket.io. Order management, kitchen display, table 

## How a human or an agent must use this file

1. Do not start work that has no requirement ID below.
2. If the task is missing, add a requirement with status `NOT_STARTED` in the same PR, before the code.
3. Do not move a requirement to `DONE` without evidence (path, test command, or URL).
4. Status values: `DONE`, `PARTIAL`, `NOT_STARTED`, `FROZEN`, `OUT_OF_SCOPE`, `OPEN`, `UNVERIFIED`.
5. `OPEN` means an existing branch or pull request already tracks it. Do not start a second solution.
6. Do not merge to the default branch unless the owner explicitly says to merge.
7. Bot branches are not product branches: `dependabot/*`, `imgbot`, `gh-pages`. Never commit product work onto them.

## Branches at audit time

Human or long-lived branches (this register is committed here):

- `fix/phase-1-pos-config`
- `main` **(default)**

Bot or publish branches (left untouched on purpose):

- `dependabot/npm_and_yarn/npm_and_yarn-2548c40aa2`

## Open pull requests (do not merge from a docs pass)

- #2 build(deps): Bump zod from 3.25.76 to 4.6.6 in the npm_and_yarn group across 1 directory (`dependabot/npm_and_yarn/npm_and_yarn-2548c40aa2` → `main`)

## Register

### REQ-POS-001 — POS, not a second website

- **Status:** `DONE`
- **Priority:** P0
- **Statement:** This repository shall stay a point-of-sale: order entry, kitchen display, table state, realtime sync. It is not the public marketing site and not the Wix app.
- **Rationale:** Three Namasté repos exist. Mixing them is the usual drift.
- **Acceptance:**
  - [x] README describes POS, kitchen, tables
  - [x] `docker-compose.yml` and `packages/` exist
- **Evidence:** README; tree.
- **Stop rule:** Do not import the marketing homepage here. Do not retarget this at a different restaurant without editing `business-data.json` in a dedicated PR.

### REQ-POS-002 — Phase-1 config branch

- **Status:** `OPEN`
- **Priority:** P0
- **Statement:** `fix/phase-1-pos-config` shall be read before changing ports, socket paths, or env names.
- **Rationale:** The branch exists to correct configuration, not to add features.
- **Acceptance:**
  - [x] Branch exists
- **Evidence:** Branch list.
- **Stop rule:** Do not start a new config style on `main` while that branch is open.

### REQ-POS-003 — CLAUDE.md and docs stay

- **Status:** `DONE`
- **Priority:** P1
- **Statement:** `CLAUDE.md` and `docs/` shall remain the contributor notes. This register does not delete them.
- **Rationale:** They are existing agent instructions.
- **Acceptance:**
  - [x] Both exist
- **Evidence:** Root tree.
- **Stop rule:** If CLAUDE.md conflicts with this register on scope, stop and reconcile.

## Toolchain — what is allowed to touch this repository

These tools are connected to the owner. They are not all in scope here.

| Tool | Rule for this repo |
|---|---|
| GitHub (`github-ops`) | Source of truth. Read this register before editing. Do not merge to the default branch, force-push, delete branches, or close issues without an explicit instruction. |
| Python PEP 8 reviewer | Does not apply. Do not reformat this repo with PEP 8 or Black. |
| Vercel | Not evidenced at the repo root. Do not add Vercel as a drive-by. |
| Netlify | Not evidenced. Do not add Netlify beside an existing host. |
| Figma | Design reference only if a file URL is already in the repo. Do not redesign the UI from a blank file. |
| HyperFrames by HeyGen | Video only if a requirement ID in this register asks for video. |
| Metricool, Canva, Gamma | Marketing side-tools. Do not import their exports as application source, and do not put client tokens in git. |
| Whop | Not a payment rail unless a requirement names Whop. |
| ClickUp, Excalidraw, Google Drive | Notes, diagrams, and assets. They do not override this register. Do not dump Drive folders into the repo. |
| Wix | Only if this register or `wix.config.json` / `wix-blocks/` says this is a Wix app. |

If a tool is not named by a requirement, leave it alone.

## Verification note

This audit did not install dependencies, run test suites, or click through production. `DONE` means the repository already documents or contains the artifact. `PARTIAL` means the contract is written and the behavior was not re-executed. Re-check before telling a client the feature is finished.
