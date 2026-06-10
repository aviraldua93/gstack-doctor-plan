<!-- /autoplan restore point: /c/Users/aviraldua/.gstack/projects/gstack-smoketest/feat-gstack-doctor-autoplan-restore-20260610-115517.md -->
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


---

# /AUTOPLAN REVIEW REPORT

**Run mode:** Smoke test (combined Design+Eng+DX subagent; CEO had its own).
**Codex CLI:** unavailable → all phases ran single-voice. ⚠ This review reflects ONE independent reviewer per phase, not two — the consensus tables below show subagent + my own analysis only.
**Phases run:** CEO ✓ | Design ✓ | Eng ✓ | DX ✓
**Generated:** 2026-06-10T12:02:19.1196357-07:00

---

## Phase 1 — CEO Consensus

| Dimension | Claude subagent | Codex | My analysis | Consensus |
|---|---|---|---|---|
| 1. Premises valid? | ✗ DOCTOR-IS-BAND-AID | N/A | ✗ agrees | DISAGREE-WITH-PLAN |
| 2. Right problem to solve? | ✗ install architecture is the real bug | N/A | ✗ agrees | DISAGREE-WITH-PLAN |
| 3. Scope calibration correct? | ⚠ over-narrow (just hooks) | N/A | ⚠ agrees | CONFIRMED-CONCERN |
| 4. Alternatives explored? | ✗ in-repo shims, auto-repair, CI-matrix tests dismissed | N/A | ✗ agrees | CONFIRMED-CONCERN |
| 5. Competitive/market risks? | ⚠ upstream may ship gstack-doctor | N/A | ⚠ agrees | CONFIRMED-CONCERN |
| 6. 6-month trajectory sound? | ✗ magic counts will rot; safety-critical claim untestable | N/A | ✗ agrees | CONFIRMED-CONCERN |

### Top CEO findings
- **C1 [CRITICAL] [USER CHALLENGE]** — Doctor diagnoses a broken install state but does not prevent it. Both voices say: the real fix is install-architecture coherence, not a diagnostic skill bolted on top. Either build the architectural fix, or reframe doctor as ONE artifact of an install-validation system. **Auto-decide:** SURFACE TO USER (this is a user-challenge, not auto-decidable).
- **C2 [CRITICAL]** — Doctor binary lives at \untime/bin/gstack-doctor\ per the plan, but that is the runtime root it is diagnosing (chicken/egg). When that root is missing, doctor cannot run. **Auto-decide:** MOVE binary into the marketplace plugin tree; runtime checks are advisory. (P5 explicit over clever.)
- **C5 [CRITICAL]** — File existence is not proof a hook script works. A green check for "careful hook script" can ship while careful actually fails open. **Auto-decide:** ADD behavioral probes (dry-run a destructive command, assert hook returns ask/block). (P1 completeness.)

## Phase 2 — Design Consensus

| Dimension | Subagent | Codex | My analysis | Consensus |
|---|---|---|---|---|
| 1. Information hierarchy sound? | ✗ inventory before failure | N/A | ✗ agrees | CONFIRMED-FAIL |
| 2. Counter math unambiguous? | ✗ 7/9 vs 1 issue vs 1+1 contradicts | N/A | ✗ agrees | CONFIRMED-FAIL |
| 3. All result states defined? | ✗ only mixed-state shown | N/A | ✗ agrees | CONFIRMED-FAIL |
| 4. Glyph/color portable? | ✗ Unicode + color hard-coded | N/A | ✗ agrees | CONFIRMED-FAIL |
| 5. Repair hints actionable? | ✗ generic, not per-check | N/A | ✗ agrees | CONFIRMED-FAIL |
| 6. Accessibility considered? | ✗ not mentioned | N/A | ✗ agrees | CONFIRMED-FAIL |

### Top Design findings
- **D1 [HIGH]** — Failures appear at the bottom of the dashboard; users scan top-to-bottom and miss what they need to act on. **Auto-decide:** GROUP BY OUTCOME — Failures, then Warnings, then a Passed: N/M summary. (P5.)
- **D2 [HIGH]** — "7/9 checks passed. 1 warning, 1 failure" with one "Run install.ps1..." line is ambiguous. **Auto-decide:** EXPLICIT COUNTERS — \Passed: 7 | Warnings: 1 | Failures: 1 | Repairs available: 1\. (P5.)
- **D4 [MEDIUM]** — ✓ ✗ ⚠ + ANSI color break in CI, older Windows terminals, screen readers, redirected logs. **Auto-decide:** ADD \NO_COLOR\ env support and ASCII fallback (\[OK] [FAIL] [WARN] [SKIP]\). (P1.)

