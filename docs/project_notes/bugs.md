# Bug Log

Chronological log of bugs encountered and resolved. Keep entries brief.

## Format

Each entry: date, issue, root cause, solution, and optional prevention note.

---

### 2026-03-27 - GPUI git dep pulls entire Zed monorepo
- **Issue**: First `cargo build` takes very long or times out
- **Root Cause**: The `gpui` git dependency fetches the full Zed monorepo (~1GB+)
- **Solution**: Wait for the initial fetch to complete; subsequent builds use the cargo cache
- **Prevention**: Avoid `cargo clean` unnecessarily — it forces a full re-fetch

### 2026-03-27 - gpui + gpui-component version mismatch
- **Issue**: Compile errors when GPUI API changes after a git dep update
- **Root Cause**: `gpui-component` pins a specific GPUI revision; pulling HEAD of both causes drift
- **Solution**: Check `gpui-component`'s `Cargo.toml` for the `gpui` rev it expects, then pin `kairo-ui/Cargo.toml` to match
- **Prevention**: Always align revisions; never update one git dep without checking the other

### 2026-12-30 - `cargo build --locked` fails after every release
- **Issue**: Cargo wants to rewrite `Cargo.lock` on a clean checkout
- **Root Cause**: `bump-version.sh` wrote the workspace version for `kairo-core`, which sets its own version
- **Solution**: Only bump the crates that use `version.workspace = true`

### 2026-12-30 - No Kairo icon on the window (Linux)
- **Root Cause**: `app_id` alone only works once the `.desktop` file and icon are installed
- **Solution**: Embed `assets/icons/kairo-256.png` through `WindowOptions::icon` (X11). Wayland still needs the installed files
