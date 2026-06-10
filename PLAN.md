# PLAN: `/gstack-doctor` — diagnostic skill for gstack-copilot

**Branch:** `feat/gstack-doctor`
**Status:** Draft for review
**Author:** smoketest
**Related issue:** [aviraldua93/gstack-copilot#3](https://github.com/aviraldua93/gstack-copilot/issues/3) (verify hook no-op claim)

---

## Problem

`plugins/gstack/hooks.json` registers two `preToolUse` hooks (`gstack-careful`, `gstack-freeze`) that shell out to scripts under `$HOME/.copilot/skills/gstack/{careful,freeze}/bin/check-*.sh`. These scripts only exist after `install.ps1` runs (the runtime install). Users who install only via the marketplace path get the hooks registered without the scripts. The README claims they "silently no-op" in that state — but this isn't verified anywhere in the repo, isn't tested, and is at the mercy of upstream Copilot CLI's hook engine semantics.

Users have no way to tell, on a fresh install, whether:
1. The plugin's safety guardrails (`careful` blocks destructive commands, `freeze` blocks edits outside scope) are actually wired up and enforcing.
2. The runtime binaries referenced in skill preambles (`gstack-config`, `gstack-repo-mode`, `gstack-update-check`, 70+ others) are present.
3. The Playwright Chromium runtime is installed and reachable from the path the `browse` skill expects.

This is a **safety-critical** plugin. If guardrails fail open with no signal, users operate with false confidence. If they fail closed silently, the plugin is broken without obvious cause.

## Goal

Add a `/gstack-doctor` skill that runs a comprehensive health check on the install in under 5 seconds and reports green/red per component. Surface a one-line hint in the README's install section: "After install, run `/gstack-doctor` to verify."

## User-visible behavior

A developer in a fresh `copilot` session types `/gstack-doctor`. Within 5 seconds they see a CLI dashboard:

```
gstack doctor — install health check
═══════════════════════════════════════
✓ Plugin registered          (gstack@gstack-copilot v0.2.1)
✓ 53 skills loaded           (.../marketplaces/.../plugins/gstack/skills/)
✓ Runtime root present       (~/.copilot/skills/gstack/)
✓ 73 runtime binaries        (bin/)
✓ careful hook script        (careful/bin/check-careful.sh, executable)
✓ freeze hook script         (freeze/bin/check-freeze.sh, executable)
⚠ Bun on PATH                (1.3.14, expected 1.3.10 — drift)
✓ Playwright Chromium        (~/AppData/Local/ms-playwright/chromium-1208/)
✗ Browse server bundle       (browse/dist/server-node.mjs missing)
─────────────────────────────────────────
7/9 checks passed. 1 warning, 1 failure.

Run install.ps1 -SkipBun -SkipPlaywright to repair browse server.
```

Color: ✓ green, ✗ red, ⚠ yellow.

If all checks pass, exit with a one-line "All clear" summary.
If any check fails, exit with actionable repair instructions per-check.

## In-scope checks (v1)

| Check | Pass condition | Repair hint |
|---|---|---|
| Plugin registered | `copilot plugin list` includes `gstack` | `copilot plugin install gstack@gstack-copilot` |
| Skills count | ≥53 skill dirs under `plugins/gstack/skills/` | Reinstall plugin |
| Runtime root | `~/.copilot/skills/gstack/` exists | `install.ps1` |
| Runtime binaries | `bin/` has ≥70 files | `install.ps1` |
| Hook scripts | Both check-*.sh files exist and executable | `install.ps1` |
| Bun on PATH | `bun --version` returns a value | Add `~/.bun/bin` to PATH |
| Bun version drift | Installed version matches pin | Warn only, suggest manual upgrade |
| Playwright Chromium | `~/AppData/Local/ms-playwright/chromium-*/` exists | `bunx playwright install chromium` |
| Browse server bundle | `browse/dist/server-node.mjs` exists | `install.ps1 -SkipBun -SkipPlaywright` |

## Out of scope

- Auto-repair (just report; let the user run the fix).
- Cross-platform check semantics (Mac/Linux paths differ — handle in v2).
- Performance benchmarks (covered by `/gstack-benchmark`).

## Implementation

Single bash script: `~/.copilot/skills/gstack/bin/gstack-doctor` (~80 lines). Invoked by SKILL.md preamble at `plugins/gstack/skills/gstack-doctor/SKILL.md`. Skill body just calls the binary and pipes output to the user.

New files:
- `plugins/gstack/skills/gstack-doctor/SKILL.md` (~30 lines)
- `gstack-upstream/bin/gstack-doctor` (~80 lines bash, compiled to `gstack-doctor.exe` on Windows)

Modified files:
- `README.md` — add one-line hint in install section
- `install.ps1` — copy `gstack-doctor` binary into the runtime root (one line added to the `for sub in bin browse/dist ...` loop)

Failure mode coverage:
- Missing file: ✗ with path + repair hint
- File exists but not executable (`chmod -x`): ⚠ with chmod hint
- Bun version drift: ⚠ (not ✗) since it's tolerable
- Network-dependent check (Playwright CDN reachable): skip in v1; rely on local filesystem presence

## Tests

- Unit: bash test under `tests/gstack-doctor.bats` covers each pass condition and each fail mode with a tmpdir stub of `$HOME`.
- Integration: stress-test entry in `STRESS_TEST_REPORT.md` that runs `/gstack-doctor` on a clean Windows VM after marketplace install (expect ≥5 failures) and after `install.ps1` (expect all green).

## Risks

1. **Path drift across Copilot CLI versions** — if the plugin's install path changes (currently `%LOCALAPPDATA%\copilot\marketplaces\...\plugins\gstack\`), the "Plugin registered" check breaks. Mitigation: use `copilot plugin list` parse, not path inspection.
2. **False negatives from antivirus** — Windows Defender occasionally quarantines `.exe` files Bun compiles. Check that quarantine differs from "missing" with a clear message.
3. **Skill discovery race** — if Copilot CLI hasn't indexed the new skill yet, the check could pass but `/gstack-doctor` isn't invokable. Add a "Tip: restart `copilot` if you just installed" footer.

## Effort

~3 hours implementation + 1 hour tests. CC effort: ~15 min.
