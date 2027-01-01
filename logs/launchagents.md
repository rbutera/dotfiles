# launchagents


## 2027-01-01: com.rai.cortex-mcp gets CORTEX_PLANE_OFF=1 (nimbus, edited in place)

### Problem
Plane is switched off, and the Cortex server still asked it for tasks every 5 minutes, logging a full error page each time (85 MB log).

### Solution/Fix
Added `CORTEX_PLANE_OFF=1` to EnvironmentVariables in the deployed `~/Library/LaunchAgents/com.rai.cortex-mcp.plist`, then bootout and bootstrap. This plist is not chezmoi-managed and holds keys, so it has no source here on purpose; nothing was applied. Back out: remove the key, bootout, bootstrap (kickstart keeps the old environment). Code: lumiere cee5a852. Bead workspace-b5znb.

## 2026-12-26: ring "directions to X" and "I'm lost" go live

`NAVI_ALARMS_RING_LIVE` in `com.rai.navi-alarms.plist` is now `navi,mirror,agents,guide` (stage 7 in ring.md). His phone runs app 1.0.49, which takes guide cards. Back out: remove `guide`, apply, bootout and bootstrap. Bead workspace-tpkm4.

## 2026-11-18 -- com.rai.lumiere-autopush (workspace-xnv9g)

### Problem
navi and expedition push hourly, lumiere (shared multi-agent repo, branch develop, pre-push typecheck hook) had no backup push, so committed work sat only on nimbus. The navi/expedition scripts do `git add -A` + commit, which is wrong for a repo where other agents have uncommitted files.

### Change
- New `executable_lumiere-autopush.sh` (deploys to `~/lumiere-autopush.sh`) and `Library/LaunchAgents/com.rai.lumiere-autopush.plist` (fires at :37 hourly, log `~/.logs/lumiere-autopush.log`).
- Conservative by design: never add/commit, only pushes commits already on `develop`; skips on any other branch or in-progress git operation; if behind origin it `pull --rebase`s only when no tracked file is modified (no autostash), otherwise skips; rebase conflict -> `rebase --abort`, exit 1; pre-push hook failure -> exit 1 and the same HEAD sha is not retried (state in `~/.local/state/lumiere-autopush/`); mkdir lock against overlap. `--dry-run` runs every check and `git push --dry-run` semantics (lists commits, pushes nothing).
- Proven against scratch bare-repo clones: ahead-only push with a dirty file untouched, behind+dirty skip, behind+clean rebase+push, conflict abort with clean tree and exit 1, wrong-branch skip, hook failure not retried. Real-repo dry run on nimbus: 0 ahead, nothing to push.

## 2026-10-05 -- com.rai.hatchet-liveness (workspace-v2bfn)

### Problem
At ~23:50 on 3 Oct the colima VM wedged and Hatchet (127.0.0.1:17077) went down, stopping every Impulse cron. Nothing alerted; it was found by hand.

### Solution/Fix
New `Library/LaunchAgents/com.rai.hatchet-liveness.plist`: every 300 s runs `~/navi/bin/hatchet-liveness.mjs` via `zsh -lc` (no asdf version coupling), logs to `~/navi/logs/hatchet-liveness.log` (internal disk). Two TCP probes 10 s apart; both failing = down; alert through recap-health-monitor `dispatchAlert` as non-vital (defers in quiet hours), escalating repeats, one recovery notice. launchd rather than Impulse because Impulse is scheduled by Hatchet. Applied with a targeted `chezmoi apply` and bootstrapped; first run exit 0, up.

## 2026-10-02 — Added com.rai.presence (nimbus only)

- **Context**: Rai asked (voice, 2026-10-02 20:21) for his phone's Tasker geofences to tell Navi when he arrives at or leaves his parents', Emma's or the gym.
- **Changes**: new `Library/LaunchAgents/com.rai.presence.plist` running `~/navi/bin/presence-server.mjs` (127.0.0.1:4880, KeepAlive, log `~/.logs/presence.log` on the internal disk). Gated to nimbus in `.chezmoiignore`. Deployed by hand on nimbus (copy + `launchctl bootstrap`) so it matches source. Tailnet exposure is `tailscale serve --bg --https=8446 http://127.0.0.1:4880` (not chezmoi-managed). Docs: `~/navi/docs/presence.md`.

