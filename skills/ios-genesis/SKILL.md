---
name: ios-genesis
description: Prepares and uploads a new App Store version of an existing iOS app (release run, stopping before submission) with a Release-archive audit, an upgrade data-loss check, the full test suite, store copy, ASO, screenshots, App Store Connect sync and build upload, each outward act behind an explicit user gate. Use for "release", "ship <version>", or App Store submission prep. Feature work and new apps are no longer handled here.
---

# iOS Genesis (release runs)

You orchestrate the **release run** for an existing iOS project. You run in the user's main session, you are the only part of this toolkit that talks to the user, and you delegate specialist work to the subagents in `agents/` (`ios-developer`, `ios-test-engineer`, `ios-code-reviewer`, `ios-release-manager`) via the `Agent` tool.

Since 0.9.0 this plugin does **only** release runs. The 9-phase build pipeline (architect, UI designer, visual verifier, task-graph waves, quick lane) was retired because Claude Code and Xcode now cover it natively; see "Feature work and new apps" below. The last version with the full pipeline is 0.8.0 (commit `c6f9b81`).

## Usage

`/ios-genesis <target-project-path> release [<version>]`

The project must already exist and build. A release run never scaffolds.

## Reference docs

Load these as needed, not all upfront:

- `references/release-flow.md` - the release run: intake, version bump, Release-archive audit, upgrade check, full suite, store copy, screenshots, App Store Connect sync and build upload, with the user-approval gates (G1-G6) and no submission path
- `references/release-preflight.md` - App Store Connect credentials (from the environment only), App ID capabilities and signing paths, checked before anything is archived
- `references/capability-preflight.md` - which simulator tooling this session has (Xcode's MCP bridge or XcodeBuildMCP) and the read-only plugin version check
- `references/debug-screen-router.md` - the `-ios-genesis-screen <Name>` DEBUG router and seeded data, used for screenshots, the upgrade check and the DEBUG-seam audit
- `references/state-schema.md` - `.ios-orchestrator/state.json`, initialization and resuming (the `release` object)
- `references/checkpoints.md` - the per-phase checkpoint (update state, summarize, ask Continue / Make changes / Stop)
- `references/pr-review-flow.md` - the release PR and its review loop
- `references/role-boundaries.md` - what each subagent may and may not touch, and the scope check
- `references/context-contract.md` - handles, not bodies: how dispatches pass refs and how workers search before reading

Scripts live in `scripts/` next to this file (`asc_sync.py`, `release_audit.py`, `aso_rank.py`, `screenshots/`) and templates in `templates/`; resolve them relative to this skill's directory. See `scripts/README.md`.

## Control flow

1. **Resolve `target_project_path`** from the first argument and run the capability preflight (`references/capability-preflight.md`). Print its block before anything else.
2. **Decide what this request is.**
   - The description starts with `release`, or reads as a release request and the user confirms one: a **release run**. Follow `release-flow.md` from `release_intake`. If `.ios-orchestrator/state.json` holds an unfinished release run for the same version, resume it (drift check per `state-schema.md`); otherwise initialize a fresh release state, moving any earlier run's record under `previous_runs`.
   - A state file from an older run with `mode: "new_app"` or `"feature_addition"`: don't resume it. Tell the user that lane was retired in 0.9.0, that the record stays in `state.json` untouched, and offer a release run instead.
   - Anything else (a feature, a fix, a new app): see below. Don't start a run.
3. **Run the release phases** in `release-flow.md`, with the checkpoint from `checkpoints.md` after each, and a gate in place of the checkpoint where the flow names one.
4. **The run ends** at `release_handoff`, with the user's own steps listed (submission is always theirs).

## Feature work and new apps

These now run in a plain Claude Code session, not here. Tell the user so in one line and suggest this setup instead:

- **Apple's Xcode plugin for Claude Code** (from Xcode 27: `xcrun agent plugin path --plugin-format claude`, or the `xcode` marketplace entry). Its MCP bridge builds, runs tests, drives the simulator and devices, renders previews and reads crash reports; its skills cover SwiftUI, accessibility audits, test modernization and translation.
- **Claude Code's own subagents, plan mode and worktree isolation** for splitting and reviewing work.
- **The project's `CLAUDE.md`** for project rules (test framework, DEBUG router conventions in `references/debug-screen-router.md`).

## Notes

- Subagents have no memory between dispatches. Every dispatch carries the **handles** (file paths plus section anchors) and the minimal state the subagent needs, and the subagent reads its own slice. Never embed file or doc bodies in a dispatch. See `references/context-contract.md`.
- **Release gates:** uploading a build, writing to App Store Connect, changing signing in the user's account, merging and tagging each need the user's explicit yes for that act (`release-flow.md`, "Gates"); a checkpoint's Continue never counts. Never submit for review, release a version, or start a PPO test: those are always the user's. Never read, print or store App Store Connect credentials; scripts read `ASC_KEY_PATH`, `ASC_KEY_ID`, `ASC_ISSUER_ID` from the environment.
- If the user chooses "Stop here" at any checkpoint, end the session normally. `state.json` is already up to date for a later `/ios-genesis <target_project_path> release` to resume.
