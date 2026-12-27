# Capability Preflight

Runs once at the start of every release run, including resumes, before `release_intake`. It reports which simulator tooling this session has and whether the plugin is out of date. It never installs, configures or enables anything, and it never blocks a run.

## Simulator tooling

The release run builds, archives and runs tests with `xcodebuild` and `xcrun simctl` either way. Driving the app's UI (the upgrade check's "create real data" step) is better with one of these:

| Capability | Present when the session exposes | Notes |
|---|---|---|
| `xcode_mcp` | tools from Xcode's MCP bridge (`xcrun mcpbridge`, installed by Apple's Xcode plugin for Claude Code) | Preferred. Device and simulator interaction, tests, previews, crash reports. |
| `xcodebuildmcp` | a tool with basename `snapshot_ui` **and** one with basename `tap` | XcodeBuildMCP with its `ui-automation` workflow enabled. Fallback. |

Detect by the tool **basename** (the part after the last `__`), never by the server prefix: the prefix is whatever the user named the server and differs between machines.

If neither is present, the upgrade check seeds data through the DEBUG router's seed routes (`debug-screen-router.md`) or reports the gap as an `open_risks` entry. `ios-test-engineer`'s `tools:` line grants no MCP tools, so it can't call either bridge itself. When one is present, the orchestrator does the upgrade check's create-real-data step in the main session, where the tools are, and passes the list of records it created into the test engineer's dispatch.

## Version check

Read-only and best-effort; skip it silently if a command fails or the machine is offline.

1. Read the installed version from `claude plugin list` (the `ios-genesis` row).
2. Refresh the catalog with `claude plugin marketplace update ios-orchestrator` (catalog metadata only, not the installed plugin) and read the latest advertised version.
3. If latest > installed, add a line with the update recipe:

```
  ↑ ios-genesis     0.8.0 installed, 0.9.0 available — update with:
                      claude plugin marketplace update ios-orchestrator
                      claude plugin update ios-genesis@ios-orchestrator
                    then restart the session. (This run continues on 0.8.0.)
```

Always use the qualified name `ios-genesis@ios-orchestrator`; the bare name fails.

## Output

```
Capabilities for this run
  ✔ Xcode MCP        mcpbridge tools detected — UI-driven upgrade check ON
  — XcodeBuildMCP    not connected
```

Persist the result as `capabilities` in `state.json` so a resumed run reports the same thing, and re-run the preflight on resume.