## Phase 3 — Eng Consensus

| Dimension | Subagent | Codex | My analysis | Consensus |
|---|---|---|---|---|
| 1. Architecture sound? | ✗ binary in runtime root | N/A | ✗ agrees | CONFIRMED-FAIL |
| 2. Test coverage sufficient? | ✗ bats stub too narrow | N/A | ✗ agrees | CONFIRMED-FAIL |
| 3. Performance risks addressed? | ⚠ copilot plugin list is slow | N/A | ⚠ agrees | CONFIRMED-CONCERN |
| 4. Security threats covered? | ⚠ repair hints suggest network exec | N/A | ⚠ agrees | CONFIRMED-CONCERN |
| 5. Error paths handled? | ✗ unicode-username, ACLs, symlinks unaddressed | N/A | ✗ agrees | CONFIRMED-FAIL |
| 6. Cross-platform claims valid? | ✗ "Windows-first" not declared | N/A | ✗ agrees | CONFIRMED-FAIL |

### Top Eng findings
- **E1 [CRITICAL]** — Same as C2: binary location conflicts with invocation model. **Auto-decide:** MOVE to marketplace plugin tree. (P5.)
- **E3 [HIGH]** — 80-line monolithic bash script is not extensible per-check. **Auto-decide:** STRUCTURE each check as \{id, status, message, evidence, repairHint}\, separate renderer. (P1 completeness, P5 explicit.)
- **E4 [HIGH]** — \un --version returns a value\, \chromium-* exists\, \server-node.mjs exists\ — none of these prove the installed thing actually works. **Auto-decide:** EXECUTION PROBES (call \un --version\, call \server-node.mjs --help\, etc.). (P1.)

## Phase 3.5 — DX Consensus

| Dimension | Subagent | Codex | My analysis | Consensus |
|---|---|---|---|---|
| 1. Time-to-answer < 2s? | ✗ no streaming output | N/A | ✗ agrees | CONFIRMED-FAIL |
| 2. Invocation model open? | ✗ skill-only | N/A | ✗ agrees | CONFIRMED-FAIL |
| 3. Error messages actionable? | ✗ generic repair commands | N/A | ✗ agrees | CONFIRMED-FAIL |
| 4. Scoped iteration supported? | ✗ no --check flag | N/A | ✗ agrees | CONFIRMED-FAIL |
| 5. Docs sufficient? | ✗ one-line README hint | N/A | ✗ agrees | CONFIRMED-FAIL |
| 6. Machine-readable mode? | ✗ no --json (also CEO C8) | N/A | ✗ agrees | CONFIRMED-FAIL |

### Top DX findings
- **DX1 [HIGH]** — User attention budget is ~2 seconds. Plan's output streams entire checklist before showing summary. **Auto-decide:** SUMMARY FIRST line, then "Details below if interested." (P5.)
- **DX2 [HIGH]** — Doctor only invocable as Copilot skill. When skill discovery itself is broken (the exact case doctor is supposed to diagnose), the user has no escape hatch. **Auto-decide:** ALSO ship as \gstack-doctor\ shell binary in runtime root + document path. (P2 boil lakes — fix the whole reachable surface.)
- **DX3 [HIGH]** — \Run install.ps1 -SkipBun -SkipPlaywright\ assumes cwd is the repo root. Marketplace-only users do not have the source checkout. **Auto-decide:** Repair hints must include ABSOLUTE detected paths, OR a remediation that works without the source.

## Cross-Phase Themes (concerns flagged in 2+ phases independently)

- **Theme: install architecture is the real bug** — CEO C1, Eng E1, DX DX2 all flag the same root cause. High-confidence signal. The doctor is a useful symptom-revealer, not a fix.
- **Theme: machine-readable mode is missing** — CEO C8, DX DX5 both flag. Add \--json\ + stable exit codes.
- **Theme: validation depth is shallow** — CEO C5, Eng E4 both flag. File existence ≠ working behavior. Add execution probes for safety-critical checks.

## Decision Audit Trail

