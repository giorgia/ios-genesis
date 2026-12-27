# ios-genesis

A Claude Code plugin that prepares and uploads a new App Store version of an existing iOS app: a **release run** that stops before submission.

```
/ios-genesis ~/Projects/my-app release 3.3.0
```

One command takes a release from intake to an uploaded, attached build: version bump across every target, a Release-archive audit, an upgrade check for data loss, the full test suite with regressions separated from pre-existing failures, store copy and review notes checked against the code, an ASO pass, screenshots, App Store Connect sync and the build upload. Every outward act waits for your explicit yes, and nothing submits for review.

Until 0.8.0 ios-genesis was also a full build pipeline: seven specialist subagents across nine phases, from idea interview to merged PR. That pipeline is retired in 0.9.0 (see below). Its story is kept in [History](#history) and in [the ios-genesis blog](https://github.com/giorgia/ios-genesis-blog); the last version with it is 0.8.0, commit `c6f9b81`.

## Why only releases now

In 2026 the platform caught up with most of what the pipeline did from the outside:

- **Xcode 27 and Apple's Xcode plugin for Claude Code** give agents builds, test runs, simulator and device interaction, SwiftUI preview renders and crash reports through Xcode's own MCP bridge (`xcrun mcpbridge`), plus Apple-written skills for SwiftUI, accessibility audits, test modernization and translation. That replaces the shell-driven visual verifier and the XcodeBuildMCP setup.
- **Claude Code's own subagents** now take a model and effort per agent, worktree isolation, background runs and persistent memory, and plan mode covers the approve-before-code checkpoint. That replaces the task-graph waves, the context scout and most of the orchestration.

What no first-party tool does is the release itself: the checks a Debug simulator build never exercises, the upgrade test that caught a SwiftData data-loss bug before Cadenza 3.0.0 shipped, store copy checked against the code and the privacy policy, and App Store Connect writes behind explicit gates. That's what this plugin keeps.

## What a release run does

`release_intake` → `version_bump` → `release_audit` → `upgrade_check` → `release_tests` → `store_assets` → `screenshots` → `release_pr` → `asc_sync` → `build_upload` → `release_handoff`. The full flow is in [`skills/ios-genesis/references/release-flow.md`](skills/ios-genesis/references/release-flow.md).

- **Gates.** Writing to App Store Connect (G1), changing signing in your developer account (G2), uploading the build (G3), attaching it (G4), merging (G5) and tagging (G6) each need your yes for that act. A checkpoint's Continue never counts. **Nothing submits for review**: there is no code path for it.
- **Release preflight** checks the API key's role and every App ID's capabilities before anything is archived, and a local export proves signing before the upload gate.
- **Scripts** in `skills/ios-genesis/scripts/`: `asc_sync.py` (App Store Connect API, dry run by default), `release_audit.py`, `aso_rank.py` (public iTunes Search API) and a screenshot pipeline template (`capture.sh` through the DEBUG router, `compose.py`). Credentials come only from `ASC_KEY_PATH`, `ASC_KEY_ID` and `ASC_ISSUER_ID` in the environment.
- **DEBUG screen router.** Screenshots and the upgrade check launch the app on a named screen with `-ios-genesis-screen <Name>`; the audit checks that none of it ships in Release. See [`debug-screen-router.md`](skills/ios-genesis/references/debug-screen-router.md).
- **Subagents:** `ios-developer` (version bump, fixes for release findings, the PR), `ios-test-engineer` (upgrade check, full suite), `ios-code-reviewer` (the release PR) and `ios-release-manager` (audit, store assets, screenshots, checklist).

Not yet exercised end to end: `asc_sync.py`'s write paths haven't run against App Store Connect from this plugin. Their read-only paths ran against Cadenza's real archive, metadata and raws.

## Feature work and new apps

Use a plain Claude Code session with Apple's Xcode plugin:

```
xcrun agent plugin path --plugin-format claude
```

(or install the `xcode` entry from the Claude Code plugin marketplace), keep project rules in `CLAUDE.md`, and use Claude Code's subagents and plan mode for splitting and reviewing work. If a project was set up by ios-genesis 0.7.3 to 0.8.0, its `CLAUDE.md` may still say to route all work through the `ios-genesis` skill; update that line yourself.

## Installation

Requires [Claude Code](https://claude.com/claude-code), Xcode command line tools and an authenticated [`gh` CLI](https://cli.github.com) for the release PR. Recommended: Apple's Xcode plugin (above) so the upgrade check can drive the app's UI; [XcodeBuildMCP](https://github.com/cameroncooke/XcodeBuildMCP) with its `ui-automation` workflow works as a fallback.

```
/plugin marketplace add giorgia/ios-genesis
/plugin install ios-genesis@ios-orchestrator
```

Restart the session (or `/reload-plugins`), then run `/plugin` and confirm `ios-genesis` is listed and enabled.

**Optional: cut token cost.** Deny reads of generated files in `~/.claude/settings.json` or the project's `.claude/settings.json`:

```json
{
  "permissions": {
    "deny": [
      "Read(**/*.pbxproj)",
      "Read(**/Package.resolved)",
      "Read(**/*.xcodeproj/**)",
      "Read(**/Pods/**)",
      "Read(**/DerivedData/**)",
      "Read(**/__Snapshots__/**)"
    ]
  }
}
```

## History

What follows is the README of the full pipeline (0.1 to 0.8), kept as the record of what was built and learned. The agents and reference docs it describes, other than the four release agents, were removed in 0.9.0; read them at commit `c6f9b81`.

### Why a team of agents?

A single agent asked to "build an app" mixes concerns: it designs while implementing, reviews its own work with the same context that produced the bugs, and forgets requirements as its context fills up. ios-genesis splits the work the way an engineering team does:

| Agent | Owns | Explicitly may not |
|---|---|---|
| `ios-architect` | Requirements, module breakdown, `docs/architecture.md` | Screen layouts, code |
| `ios-ui-designer` | Screens, navigation, view hierarchy, `docs/design.md` + mockups | Architecture decisions, Swift code |
| `ios-developer` | Implementation, scaffolding, builds, branches/commits/PRs | Redefining architecture/design, test code |
| `ios-visual-verifier` | Simulator install/launch, launch-screen screenshots, structural comparison against the design | Editing files, committing, fixing its own findings |
| `ios-test-engineer` | Test code, running the suite | Touching app code (bugs get escalated, not patched) |
| `ios-code-reviewer` | PR review comments and verdicts | Pushing fixes itself |
| `ios-release-manager` | `docs/release-checklist.md`; in release runs, Release-archive audits, store copy, ASO and screenshots | Editing the project it audits; any upload, App Store Connect write or submission |

Every agent is dispatched fresh with zero memory. The orchestrator passes each one everything it needs — prior artifacts, summaries, user feedback — and receives a structured report back. No shared context means no context pollution, and every handoff is an explicit, inspectable contract.

Boundaries are *enforced*, not just prompted: after every phase the orchestrator diffs the working tree against that phase's expected file patterns. An out-of-scope change isn't silently reverted — it's logged as a risk and surfaced to you at the checkpoint.

### The pipeline

```mermaid
flowchart LR
    I[Interview] --> A[Architect] --> D[UI Designer] --> Dev[Developer] --> V[Visual Verifier] --> T[Test Engineer]
    T --> PR[PR Creation] --> R[Code Review] --> M[Merge] --> RM[Release Manager]
    V -- "issues found" --> FixV[Developer: address visual] --> V
    R -- "changes requested" --> Fix[Developer: address review] --> Retest[Test Engineer: retest] --> R
```

After **every** phase, a checkpoint: the orchestrator updates the state file, runs the scope check, summarizes what was actually produced (module lists, screen hierarchies, test results — not just "phase done"), lists every open risk, and asks you to **continue**, **make changes first** (re-dispatches the same agent with your feedback), or **stop**.

### Loop engineering

The pipeline is built from nested feedback loops, each with an explicit exit condition and a bounded retry budget:

- **Build loop** — the developer builds with `swift build`/`xcodebuild`, fixes, and rebuilds; capped at 3 attempts, then it stops and reports the failure instead of thrashing.
- **Test loop** — the test engineer runs the suite and repairs *test* code up to 3 attempts. If the failure looks like an app bug, it escalates rather than patching code it doesn't own.
- **Review loop** — a real `gh` PR review, capped at 2 rounds: reviewer requests changes → developer addresses them → test engineer retests if behavior changed → reviewer verifies its own previous comments. Unresolved round-2 issues go to the human, never auto-merged.
- **Visual verification loop** — a dedicated verifier agent installs the built app on a simulator, screenshots the launch screen, and structurally compares it against the design reference (the Figma mockup, your provided designs, or the design doc); discrepancies route back through the developer, capped at 2 rounds. This is the loop that catches the class of bug invisible to compilers, unit tests, and diff-reading reviewers — a button that renders collapsed, a missing component, a crash on launch.
- **Verification loops** — the orchestrator independently re-runs tests before presenting results, and the UI designer must verify a generated Figma file actually contains the mockups (via metadata/screenshot inspection) before linking it — because "the tool said it worked" is not evidence.
- **Human checkpoint loop** — "make changes first" re-dispatches any phase with your feedback appended, then re-runs the full checkpoint from the top.

### State machine & resumability

Every run maintains `.ios-orchestrator/state.json` in the target project: current phase, an append-only history of completed phases, and a **risk registry**. Risks raised by any agent accumulate across the run and appear at every checkpoint; an entry can only be removed by you dismissing it or a later agent explicitly resolving it by id — never silently dropped.

Stop at any checkpoint and re-run `/ios-genesis <path>` later: the orchestrator reloads the state, checks whether the repo's HEAD drifted from what it last recorded (and shows you the intervening commits if so), and continues from the exact phase it left off.

### 0.3.0 — task board and fan-out

The architect now decomposes the scope into a **task graph**: independently buildable units (`screen`/`feature` tasks) plus an optional `foundation` task (shared models, app entry, theme, and the debug screen router) that everything depends on, and an optional `integration` task (navigation wiring, router registry) that depends on everything. Each task declares the files it owns; ownership is disjoint and enforced by the post-phase scope check.

Phases execute their slice of the graph in **waves** — up to 3 tasks at a time (you can change the cap at any checkpoint), dispatched as concurrent subagents. A **live task board** (Claude Code's native task list) mirrors every task through the run: what's pending, what each agent is doing right now, what's done, what failed.

**Writing is parallel; building is serial.** In a shared Xcode target, compilation is inherently an integration act — a build sweeps in every file present, including a sibling's half-written screen. So fan-out agents only write (a local `swiftc -typecheck` at most), and the orchestrator runs `xcodegen generate` + one build at wave end, attributing any compile errors back to the owning tasks by file ownership and re-dispatching just those agents. Test runs follow the same shape: one `build-for-testing`, then per-task `test-without-building` runs on separate simulators.

Supporting changes: a new **init-time git model** (repo, `.gitignore`, and a working branch exist before the first agent runs; every checkpoint makes a `wip(<phase>)` commit, so every phase has a baseline and resume is exact), and a **debug-only screen router** (`-ios-genesis-screen <Name>`, compiled behind `#if DEBUG`) that lets each visual verifier launch directly into the screen its task built instead of only seeing the launch screen.

### 0.6.0 — the quick-fix lane

Not every change needs nine phases. A one-line bug fix used to walk the same architect → designer → developer → verifier → tester → reviewer → merge → release pipeline as a whole new feature — paying full price in tokens and round-trips for a trivial edit.

`feature_addition` runs now start with a **cheap classification pass**: the architect does a quick survey (no architecture doc, no task graph) and labels the change `small` or `large`. A `large` change runs the full pipeline exactly as before. A `small` change enters the **quick lane**: a single up-front confirmation ("this is small — here's the plan; proceed?"), then it runs autonomously — implement → test the changed files → single-pass code review → PR → **auto-merge** — skipping the UI designer, release manager, fan-out waves, and all the intermediate checkpoints. Visual verification runs only if the change actually touches a screen. If you judge the change bigger than "small" at the confirmation, one answer drops it back onto the full pipeline; if any safety phase fails (build, tests, review), the lane stops and reports instead of merging.

`new_app` is always "large" and untouched. The lane's reference doc loads only on quick-lane runs, so it adds zero overhead to normal runs.

### 0.7.0 — the context contract

Every subagent dispatch used to re-ship the whole architecture and design docs, and every cold worker explored the project from scratch — reading 900-line files to change one line, and 20k-token `project.pbxproj` files that are never worth it. On a multi-task run the design doc got re-embedded once per task. That's the token cost that made a small change expensive.

v0.7.0 makes the orchestrator carry **handles, never bodies**, and gives workers a cheap map so they never explore:

- **Repo map** — the orchestrator regenerates a compact symbol index (`.ios-orchestrator/symbols.txt`, gitignored) on its build rhythm.
- **Context Scout** — a cheap `haiku` agent that, before any worker that reads existing code, returns the exact files and line ranges to load; the worker opens with those and nothing else.
- **Refs, not bodies** — dispatches pass `docs/design.md#Home` / `.ios-orchestrator/scope.md#<section>` refs; the Architect writes the feature-addition scope to a gitignored file instead of stuffing it into `state.json`; the orchestrator holds zero file bodies.
- **Search before read** — every worker greps first and reads with `offset`/`limit`; never a whole large file.
- **Deny list** — expensive generated files are refused (see the install snippet above).

It's a plumbing change: the output of a run is identical, the token cost is not. Module-split into SPM packages (finer isolation, faster builds) is deferred to a later release.

### 0.7.3 — sessions default back into the pipeline

A project built with ios-genesis should keep being driven through ios-genesis, even in a brand-new Claude Code session that has none of the prior conversation's context. At initialization the orchestrator now provisions a root **`CLAUDE.md`** (only when the project doesn't already have one — an existing `CLAUDE.md` is never touched) recording that the project is ios-genesis-managed and that new feature/build/change/fix/release requests should be routed through the `ios-genesis` skill by default unless you say otherwise. Unlike the gitignored `.ios-orchestrator/` state dir, this file is committed and ships with the repo, so every future session reads it on open. It's orchestrator bookkeeping, exempt from the scope check like the `.gitignore` init append.

The run-start **capability preflight** also gained a read-only **version check**: it compares the installed plugin against the latest published version and, if you're behind, prints the update recipe (`claude plugin marketplace update ios-orchestrator` → `claude plugin update ios-genesis@ios-orchestrator` → restart) before proceeding. It's advisory only — it never updates the plugin itself (that needs a restart) and never blocks the run.

### 0.8.0 — release runs, up to (not including) submission

Shipping Cadenza 3.0.0 took a lot of hand orchestration past the old release-manager checklist: App Store Connect API sync of text, review notes and screenshots, screenshots for iPhone, iPhone Duo and the header/search creatives, an ASO keyword pass, an upgrade test that caught a SwiftData data-loss bug, Release-archive checks, and a build upload that failed on signing permissions. `/ios-genesis <path> release [<version>]` now does all of it as a **release run** (`skills/ios-genesis/references/release-flow.md`):

intake (version, positioning, blocking issues; `release/<version>` from the latest main) → version bump (app and every extension together) → **Release-archive audit** (versions, signing, entitlements, a privacy manifest per bundle, `strings` for DEBUG routes, required-reason APIs per target, network code) → **upgrade check** (previous release installed with real data, the new build installed over it) → full suite, with failures re-run on clean main to separate regressions from pre-existing ones → store copy, review notes, privacy-policy and claims checks, ASO → screenshots → release PR → App Store Connect sync → build upload → hand-off.

- **Gates.** Writing to App Store Connect, changing signing in your developer account, uploading the build, attaching it, merging and tagging each need your explicit yes for that act. **Nothing submits for review**: there is no code path for it, and the run ends by telling you to submit.
- **Release preflight** (`release-preflight.md`) checks, before anything is archived, what blocked the 3.0.0 upload: the API key's role (cloud signing needs an Admin key) and whether every App ID, extensions included, has every capability its entitlements use. A local export (destination `export`) proves signing before the upload gate; Xcode Organizer is the documented fallback.
- **Scripts** in `skills/ios-genesis/scripts/`: `asc_sync.py` (App Store Connect API; dry run by default; `check`, `preflight`, `plan`, `sync`, `builds`, `attach-build`), `release_audit.py`, `aso_rank.py` (public iTunes Search API), and a screenshot pipeline **template** (`capture.sh` through the DEBUG router, `compose.py` from a `shots.json`) that each project copies and styles. Credentials come only from `ASC_KEY_PATH`, `ASC_KEY_ID`, `ASC_ISSUER_ID` in the environment; nothing stores them.

Not yet exercised end to end: the scripts' read-only paths were run against Cadenza's real archive, metadata and raws, but `asc_sync.py`'s write paths and the release flow as a whole haven't run against App Store Connect from this plugin yet.

### Field-tested

The pipeline was validated end-to-end against a real GitHub repository: a counter app went from interview to squash-merged PR to release checklist across every phase. The dry run wasn't a demo — it was designed to find failures, and it found four real ones that are now fixed:

1. **Plugin manifest bug** — `plugin.json` declared `agents`/`skills` paths that Claude Code's schema rejects (they're auto-discovered); the plugin wouldn't install.
2. **Silent Figma failure** — the UI designer created an empty Figma file and reported success, because generation was never verified. Now: mandatory metadata/screenshot verification with a retry-then-report-as-risk fallback.
3. **GitHub self-approval restriction** — `gh pr review --approve` fails when the PR author and reviewer are the same account (the normal case for a solo developer). Now: automatic fallback to a clearly-prefixed review comment, with the pipeline driven by the agent's structured verdict rather than GitHub's formal review state.
4. **Opaque checkpoints** — summaries said *that* a doc was written, not *what's in it*. Now checkpoints must surface actual artifact content.

The run also demonstrated the risk registry working as designed: agents self-reported limitations (SPM-only scaffold, a Dynamic Type gap) that were carried through every checkpoint and landed as action items in the release checklist.

**A second run — this time to ship.** ios-genesis then built *Cadenza*, an AirPods-motion jump-rope counter, as a real app headed for the App Store rather than a throwaway scratch project. One session took it from idea interview to a merged PR with a **168-test suite** (independently re-run green), **six** visually-verified UI states across a **six-task graph**, HealthKit workout write-back, and a release checklist — across all **nine** phases in roughly a workday of human review time. The honest headline: the pipeline self-caught four minor test issues and passed its own visual and code review clean, while the four issues that *actually mattered* — two on-device jump-detection bugs and two first-run UX gaps — were caught by a human at the checkpoints. That isn't the pipeline failing; it's the two things a simulator structurally can't do (feel a real sensor, judge a first-run experience), and exactly what the human checkpoints — and the v0.4.0 roadmap — exist for. Full story: [the blog](https://github.com/giorgia/ios-genesis-blog).

## License

MIT
