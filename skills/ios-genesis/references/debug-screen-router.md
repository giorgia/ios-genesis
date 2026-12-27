# DEBUG screen router

A Debug-only launch argument that opens the app straight on a named screen, optionally with seeded data. It's the one convention from the retired build pipeline that the release run still depends on, so it's documented here on its own.

## The convention

- **Launch argument:** `-ios-genesis-screen <Name>`, read at app start. `<Name>` is the screen's canonical display name ("Home", "Settings Detail"), the same name the project's design doc or `CLAUDE.md` uses for it.
- **Compiled only in Debug:** the router type, its registry and every fixture or seed it uses sit behind `#if DEBUG`. A Release build must contain none of them; `release_audit.py archive --debug-marker …` checks that with `strings` on every executable.
- **Seeded routes:** a route may also seed the data the screen needs (for example `HubSavedForLater` opening the hub with two saved imports). Seeds write to a temporary folder or an in-memory store and never touch the user's real data.
- **Unknown names are ignored:** `simctl launch` doesn't fail when a name isn't registered; the app just opens normally. Anything that launches through the router must check the screenshot, not the exit code.

## Who uses it

- `screenshots` (`release-flow.md` §7): `capture.sh` launches each shot through the router, per locale.
- `upgrade_check` (§4): seed routes in the previous build, if it has them, create real records before the new build is installed over it.
- `release_audit` (§3): the router, registry and fixture type names are the `--debug-marker` values.

## Adding it to a project

When a project has no router yet, add it in a normal feature PR, not inside a release run: one small `DebugRouter` that reads the argument and switches on the name, plus a registry entry per screen. Note the convention in the project's `CLAUDE.md` so every session keeps it.
