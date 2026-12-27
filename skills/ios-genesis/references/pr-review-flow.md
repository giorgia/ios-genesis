# PR-Based Review Flow

> **Since 0.9.0** ios-genesis runs only release runs (`release-flow.md`). Sections here about `new_app`, `feature_addition`, the quick lane, task-graph waves, the architect, UI designer or visual verifier describe the retired pipeline. They stay so older `state.json` files still read correctly; their reference docs and agents are in 0.8.0 (commit `c6f9b81`).

Covers the `pr_creation`, `code_review`, and `merge` phases.

## Prerequisite: gh CLI authenticated

Before reaching `pr_creation`, the orchestrator checks `gh auth status`. If not authenticated, surface a clear message to the user (e.g. "The `gh` CLI isn't authenticated - run `gh auth login`, then re-run `/ios-genesis` to resume from this point.") and stop. `state.json` is unchanged, so resuming re-enters at `pr_creation`.

## pr_creation

The working branch is already created and checked out at state initialization (see `state-schema.md`). Dispatch `ios-developer` with `dispatch_type: create_pr` to push it and open the PR (see `agents/ios-developer.md`):

- **`new_app`**: `branch_name: "feature/initial-implementation"`. If the target project has no GitHub remote, checkpoint with the user first: ask (via `AskUserQuestion`) whether to create a GitHub repo (public or private) via `gh repo create`. Once a remote exists, proceed with the dispatch.
- **`feature_addition`** with no GitHub remote (a pre-existing local-only project): same checkpoint as above - ask via `AskUserQuestion` whether to create a GitHub repo via `gh repo create` (or add an existing remote with `git remote add`). Once a remote exists, proceed with the dispatch.
- **`feature_addition`**: `branch_name: "feature/<slug>"`, where `<slug>` is derived from the change description (lowercase, spaces to hyphens, e.g. "add login screen" -> "add-login-screen").
- `pr_description_context`: build from `architecture_summary`, `design_summary` (if applicable), and the Developer's `summary` from its `implement` dispatch report (`phases_completed`'s most recent `developer` entry).
- **Issue-driven runs (`source_issues` non-empty):** *before* dispatching `create_pr`, present the `Closes #N` list (default: every issue in `source_issues`) via `AskUserQuestion` and let the user drop any issue whose work isn't complete. Append a `Closes #N` line per retained issue to `pr_description_context`; the developer reproduces these trailers verbatim in the PR **body** (see `agents/ios-developer.md`). Putting the keyword in the PR description — not a commit message — is required because `merge` squash-merges (which rewrites commits); only the body keyword triggers GitHub's auto-close on merge. Dropped issues get no `Closes` line and stay open (no comment). If `source_issues` is empty or unset, this step is a no-op. The `merge` phase itself is unchanged. See `issue-driven-runs.md`.

After the dispatch, run the `developer`/`pr_creation` scope check (see `role-boundaries.md`), update `state.json` (`pr_url`, `last_commit_sha`), and run the standard checkpoint (`checkpoints.md`).

**Legacy path (pre-0.3.0 state files):** for runs where `state.json` has no `task_graph` key, `pr_creation` retains its v0.2.0 git responsibilities: a mid-pipeline `new_app` resume from v0.2.0 may have no repo yet, so `git init`, initial commit on the default branch, and branch creation (`feature/initial-implementation`) happen here. Exception: a resume with no `task_graph` but `last_commit_sha` set while `phase` is `architect` is a v0.3.0 pre-graph resume — the working branch already exists; do not route it to this legacy init path (see `state-schema.md`'s Field reference for the discriminator).

## code_review loop

1. Set `review_round` to 1 in `state.json` (it starts at 0).
2. Dispatch `ios-code-reviewer` with `target_project_path`, `pr_url`, `review_round`, `architecture_summary`, `design_summary` (if applicable).
3. If the report's `status: approved` -> proceed to `merge`.
4. If `status: changes_requested`:
   a. Dispatch `ios-developer` with `dispatch_type: address_review`, plus its always-required fields (`mode`, `target_project_path`, `architecture_summary`, `design_summary` if applicable), `reviewer_comments` (verbatim from the reviewer's report), and `work_summary` (built from `state.json`'s `phases_completed`).
   b. If the developer's changes affect behavior (use judgment based on the developer's report summary), dispatch `ios-test-engineer` with `dispatch_type: retest`, plus its always-required fields (`mode`, `target_project_path`, `architecture_summary`, `design_summary` if applicable), `reviewer_comments`, and `developer_summary` (the developer's report `summary` from step 4a).
   c. If `review_round == 1`: increment to 2, pass `previous_comments` (the round-1 reviewer's comments) to the reviewer, and go back to step 2.
   d. If `review_round == 2` and issues remain: stop looping. Surface the unresolved comments to the user at the checkpoint (do not proceed to `merge` automatically) and let the user decide via the standard checkpoint options.
5. Run the standard checkpoint (`checkpoints.md`) after the loop concludes (whether approved or stopped at round 2). In both cases `phase_status` is set to `"complete"` for `code_review` (per `checkpoints.md` step 1) - even when stopped at round 2 with unresolved issues, since the run can be resumed and `code_review` re-entered manually later if the user addresses the remaining comments outside the orchestrator.

## merge

Only reached if `code_review` resulted in `status: approved`. Run `gh pr merge <pr_url> --squash`.

- **Success**: after the merge completes, run `git checkout <default branch>` then `git pull` so the local checkout is on the merged history — post-merge phases (`release_manager`) commit to the default branch and must operate on up-to-date HEAD. Then update `state.json` (`phase: "merge"`, `phase_status: "complete"`) and run the standard checkpoint.
- **Failure** (conflicts, pending/failed required checks, etc.): surface the `gh` error output to the user as-is - do not retry automatically. The user can resolve the underlying issue (e.g. fix required checks) and ask the orchestrator to retry the merge, which re-enters this step.