| # | Phase | Decision | Classification | Principle | Rationale |
|---|---|---|---|---|---|
| 1 | CEO | Move doctor binary to marketplace plugin tree (not runtime root) | AUTO-DECIDE | P5 explicit | Resolves chicken-and-egg; doctor must run when runtime is broken |
| 2 | CEO | Add behavioral probes for safety-critical hooks | AUTO-DECIDE | P1 completeness | "Safety-critical" claim untestable without them |
| 3 | CEO | Use build-time manifest, not hard-coded counts | AUTO-DECIDE | P5 explicit | 53/70+/1208 will rot in <3 months |
| 4 | CEO | DOCTOR-AS-ARCHITECTURE — reframe as part of install-validation system | **USER CHALLENGE** | — | Both voices say plan solves the symptom not cause; user picks. |
| 5 | Design | Group output by outcome (Failures → Warnings → Passed) | AUTO-DECIDE | P5 explicit | Failures should not be buried |
| 6 | Design | Add NO_COLOR + ASCII fallback | AUTO-DECIDE | P1 completeness | Terminal portability |
| 7 | Design | Define all 5 result states (pass/warn/fail/skip/error) | AUTO-DECIDE | P1 completeness | Implementer otherwise picks arbitrarily |
| 8 | Eng | Structure each check as a typed record + separate renderer | AUTO-DECIDE | P1+P5 | Monolithic bash is untestable |
| 9 | Eng | Execution probes for safety-critical checks | AUTO-DECIDE | P1 completeness | Existence ≠ behavior (see C5) |
| 10 | Eng | Test matrix: PowerShell native, WSL, macOS, paths with spaces/non-ASCII | AUTO-DECIDE | P1 completeness | Bats stub insufficient |
| 11 | Eng | Single bash script compiled to .exe vs Node/Bun rewrite | **TASTE** | P3 pragmatic | Implementation choice with real tradeoffs |
| 12 | DX | Summary-first output (one line), details after | AUTO-DECIDE | P5 explicit | User attention budget is 2s |
| 13 | DX | Also ship as \gstack-doctor\ shell binary | AUTO-DECIDE | P2 boil lakes | Escape hatch when skill discovery is broken |
| 14 | DX | Repair hints with absolute paths | AUTO-DECIDE | P5 explicit | Marketplace users have no source checkout |
| 15 | DX | --json + --check <name> + --no-slow flags | AUTO-DECIDE | P1 completeness | Matches brew/npm/gh doctor ecosystem expectations |

## NOT in scope (deferred to TODOS.md after approval)

- Auto-repair mode (\--repair\ flag) — out of scope per plan; queued as v2.
- Cross-platform parity (mac/linux execution probe semantics) — v2.
- Network reachability probe for Playwright CDN — v2 (filesystem-only in v1).
- Architectural install rewrite (the C1 user-challenge result) — separate plan if approved.

## What already exists

- Plugin registration / skills enumeration: \copilot plugin list\ returns parseable list.
- Runtime root: \~/.copilot/skills/gstack/\ populated by \install.ps1\ (verified this session).
- Hook scripts (\careful/bin/check-careful.sh\, \reeze/bin/check-freeze.sh\) ship via \install.ps1\ copy step.
- Bun and Playwright artifacts: detectable via filesystem.

## Implementation Tasks (aggregated)

- [ ] **T1 (P1, human: ~2h / CC: ~10min) — Move doctor binary to marketplace plugin tree** (C2, E1).
- [ ] **T2 (P1, human: ~3h / CC: ~15min) — Behavioral probe harness** for careful + freeze hooks (C5).
- [ ] **T3 (P1, human: ~2h / CC: ~10min) — Build-time manifest** of expected skills/binaries to replace magic counts (C4).
- [ ] **T4 (P1, human: ~3h / CC: ~15min) — Modular check architecture** (typed record + renderer) (E3).
- [ ] **T5 (P2, human: ~2h / CC: ~15min) — \--json\ + \--check\ + \--no-slow\ flags + stable exit codes** (C8, DX4).
- [ ] **T6 (P2, human: ~2h / CC: ~10min) — Output reordering** (failures first, summary first line) + NO_COLOR + ASCII fallback (D1, D4, DX1).
- [ ] **T7 (P2, human: ~3h / CC: ~20min) — Shell-invokable \gstack-doctor\ binary** with PATH instructions (DX2).
- [ ] **T8 (P2, human: ~2h / CC: ~15min) — Repair hints with absolute paths + marketplace-compatible fallback** (DX3).
- [ ] **T9 (P3, human: ~4h / CC: ~30min) — Install-matrix CI tests** (C7, E5).

**Total: ~23h human / ~2.5h CC** — significantly larger than the plan's original estimate of "~3h + ~15min CC".

## Completion Summary

- 24 review findings total (4 critical, 11 high, 9 medium).
- 14 auto-decisions, 1 taste decision (E2: bash+exe vs Node/Bun rewrite), 1 USER CHALLENGE (C1: band-aid vs architectural fix).
- Effort estimate revised upward 6-8x from original.
- 5 task-list items have priority P1 and should ship in any v1 worth releasing.
- 3 cross-phase themes confirmed by multiple voices.

## GSTACK REVIEW REPORT
