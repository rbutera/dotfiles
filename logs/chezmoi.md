# chezmoi config changes log

## 2026-09-29 — chezmoi-sync on nimbus: 9 drifted files resolved, skill hardened

### Resolutions
- `~/.agents/skills/{ask-matt,implement}/SKILL.md`: kept source (the `/matt-tdd` and `/matt-teach` renames had never been applied).
- `~/.claude/settings.json`, `~/.codex/config.toml`: kept source via `apply --force`. The drift was content-equivalent (PreToolUse hook order; TOML single vs double quotes), so the merge scripts own them.
- `~/.config/zsh/oura.zsh`: kept source (new Oura secrets group, first deploy).
- `~/.omp/agent`: kept deployed mode `0700` by renaming `dot_omp/agent` to `dot_omp/private_agent`. The directory holds omp's `agent.db`, so private is correct.
- `~/.ssh/config`: see `logs/ssh.md`. whetstone plists: see `logs/launchagents.md`.

### Near miss: `chezmoi add` on a `modify_` target
`detect-drift.sh` only flagged `*.tmpl` as templates, so it reported the two `modify_` targets as `template=no`. The sync then ran `chezmoi add` on them. That replaced both merge scripts with literal copies of the deployed files, and the codex copy contained an API key (chezmoi's own secret scan warned). Caught before anything was staged: the literals were deleted and the `modify_` scripts restored from git.

### Skill fixes (`dot_claude/skills/chezmoi-sync/`)
- `detect-drift.sh`: `modify_*` sources now report `template=yes`. The secret check matches any `onepassword*` function; `oura.zsh.tmpl` uses `onepasswordDetailsFields`, which the old regex missed, so its rendered secret was shown in a diff.
- `SKILL.md`: session probe is `op vault list`, not `op whoami`. Under desktop-app integration `whoami` reports "no active session" even while reads work. The never-add rule now names `modify_*`.

## 2026-07-18 — latios: resolve 47-file merge conflict by taking remote main wholesale

### Context
`git pull` on latios had left a merge in progress with 47 conflicted files —
nearly every tracked file showed `AA` (added-by-both). Root cause: the repo's
history was rewritten at some point, so latios's local `main` (418 commits) and
remote `main` (543 commits) only shared the ancient 2022 base `d4084ef "add
.tmux"`, making git treat every file as independently added on both sides.

### Diagnosis (patch-equivalence, not eyeballing 47 diffs)
- `git rev-list --cherry-pick` showed the two histories are mostly rebased
  duplicates of each other. Local-unique commits since 2026-04: **zero** —
  GELATO_API_KEY, narrate TTS switch, impulse kinto jobs etc. all exist on
  remote under different hashes.
- Only 3 genuinely local-unique non-merge commits, all from **2022-07** ("fix
  github auth token", "fix hosts", "add fig and .ssh") — long superseded.
- Local newest commit 2026-06-01 vs remote 2026-07-17 → latios was a strict
  stale subset; remote is canonical (kinto/nimbus work).

### Resolution
- `git read-tree -u --reset MERGE_HEAD` — set index + worktree to the remote
  tree verbatim, keeping the merge state, then committed (f95d443). Local
  history is preserved as the merge's first parent; nothing force-pushed, no
  `reset --hard`.
- Pushed to origin so future pulls on any machine are ordinary merges.

### Follow-up
- `chezmoi diff`/`apply` on latios after this — the source jumped ~6 weeks, so
  deployed configs will drift until applied (needs a 1Password session).

## 2026-07-14 — chezmoi-sync: kill recurring claude.json / npmrc drift + merge ark.json

### Context
`/chezmoi-sync` run. Detector flagged 4 drifted files, all templates:
`.claude.json`, `focused/ark.json`, `.env`, `.npmrc`. Two were *recurring*
drift (self-inflicted by tooling), so the fix was structural, not a one-off
reconcile — Rai's directive was "make the trailing newline a non-factor" and
"convert npmrc into a modify script and leave the auth token out of it".

### `.claude.json` — permanent trailing-newline fix (modify script)
- Symptom: perpetual 1-byte drift. `modify_dot_claude.json.tmpl` ended with
  `jq`, which always emits a trailing newline; Claude Code rewrites
  `~/.claude.json` with **no** trailing newline → drifts every session.
- Fix: capture the `jq` output in `result=$(…)` (strips trailing newlines) and
  emit with `printf '%s' "$result"` (no newline). Output now byte-identical to
  Claude's own writes. Drift can't recur. (See chezmoi-modify-scripts.md.)

### `focused/ark.json` — merge (kept deployed + re-added hang-fix)
- Deployed (07-03) had diverged from source (07-01) *both ways*: deployed used
  `ark-discord` channelSource + had `snooze`/`recap`/`email` blocks but had
  **lost** the `--disallowedTools AskUserQuestion` hang-fix; source used
  `discord-text-plugin`, dropped those blocks, kept the hang-fix.
- Resolution (Rai's call): treat live 07-03 config as canonical, rewrite
  `focused/ark.json.tmpl` to match it (ark-discord, snooze, recap, email) **and**
  re-add `--disallowedTools AskUserQuestion`, then `apply --force` so the live
  file actually regains the hang-fix. Florence picks it up on next reload.

### `.env` — keep source (apply --force)
- Only diff was an additive comment block documenting why `ANTHROPIC_API_KEY` is
  intentionally absent (rank-3 API key would outrank the Max /login creds). No
  secret-value change. Applied; no source edit.

### `.npmrc` — converted to modify script, auth token now untracked
- Deployed npm token (07-11, `…0OghvD`) was **newer** than the 1Password item
  `op://Private/npm auth/credential` (06-22, `…0fxfxI`) — a local `npm login`
  rotated it, 1Password never caught up. Blind `apply --force` would have
  reverted npm auth to the stale token.
- Fix (Rai's call): retired `private_dot_npmrc.tmpl` (1Password-templated) for
  `modify_private_dot_npmrc`. It emits the managed supply-chain directive block
  and preserves any `^//` registry line (tokens/creds) verbatim from the
  existing file. Token is no longer tracked in chezmoi *or* 1Password → drift
  can't recur. `private_` prefix keeps 0600. (See npm.md.)

## 2026-07-13 — chezmoi-sync: finish `main` merge + reconcile deployed drift

### Context
Session started mid-merge (`git merge` of `origin/main`, 13 commits behind) with
a single conflict in `logs/codex.md`, followed by a full `/chezmoi-sync` run.

### Merge
- Resolved `logs/codex.md` by keeping **both** log entries newest-first
  (2026-07-13 sandbox-friction on top, then 2026-07-11 GPT-5.6 reasoning), then
  committed the merge (`8bb7a66`) and pushed. A stray `pull --rebase --autostash`
  re-triggered the same conflict; aborted the rebase back to the clean merge
  (I was already `ahead 3, behind 0`, so the pull was a no-op anyway).

### 1Password gate
- `op whoami` reports "no active session" (stale `OP_SESSION_personal` env var),
  but the **1Password desktop-app CLI integration** authorizes `op read`/`op vault
  list` directly — so templates render fine despite `whoami` failing. The sync
  detector only needs `chezmoi status` to succeed, which it does.
- The deployed `detect-drift.sh` was the **old** pre-merge version
  (`${CHEZMOI:-chezmoi}` + 20s timeout), so it errored `chezmoi-not-found`;
  ran `chezmoi status` directly instead. Applying Group A updated the deployed
  detector to the fixed `$CHEZMOI_SYNC_BIN`/180s version.

### Group A — un-applied merge (source authoritative; `apply --force`)
Deployed this machine's copies of the just-merged source (nothing deployed-side
to lose — all ` M`/new/benign-churn): `codex-teammate.md`, `settings.json`,
`detect-drift.sh`, `herdr/config.toml`, `.pi/agent/auth.json` (had to `mkdir -p
~/.pi/agent` first), `.ssh/config`, and the re-merge modify-scripts
(`.claude.json`, `.codex/config.toml`, `.config/impulse/jobs.json`).

### Group B — genuine deployed drift, kept deployed by updating source
- **`dot_tool-versions`**: `chezmoi add` — source said `bun 1.3.9`, deployed (and
  kinto) run `bun 1.3.14`. Kept deployed.
- **`dot_zshrc.tmpl`**: appended the `# >>> grok installer >>>` PATH/compinit
  block the grok installer had added to the live `~/.zshrc`.
- See `logs/ssh.md` (authorized_keys) and `logs/ark.md` (navi) for the other two.

### Residual
`.claude.json` still shows `MM` — a trailing-newline-only diff (jq emits `\n`,
Claude Code doesn't). Documented benign churn (see 2026-06-24 in `logs/claude.md`);
left as-is.

### Verification
Each Group B template re-rendered with `chezmoi execute-template` and `diff`-ed
byte-for-byte against its deployed file — all identical. Committed only the four
touched source paths (+ these logs); pushed.

## 2026-07-13 — Fix chezmoi-sync detector: `$CHEZMOI` env var collision

### Problem

`/chezmoi-sync` failed immediately with `ERROR | chezmoi-not-found`, even though
`chezmoi` was on PATH (`~/.asdf/shims/chezmoi`). The detector took its binary
path from an env override, `CHEZMOI="${CHEZMOI:-chezmoi}"` — but `CHEZMOI=1` was
already exported in the environment (chezmoi sets `CHEZMOI=1` in scripts it
runs, and the session inherited it). So the script resolved the binary to the
literal string `1`, and `command -v 1` failed the presence check.

### What changed

- **`dot_claude/skills/chezmoi-sync/detect-drift.sh`**: The override variable is
  now `CHEZMOI_SYNC_BIN` instead of `CHEZMOI`, with a comment explaining why the
  bare name is unusable. Applied to the deployed skill.

With the fix, the detector reaches `chezmoi status` and fails cleanly on the
1Password gate (exit 1, "multiple accounts found") rather than hanging. That gate
was then fixed separately — see logs/zshenv.md, 2026-07-13 (OP_ACCOUNT).

### Second bug: timeout far too short

Once 1Password was selecting an account correctly, the detector still reported
`STATUS_BLOCKED | need-op-session` — a false alarm. A full `chezmoi status` walk
renders every template and so pays one `op` round-trip per secret: measured at
**87s** on this repo with a perfectly healthy session. The detector's default
`STATUS_TIMEOUT` was 20s, so it tripped the timeout and blamed the op session.

- **`dot_claude/skills/chezmoi-sync/detect-drift.sh`**: default
  `CHEZMOI_SYNC_STATUS_TIMEOUT` raised 20s → 180s.

Both fixes verified together: the detector now runs from a clean shell with no
sign-in and no env overrides, listing drift in ~90s.

## 2026-07-01 — Bake the "never leave the source repo dirty" golden rule into CLAUDE.md + AGENTS.md

### Motivation

Rai's standing golden rule (2026-07-01): whenever an agent finds this chezmoi source repo dirty, it must commit and push it, never stash-and-forget. Previously this lived only in Florence's bd memory (`chezmoi-golden-rule`), so it depended on Florence remembering. Baking it into the repo's agent-guidance file makes any agent touching chezmoi (Claude Code, Codex, etc.) obey it without external memory (Brita filter).

### What changed

- Added a **"Golden Rule: never leave the source repo dirty"** section to `CLAUDE.md`, right after Agent requirements: inspect all drift (including un-authored), commit sane diffs with a clear message + push, surface suspicious diffs to Rai, never leave dirty.
- Created `AGENTS.md` as a **symlink to `CLAUDE.md`** so cross-tool agents (Codex and anything reading AGENTS.md) get the same guidance from a single source of truth (no duplication → no drift, fitting given the topic).

Both are plain files (no 1Password), safe to commit without a session.

## 2026-06-03 — Add io.focused.nightly-health launchd plist

### Motivation

The nightly system-health job (OpenSpec change `nightly-system-health`, tasks 6.1/6.2) needed a launchd plist managed via chezmoi so the schedule is version-controlled and deployed deterministically, but inert until manually armed.

### What changed

Added `Library/LaunchAgents/io.focused.nightly-health.plist` to the chezmoi source. This is a plain XML file (no 1Password template functions), so `chezmoi apply ~/Library/LaunchAgents/io.focused.nightly-health.plist` is safe to run without a 1Password session.

The plist configures:
- Label: `io.focused.nightly-health`
- ProgramArguments: `/bin/bash /Users/rai/focused/scripts/health/nightly-health.sh`
- StartCalendarInterval: five entries for Weekday 1-5 (Mon-Fri), Hour 7, Minute 0
- RunAtLoad: false (inert until armed)
- EnvironmentVariables: HOME, PATH (including .asdf/shims for node/ark), ARK_WORKSPACE_ROOT
- StandardOutPath/StandardErrorPath: `scripts/health/logs/nightly-health-launchd{,-error}.log`

### Arm / disarm

```bash
# Arm (deploy + load):
chezmoi apply ~/Library/LaunchAgents/io.focused.nightly-health.plist
launchctl load ~/Library/LaunchAgents/io.focused.nightly-health.plist

# Disarm (stop schedule, keep file):
launchctl unload ~/Library/LaunchAgents/io.focused.nightly-health.plist

# Verify:
launchctl list | grep nightly-health
```

Companion wrapper: `~/focused/scripts/health/nightly-health.sh` (runs run.sh first, then optional ark narration step, with overall deadline watchdog). Narration disabled pending task-0.4 spike.

## 2026-05-01 — Fix `chezmoi apply` failing with multiple 1Password accounts on WSL

### Problem

After adding a work 1Password account (`focusedlabs.1password.com`) on the WSL machine, `chezmoi apply` broke:

```
[ERROR] multiple accounts found. Use the --account flag or set the OP_ACCOUNT environment variable
chezmoi: template: dot_aider.conf.yml.tmpl:1:21: error calling onepasswordRead: /usr/bin/op signin --raw: exit status 1
```

chezmoi was calling `op signin --raw` without specifying `--account`. With only one account this was fine; with two accounts `op` refuses to guess. The `account = "my.1password.com"` setting in the local config wasn't being picked up — the URL format (`my.1password.com`) was wrong; `op` expects the shorthand domain (`my`).

### Fix

Edited `~/.config/chezmoi/chezmoi.toml` (local config, not the source template):

```toml
[onepassword]
account = "my"      # was "my.1password.com" — op uses the domain shorthand, not full URL
prompt = false      # skip op signin entirely; call op read directly using existing app sessions
```

`prompt = false` is the key change: it prevents chezmoi from calling `op signin --raw` and instead relies on existing 1Password sessions. Direct `op read` already works for both the personal (`op://Private/...`) and work (`op://focused/...`) vaults because the 1Password Windows app maintains sessions for both accounts.

The `/usr/bin/op` on this WSL machine is the Windows-app-integrated 1Password CLI (auth goes via a Windows GUI prompt), not a standalone Linux keychain binary.

## 2026-04-24 — Add claude-codex-bridge MCP (bidirectional Claude <-> Codex)

### Problem

The existing Codex Claude Code plugin (`codex:rescue`, etc.) felt unwieldy for quick cross-assistant collaboration. Wanted structured MCP tools for code reviews, plan critiques, and explanations that work in both directions — Claude calling Codex and Codex calling Claude.

### Solution

Forked [Dunqing/claude-codex-bridge](https://github.com/Dunqing/claude-codex-bridge) to `rbutera/claude-codex-bridge`. The bridge is a thin MCP translation layer: two stdio servers that shell out to `codex exec` / `claude -p` and parse JSON output.

Added to chezmoi:
- **Claude side**: `codex` MCP server in `modify_dot_claude.json.tmpl` running `npx claude-codex-bridge@0.3.1 serve codex`. Gives Claude 6 tools: `codex_query`, `codex_review_code`, `codex_review_plan`, `codex_explain_code`, `codex_plan_perf`, `codex_implement`.
- **Codex side**: `claude` MCP server in `modify_private_config.toml` running `serve claude`. Mirrors the 6 tools for the other direction.
- **Skill**: `dot_claude/skills/codex/SKILL.md` — `/codex` slash command that routes to the right bridge tool.
- **Agent**: `dot_claude/agents/codex-teammate.md` — spawnable agent for longer Codex collaboration.
- **Codex skill**: `dot_agents/skills/claude/SKILL.md` — `/claude` slash command for the Codex side.

Pinned at `@0.3.1` to avoid supply chain drift from `npx` fetching latest.

## 2026-04-24 — Drift triage: Zed, settings.local.json modify script, serena untrack, codex apply

### Problem

`chezmoi status` revealed 5 drifted files across the repo. Triaged each:

- **`.config/zed/settings.json`** — chezmoi source was already correct (theme object, Monaspace Neon font, `relative_line_numbers: true`). Zed had re-injected stale agent settings into the deployed file. Just needed `chezmoi apply --force`.
- **`.claude/settings.local.json`** — static source file caused constant drift because each machine accumulates different local permissions. Converted to a `modify_settings.local.json` script that merges a baseline permission set (`WebFetch(domain:ghostty.org)`) with existing machine-specific permissions.
- **`.codex/config.toml`** — modify script already had `model_reasoning_effort = "high"` but deployed file still had `"medium"`. Applied.
- **`.serena/serena_config.yml`** — upstream Serena rewrites this file on every launch (comment changes, removed `web_dashboard_interface` key). Not worth tracking. Untracked by deleting source file.
- **`.claude.json`** — modify script already strips `cachedExtraUsageDisabledReason` on apply. No source change needed.

### Fix

- Applied `~/.config/zed/settings.json` and `~/.codex/config.toml` (no 1Password needed).
- Replaced `dot_claude/settings.local.json` (static) → `dot_claude/modify_settings.local.json` (merge script). Base perms go first, then existing on-disk perms are unioned via `jq unique`.
- Deleted `dot_serena/serena_config.yml` source to untrack.

## 2026-04-14 — Work/personal split for Anthropic OAuth token

### Problem

Started a new job (`latios` is the work machine). The `CLAUDE_CODE_OAUTH_TOKEN` in `dot_zshenv.tmpl` was a single personal credential rendered on all machines.

### Fix

- Added `work = ["latios"]` to `[host_groups]` in `.chezmoidata.toml`
- Wrapped `CLAUDE_CODE_OAUTH_TOKEN` in `dot_zshenv.tmpl` with a host group conditional:
  - `work` machines → `op://focused/claude code oauth token/credential`
  - all other machines → existing personal path `op://Private/Anthropic/Saved on console.anthropic.com/token`

To add more work machines later: append the hostname to `work = [...]` in `.chezmoidata.toml`.

## 2026-04-12 — Untrack `opencode/package.json` and `picom` config

### Problem

Two sources were being managed by chezmoi but shouldn't be:

- `dot_config/opencode/package.json` — node package manifest tracked in chezmoi by accident; should live alongside the opencode install, not in dotfiles.
- `dot_config/symlink_picom` — a chezmoi-managed symlink pointing `~/.config/picom` → `../dotfiles/.config/picom`. No longer wanted.

### Fix

Removed both source files directly from `~/.local/share/chezmoi/`:

- `dot_config/opencode/package.json`
- `dot_config/symlink_picom`

(Equivalent to `chezmoi forget`, which couldn't be used here because it prompts interactively and the agent has no TTY.) Deleting the source untracks the target without touching the deployed files in `~/.config/`.
## 2026-04-08 — Resolve stash conflicts (zshenv, codex config)

### Problem

`git stash pop` conflicted with recent commits:
- `dot_zshenv.tmpl`: stash added `CLAUDE_CODE_OAUTH_TOKEN` and `OPENCLAW_DISCORD_READA`; HEAD added a `dev_infra` DB_URL block. Both modified.
- `dot_codex/private_config.toml.tmpl`: stash added `[features] multi_agent = true`, but HEAD had replaced the template with a `modify_private_config.toml` Python script (commit 9f5aed3).

### Fix

- `dot_zshenv.tmpl`: kept both changes — new env vars from stash plus the `dev_infra` conditional block from HEAD.
- Codex: accepted the template deletion, ported `features.multi_agent = True` into the new `modify_private_config.toml` BASE dict.
- Also includes `dot_chronicler.json.tmpl` update (paths moved from `.openclaw/workspace-navi` to `navi/` directory structure).

## 2026-04-08 — Track Claude plugin and MCP configs in chezmoi

### Problem

Serena MCP plugin was opening a browser window on every Claude Code startup (`web_dashboard_open_on_launch: true`). Fixed the setting, but the config at `~/.serena/serena_config.yml` wasn't tracked in chezmoi, nor were other Claude plugin/MCP configs.

### Fix

Added three new files to chezmoi:
- `dot_serena/serena_config.yml` — Serena plugin config (with `web_dashboard_open_on_launch: false`)
- `dot_config/mcp-config.json` — global MCP server registry (currently has open-websearch)
- `dot_claude/settings.local.json` — machine-specific Claude Code permission overrides

## 2026-04-04 — Ignore AI tool workspace dirs in .gitignore

### Problem

AI tools (Cursor, Codex CLI, Gemini CLI, Kilocode, OpenCode) create their own `.cursor/`, `.codex/`, `.gemini/`, `.kilocode/`, `.opencode/` directories when run inside the chezmoi source dir, polluting `git status`.

### Fix

Added the five directories to `.gitignore`. Follows the same pattern as `.claude/` which was already ignored. The chezmoi-managed `dot_codex/` (and `dot_claude/`) source dirs are unaffected.

## 2026-03-28 — Fix empty bash function bodies crashing chezmoi apply on macOS

### Problem
`chezmoi apply` failed on macOS with:
```
bash: line 32: syntax error near unexpected token `}'
```

The root cause: `install_linux_dependencies()` and `install_wsl_clipboard()` were defined unconditionally in `run_once_03_install-packages.sh.tmpl`, but their entire bodies were wrapped in `{{ if eq .chezmoi.os "linux" }}`. On macOS, the template rendered these as empty-body functions (just whitespace), which is invalid bash syntax.

Previous commits (c6bffbe, d8e65a6) had fixed a related issue — `.osRelease.id` being evaluated inside `and`/`or` function calls on macOS — but did not address the empty-body problem.

### Fix
Moved both Linux-only function definitions inside a top-level `{{ if eq .chezmoi.os "linux" }}` block in `run_once_03_install-packages.sh.tmpl`. The functions are only called on Linux (already guarded), so this is safe. The rendered bash on macOS no longer contains these functions at all.

## 2026-03-28 — Guard Cargo env sourcing in zshenv

### Problem
Shell startup emitted:
```
/Users/rai/.zshenv:.:55: no such file or directory: /Users/rai/.cargo/env
```
because `dot_zshenv.tmpl` always sourced `$HOME/.cargo/env`, even when Rust/Cargo was not installed yet.

### Fix
Wrapped the source line in a file-existence check in `dot_zshenv.tmpl`:
```
if [ -f "$HOME/.cargo/env" ]; then
  . "$HOME/.cargo/env"
fi
```
This keeps shell startup clean on machines where Cargo has not been initialized.

## 2026-07-25 — Apply the non-1Password-dependent targets on nimbus, and make chezmoi fail fast without an `op` session

### Problem
Rai asked to bring chezmoi up to date and apply "the non-1password-reliant files" on nimbus. Three obstacles:

1. **No active 1Password session.** `op whoami` returned `no active session found for account RTBK7UHJFNF7FB7ELCPJRRLDGM`. Note that `op account list` succeeds *without* a session (it only reads local account config), so it is **not** a valid session check despite being the one suggested in CLAUDE.md and in the `navi:chezmoi` skill. Use `op whoami`.
2. **`chezmoi status` hung on an interactive prompt** rather than failing. The local config had no `[onepassword] prompt` setting, so chezmoi called `op signin` and blocked on `Enter the password for rai@rbutera.com` — unanswerable by an agent. (It then errored with `operation not supported by device` because biometric unlock is unavailable in that context.)
3. **`chezmoi status` is NOT safe without 1Password**, contrary to the claim in both `CLAUDE.md` and `~/navi/skills/chezmoi/SKILL.md`. It renders every managed template to compute target state, so it aborts at the first `onepasswordRead`. Only per-target invocations scoped away from those templates are safe. Both docs should be corrected.

### Fix
Added to `~/.config/chezmoi/chezmoi.toml` (the local config, not the source template — this is the documented location for it):
```toml
[onepassword]
  prompt = false
```
chezmoi now fails fast with a clear `You are not currently signed in` error instead of hanging indefinitely.

Then split the 399 managed targets by whether their source actually renders a secret. The precise test is **source is a `.tmpl` AND contains `onepasswordRead`** — 25 such templates, mapping to 24 managed targets. Two earlier, looser filters were both wrong and worth recording so they are not repeated:
- `grep onepassword` (no `Read`) over-matched 4 extra sources that only *mention* 1Password in prose or shell (`dot_claude/skills/chezmoi-sync/SKILL.md`, `detect-drift.sh`, `dot_config/aichat/messages.md`, `bin/executable_add-api-key`, plus 11 `logs/*.md`).
- Ignoring the `.tmpl` requirement flagged verbatim-copied files as gated. chezmoi only renders templates; a non-template source containing the literal string `onepasswordRead` needs no session at all.

Applied 276 targets (the 375 non-gated, minus 95 directories — passing a directory makes chezmoi recurse into gated children and abort the batch — minus 4 deliberate exclusions below). Verified: out-of-date count went from 36 to exactly the 3 deliberately-excluded entries, so the apply was complete rather than silently partial.

### Deliberately NOT applied
- **`~/.ssh/config`** (`MM`). Applying would delete two lines:
  ```
  Include /Users/rai/.colima/ssh_config
  Include /Volumes/ExternalNVMe/home/.colima/ssh_config
  ```
  These are written by **colima itself** on start, not by Rai, so this target will re-drift to `MM` after every colima start — it is a permanent-dirty by design, not user drift. It is also directly implicated in a prior outage: the autopush scripts had to add `GIT_SSH_COMMAND="ssh -F /dev/null ..."` because git's ssh intermittently failed reading that Include off the external NVMe (`Can't open user config file ... Interrupted system call`), which silently broke the navi and expedition backups for 16 and 5 days respectively. And at the time of writing colima is down with a hung `colima start`, with an agent actively restoring it — editing this file mid-restore would corrupt that diagnosis. **Open decision for Rai:** either add the Include lines to `dot_ssh/config.tmpl` so the file stops showing as drifted forever, or accept permanent `MM` here.
- **`~/.config/impulse/jobs.json`.** `logs/impulse.md` records that the deployed file and the template have diverged *both* ways and explicitly warns: do NOT `chezmoi apply` the template wholesale or it will regress the deployed job set. Not currently reported as out-of-date, but excluded explicitly so a future batch apply cannot catch it by accident.
- **`~/.claude/hooks/__pycache__/` and `agent-delivery-rule.cpython-314.pyc`** (`A`). A compiled Python bytecode cache should never be a managed dotfile. The correct fix is to remove it from the source and add it to `.chezmoiignore`; deferred rather than done here to keep this change to what Rai asked for.

### Also committed
`dot_config/impulse/agents.json.tmpl` (navi `coldModeIntervalMs` 900000 → 3600000) and its `logs/impulse.md` entry had been applied to the deployed file on 2026-07-22 but never committed to the source repo, so the change existed on disk with no version history. Committed now.

## 2026-07-25 — Pin Florence to claude-opus-5 on kinto (mirror of the navi pin earlier the same day)

### Problem
Florence's `focused/ark.json.tmpl` set `"model": "opus"`. On Claude Code CLI **2.1.220** the bare
`opus` alias resolves to **`claude-opus-4-8`**, not Opus 5 — so Florence was running a generation
behind while her config read "opus" and looked correct. This is a wrong-side failure: the config
string is the thing a human checks, and it said the right word while meaning the wrong model.

Verified rather than assumed, three ways:
- Her live session transcript's own assistant turns reported `model: claude-opus-4-8`.
- `claude --model opus -p ... --output-format json` on 2.1.220 resolved to `claude-opus-4-8` (i.e.
  the alias mapping did NOT change in the version bump — re-checked on the new CLI, not carried
  over from the pre-update measurement).
- `claude --model claude-opus-5 ...` returned exit 0 and resolved to `claude-opus-5`, confirming
  the account has access before anything was pinned.

### Fix
`focused/ark.json.tmpl`: `"model": "opus"` → `"model": "claude-opus-5"`, matching the form already
used in `navi/ark.json.tmpl` (commit `0c4b046`). Applied via `chezmoi apply ~/focused/ark.json` and
verified by reading the deployed `~/focused/ark.json` back off disk. Same change as was made for
navi earlier today; both agents are now pinned to the full model id and neither relies on an alias.

**Rule going forward: never put a bare model alias in an `ark.json`.** Pin the full id. An alias is
a redirect controlled by the CLI, so it can silently re-point on any update, and nothing in Ark
will notice or complain.

### Gotcha found en route (worth its own fix)
kinto's chezmoi repo had `branch.main.remote` set to the remote **URL** (`git@github.com:rbutera/dotfiles.git`)
instead of the remote **name** (`origin`). Consequence: `@{u}` does not resolve to a remote-tracking
branch, so `git rev-list --left-right --count HEAD...@{u}` errors out. Push and pull still work, but
any staleness/ahead-behind check written against `@{u}` fails on this machine — the same class of
silent breakage that let the navi and expedition autopush jobs sit dead for 16 and 5 days. kinto was
also 2 commits behind origin/main at the time (fast-forwarded before committing, so no divergence).
||||||| parent of 141ed5a (chezmoi: stop managing __pycache__/*.pyc (a tracked .pyc was a permanent pending-add in status))

## 2026-07-25 — Stop managing Python bytecode caches (`__pycache__` / `*.pyc`)

### Problem
`~/.claude/hooks/__pycache__/agent-delivery-rule.cpython-314.pyc` was a **tracked chezmoi source
file** (`dot_claude/hooks/__pycache__/executable_agent-delivery-rule.cpython-314.pyc`, added 09:37
the same morning, almost certainly swept in by a `chezmoi add` while the hook was being worked on).
A compiled bytecode cache is a build artifact, never a dotfile.

Left alone it reported as a permanently-pending `A` (would-add) entry in `chezmoi status`, forever.
That matters more than the file does: a status output with a permanent entry in it trains us to skim
past the whole output, which is how a real drift gets missed. Same reasoning as the vault-filename
alarm being scoped to regressions — a lamp that is always on is read exactly as often as one that is
always off.

### Fix
- Added `**/__pycache__` and `**/*.pyc` to `.chezmoiignore` (patterns match target paths).
- `git rm -r dot_claude/hooks/__pycache__` — removed from index and worktree. Recoverable from git
  history; nothing was deleted outside version control.
- **Did NOT delete the deployed `~/.claude/hooks/__pycache__`.** Python regenerates it and it belongs
  there. The change is that chezmoi no longer *manages* it, which is the actual defect.

### Verified
- `chezmoi status ~/.claude/hooks/__pycache__` → `not managed` (previously a pending add).
- `chezmoi managed` still lists `~/.claude/hooks/agent-delivery-rule.py`, and the deployed hook is
  present, 5.6k, mode `-rwxr-xr-x`. The negative check matters here: the artifact went, the source
  hook did not.

## 2026-08-02

**Problem/motivation:** `CLAUDE.md` documented a way for an agent to check whether a 1Password session was active before attempting `chezmoi apply`, and that check could never return true. It said to run `op account list 2>/dev/null | grep -q personal`. Measured on this machine: `op account list` prints only URL, email and user id, and `--format=json` shows the account has no `shorthand` field at all (`url: my.1password.com`). The string `personal` appears nowhere in that output, so the grep always failed and the check could only ever report "no session" regardless of the truth. The local config agrees, identifying the account as `account = "my.1password.com"` rather than by an alias. The same broken assumption produced the `OP_SESSION_personal` variable name in the surrounding prose; no `OP_SESSION_*` variable is set in an agent shell at all, and the only `OP_*` variable present is `OP_ACCOUNT`.

**Changes:** Replaced the check in `CLAUDE.md` with `timeout 12 op vault list >/dev/null 2>&1` read by EXIT CODE, which needs authentication but touches no secret. Recorded that `0` means authenticated and `124` means `op` sat waiting for an interactive unlock. Also recorded the caveat that a deliberately-invalid control returns 124 as well, because `op` prompts before it validates, so 124 means "would prompt" rather than specifically "auth failed" and `0` is the only unambiguous reading. Corrected the signin suggestion from `op signin --account personal` to `op signin`, and left the original broken command quoted in the correction notice so a future reader can see it was wrong rather than wonder why it changed.

**Not changed:** the `[onepassword] prompt = false` recommendation, which was verified as already present in `~/.config/chezmoi/chezmoi.toml`, so `chezmoi apply` does fail fast rather than hanging.

## 2026-08-18 — Recover local checkout from a conflicted pull

**Problem/motivation:** The local `main` branch was left in an interrupted merge after pulling
`origin/main`, with 36 unmerged paths and an apparent divergence of 96 local commits versus 707
remote commits. The commit graph had multiple merge bases, making the raw ahead/behind counts look
more alarming than the actual content divergence.

**Changes:** Verified with `git cherry -v origin/main HEAD` that every local patch was already
represented upstream, including the `host_groups.work` Impulse fix. Preserved the pre-pull tip at
`rescue/pre-sync-2026-08-18-8b22486`, aborted the interrupted merge, fetched `origin`, and aligned
`main` to `origin/main`. This avoided committing an enormous merge that would have resurrected stale
configuration alongside the current remote state.

## 2026-08-18 — Keep repo metadata and macOS LaunchAgents off Linux targets

**Problem/motivation:** The first apply after recovering the checkout exposed three newly tracked
sources as pending additions on Lancelot: the repository's root `AGENTS.md` and two macOS
LaunchAgents. Deploying the project-specific agent guide to `~/AGENTS.md` would incorrectly scope it
over every repository under the home directory, while creating `~/Library/LaunchAgents` on Linux is
platform-inappropriate.

**Changes:** Added `AGENTS.md` to the repo-metadata ignore list and ignored the complete `Library/`
tree on non-darwin systems. Every tracked target in that tree is a macOS LaunchAgent, so directory-
level exclusion also prevents empty `Library` and `Library/LaunchAgents` objects from remaining in
`chezmoi status`. The LaunchAgents remain managed on macOS.

## 2026-09-29
- Added dot_config/zsh/oura.zsh.tmpl: exports OURA_CLIENT_ID / OURA_CLIENT_SECRET from the 1Password item "Oura API" (Private; fields client_id, client_secret) for ~/navi/bin/oura.mjs, which reads process.env before ~/navi/.env. Motivation: Rai set up an Oura developer app so Navi can read his ring data.

## 2026-10-27 -- ARK_WORKSPACE no longer overrides an agent's own workspace

### Problem
dot_zshenv.tmpl exported ARK_WORKSPACE unconditionally (tilly on work hosts, navi elsewhere). Every zsh, even a child of an Ark session, reset it. Malfoy on latios therefore saw ARK_WORKSPACE=/Users/rai/tilly in her Bash tool, and Tilly on nimbus (after the ark-hop) saw /Users/rai/navi. Ark-scoped scripts (boot-complete, writeback) then pointed at another agent's workspace.

### Solution/Fix
Changed it to the default-only form `${ARK_WORKSPACE:-$HOME/<agent>}`. Ark sessions keep their own value, and plain shells still get the host default. The deployed ~/.zshenv was edited identically on nimbus and latios, because applying this template needs a 1Password session.

## 2026-10-27 -- GOG_ACCOUNT default

### Problem
Once Tilly added a second gog account (rai@conveo.ai), every gog call without --account failed with "missing --account". That silently broke Navi's calendar, Gmail and morning jobs.

### Solution/Fix
dot_zshenv.tmpl exports GOG_ACCOUNT="${GOG_ACCOUNT:-rai@rbutera.com}" on every host. An explicit --account (Tilly's rai@conveo.ai calls) still wins. The deployed ~/.zshenv on nimbus and latios was edited identically, because applying this template needs 1Password.

## 2026-10-27 -- shell-trap-check hook guarded for hosts without ~/navi

### Problem
The Mac PreToolUse Bash hook ran `node /Users/rai/navi/bin/shell-trap-check.mjs`. latios has no ~/navi, so every Bash call there (Malfoy, Tilly) threw MODULE_NOT_FOUND.

### Solution/Fix
The hook is now `[ ! -f <script> ] || node <script>`. It is a no-op where the script is missing, and where it exists node's exit code (including a blocking 2) still propagates.

## 2026-11-03 -- ARK_WORKSPACE default follows the host's resident agent; `ark` on latios

### Problem
dot_zshenv.tmpl defaulted ARK_WORKSPACE to ~/tilly on every host in host_groups.work (latios). Tilly now lives on spitfire; latios's resident is Malfoy and Spike's is Sage, so any `ark` command without --workspace started a stray Tilly (twice on 3 Nov, bead workspace-fk1pi). Separately latios had no `ark` on PATH: lumiere's apps/ark/bin/ark pointed at /opt/ark (absent) and ark-wrapper.sh used `node --require`, which cannot run subcommands.

### Solution/Fix
- .chezmoidata.toml: new [ark_workspaces] map (nimbus=navi, latios=malfoy, spike=sage).
- dot_zshenv.tmpl: default from the map; unlisted non-work hosts keep navi; unlisted work hosts get NO default, so ark refuses.
- dot_local/bin/executable_ark: runs ~/dev/lumiere/apps/ark/dist/main.js (nimbus's pnpm shim targets the same file). ~/.local/bin is on latios's PATH.

## 2026-11-10 -- Remove OpenClaw aliases and systemd drop-in

### Problem
OpenClaw is unhooked at runtime (8 Nov); aliases rrnavi, ocfg, updatenavi and the openclaw-gateway systemd env drop-in only pointed at it. No live caller found in navi/bin, skills, lumiere apps or LaunchAgents.

### Solution/Fix
Removed the three aliases (updatenavi called rrnavi) from dot_aliases.tmpl and deleted the drop-in from source. dot_zshrc.tmpl OpenClaw completion line (82-83) left: deployed ~/.zshrc has an uncommitted "Unity CLI" line absent from source, so applying would wipe it. Catch the source up to that first, then drop the completion line.

## 2026-11-17 -- qmd index.yml under chezmoi

### Problem
~/.config/qmd/index.yml (recall collections, globs, chronicler ignore list) was not backed up; a rebuild would lose it.

### Solution/Fix
Added dot_config/qmd/index.yml (no secrets, plain file). It holds nimbus-only absolute paths, so .chezmoiignore skips it on every host except nimbus.

## 2026-11-18 -- cp/mv/rm safe-ops only on a real terminal (workspace-rn4n6)

### Problem
Prezto's utility safe-ops aliased cp/mv/rm/ln to `-i`. Agent shells inherit those aliases from a shell snapshot taken by `zsh -i` with no tty (which still reports interactive), so a bare `cp a b` onto an existing file prompts and HANGS until the command times out, and later steps in the same command never run. `[[ -o interactive ]]` alone is not enough for that reason.

### Solution/Fix
dot_zpreztorc.tmpl: safe-ops is 'yes' only when `[[ -o interactive && -t 0 && -t 1 ]]`, else 'no'. Applied only ~/.zpreztorc (no onepasswordRead). Proof: `zsh -i -c` with stdin from /dev/null now shows `rm='nocorrect rm'` and `cp a b` over an existing file returns rc 0 with no prompt; `zsh -c 'cp a b'` rc 0; a python pty interactive shell still shows `cp='nocorrect cp -i'`. Agent shells pick it up when their snapshot regenerates.

## 2026-11-18 - autopush scripts brought under chezmoi (bead workspace-wtn4j)

Problem: `~/navi-autopush.sh` and `~/expedition-autopush.sh` (hourly launchd jobs that commit and push as Rai) were plain files in no repo, so any edit was an undoable deploy with no history or rollback.

Change: added `executable_navi-autopush.sh` and `executable_expedition-autopush.sh` at the source root (deploy to `~/navi-autopush.sh` and `~/expedition-autopush.sh`, the exact paths the plists use, so no plist change and no bootout/bootstrap). Neither contains template syntax or onepasswordRead. Content copied byte-for-byte from the live files: `chezmoi status` and `chezmoi diff` on both targets are empty, so no apply was needed. Verified both end to end against scratch repos (expedition via HOME override, navi via NAVI_AUTOPUSH_REPO): each committed the dirty file and pushed to a scratch bare origin.

Edit the source from now on, then `chezmoi apply ~/navi-autopush.sh` (safe without 1Password).

## 2026-11-27 -- navi-autopush.sh: classify push failures, stash safety, size gate (workspace-2le4a)

### Problem
24-27 Nov every push failed with GitHub GH001 (two videos >100 MB). The script treated every failure as non-fast-forward (stash, pull --rebase, retry); a no-op `git stash push` still exited 0 so it popped an old unrelated stash, and the next `git add -A` committed the conflict markers. The staleness alert carried no cause.

### Solution/Fix
executable_navi-autopush.sh: stderr classified via ~/navi/bin/autopush-lib.mjs, rebase retry only for non-fast-forward; refs/stash compared before/after stash push and popped only if new; refuses `git add -A` while unmerged paths exist; files over 95 MiB held back (untracked ones appended to .gitignore, never deleted); every run writes ~/navi/state/autopush-last-result.json read by recap-health-monitor's push-staleness guard. Tests: ~/navi/tests/test_navi_autopush.mjs.

## 2026-11-27 -- navi-autopush pushes unpushed commits on a clean tree (workspace-knqlg)

### Problem
navi-autopush.sh exited at "Repo is clean, nothing to do" before pushing, so a checkpoint whose push failed was never retried once the tree went clean.

### Solution/Fix
When clean, count `git rev-list --count @{u}..HEAD` (no upstream = treat as 0). Above 0: push via push_with_retry (same classification, non-ff-only rebase retry, result file). Zero: keep the exit and write an ok result (cause "clean"). push_with_retry moved above the clean check. Tests in ~/navi/tests/test_navi_autopush.mjs.

## 2026-12-05 -- zprofile: asdf shims ahead of Homebrew (workspace-kyyrs)

### Problem
`zsh -lc` resolved Homebrew node 26.8.2 in ~/dev/lumiere, ignoring its .tool-versions (nodejs 24.16.0), because `export PATH=/opt/homebrew/bin:$PATH` in dot_zprofile.tmpl pushed Homebrew ahead of ~/.asdf/shims.

### Solution/Fix
Re-prepended `$HOME/.asdf/shims` straight after the Homebrew line in dot_zprofile.tmpl. Login shell in lumiere now gives v24.16.0; elsewhere the asdf global. Rollback: revert the commit, `chezmoi apply ~/.zprofile`.

## 2026-12-19 -- lumiere-autopush fast-forwards a clean tree that has fallen behind

### Problem
The script exited "nothing to push" when develop was 0 ahead, before any pull, so a clean ~/dev/lumiere behind origin was never updated and jobs run from that tree used stale code.

### Solution/Fix
When 0 ahead: up to date -> log; behind + dirty tracked files -> log "behind N, dirty: M tracked files", no pull; behind + clean -> `git merge --ff-only origin/develop` (failure logs and exits 1). Push path unchanged. Added LUMIERE_AUTOPUSH_STATE override (state dir) next to the existing LUMIERE_AUTOPUSH_REPO. Bead workspace-2k5lj.

## 2026-12-22: prezto safe-ops off everywhere (Malfoy, latios)

### Problem
Seraphine's session on latios hung 5 minutes on `cp file /dev/null` ("overwrite /dev/null? (y/n)") and Rai's DMs queued behind it. latios's deployed ~/.zpreztorc still had safe-ops 'yes' (the tty-only fix was never applied here), and agent shell snapshots carried `cp -i`.

### Solution/Fix
Rai, Discord 22 Dec 16:34: "just delete my alias or whatever". dot_zpreztorc.tmpl now sets safe-ops 'no' unconditionally; applied ~/.zpreztorc on latios. Proof: `zsh -ic 'whence -v cp mv rm'` shows no -i. Running agent sessions keep their old snapshot until they restart; other machines need `chezmoi apply ~/.zpreztorc`.