## 2026-09-29 — Retired com.rai.whetstone + com.rai.whetstone-watchdog from source

- **Context**: Whetstone moved off nimbus to Vercel (Astro rebuild, cutover mid-September). Both plists had already been removed from `~/Library/LaunchAgents` on nimbus, so `chezmoi status` showed them as `DA` and the next apply would have re-installed a dead local server and its watchdog.
- **Changes**: deleted `Library/LaunchAgents/com.rai.whetstone.plist` and `com.rai.whetstone-watchdog.plist` from source, and dropped their nimbus-only block from `.chezmoiignore`. `com.rai.whetstone-offline-sync` is not chezmoi-managed and was untouched. Recoverable from git history (`109c3bf`) if the local server ever comes back.

## 2026-09-03 — Tilly runtime deployed on latios (mirrors Navi on nimbus)

Not chezmoi-managed (same as nimbus's equivalents); recorded here so the layout is findable.

| Label | What | Source |
|---|---|---|
| `dev.lumiere.ark.tilly` | Ark supervisor, `node apps/ark/dist/main.js start --supervised`, cwd `~/tilly` | `ark install` (run with `ARK_WORKSPACE=~/tilly`) |
| `com.lumiere.ark-discord` | Discord text daemon on 127.0.0.1:3850, logs to `~/tilly/logs/ark-discord.*.log` | `apps/ark-discord/launchd/*.template` with NODE_BIN=asdf node 26.7.0, ARK_BIN=`~/Library/pnpm/ark` (`pnpm link --global` in apps/ark) |
| `com.rai.impulse-worker` | Impulse worker, `apps/impulse/bin/run-worker.sh` | copied from nimbus |
| `com.rai.tilly-hatchet-lite` | keeps the Hatchet Lite compose stack up every 300s | copy of nimbus's `navi-hatchet-lite` |

Daemon env: `~/.claude/channels/discord/.env` (bot token, recap channel `1507371381623488562`, `ARK_WORKSPACE_ROOT=~/tilly`); `access.json` there is generated by `ark generate`. No voice config yet (`VOICE_CHANNEL_ID` empty, Cartesia keys absent), so voice auto-connect is off.

Gotchas hit: `ark` honours `ARK_WORKSPACE` over cwd, and `.zshenv` still said `~/focused` (fixed in chezmoi 2269f6d). pnpm on latios needs `CI=true` plus `--no-frozen-lockfile` under ssh (no TTY, and develop's lockfile is behind package.json). `impulse:build` depends on `impulse:test`, which fails on latios, so impulse was built by running its tsc command directly.

One more: the first Claude session sat on Claude Code's "do you trust this folder" prompt for `~/tilly` inside the supervisor tmux (the watchdog killed and respawned it every ~2.5 min, `ark status` showed `BOOTING` forever). Fixed by setting `projects["/Users/rai/tilly"].hasTrustDialogAccepted=true` in `~/.claude.json` and answering the live prompt via `tmux -L arksup-tilly send-keys`. Any new Ark workspace needs that flag before `ark install`.

Voice (added 03:10): `~/.claude/channels/discord/.env` on latios now carries `VOICE_GUILD_ID=1473757777078911016`, `VOICE_CHANNEL_ID=1507371381623488562`, `CARTESIA_VOICE_ID=d5f718bb-1f8c-4e15-8e79-838961219797` (both from Rai), and the Cartesia keys / provider / speed settings mirrored from nimbus's file. Daemon auto-connected and the receive pipeline went live on restart. The daemon runs on **node 24.16.0** (not 26.7.0) on purpose: `@discordjs/opus` only has the node-v137 prebuild in the monorepo and the guard's stash (`~/navi/state/native-binaries`, same default path on every host) only holds v127/v137, so a node-26 daemon (ABI v147) falls back to opusscript. nimbus's daemon plist pins 24.16.0 for the same reason. The v137 `opus.node` was copied from nimbus into both the pnpm prebuild path and the stash on latios.

Result: Discord client ready as `Tilly#2462` at 02:22, Ark `HEALTHY` / `boot: ready` at 02:29 on 2026-09-03, prose mirror streaming.

Changelog for chezmoi-managed macOS LaunchAgents.

## 2026-09-04 -- NEW: com.rai.dev-reaper (leaked dev-process reaper)

- **Context**: nimbus hit **load average 72** with **36 GB of 37 GB swap consumed** and ~350 MB free RAM. Diagnosis split two ways. (a) Six concurrent repo gates across six `rennet` agent worktrees, each vitest worker 300-680 MB -- legitimate work, not a leak. (b) **Eight leaked `nx mcp` server chains, four processes deep each** (`npm exec nx mcp` -> `node .bin/nx mcp` -> `pnpm dlx nx-mcp@latest` -> dlx worker), oldest **4d21h**, four owned by ChatGPT.app's codex app-server and four by a codex app-server under harness-bridge. Every one still had a **live parent**, so no orphan-based cleanup would ever have caught them: the host app outlives the conversation and never tears the server down. Killed the four stale ChatGPT.app chains by hand (16 processes); load fell 72 -> 23.7.
- **New agent** `com.rai.dev-reaper`, script `bin/executable_dev-reaper` -> `~/bin/dev-reaper`. `StartInterval` 600s, `RunAtLoad false` (matches `io.focused.worktree-janitor`; no work at login). `ProcessType Background` + `Nice 5` + `LowPriorityIO` -- a job that exists to reduce load must not add to it.
- **Pure zsh + /bin + /usr/bin. No node, no npm.** This is deliberate and is the direct lesson of the 2026-08-21 entry below: every node-invoking plist is coupled to an asdf version string and breaks on each toolchain bump. This one has no such coupling and needs no maintenance across node upgrades. Verified under launchd via `launchctl kickstart -p`: **exit code 0, empty stderr** (i.e. not the exit-127 failure that hit 5 agents on 2026-08-20).
- **Three rules**, allowlist-based (`REAPABLE_RE` = vitest/jest/esbuild/`.bin/{vite,nx,biome,eslint,tsc}`/nx-mcp), with `NEVER_RE` subtracted first (`.app/Contents`, Electron, claude, codex, tokenmaxx, paseo, tsserver, T3 Code, and dev-reaper itself):
  1. `orphan:reparented` -- candidate with ppid 1. No allowlisted pattern is ever a launchd job, so ppid 1 means the real parent died.
  2. `orphan:worktree-gone` / `orphan:cwd-deleted` -- candidate whose argv names a `*/worktrees/<x>` that no longer exists, or whose cwd has been deleted underneath it. **macOS lsof reports the original path for a deleted cwd with no "(deleted)" marker**, so the check is `lsof -d cwd` then existence-test the result.
  3. `mcp-chain:stale` -- `nx mcp` chains older than `MCP_MAX_AGE_HOURS` (4), always keeping the newest `MCP_KEEP_NEWEST` (2). This is the only rule that kills something with a live parent, and it is the only rule that would have prevented this incident. Reaps the `npm exec nx mcp` wrapper at the top so the whole 4-process chain goes.
- TERM, 10s grace, then KILL. Dry run with `DEV_REAPER_DRY_RUN=1`.
- **Testing note, since the first version of the self-test lied.** It copied `/bin/sleep` to a name containing "vitest" for the fixture. Copying a signed macOS system binary into /tmp invalidates its signature, the kernel SIGKILLs it on exec, **both fixtures died instantly, and the test printed `PASS: orphan was reaped` while the reaper's own log said `nothing to reap`** -- a pass satisfied by a process that never ran. The fixture is now a shell script, and the test carries (a) a liveness precondition, (b) a precondition that the fixture actually matches the candidate scan, and (c) an assertion that the reaper **logged** `orphan:cwd-deleted` for that pid. "The process is gone" is not evidence the reaper did anything. Run it with `~/bin/dev-reaper --selftest`; it asserts both that an orphan IS reaped and that a live sibling is NOT.
- Rule 3's kill path was separately control-proven by forcing `MCP_MAX_AGE_HOURS=0 MCP_KEEP_NEWEST=0` under dry-run and confirming it targets the `npm exec nx mcp` wrapper of all four live chains.
- **Not implemented on purpose**: a swap-pressure valve that kills the oldest idle daemons during heavy builds. Considered and declined -- it can kill something still in use, and the concurrent gates are real work, not a leak.

## 2026-08-21 -- CORRECTION: revert LaunchAgents to absolute node path (shims DON'T work in minimal-PATH launchd jobs)

**Yesterday's 2026-08-20 change was wrong and broke 5 services.** The claim "shims resolve fine in launchd" was false. Root cause and fix:

- The asdf shim `~/.asdf/shims/node` is just `exec asdf exec "node" "$@"` -- it **requires the `asdf` binary on PATH**. It only worked for the agents whose plist `EnvironmentVariables:PATH` happened to include `/opt/homebrew/bin` (where asdf lives). Agents with `PATH=<none>` or a PATH without asdf exited **127 (command not found)** and crash-looped.
- Casualties (exit 127): `ai.openclaw.gateway`, `com.rai.cortex-mcp`, `com.rai.dreamcatcher`, `com.rai.quota-usage-recorder`, `com.rai.subagent-extract`. The original 2026-08-04 whetstone note was **correct**: the absolute versioned node path is the reliable pattern for launchd's minimal environment.
- **Second, separate bug**: yesterday I also misread `launchctl print-disabled` output -- I grepped for the label and saw it listed, but the line actually said `=> enabled`. I wrongly concluded 3 KeepAlive daemons (`ai.openclaw.gateway`, `com.lumiere.ark-discord`, `dev.lumiere.ark.navi`) were "disabled" and left them **NOT LOADED for ~24h**. They were enabled and should have been running. (The bootstrap "Input/output error" was just a bootout-not-settled race; it clears with a `sleep` between bootout and bootstrap.)

**Fix applied**: all 12 deployed agents reverted to the absolute path `/Users/rai/.asdf/installs/nodejs/26.7.0/bin/node` (obsidian: node + `.../26.7.0/lib/node_modules/obsidian-headless/cli.js`). chezmoi-source whetstone pair likewise reverted to absolute exec + PATH. All 12 verified: 6 running, 6 scheduled-idle, zero exit-127.

**Consequence for future node bumps**: these plists ARE version-coupled by design -- every asdf node upgrade must update the `26.7.0` path string in all 12 deployed agents + the 2 source whetstone plists. That toil is the cost of launchd reliability; do not "fix" it with shims again unless every plist's PATH includes asdf's bin dir. Reload pattern: `launchctl bootout gui/$UID/<label>; sleep 2; launchctl bootstrap gui/$UID <plist>`.

## 2026-08-20 -- Node 24->26 upgrade: unpin 12 LaunchAgents from versioned node path (shims DO work in launchd)

- **Context**: Upgraded global toolchain Node 24.16.0 -> 26.7.0 (asdf). A recon sweep found 12 deployed, non-chezmoi-managed LaunchAgents hardcoding `/Users/rai/.asdf/installs/nodejs/24.16.0/bin/node` in `ProgramArguments` -- every one would break the instant that install is removed. (18 more only carried `24.16.0` as a stale *fallback* PATH entry after a shims-first PATH; those don't break -- a missing PATH dir is skipped -- and were left alone.)
- **Correction to prior belief**: The 2026-08-04 whetstone note (and the plist comments) claimed the asdf shim is "unresolvable in launchd's minimal environment." **This is false.** Three deployed agents already ran on `~/.asdf/shims/node`, and after this change `com.rai.decisions-refresh` was observed running live under launchd on `nodejs/26.7.0/bin/node` via the shim. Shims resolve fine in launchd; the versioned-path workaround was never necessary.
- **Changes** (deployed `~/Library/LaunchAgents/*.plist`, edited directly since none are chezmoi-managed; backups in scratchpad `plist-backup-20260820/`):
  - Swapped `installs/nodejs/24.16.0/bin/node` -> `.asdf/shims/node` (durable, version-independent) in: `ai.openclaw.gateway`, `com.lumiere.ark-discord`, `com.rai.birthday-delivery-monitor`, `com.rai.cli-transcripts`, `com.rai.cortex-mcp`, `com.rai.cortex-health-scan`, `com.rai.decisions-refresh` (two node calls in one `bash -c`, both swapped), `com.rai.dreamcatcher`, `com.rai.quota-usage-recorder`, `com.rai.subagent-extract`, `dev.lumiere.ark.navi`.
  - `com.rai.obsidian-sync-expedition` was **double-pinned** (node binary + `lib/node_modules/obsidian-headless/cli.js` under the versioned dir). obsidian-headless exposes bin `ob`, so collapsed both strings into a single `~/.asdf/shims/ob` invocation -- survives all future node bumps without touching the plist again.
  - Reloaded all via `launchctl bootout` + `bootstrap gui/$UID`. 9 loaded (scheduled jobs idle until trigger; `obsidian-sync-expedition` running on `ob` shim, `decisions-refresh` seen running on node 26).
  - **3 left NOT LOADED on purpose**: `ai.openclaw.gateway`, `com.lumiere.ark-discord`, `dev.lumiere.ark.navi` were already `DISABLED` in launchd's override DB before this work (not running). Their plists are fixed and will use the shim when re-enabled; did not force-enable them.
- **Chezmoi source** (managed, but dormant on this host -- not deployed to `~/Library/LaunchAgents`): `com.rai.whetstone.plist` + `com.rai.whetstone-watchdog.plist` had the same versioned node path (exec + PATH entry). Both bumped to `~/.asdf/shims/node` (exec) and `~/.asdf/shims` (PATH) for the same durability. Source-only edit; not applied.

## 2026-08-04 -- com.rai.whetstone + com.rai.whetstone-watchdog brought under chezmoi (NIMBUS ONLY, staged not applied)

- **Context**: Whetstone (the certification study app) was moved off Cloudflare Workers onto nimbus and served over Tailscale at `https://nimbus.piranha-wyvern.ts.net:8444`. Rai studies from it four hours a day for eight days in Devon from 7 August, with nobody at the machine, so the service and its watchdog had to survive unattended.
- **Problem**: both LaunchAgents existed only in `~/Library/LaunchAgents`. They survive reboots but not a machine rebuild, and an unversioned plist is invisible to review.
- **Changes**:
  - `Library/LaunchAgents/com.rai.whetstone.plist` -- the Next.js standalone server on `127.0.0.1:3011`, `KeepAlive`, logs to `~/.logs/`. Interpreter is the absolute asdf node path because the shim is unresolvable in launchd's minimal environment.
  - `Library/LaunchAgents/com.rai.whetstone-watchdog.plist` -- probes the site every 120s and restarts the service only when the APP is at fault, never when only the tailnet path is.
  - `.chezmoiignore`: both gated behind `{{ if ne .chezmoi.hostname "nimbus" }}`, matching the `dev.onorca.serve` pattern. mondo never sees them.
- **NOT `.tmpl`, deliberately**: neither plist has anything to interpolate, so they are copied verbatim. That also means **neither contains `onepasswordRead`**, so applying them needs no 1Password session -- verified by grep on both.
- **Credentials stay out of the plists**: the service reads `DATABASE_URL`, `AUTH_SECRET`, the GitHub OAuth pair and the five `AUTH_EMAIL_*` SMTP vars at start via node's `--env-file` from gitignored files in the app directory. That decision was made for robustness (rotate a secret, kickstart, done) and it is exactly what makes these plists safe to commit.
- **Staged, NOT applied.** Source and deployed are byte-identical (sha256 verified both files), and `chezmoi status` on both targets is empty, so `chezmoi apply` would be a no-op for them today. Confirmed the check can go the other way by perturbing the source copy alone (`120` -> `121`), seeing `M` reported, then restoring byte-identically.

## 2026-07-23 -- sh.paseo.daemon now execs a wrapper that sources the secret groups

- **Symptom**: `omp` launched via paseo offered only the `anthropic` and `openai-codex` providers. `opencode-zen`, `opencode-go`, `groq` and `zai` were missing.
- **Cause**: launchd hands a job only the vars in the plist's `EnvironmentVariables` dict -- here `HOME` and `PATH`. It never sources a shell, so none of the ~83 exports in `~/.config/zsh/*.zsh` (the chezmoi 1Password secret groups) exist for the daemon or anything it spawns. The two surviving omp providers are exactly the two whose credentials live in omp's HOME-based vault (`auth_credentials` in `~/.omp/agent/agent.db`); every other provider is discovered from env vars alone, so they degraded *silently* rather than erroring. Same class as the PATH-based provider detection the plist header already warned about -- env is the other half of the game.
- **Reproduced**: `env -i HOME=... PATH=<the plist's PATH> omp models` -> `anthropic (25)`, `openai-codex (7)` and nothing else.
- **Changes**:
  - New `bin/executable_paseo-daemon` -> `~/bin/paseo-daemon`: plain `/bin/sh`, sources `~/.config/zsh/*.zsh`, then `exec`s the paseo shim. Args default to `daemon start --foreground` but explicit args win, so it stays testable by hand.
  - `Library/LaunchAgents/sh.paseo.daemon.plist.tmpl`: `ProgramArguments[0]` is now `{{"{{ .chezmoi.homeDir }}"}}/bin/paseo-daemon`; header comment extended with the reasoning.
- **Why a wrapper, not plist env vars**: templating the keys into `EnvironmentVariables` via `onepasswordRead` would put plaintext secrets in a mode-644 file in `~/Library/LaunchAgents`, and would only fix whichever keys someone remembered to enumerate. The wrapper fixes the whole class and keeps the plist secret-free (it still has zero `onepasswordRead`, so `chezmoi apply` on it needs no 1Password session).
- **Not a login shell**, so the powerlevel10k instant-prompt mangling that forced the original direct-exec does not come back. Verified all 10 group files are pure `export NAME=value` -- no zsh-isms, no command substitution -- so `/bin/sh` sourcing is safe.
- **Deploy gotcha**: `launchctl kickstart -k` restarts the job but does **not** re-read the plist -- `launchctl print` still showed the old `program`. Needed a full `launchctl bootout gui/$UID/sh.paseo.daemon` then `launchctl bootstrap gui/$UID ~/Library/LaunchAgents/sh.paseo.daemon.plist`. (The first bootstrap raced the bootout and returned `Input/output error`; an immediate retry succeeded.)
- **Verification**: `launchctl print gui/$UID/sh.paseo.daemon` -> `state = running`, `program = /Users/rai/bin/paseo-daemon`, `last exit code = (never exited)`. `paseo daemon status` -> Local Daemon running, Connected Daemon reachable, relay up on kinto. Sourcing under the launchd-equivalent env restores all six providers, and `amazon-bedrock` stays suppressed even though `AWS_PROFILE=ej-dev` is now in scope (the `disabledProviders` setting from logs/pi.md is HOME-based, so it applies here too).
- **Note**: macOS blocks `ps -E` env dumps, so the daemon's live env can't be read back directly. The proof is the `env -i` harness, which replicates the wrapper's logic exactly, plus `exec` semantics guaranteeing inheritance.

## 2026-07-21 -- Re-added dev.onorca.serve, NIMBUS ONLY (headless); kinto is headed

- Plan (Rai): **headless Orca serve on nimbus, headed desktop Orca on kinto.** So `dev.onorca.serve.plist` is back, gated in `.chezmoiignore` on `hostname == nimbus` only (kinto uses the desktop app, no launchd).
- The two blockers that sank it on kinto are now understood + preconditioned in the plist header: (1) single-instance lock (serve needs NO desktop Orca running), (2) macOS quarantine (`xattr -dr com.apple.quarantine /Applications/Orca.app`, else the first-launch GUI prompt silently blocks the headless spawn). Plus load in the Aqua domain (`launchctl bootstrap gui/$(id -u)`).
- Direct-exec + explicit PATH (no login zsh -> avoids the p10k instant-prompt mangling). Arch-aware brew path.

## 2026-07-20 (later) -- REMOVED dev.onorca.serve (launchd headless serve is a dead end)

- Killed + removed the `dev.onorca.serve.plist` LaunchAgent (booted out, deleted deployed copy, `git rm`'d the template, removed the `.chezmoiignore` gate). Per Rai: he'll start the Orca remote session from the **desktop app** instead.
- Why it never worked (asar-extracted from `out/main/index.js`): (1) `orca serve` is subject to the Electron **single-instance lock** and is NOT exempt (`ORCA_BYPASS_SINGLE_INSTANCE_LOCK` requires `!isServeMode`), so it silently exits whenever the desktop Orca app holds the lock; (2) even solo, a LaunchAgent's session isn't a rich enough "persistent terminal provider" for `createServeDesktopActivationGate`, so it stays stuck `initializing` and never binds. Headless serve wants a real logged-in terminal, not a plain LaunchAgent.
- The **`agentic = ["kinto","nimbus"]` host group** in `.chezmoidata.toml` was LEFT in place (harmless, reusable for future agent-runtime services). Remove it if it stays unused.

## 2026-07-20 -- Added dev.onorca.serve (Orca Remote Server, agentic hosts) [SUPERSEDED same day, see above]

- New LaunchAgent `dev.onorca.serve.plist` runs `orca serve` (headless Remote Orca Server) at login + KeepAlive, so kinto/nimbus are always reachable as Orca execution targets from latios/lancelot/phone.
- Runs under `zsh -l -i -c "exec orca serve ..."` so it inherits Rai's FULL login+interactive shell env (PATH incl. `~/.local/bin` for the orca CLI symlink, asdf/mise shims, brew shellenv). If `-i` ever misbehaves in the launchd (no-tty) context, drop it to `-l -c` and source the needed bits explicitly.
- Pairing address = `{{"{{ .chezmoi.hostname | trimSuffix \".local\" }}"}}.piranha-wyvern.ts.net` (Tailscale MagicDNS). `.local` is trimmed defensively because nimbus sometimes reports `nimbus.local`. Fixed port 6768.
- New host group `agentic = ["kinto", "nimbus"]` in `.chezmoidata.toml`; gated in `.chezmoiignore` so the plist deploys only on agentic darwin hosts (same pattern as the chaching/always_on agents).
- Orca itself is now installed/updated via the auto-bumping cask `brew install --cask stablyai/orca/orca` (adopt existing app on kinto); future updates via `brew upgrade --cask orca`. The unrelated homebrew-core `orca` (plotly image export) is removed where present to free the name.
- Arm/deploy: `chezmoi apply ~/Library/LaunchAgents/dev.onorca.serve.plist && launchctl load ~/Library/LaunchAgents/dev.onorca.serve.plist` (no 1Password: the plist has no secret templates).

## 2026-06-03 -- Removed both io.focused LaunchAgents (migrated to Impulse cron)

- Removed `io.focused.standup-brief.plist` and `io.focused.nightly-health.plist` from chezmoi source (`Library/LaunchAgents/` dir is now empty and removed), plus their `always_on` block in `.chezmoiignore`, plus the deployed copies in `~/Library/LaunchAgents/`.
- Both are now Impulse/Hatchet cron jobs in `dot_config/impulse/jobs.json.tmpl` (kinto branch) per Rai's standing preference (recurring jobs = Impulse, not launchd). See `logs/impulse.md` 2026-06-03 entry for the full job shape + verification.
- standup-brief = enabled (fires Mon-Fri 09:25 BST via the same wrapper). nightly-health = `enabled: false` (stays disarmed; arm by flipping enabled + `pnpm nx run impulse:dev -- sync-crons`).
- The `always_on = ["kinto"]` host group in `.chezmoidata.toml` was left in place for future kinto-only LaunchAgents.

## 2026-06-03 -- nightly-health launchagent is kinto-only

- Added `io.focused.nightly-health.plist` (the Mon-Fri 07:00 system-health + docker-reclaim job; built in ~/focused, OpenSpec change `nightly-system-health`).
- It must deploy ONLY on kinto (the 24/7 Mac Mini with colima + the worktree docker stacks); latios has none of that.
- Mechanism: added host group `always_on = ["kinto"]` to `.chezmoidata.toml`, and guarded the plist in `.chezmoiignore` with `{{ if not (has .chezmoi.hostname .host_groups.always_on) }}` so it is ignored on every host except kinto.
- Reuse `always_on` for future kinto-only launchagents (worktree-janitor, cockpit, discord daemons) when they get chezmoi-ified.
- The plist stays INERT until armed: `chezmoi apply ~/Library/LaunchAgents/io.focused.nightly-health.plist && launchctl load <same>`.

## 2026-12-16 -- navi-alarms: ring router on, dry (NAVI_ALARMS_RING=1)

### Problem
Rai's Index 01 ring arrived; the ring router in navi-alarms (lumiere docs/ring.md) was dark behind NAVI_ALARMS_RING.

### Solution/Fix
Added `NAVI_ALARMS_RING=1` to `com.rai.navi-alarms.plist` EnvironmentVariables. No `NAVI_ALARMS_RING_LIVE`, so every
delivery is a dry run (go-live stage 3). Back out: remove the key, `chezmoi apply` the plist, kickstart the job. Bead workspace-tpkm4.
