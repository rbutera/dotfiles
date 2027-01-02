## 2027-01-02 -- ten more jobs to the in-process scheduler (bead workspace-cwx69)

### Problem
42 enabled jobs were still run by Hatchet, which is being retired batch by batch.

### Fix
Added to `inprocessJobs`: `due-bead-whisper`, `ark-hop-fence-watch`, `agents-nightly-renew`, `obsidian-latios-check`, `todoist-stale-review`, `dream-sources-seed` and the four weekly chronicler jobs. 64 ids listed, 63 enabled. Why the rest of batch B stayed: vault note "Impulse In-Process Scheduler", section "2 Jan 2027". Undo: take these ten off the end of the list, apply `~/.config/impulse/config.json`, restart `com.rai.impulse-worker`.

## 2026-12-29 -- fluxer-prune job (bead workspace-nxlgp)

### Problem
The Fluxer app downloads up to eight versions a day (about 300 MB each) and only cleans up when it restarts. On 29 Dec that helped take the boot disk to 9.2 GB free.

### Fix
Added job `fluxer-prune` (cron `22 3,15 * * *`, Europe/London, node script `~/navi/bin/fluxer-prune.mjs --apply`). It keeps every version named in the app's state.json (the keys of `shell_ranges` do not count), the one the running app loaded, and anything younger than 2 hours. Anything unexpected deletes nothing and exits 2. Log: `~/Library/Logs/fluxer-prune.log`. Tests: `~/navi/bin/fluxer-prune.test.mjs`.

## 2026-12-31 -- tokenmaxx-health-guard switched off

### Problem
Both tokenmaxx logins on nimbus (and all three on latios) are dead, and plain `claude -p` hung on port 8459. All agents have been on nocap since 27 Dec.

### Solution/Fix
`~/.claude/settings.json` on nimbus and latios now points at nocap (`ANTHROPIC_BASE_URL` port 8469 and `_CLAUDE_CODE_ASSUME_FIRST_PARTY_BASE_URL=1`; both keys are machine-local, the modify script keeps them). Backup beside it: `settings.json.before-nocap-20261231`. Job disabled in `jobs.json.tmpl`. Bead workspace-hytxa.

## 2026-11-20 -- action-mail-watch job (bead workspace-z62pw)

### Problem
Fri 20 Nov: Tesco emailed at 07:36 that the 9-10 grocery order's payment had failed (fix by 9AM). The Auto/Receipts archive filter archived it, the 05:15 morning brief had already run, and nothing read his mail again before the deadline; Rai found it himself at 08:53.

### Fix
Added job `action-mail-watch` (cron `*/15 6-21 * * *`, Europe/London, timeout 300, node script `~/navi/bin/action-mail-watch.mjs`). It searches `in:anywhere` (so archived Auto/* mail counts) over the time since its last good check, matches subject + snippet against action-needed shapes, and whispers Navi's live session one line per new hit with any deadline. Could-not-check whispers loudly and exits 2. Tests: `~/navi/bin/action-mail-watch.test.mjs`. Applied with `chezmoi apply ~/.config/impulse/jobs.json`, then `sync-crons --prune`. Note: `~/expedition/Action Needed Mail Watch.md`.

## 2026-12-28 -- bztransmit-restart threshold 8192 to 10240 MB

### Problem
The guard ended a backup pass at 10:17 after 4 h 38, at 8,412 MB. No backup had finished since 24 Dec. Passes that finish stay under 6.5 GB; this one had four days of changes to work through.

### Solution/Fix
Threshold 10240 in payload.args and inputs.args, just above nimbus-diskguard's pause line (10000 MB for now). Put both back after a finished pass (bead workspace-wstz6).

## 2026-11-18 -- stewardship-emit job (portfolio-pulse + mission-board-staleness)

### Problem
The expedition dashboard stewardship panel reads `state/portfolio-pulse/latest.json` and `state/mission-board-staleness/latest.json` (plus schedule.json for each), but only cortex-health ever wrote its files. Both rows were stuck on "not yet run" (bead workspace-tt6w).

### Fix
Added job `stewardship-emit` (cron `0 7 * * 1`, Europe/London, node script `~/navi/bin/stewardship-emit.mjs`). It writes both latest.json and schedule.json atomically from counts over PORTFOLIO.md and the mtimes of PORTFOLIO.md/MISSION.md. Tests: `~/navi/bin/stewardship-emit.test.mjs`. Rendered template checked: valid JSON, 92 jobs.

## 2026-11-18 -- bead-triage-weekly moved from ark whisper to ark-spawn

### Problem
The job ran `ark whisper` into Navi's main session, so a renew of that session killed the triage and its Tatls. Rai (voice, 18 Nov 16:03) wants recurring work independent of Navi's session.

### Fix
`bead-triage-weekly` is now `target.kind: ark-spawn`, agent `tatl`, cwd `~/navi`, model sonnet, maxTurns 200 (`ark run tatl -- --model sonnet --max-turns 200 <prompt>`). The prompt tells the spawned session to follow skills/bead-triage/SKILL.md, dispatch subagents in the foreground, write summary.md plus one letter pointer line, and message no one. Cron `30 4 * * 0` Europe/London unchanged.

## 2026-11-11 -- Hermione's Impulse config renamed to Summer (Malfoy)

### Problem
Rai renamed the latios culture agent from Hermione to Summer (Discord 15:41, 11 Nov). A separate, new Hermione agent comes later, so the old `impulse-agents/hermione` path and the `hermione` Hatchet namespace had to be freed.

### Change
`dot_config/impulse-agents/hermione` was moved to `summer` and caught up with the live latios files: agentId and namespace `summer`, workspace `/Users/rai/summer`, job ids `summer-weekly-digest` and `summer-digest-catchup`, and prompts saying "You are Summer". The `.chezmoiignore` latios-only entry now names `summer`. On latios, the two old crons were pruned from the `hermione` namespace (`sync-crons --prune` against an emptied jobs.json) and synced under `summer`. The old live dir is kept as `~/.config/impulse-agents/hermione.retired-20261111`. The .env (Hatchet creds) stays host-local. Not applied here: latios already matches.

## 2026-10-11 -- latios jobs.json: template caught up with live; quota-scrape disabled (Tilly)

### Problem
The latios `quota-scrape` job (CamoFox scraper) failed every five minutes with `missing_cookies_file` (`~/.camofox/cookies` does not exist on latios; about 23.5k failures in the worker log since early September). Nothing reads its output: the quota sensor's live source is tokenmaxx. The freshness watchdog still guarded the file and sent Rai a stale-quota Discord alert every six hours (141 sent). Separately, the live latios `~/.config/impulse/jobs.json` had drifted from this template (outreach-daily and tailor-draft paused with tailor-draft moved to `tailor-gate.sh`, daily-blog at 19:30 with the publish step, navi-shift-handover live-only), so a `chezmoi apply` would have silently re-enabled the paused job-hunt jobs.

### Change
The latios branch of `dot_config/impulse/jobs.json.tmpl` was regenerated from the live file (`/Users/rai` back to `{{ .chezmoi.homeDir }}`, the todoist-hygiene comment kept), then `quota-scrape` set `enabled: false` with a `disabledReason`. Render-checked: the rendered file equals the live file job for job except quota-scrape. Applied with `chezmoi apply --force ~/.config/impulse/jobs.json` (force because the target had been hand-edited; content verified first). `sync-crons --prune` run by hand. The watchdog fix is lumiere #155 (stands down when tokenmaxx is the live source).

# Impulse XDG Config — Chezmoi Management Log

## 2026-10-08 -- disable nimbus quota-scrape CamoFox shadow (workspace-997st)

### Problem
The nimbus `quota-scrape` job (a CamoFox shadow since 2026-07-29; the canonical file is written by `quota-scrape-oauth`) failed every run on 7 Oct (286 FAILED in Hatchet) with `account_session_invalid`: the claude.ai cookies at `~/.camofox/cookies/claude.txt` have expired. Failed runs left scraper `node` processes alive for hours (two found at 5h55m and 7h40m). Nothing reads its output (`subscription-usage-camoufox.json`).

### Change
`enabled: false` plus a `disabledReason` on the nimbus shadow entry in `dot_config/impulse/jobs.json.tmpl`; the latios entry is untouched. Applied, then `impulse sync-crons --prune` removed the `navi/quota-scrape` cron (and stale crons for `chatgpt-invoice-monthly` base name and `narrate-daily`/`narrate-weekly`, all already disabled or replaced by variants). All 36 enabled cron jobs were checked as registered afterwards. Orphan processes killed. Re-enable once Rai re-auths the CamoFox cookies.

## 2026-10-05 -- bztransmit-restart nightly cron (nimbus, workspace-v2bfn)

### Problem
The 2026-10-03 04:15 kernel panic (watchdogd missed check-ins for 91 s) happened with four Backblaze bztransmit processes holding 21.7 GB of footprint on a 16 GB machine; the compressor was at 100% of its segment limit with low swap. bztransmit regrows: 5.66 GB on 4 Oct, 9.6 GB across two processes at 01:34 on 5 Oct.

### Solution/Fix
Added the `bztransmit-restart` job (nimbus branch, after `claude-transcript-archive`): `30 3 * * *` Europe/London, runs `~/navi/bin/bztransmit-restart.mjs --threshold-mb 4096`, which sums footprint via `sudo -n footprint` and TERMs every bztransmit (KILL after 15 s) when the total is over 4 GB; bzserv respawns it, so backup continues. Unreadable footprint exits 2 (could-not-check). Log: `~/.logs/bztransmit-restart.log`. Applied with `chezmoi apply ~/.config/impulse/jobs.json` (no 1Password needed), `sync-crons` run by hand: Hatchet `WorkflowTriggerCronRef` shows `navi/bztransmit-restart | 30 2 * * *` (UTC). First manual live run 01:34 restarted 9,580 MB.

## 2026-10-03 -- perch-quota-order cron (nimbus, dry-run)

### Problem
Perch agents and Navi share three Claude Max accounts behind tokenmaxx, and Navi switches the active account by hand (quota-steward skill). Wren wants a daemon that decides the ordering (soonest weekly reset first, skip 5h >= 85% or weekly >= 75%, never touch the reset credit) so its decisions can be compared with Navi's real switches before anything goes live.

### Solution/Fix
Added the Impulse cron `perch-quota-order` to `dot_config/impulse/jobs.json.tmpl` (nimbus branch, after `perch-tripwires`): `*/5 * * * *` Europe/London, `/usr/bin/python3 .../orch/foreman/quota/quota-order.py`, timeout 90, enabled. The script is DRY-RUN only (no switch code path), logs one JSON line per run to `~/.logs/perch-quota-order/decisions.log` (internal disk) including tokenmaxx's real activeAccountId. Impulse, not launchd, per the nimbus house rule. No onepasswordRead in the file, so `chezmoi apply ~/.config/impulse/jobs.json` ran without a 1Password session. Template render-checked (49 jobs, valid JSON). Registration in Hatchet needs `impulse sync-crons` (the worker runs it on start); worker restart left to Wren.

## 2026-09-14 -- Todoist triage jobs ENABLED (Rai: "just go", 08:50)

Rai gave the go by voice at 08:50. Flipped all four nimbus `todoist-*` jobs to
`enabled: true` in `dot_config/impulse/jobs.json.tmpl`, disabled Tilly's
`todoist-hygiene` (latios branch) to `enabled: false` with a dated Go-template
comment naming the decision, deployed jobs.json + prompts, and restarted the
worker (`launchctl kickstart -k gui/$(id -u)/com.rai.impulse-worker`; PID
53892 -> 29792).

- **Hard per-job day-one caps added to the helper** (`bin/todoist-triage.mjs`,
  `DEFAULT_JOB_CAPS` + `resolveCap`): gardener 8, overdue-spread 5,
  tomorrow-three 6, stale-review 40. The map is the CEILING; the env
  `TODOIST_TRIAGE_DAILY_CAP` can only LOWER a job, never raise it above its
  mapped value. Raising = editing the map (a reviewed code change). 24/24 tests,
  red-proofed (env-wins bug returns 40 for gardener; `resolveCap('todoist-gardener','40')===8` catches it).
- **`no-triage` label created in Todoist** via the API (id `2185069496`); label
  set is now waiting/quick/deep/errand/someday/no-triage.
- **First live run: the 1pm (13:00 London) gardener.** overdue-spread fires
  tomorrow 07:30, tomorrow-three tonight 20:00, stale-review Sun 18:00.

⚠️ **Cron-sync first-registration gotcha (cost me a step, worth knowing):**
`run-worker.sh` runs `main.ts sync-crons` (with `|| true`) BEFORE the worker
registers its Hatchet workflows. These are the FIRST sidecar-kind CRON jobs, so
the `impulse-claude-sidecar` workflow was not yet on the Hatchet server at
sync time; `syncCronForJob` threw `Workflow with name navi_impulse-claude-sidecar
not found` and aborted, so the four todoist crons did NOT register on the first
boot even though the loader saw them enabled. Fix: after the worker booted (and
registered the sidecar workflow), re-ran `main.ts sync-crons` once and all four
registered. Verified AT THE HATCHET LEVEL (`crons.list({workflow})`): exactly 4
sidecar crons, correct UTC exprs (gardener `0 8,12,16,20`, etc.). This is a
one-time bootstrap cost; the workflow persists server-side now. Follow-up
candidate: reorder run-worker.sh (register workflows, then sync-crons) so a new
workflow kind's first cron registers on the first boot.

⛔ **Still open:** Tilly's `todoist-hygiene` is STILL enabled and its worker is
ALIVE on latios (I confirmed via ssh). My template edit does not reach latios
without a push (no push here) and Rai wants that handoff via Tilly. So both
tidiers touch the same Todoist today. Rai to tell Tilly to disable it (or finish
wiping latios). Mine are capped/logged/conservative, so overlap = churn, not damage.


## 2026-09-14 -- Todoist ADHD triage jobs (four, nimbus, disabled at ship)

Rai's ask (voice, 08:17 London): Impulse jobs that keep his Todoist pruned,
tagged, scheduled and fleshed-out, tuned for ADHD, with a PDF report. Bead
`workspace-a2wlr`. Added four jobs to the NIMBUS branch of
`dot_config/impulse/jobs.json.tmpl`, all `enabled: false`:

- `todoist-gardener` -- `0 9,13,17,21 * * *`. Files, tags, sharpens vague
  titles into next actions, enriches bare links (title + one neutral line only).
- `todoist-overdue-spread` -- `30 7 * * *`. Spreads overdue across the coming
  days; never moves a hard-deadline task more than a day.
- `todoist-tomorrow-three` -- `0 20 * * *`. Tags three tasks `@tomorrow` (does
  NOT overwrite due dates).
- `todoist-stale-review` -- `0 18 * * 0`. Tags 30+-day-stale tasks `@review`
  and writes a digest.

All four are `target.kind: "sidecar"`, `model: "claude-opus-4-8"` (full id
pinned), `identity: "navi"` -- a bare `claude --print` worker, NOT `ark-spawn`,
so Navi's continuity is never loaded into a task-editing run (privacy + cost).
Model passed in both `target.model` and `inputs.model` (sidecar defaults to
sonnet otherwise). Prompts are self-contained files under
`dot_config/impulse/prompts/todoist-*.md`.

Every write goes through `~/navi/bin/todoist-triage.mjs` (the one tested, capped,
logged, reversible helper; no delete op). Guardrails: `no-triage` exemption
label, global Therapy Homework project exemption (id `6hW5784gcxcxQv5G`), per-job
daily cap (fail-closed), recurring-reschedule refusal, evidence-gated complete,
before/after JSONL log. Deployed jobs.json + prompts with `chezmoi apply` (these
paths have no 1Password dependency; no signin session was present, none needed).
Wiring proven with `impulse trigger --dry-run` per job. See
`~/expedition/Todoist Triage Jobs.md` and the report at
`~/life/docs/todoist-triage-report-2026-09-14.pdf`.

⚠️ Do NOT enable until Tilly's `todoist-hygiene` (latios, enabled, hourly) is
confirmed dead -- it writes the same account and would fight these.

## 2026-09-04 -- Disk headroom mechanism: two nimbus reclaim jobs

Rai's ask (2026-09-04): a long-term fix for nimbus's internal disk, not another
one-off purge. Added two jobs to `dot_config/impulse/jobs.json.tmpl`, NIMBUS
BRANCH ONLY:

- `disk-headroom-reclaim` -- weekly, Sunday 04:10 London, runs
  `node ~/navi/bin/disk-headroom.mjs` (gated reclaim of regenerable churn: dead
  agent worktrees, nx/npm caches, pnpm prune, brew, old Claude/asdf-node versions).
- `disk-headroom-measure` -- daily, 04:00 London, runs the same with `--dry-run`
  (measure only, keeps `~/navi/state/disk-headroom.json` fresh; does NOT advance
  the reclaim timestamp the guard watches).

Both also written into the DEPLOYED `~/.config/impulse/jobs.json` (chezmoi apply
needs a 1Password session that was absent), and registered in Hatchet via
`sync-crons` (navi/disk-headroom-reclaim 10 3 UTC Sun, navi/disk-headroom-measure
0 3 UTC daily). The recap-health-monitor `disk-reclaim-stale` guard alarms if the
last real reclaim is >8 days old. See bead workspace-n93ix and
`~/expedition/Nimbus Disk Headroom.md`.


## 2026-09-03 -- kinto block becomes latios (Florence -> Tilly)

See `logs/ark.md` 2026-09-03. Every `kinto` branch in `config.json`, `agents.json`,
`jobs.json` and `.env` now targets latios with agent id / namespace `tilly` and
workspace `~/tilly`. Focused-only jobs (jira-sync, standup-brief, nightly-health,
demo-env-refresh) deleted. Hatchet creds move to `op://Private/Hatchet Latios`.

## 2026-07-29 -- Quota producer cutover: OAuth usage endpoint replaces CamoFox as primary (nimbus only)

**Motivation:** bead `workspace-cdkdk`. The CamoFox quota scraper had read
`is_authenticated: false` / `windows: []` / `classification: terminal` for the whole
of 2026-07-29, so every autonomy gate that consults quota proceeded blind. Its chain
has four independent rot points: the CamoFox binary, `~/.camofox/cookies/claude.txt`
expiry, the claude.ai session, and the page shape. Rai found tokenmaxx and asked
whether its method was more resilient; the investigation found something better than
tokenmaxx's undocumented response headers, namely a first-party endpoint,
`GET https://api.anthropic.com/api/oauth/usage`, authenticated with the Claude Code
OAuth token from the macOS Keychain. Same organisation (confirmed via the
`anthropic-organization-id` response header matching the org id in the CamoFox URL),
same field names, so the existing parser and every downstream consumer are unchanged.

**Changed** in `dot_config/impulse/jobs.json.tmpl`, NIMBUS BRANCH ONLY:

- Added `quota-scrape-oauth`, running `libs/claude-quota-scraper/dist/oauth-cli.js`,
  every 5 minutes. It is now the PRIMARY: no `--output` override, so it writes the
  canonical `~/.local/state/impulse/subscription-usage.json` and appends to the
  canonical `scrape-events.jsonl`.
- `quota-scrape` (the CamoFox scraper) is demoted to a SHADOW. It keeps its job id
  and cron, and gains
  `--output=~/.local/state/impulse/subscription-usage-camoufox.json` and
  `--events=~/.local/state/impulse/scrape-events-camoufox.jsonl`.

kinto and the default branch are untouched and still run CamoFox as primary: the
OAuth reader is proven against this machine's keychain and nothing else, and Florence
has her own credentials.

**Why no job was renamed or removed:** adding or deleting a job id would need
`sync-crons --prune` to clear the stale Hatchet cron, and prune deletes any cron whose
job is absent from the DEPLOYED `jobs.json`. There is pre-existing drift there
(`wttj-pipeline-tick` is in the template and not deployed, because it shipped
deliberately unapplied on 2026-07-29 for want of a 1Password session), so a prune would
have deleted a cron that was not mine to touch. Expressing the cutover as an args
change on two jobs that already exist avoids the question entirely. Both ids stay
accurate: `quota-scrape` genuinely IS the CamoFox browser scrape, and the OAuth reader
is not scraping anything.

**Why the two producers get separate `--events` files:** the quota freshness watchdog
treats any recent terminal failure in the event tail as reason to alert the owner.
Leaving both on one file would let the permanently-failing CamoFox shadow raise an
alarm about a perfectly healthy primary. `--events` was added to both CLIs for this.

**Applied:** by hand to `~/.config/impulse/jobs.json`, because `op whoami` reports the
account is not signed in and `chezmoi apply` therefore cannot render the template. The
deployed file and the template carry the identical change and were diffed key by key
after editing, so a later `chezmoi apply` is a no-op for this file.

Then `tsx src/main.ts sync-crons` from `apps/impulse` (required: the cron's stored
input carries the args), and `launchctl kickstart -k gui/501/com.rai.impulse-worker`
so the worker picked up two source changes in `apps/impulse` that it had been running
without for 29 hours.

**Verified live, on the real schedule rather than by kickstart:**

- 20:20:00 the shadow job wrote real numbers to the shadow path while CamoFox wrote
  `windows: []` to the canonical path at 20:20:05, proving the scheduled invocation
  works before anything depended on it.
- 20:25:00 after the cutover, canonical `subscription-usage.json` read
  `source: oauth-usage-api`, `is_authenticated: true`, five_hour 3%, seven_day 60%.
- 20:25:06 CamoFox wrote `account_session_invalid` to the shadow path, still running,
  still not deleted.
- 20:25:35 the restarted worker's blackboard in Postgres read
  `quota.fiveHourPercent 3`, `quota.sevenDayPercent 60`, `quota.usedPercent 60`,
  `quota.level healthy`. Quota is measurable again for the first time that day.

**To revert:** in the nimbus branch of the template, give `quota-scrape` back its bare
`["<home>/dev/lumiere/libs/claude-quota-scraper/dist/cli.js"]` args and give
`quota-scrape-oauth` the `--output`/`--events` shadow overrides (or set it
`"enabled": false`), mirror into `~/.config/impulse/jobs.json`, run `sync-crons`, and
restart the worker. Nothing was deleted, so the old arrangement is a config edit away.

## 2026-07-29 -- Add wttj-pipeline-tick (WTTJ job-application pipeline, shipped disabled)

**Motivation:** bead `workspace-328pb`, child of `workspace-g179l`/`workspace-bgizk` (the WTTJ job-application pipeline, career-critical probation insurance). Four sibling beads had already shipped the pipeline, the phrasing library, the public sourcing adapter, and the Impulse-tick entrypoint itself (`dist/impulse-tick.js`, bead `workspace-s7aos`) — the only missing piece was scheduling it. Design doc: `~/dev/expedition/projects/career/wttj-pipeline-impulse-wiring-design-2026-07-18.md`.

**What changed in `dot_config/impulse/jobs.json.tmpl`:**
- Added one job, `wttj-pipeline-tick`, to the **nimbus** branch only (end of array, after `ark-discord-failed-audio-sweep`). Cron `0 */6 * * *` Europe/London (every 6h, the design doc's proposed default — Rai did not weigh in on cadence before this ticked, so the recommended default was used per the bead's own instruction). `maxConcurrent: 1`, `dedupe: skip-if-running`, `quotaAware: false` (this job gates its own quota internally; the flag is schema-required but unconsumed for `script`-kind targets — checked against `apps/impulse` source, not assumed), `timeout: 1800`.
- Target: `node ~/dev/lumiere/apps/wttj-pipeline/dist/impulse-tick.js` directly, no wrapper script (the entrypoint needs no local-secret loading, unlike `majora-gatekeeper.sh`). `inputs.cwd` set to the app directory — deliberately, so the entrypoint's own default state-dir resolution (`./state/wttj-pipeline` relative to cwd) lands on the exact absolute path `recap-health-monitor.mjs`'s existing WTTJ guard (`workspace-zn6mb`) already hardcodes. No `WTTJ_PIPELINE_STATE_DIR` override anywhere, by design.
- **`enabled: false`.** `WTTJ_PIPELINE_ENABLED` (the app-level env gate) also remains unset everywhere. Both are deliberate, belt-and-suspenders (Rule 57) — this is the single decision that takes WTTJ live, and it stays Rai's.
- No other job touched. kinto and the fallback branch unchanged.

**Cadence/guard coupling checked, not assumed:** `recap-health-monitor.mjs`'s `WTTJ_PIPELINE_CADENCE_MS` constant is `6 * 60 * 60 * 1000` — matches the landed cadence exactly, so that file needed no edit. Recorded on the bead and in `wttj-pipeline-STATE.md` so the arithmetic is on record rather than trusted.

**NOT deployed.** Source only. `chezmoi execute-template` renders and parses (30 jobs on nimbus); a target-scoped `chezmoi diff -- ~/.config/impulse/jobs.json` shows exactly this one addition and nothing else (`chezmoi diff` with no target failed on an unrelated file's expired 1Password read — `dot_aider.conf.yml.tmpl` — so the diff was scoped instead of skipped). A full `chezmoi apply` was not attempted: `op whoami` reports "account is not signed in" despite `op account list` succeeding (that command lists configured accounts and needs no live session — verified the distinction before trusting it), so no session is actually active.

## 2026-07-28 -- Add ark-discord-failed-audio-sweep (7-day retention on preserved voice audio)

**Motivation:** On 2026-07-28 a long voice utterance died to a local STT timer and was unrecoverable by construction — the audio had been streamed to Cartesia and the buffer released. Rai decided on voice at 18:31 BST that any audio which FAILS is preserved on disk for 7 days and then cleaned up, verbatim: *"it should never happen that we can't just regenerate from my audio."* The ark-discord daemon now preserves that audio (bead `workspace-ccxq7`, lumiere commit `2bfb8ade`).

The daemon sweeps expired files at startup and every 6h, but the DELETE half of the decision is a privacy promise and has to hold when the daemon is dead. A retention policy that only runs when everything is fine is not a retention policy, so the same sweep also runs out of process. Impulse cron rather than a new launchd agent, per hot.md Rule 65.

**What changed in `dot_config/impulse/jobs.json.tmpl`:**
- Added one job, `ark-discord-failed-audio-sweep`, to the **nimbus** branch only. Daily cron `10 4 * * *` Europe/London (`trigger.kind: "cron"` — `"interval"` has no execution path), `maxConcurrent: 1`, `dedupe: skip-if-running`, `quotaAware: false`, `enabled: true`.
- Target: `node ~/dev/lumiere/apps/ark-discord/dist/failed-audio-retention-cli.js`. Same `sweepFailedAudio` the daemon calls — one implementation, two independent triggers, deliberately not a second copy of the retention rule.
- No other job touched. kinto and the fallback branch unchanged.

**NOT deployed.** Source only. `chezmoi execute-template` renders and parses (29 jobs); `chezmoi diff ~/.config/impulse/jobs.json` shows this addition and nothing else. A full `chezmoi apply` was not possible — `chezmoi status` errors on a 1Password authorization timeout, so no `op` session was live.

⚠️ **Ordering matters on deploy:** the job points at a `dist/` artifact that does not exist until `nx build ark-discord` has run. Apply it AFTER the build, or it errors nightly until then.

## 2026-07-21 -- Give Majora canary and repair runs enough scheduler headroom

**Motivation:** The redesigned OpenAI-only Majora engine completed its accepted live canary in five minutes, while a bounded timeout/retry can legitimately exceed the previous 600-second Impulse job limit. A scheduler kill would strand the vault lock until stale-lock recovery and turn a valid repair pass into an operational failure.

**What changed in `dot_config/impulse/jobs.json.tmpl`:**
- Raised only the `majora-research-engine` job timeout from 600 to 900 seconds.
- Kept `maxConcurrent: 1` and `dedupe: skip-if-running`; the 15-minute ceiling remains below the engine's 20-minute stale-lock TTL.
- Applied the single plain-config target and re-synced the existing Hatchet cron; no other Impulse job changed.

## 2026-06-20 -- Remove session-recap-tick job (recap retired)

**Motivation:** The `/recap` HTTP endpoint and `recap-cli.ts` producer were removed from discord-text-plugin (chore/retire-recap). The prose-mirror accumulator is now the sole transcript-to-Discord path. The `session-recap-tick` Impulse cron job was the producer for the now-deleted endpoint.

**What changed in `dot_config/impulse/jobs.json.tmpl`:**
- Removed `session-recap-tick` job object from the kinto branch (was hourly cron, `enabled: true`).
- Removed `session-recap-tick` job object from the nimbus branch (was every 10m cron, `enabled: true`).

**Deployed:** job already disabled (enabled:false) in the deployed `/Users/rai/.config/impulse/jobs.json` on nimbus; entire object now removed from the template. sync-crons --prune run to confirm no stale Hatchet crons remain.

## 2026-06-03 -- Add Florence daily-blog Impulse job (bead focused-9fia)

**Motivation:** Florence's daily blog automation, modeled on Navi's journal pipeline (same `ark run <agent>` -> skill-mode shape). Rai's standing rule (bd memory `scheduled-recurring-jobs-on-kinto-impulse-jobs-hatchet`): recurring jobs on kinto = Impulse/Hatchet cron, NOT launchd. The blueprint (`~/focused/vault/References/Florence Daily Blog.md`) originally suggested launchd; explicitly overridden to Impulse to match Navi.

**What changed in `dot_config/impulse/jobs.json.tmpl` (kinto branch):**
- Added job `daily-blog` (enabled): cron `30 21 * * *` Europe/London (21:30 BST, after lamplight nightly digest at 22:00 is fine since the post reads breadcrumb + transcripts which are current by then), `target.kind: ark-spawn`, agent `florence`, model `opus`, `maxTurns: 40`, `timeout: 2700`, `dedupe: skip-if-running`, tags work/kinto/blog.
- Carries both `promptFile: prompts/florence-daily-blog.md` (Navi-parity) and an inline `inputs.prompt` (the live ark-spawn workflow factory reads `inputs.prompt`, so the inline copy is what actually runs). The prompt is a thin launcher: read `~/focused/.claude/skills/daily-blog/SKILL.md`, pick mode by day-of-week (`date +%u`; Mon-Fri weekday-post, Sat-Sun weekend-post), write to `~/focused/vault/Blog/`, DM Rai on Discord (chat_id 1499031021746913341).

**New file:** `dot_config/impulse/prompts/florence-daily-blog.md` (thin launcher, mirrors Navi's `journal-full-post.md` shape).

**The skill itself** lives in the focused repo at `~/focused/.claude/skills/daily-blog/` (SKILL.md router + persona.md/voice-and-spine.md/research-step.md/weekend-wild.md references), committed separately to focused.

**Registration flow (done):** edited chezmoi source -> `chezmoi apply ~/.config/impulse/jobs.json ~/.config/impulse/prompts/florence-daily-blog.md` (no onepasswordRead in these targets, so no 1Password session needed) -> `pnpm nx run impulse:dev -- sync-crons`.

**Verification:** `list-jobs` shows `daily-blog` enabled. `sync-crons` registered `florence/daily-blog -> 30 20 * * * UTC` (= 21:30 BST). Worker `dev.lumiere.impulse-florence` is running (launchd keepalive, state=running). The job is ARMED: it will fire nightly at 21:30 BST starting tonight. First auto-run is reviewable (it writes the post AND DMs Rai; if voice is off, iterate on the skill refs). A dry-run sample post #2 was hand-generated to `~/focused/vault/Blog/daily-blog-SAMPLE.md` (Wednesday = weekday-post) before arming.

## 2026-06-03 -- Migrated standup-brief + nightly-health from launchd to Impulse cron jobs

**Motivation:** Rai's standing preference (bd memory `scheduled-recurring-jobs-on-kinto-impulse-jobs-hatchet`): recurring jobs on kinto = Impulse/Hatchet cron entries, not launchd LaunchAgents. Two jobs were still launchd plists.

**What changed in `dot_config/impulse/jobs.json.tmpl` (kinto branch):**

- Added job `standup-brief` (enabled): cron `25 9 * * 1-5` Europe/London, `target.kind: script`, runs `bash {{ .chezmoi.homeDir }}/focused/scripts/standup-brief/standup-brief.sh` (the SAME wrapper the launchd job used; it loads the whisper token + ark port, checks readyz, then `ark whisper command /standup-brief`). `inputs` carries cmd/args/cwd for the `impulse-script` workflow factory.
- Added job `nightly-health` (enabled: false -- DISARMED): cron `0 7 * * 1-5`, runs `bash {{ .chezmoi.homeDir }}/focused/scripts/health/nightly-health.sh`. Stays INERT because sync-crons + the worker both filter on `enabled`; a disabled job gets NO Hatchet cron and is pruned if previously synced. Rai arms it later by flipping `enabled: true` and re-running sync-crons (no chezmoi/launchd dance).

**Job entry shape (learned):** each entry needs `id`, `name`, `trigger` (cron expr + tz), `target` (`{kind: script, bin}` for shell jobs, or `ark-spawn` for prompts), `payload` (`{kind: shell, cmd, args}` descriptor), `policy` (maxConcurrent/quotaAware/dedupe, optional timeout secs), `enabled`, optional `tags`, and `inputs` -- the runtime block the generic workflow factory actually reads (`cmd`, `args`, `cwd`, optional `env`). Script jobs all share the `impulse-script` Hatchet task (runners.ts spawns cmd/args in cwd; non-zero exit = step failure).

**Registration flow:** edit chezmoi source -> `chezmoi apply ~/.config/impulse/jobs.json` -> `pnpm nx run impulse:dev -- sync-crons` (registers `<namespace>/<job.id>` crons into Hatchet, converting Europe/London to UTC). The long-running worker `dev.lumiere.impulse-florence` executes them.

**Verification:** `list-jobs` shows standup-brief enabled / nightly-health disabled. Hatchet postgres `WorkflowTriggerCronRef` has `florence/standup-brief | 25 8 * * 1-5` (UTC = 09:25 BST), nightly-health correctly absent. `trigger standup-brief` (STANDUP_DRY_RUN=1) ran the wrapper end to end: exitCode 0, session ready, would-whisper confirmed. standup-brief WILL fire 2026-06-04 09:25 BST.

**Removed:** both launchd plists (`io.focused.standup-brief.plist`, `io.focused.nightly-health.plist`) from chezmoi source `Library/LaunchAgents/` (dir now empty, removed), plus their `.chezmoiignore` `always_on` conditional block, plus the deployed copies in `~/Library/LaunchAgents/` (standup-brief unloaded first; nightly-health was never loaded). The `always_on = ["kinto"]` host group in `.chezmoidata.toml` is left in place for future kinto-only use.

## 2026-05-02 — Initial chezmoi management of ~/.config/impulse/

**Motivation:** Impulse's XDG config directory (`~/.config/impulse/`) was unmanaged. Adding it to chezmoi ensures config is reproducible across machines and version-controlled with proper secret management.

**What was added:**

- `dot_config/impulse/dot_env.tmpl` — Environment variables for the Impulse worker. Includes Hatchet connection config (host-specific nimbus/default branches), scheduler paths (templated with `chezmoi.homeDir`), Discord token via `onepasswordRead`, narrate pipeline config, temperature sensor IDs, and Claude Code OAuth token (using the same shared-oauth conditional as `dot_zshenv.tmpl`).
- `dot_config/impulse/config.json.tmpl` — Host-specific runtime config. Nimbus gets full capabilities enabled (cron, sensors, heartbeats, narrate queue, stewardship, openclaw probe); other hosts get all capabilities disabled with templated paths.
- `dot_config/impulse/agents.json.tmpl` — Agent registry (navi, shikamaru, heimerdinger, hermione, rick). Copied from `~/dev/lumiere/apps/impulse/config/agents.json`. Same across all hosts; no conditionals needed currently.
- `dot_config/impulse/jobs.json.tmpl` — Cron job definitions. Nimbus gets the full 20-job list (dossier refresh, weekly memory/continuity, journal pipeline, cortex ticks, openclaw agent ticks, narrate). Other hosts get an empty array.
- `dot_config/impulse/prompts/` — 13 static `.md` prompt files copied verbatim from `~/.config/impulse/prompts/`. No templates needed.
- `dot_config/impulse/scripts/executable_dossier-cycle.sh` — Shell script for dossier refresh job. Uses `executable_` prefix for chezmoi to deploy with +x permission.

**1Password integration:**

- `OPENCLAW_DISCORD_NAVI` → `op://Private/Navi Discord tokens/credential` (found in `dot_zshenv.tmpl` line 117)
- `CLAUDE_CODE_OAUTH_TOKEN` → `op://focused/claude code oauth token/credential` or `op://Private/Anthropic/Saved on console.anthropic.com/token` (conditional, matches `dot_zshenv.tmpl` lines 149-154)
- `HATCHET_CLIENT_TOKEN` and `HATCHET_CLIENT_TENANT_ID` — **NOT in 1Password**. These are locally-generated JWT tokens for the self-hosted Hatchet instance. Placeholder values set; TODO to store in 1Password at `op://Private/Hatchet Nimbus/{token,tenant_id}`.

**Template validation:**

- `config.json.tmpl`: renders valid JSON, nimbus branch produces correct nimbus-specific config.
- `agents.json.tmpl`: renders valid JSON with all 5 agents.
- `jobs.json.tmpl`: renders valid JSON with all 20 nimbus jobs.
- `dot_env.tmpl`: template syntax correct (cannot fully render without 1Password session for `onepasswordRead` calls).

**Not done:**

- `chezmoi apply` not run (requires active 1Password session).
- Hatchet credentials need to be stored in 1Password before the `.env` template will produce working values on nimbus.

## 2026-05-10 — Fix journal job enablement gap in jobs.json.tmpl

### Problem

All 7 journal pipeline jobs (`journal-draft-init`, `journal-morning-catchup`, `journal-hourly-append`, `journal-late-start-recovery`, `journal-title-pass`, `journal-full-post`, `journal-weekly-post`) were set to `"enabled": false` in the template, causing a 32-hour blackout of journal posts on nimbus (May 2-5).

Additionally, a stash conflict existed: the deployed `~/.config/impulse/jobs.json` had 6 additional jobs enabled (`dream-sources-seed`, `expedition-calibration`, `cortex-tick`, `cortex-review-tick`, `narrate-daily`, `narrate-weekly`) that the template had as `false`. Applying the template without fixing this would have reverted those 6 jobs.

### Solution/Fix

- Set `"enabled": true` for all 7 journal pipeline jobs in `dot_config/impulse/jobs.json.tmpl`.
- Also set `"enabled": true` for the 6 additional jobs that were already enabled in the deployed file, syncing template to deployed state.
- Jobs intentionally left disabled: `dossier-refresh`, `weekly-memory-maintenance`, `weekly-continuity-review`, `shikamaru-dart-tick`, `heimerdinger-dart-tick`, `hermione-dart-tick`, `rick-dart-tick`.
- `chezmoi apply` not run — no 1Password session active. Rai needs to run `eval $(op signin --account personal)` then `chezmoi apply ~/.config/impulse/jobs.json` to deploy. Remaining diff is cosmetic formatting only (no enabled values change).

## 2026-05-10 — Add journal-gap-check job and full-post resilience note

### Problem

The 21:00-21:10 BST journal finalization window (title-pass + full-post) is frequently missed when the Impulse worker crashes. There was no recovery mechanism — if the worker came back at 23:44 (as on May 8), the cron window had passed and the post was simply lost.

### Solution/Fix

- Added a new `journal-gap-check` job to `dot_config/impulse/jobs.json.tmpl` (cron `0 23 * * *`, Europe/London, ark-spawn, navi, sonnet, `enabled: true`, tags: journal-pipeline/nimbus, maxTurns: 40).
- Also deployed the same job to the live `~/.config/impulse/jobs.json` for immediate effect before next `chezmoi apply`.
- Created new prompt file at `dot_config/impulse/prompts/journal-gap-check.md` (and live `~/.config/impulse/prompts/journal-gap-check.md`). The prompt checks for a titled post (YYYY-MM-DD Title.md in ~/dev/expedition/blog/); if missing but draft exists, runs title-pass then full-post sequentially.
- Added a resilience note to `dot_config/impulse/prompts/journal-full-post.md` (and live equivalent): before writing, check whether the titled file exists; if not, run title-pass first. Guards against the independent cron race condition where full-post fires before title-pass completes.
- `chezmoi apply` not run — no 1Password session active. Deployed files were edited directly for immediate effect.

## 2026-05-15 — Add host-branching for agents.json template (superseded by kinto/florence)

### Problem

`agents.json.tmpl` shipped nimbus-specific OpenClaw agent definitions to ALL hosts. Work machines should not receive OpenClaw agents.

### Solution/Fix

- Originally added `host_groups.work` → flaude branch, but this was superseded by the 2026-05-21 kinto/florence work (below).
- Final template uses hostname-specific branching: `kinto` → florence, `nimbus` → navi + openclaw agents, `else` → empty array.

## 2026-05-21 — Add kinto (Florence) support across all Impulse templates

### Motivation

Kinto is a Mac Mini that runs Florence (work-Claude agent), separate from Nimbus which runs Navi (personal agent). Kinto was already in the `work` host group in `.chezmoidata.toml` but had no Impulse-specific template branches.

### Changes

**`config.json.tmpl`:**
- Added `kinto` branch in the hatchet section: namespace "florence", workerName "impulse-kinto".
- Added `kinto` branch in capabilities: cronEnabled, sensorsEnabled, heartbeatsEnabled = true; narrateQueueEnabled, stewardshipEnabled, openclawProbeEnabled = false.
- workspaceRoot already resolves to `~/focused` via the existing `host_groups.work` conditional.

**`dot_env.tmpl`:**
- Added `kinto` branch for Hatchet credentials from `op://focused/Hatchet Kinto/{token,tenant_id}` (port 18888/17077, matching nimbus docker mapping).
- Added `kinto` branch for scheduler paths: `ARK_WORKSPACE`, `FLORENCE_SCHEDULER_STATE_ROOT`, `FLORENCE_SCHEDULER_LOG_LEVEL`, `FLORENCE_SCHEDULER_NAMESPACE`.
- Added `kinto` branch for Discord: `FLORENCE_DISCORD_TOKEN` from `op://focused/Flaude Discord/credential`.
- Wrapped nimbus-only sections (narrate pipeline, temperature sensor) in `nimbus` conditional so they don't render on kinto.
- `CLAUDE_CODE_OAUTH_TOKEN` already handled by the `shared_claude_oauth` / `host_groups.work` conditional.

**`agents.json.tmpl`:**
- Added `kinto` branch with a single florence agent (adapter: ark, strategy: WORK, all optional features disabled).
- Non-kinto hosts fall through to existing nimbus agents (navi, shikamaru, heimerdinger, hermione, rick).

**`jobs.json.tmpl`:**
- Added `kinto` branch with 3 jobs: quota-scrape (every 5m, script), morning-sweep (08:30 daily, ark-spawn florence), jira-sync (08:00 daily, ark-spawn florence).
- Nimbus jobs unchanged, other hosts still get quota-scrape only.

**`../ark/config.json.tmpl`:**
- Renamed work account cookiesPath from `flaude.txt` to `florence.txt`.

### Not done

- `chezmoi apply` not run. Templates are source-only edits.
- The actual `~/.camofox/cookies/florence.txt` file needs to exist on kinto (renamed from flaude.txt or re-exported).

## 2026-05-24 — Fix scheduler/Discord sections to use host_groups.work instead of hardcoded kinto

### Problem

The scheduler paths section (line 28) and the Discord section (line 42) of `dot_env.tmpl` used `{{- if eq .chezmoi.hostname "kinto" }}` — hardcoded to the kinto hostname. This meant the Florence scheduler config and Discord token would not render on any future work host (e.g. latios) even though it was already in `host_groups.work`.

### Fix

Changed both `{{- if eq .chezmoi.hostname "kinto" }}` occurrences in the scheduler and Discord sections to `{{- if has .chezmoi.hostname .host_groups.work }}`. This matches the pattern already used at line 64 (Claude OAuth conditional) and in other templates.

The Hatchet section (lines 9-24) retains the explicit `kinto` hostname branch — it references kinto-specific 1Password credentials and should not be generalised until other work hosts have their own Hatchet items.

### Not done

- `chezmoi apply` not run. Template is source-only.

## 2026-05-25 — chezmoi template sync: proactiveMiningEnabled

**Problem:** proactiveMiningEnabled was added to deployed agents.json on nimbus (May 24, during proactive thread-mining cascade deployment) but the chezmoi source template was not updated. Next `chezmoi apply` would have reverted the flag.

**Fix:** Added `"proactiveMiningEnabled": true` to Navi's agent entry in `dot_config/impulse/agents.json.tmpl` (nimbus block only). Florence on kinto doesn't use proactive mining. Verified: template output matches deployed config exactly after edit.

## 2026-06-03 -- lamplight nightly 22:00 -> 21:00

Moved `lamplight-nightly` from `0 22` to `0 21` (Europe/London) so the full daily digest lands before the daily-blog job at 21:30 (blog reads lamplight Summary). 30-min buffer; blog tolerates a stale/missing Summary anyway. Applied + sync-crons re-registered (florence/lamplight-nightly -> 0 20 UTC).

## 2026-06-09 -- Monthly ChatGPT Pro invoice -> Focused expense job

### Problem
Rai needs his ChatGPT Pro invoice (GBP 200/mo) submitted to Focused Labs expenses monthly. OpenAI does NOT email receipts (unlike his other Stripe-billed tools), so the invoice only lives in the ChatGPT billing portal (authenticated). He asked for an Impulse job (ark-spawn) on the 1st of each month, chezmoi-defined.

### Solution/Fix
- Added job `chatgpt-invoice-monthly` to the nimbus branch of `dot_config/impulse/jobs.json.tmpl` (cron `0 9 1 * *` Europe/London, target ark-spawn navi/sonnet, enabled, promptFile).
- New prompt `dot_config/impulse/prompts/chatgpt-invoice-monthly.md`: opens ChatGPT billing via opentabs (launches Chrome itself if closed -- not a blocker, Navi has sudo + automation-mcp), grabs the latest invoice URL, runs the helper script.
- Helper (in navi repo): `~/navi/bin/chatgpt-invoice-email.mjs` resolves the official itemised PDF via Stripe's `invoicedata.stripe.com/invoice_pdf_file_url/<acct>/<token>` endpoint -> signed S3 PDF, then gog-emails it to rai.butera@focused.io with the Rippling link.
- Verified template <-> deployed in sync (chezmoi cat == deployed, 24 jobs) before adding; applied -> 25 jobs deployed. No secrets in the template, applied without 1Password.

## 2026-06-20 -- Temporarily disable Cortex Tick + Cortex Review Tick

### Problem
Rai is not actively using Cortex right now. The two scheduled Cortex jobs (`cortex-tick` every 20m, `cortex-review-tick` hourly) spawn ephemeral headless Navi sessions (`target.kind: ark-spawn`) that run do-tick/do-review against the bead+Cortex work surface. This (a) confused Rai ("are there two Navis running?"), (b) caused a near-collision with the main session's Continue roll on bead workspace-ezfr (both claimed it ~1 min apart), and (c) added ephemeral-session prose to his Discord notification flood.

### Solution/Fix
Set `enabled: false` for `cortex-tick` and `cortex-review-tick` in BOTH:
- deployed `~/.config/impulse/jobs.json` (live — read by sync-crons)
- source `dot_config/impulse/jobs.json.tmpl` (so a future `chezmoi apply` keeps them disabled; template is onepasswordRead-free so safe to apply once the wider deployed-vs-template drift is reconciled)
Then ran `tsx src/main.ts sync-crons --prune` from `apps/impulse` → pruned both crons from Hatchet (confirmed: "pruning stale cron: navi/cortex-tick", "navi/cortex-review-tick").

To RE-ENABLE later: flip both back to `enabled: true` in deployed jobs.json, re-run `sync-crons` (no --prune needed to add).

### Known drift (flagged for the dotfiles conversation)
Deployed jobs.json and the chezmoi template have diverged BOTH ways: deployed has narrate-*/journal-* set + the quota-scrape path fix; template has an older set (jira-sync, lamplight-*, morning-sweep, standup-brief, daily-blog, nightly-health, todoist-hygiene) that is NOT deployed. "Which is canonical" is unresolved — do NOT `chezmoi apply` the template wholesale or it will regress the deployed set. Cortex disable was applied to both so it survives either resolution.
## 2026-07-28 — cold-mode roll interval 60min → 15min (Rai request, reverting the 2026-07-22 quota change)
Rai (Discord, 14:58): *"we should retune the impulse dice rolls back down to every 15min in cold mode"*. Set navi's `coldModeIntervalMs` in `dot_config/impulse/agents.json.tmpl` from `3600000` (60min) → `900000` (15min), reverting the 2026-07-22 entry below. Applied with `chezmoi apply ~/.config/impulse/agents.json`, restarted `com.rai.impulse-worker` (`launchctl kickstart -k`). Verified live in `apps/impulse/logs/worker.stderr.log`: `Cold-mode heartbeat registered for agent: navi (base interval: 900s, exhaustion-throttle: disabled)` at 15:02:19, where the three preceding restarts all read `3600s`. Other agents untouched at 1200000 (20min).

⚠️ The 2026-07-22 change was made because weekly quota was at 84%. **That reason could NOT be re-checked before reverting**: `~/navi/state/subscription-usage.json` shows `windows: []`, `is_authenticated: false`, `degraded: ["scrape_failed"]`, `error: account_session_invalid` with `scraped_at` an hour old — the camoufox cookies are expired (known shape, needs Rai's browser re-auth). So the honest statement is *quota is unmeasurable right now*, NOT *quota is fine*. Rai owns the quota and asked for the change, so it was made; but the sensor that would warn him it was a mistake is blind, and `exhaustion-throttle: disabled` means 15min is a hard floor with no automatic widening. To revert: set the value back to `3600000`, apply, restart the worker.

## 2026-07-22 — cold-mode roll interval 15min → 60min (Rai request, quota)
Rai (Discord): "increase the impulse wild personal etc rolls interval to every 60 min in cold mode? I don't have much quota left" (weekly at 84% used, ~64% through the window). Changed navi's `coldModeIntervalMs` in `dot_config/impulse/agents.json.tmpl` from `900000` (15min) → `3600000` (60min). Applied via `chezmoi apply ~/.config/impulse/agents.json`, restarted `com.rai.impulse-worker` (launchctl kickstart -k). Verified live: worker log `Cold-mode heartbeat registered for agent: navi (base interval: 3600s)`. The quota modulator still stretches it longer when weekly is high — 60min is now the FLOOR, not a cap. Other agents (shikamaru/heimerdinger/etc) left at 1200000 (20min). To revert: set navi's value back to 900000 in the template, apply, restart the worker.

## 2026-08-06 -- Navi dice cadence 60m -> 30m

### Problem
Rai bought a second Claude account (more weekly quota headroom) and asked to raise Navi's cold-mode dice-roll cadence from every 60m back down to every 30m, to push harder on Rennet + the WTTJ pipeline. (Yesterday it had been dropped 900000->3600000 to conserve quota; that constraint has eased.)

### Solution/Fix
Edited source `dot_config/impulse/agents.json.tmpl`, nimbus branch, agentId "navi": `coldModeIntervalMs` 3600000 -> 1800000 (30 min). Only navi/nimbus touched; shikamaru/heimerdinger/hermione/rick untouched. No onepasswordRead in the file, so applied without a 1P session. `chezmoi apply ~/.config/impulse/agents.json`, then `launchctl kickstart -k gui/501/com.rai.impulse-worker`. Verified LOADED in the running process (not just deployed): worker.stderr.log registration line at 10:55:37 reads `base interval: 1800s` (new pid 93474), history 900s->3600s->1800s.

## 2026-09-04 -- Add deadline-radar cron (nimbus)

### Problem
The new /navi/deadlines dashboard panel (bead workspace-kss3l) reads a host-produced scan file (~/navi/state/deadline-radar.json). Nothing refreshed it on a schedule, so freshness would decay to could-not-check after 90 min.

### Solution/Fix
Added job id `deadline-radar` to `dot_config/impulse/jobs.json.tmpl` nimbus branch AND the deployed `~/.config/impulse/jobs.json` (kept in sync): cron `*/30 * * * *` Europe/London, target/payload kind script. Command is a secret-free wrapper `zsh -c 'source ~/.config/zsh/tools.zsh 2>/dev/null; exec node ~/navi/bin/deadline-radar-scan.mjs'` -- sourcing tools.zsh gives the child GOG_KEYRING_PASSWORD + TODOIST_API_TOKEN (both plain exports there) so calendar+Todoist read, with NO secret in git or the job file. Producer degrades per-source to could-not-check on any missing env, so worst case is beads-only. No `chezmoi apply` (needs 1P session); deployed copy written directly so it is live for the next worker sync-crons. To register in Hatchet now: restart com.rai.impulse-worker (run-worker.sh runs sync-crons on start).
## 2026-09-04 — role-packet-corpus producer cron (bead a46ec)

Added the Impulse cron `role-packet-corpus` (`dot_config/impulse/jobs.json.tmpl`, nimbus branch): `0 */6 * * *` Europe/London, zsh wrapper that sources `tools.zsh` (for `bd` on PATH) then execs `~/navi/bin/role-packet-corpus.mjs`. The producer builds `~/navi/state/role-packet-corpus.json` (open non-sealed beads + career notes + `~/expedition/*.md` + chronicler topics + MDX reports + STAR stories + pickable roles) which the read-only `/navi/role-packets` dashboard route reads (the container mounts `~/navi/state` read-only and cannot run `bd`). Mirrors the deadline-radar producer pattern. Deployed `~/.config/impulse/jobs.json` updated directly (no 1Password session for `chezmoi apply`); registration proven via `impulse sync-crons` -> `navi/role-packet-corpus -> 0 5,11,17,23 * * * UTC`.


## 2026-09-06 — role-packet-verdict cron (bead workspace-vgql5)

Added the Impulse cron `role-packet-verdict` (`dot_config/impulse/jobs.json.tmpl`, nimbus branch), directly after the `role-packet-corpus` job it depends on: `10 */6 * * *` Europe/London (ten minutes after the corpus build's `0 */6 * * *`, so the corpus JSON is fresh when the judge reads it), zsh wrapper that sources `tools.zsh` then execs `~/navi/bin/role-packet-verdict.mjs`, `timeout` 600, enabled. The verdict producer reads `~/navi/state/role-packet-corpus.json`, compiles a packet per roster JD with the dashboard's pure matcher, asks the free Codex judge (`openai-codex/gpt-5.6-sol`, Rule 54 free path, no paid key) for FIT / STRETCH / NOT_A_FIT, and writes `~/navi/state/role-packet-verdicts.json` keyed by JD sha256. Idempotent: a JD already carrying a verdict is skipped unless `--force`, so the unattended run only judges new or changed JDs. The dashboard mounts `~/navi/state` read-only and attaches the cached verdict per JD; nothing re-ran the script before, so a new roster role showed "not computed" until run by hand. Ran once by hand to confirm unattended shape: exit 0, one new role judged (Lupa FIT, 7.2s), five cached skipped, file rewritten. Registration in Hatchet is via `impulse sync-crons`, which the worker (`com.rai.impulse-worker`) runs on start; a `chezmoi apply` of the deployed `~/.config/impulse/jobs.json` needs a 1Password session (see below). A `role-packet-verdicts-freshness` guard in `recap-health-monitor.mjs` alarms amber if the verdicts file is more than 24h older than the corpus file. See `~/expedition/Recap Health Monitor Guard Ledger.md`.


## 2026-09-06 — due-bead whisper alarm cron (bead workspace-bfxqs)

Added the Impulse cron `due-bead-whisper` (`dot_config/impulse/jobs.json.tmpl`, nimbus branch, directly after `role-packet-verdict`): `*/15 * * * *` Europe/London, `timeout` 120, enabled, zsh wrapper that sources `tools.zsh` (for `bd` on PATH) then execs `~/navi/bin/due-bead-whisper.mjs`. Fixes the defect where a gated DELIGHT gift (e.g. the 12 Aug eclipse "same coast, same sky" note, `workspace-ut0mh`, which fired 3h late) can rot during a long live conversation, because the only thing that fires it — `bead-schedule-check.mjs --due-now` at step 0 of a heartbeat tick — is starved when no Continue/Wild/Personal tick gets a turn. The new script runs the SAME due-now scan independent of the dice; for every gated bead that is due and not yet announced for its current defer instant (state `~/navi/state/due-bead-whispers.json`, keyed by id+instant), it posts ONE whisper (POST /whisper on the Ark lifecycle server) naming ONLY the bead id (sealed-safe, Rule 83). Fails toward could-not-check on a dead scan and could-not-whisper on a non-2xx (never recording, so the next run retries). No per-job log path field: matches the `role-packet-verdict`/`deadline-radar` precedent shape (the impulse worker's own stdout/stderr lands in `~/.logs`). Template render-checked via `chezmoi execute-template` piped through a JSON parse (38 jobs, valid). Registration in Hatchet is via `impulse sync-crons`, which the worker (`com.rai.impulse-worker`) runs on start; `chezmoi apply --force ~/.config/impulse/jobs.json` is safe (no onepasswordRead refs in the file), then `launchctl kickstart -k gui/$(id -u)/com.rai.impulse-worker` to register.

## 2026-09-12 -- narrate jobs run nx directly, no pnpm reconciliation (bead workspace-g79zu)

### Problem
The `abie0` decision card (2026-09-12 02:31) found the impulse-worker narrate jobs (`narrate-daily`, `narrate-weekly`, four occurrences: `payload.args` + `inputs.args` on each) shell out to `pnpm nx run narrate:dev ... && pnpm nx run narrate:podcast-feed`. Under the worker's PATH that resolves to homebrew pnpm 10.33.0, against a lumiere `node_modules` stamped by pnpm 11.0.8: the same mutation class as the chronicler job fixed in `3swmj` (lumiere `d7b7d2c8`), where running the wrong pnpm reconciles the lockfile and can strip native prebuilds mid-run.

### Solution/Fix
Source-only edit, `dot_config/impulse/jobs.json.tmpl`, lines 956/968/987/999: `pnpm nx run` -> `./node_modules/.bin/nx run` for the two narrate jobs only (both `payload.args` and `inputs.args` on each). Both jobs' `inputs.cwd` is `/Users/rai/dev/lumiere`, where `node_modules/.bin/nx` exists, so the relative path resolves; no other job in this template uses pnpm. Proved scope with `chezmoi execute-template` rendered before and after the edit: the only diff between the two renders is the four narrate lines. Diffed the after-render against the deployed `~/.config/impulse/jobs.json`: identical apart from the four narrate lines plus a pre-existing 63-line block (two register-build jobs already in the template but not yet applied to the deployed file: unrelated pending drift, not touched). Rendered JSON parses (`JSON.parse`, 41 jobs). No `chezmoi apply` (needs Rai's 1Password session; two other applies already pending for him, this is a third). Deployed jobs.json, launchd and lumiere untouched.

## 2026-10-03 -- perch-tripwires cron (Perch delivery-flow tripwires, nimbus)

### Problem
Wren (Perch foreman) needs delivery-flow metrics (ready-to-landed p50/p90, ready age, queue vs test-step time, feature-landing gap, CI commit share, postmerge cancellations, open PRs, pause page, runners) measured every 10 minutes with no LLM, so a stall shows up in a file rather than depending on an agent noticing.

### Solution/Fix
Added Impulse job `perch-tripwires` (`dot_config/impulse/jobs.json.tmpl`, nimbus branch, last entry): cron `*/10 * * * *` Europe/London, `zsh -lc 'exec node .../orch/foreman/tripwires/tripwire.mjs >> ~/.logs/perch-tripwires.log 2>&1'`, timeout 240, skip-if-running. Log is on the internal disk (not /Volumes/ExternalNVMe, which kills launchd jobs with EX_CONFIG 78); no launchd plist was installed. Script, ALERT.md, latest.json and history.jsonl live in `/Volumes/ExternalNVMe/Perch-port/unity-sandbox/orch/foreman/tripwires/`. No onepasswordRead in the file, so `chezmoi apply ~/.config/impulse/jobs.json` worked without 1Password; `launchctl kickstart -k gui/501/com.rai.impulse-worker` registered it (`[sync-crons] synced ... (navi/perch-tripwires)`).

## 2026-10-03 -- claude-transcript-archive weekly job (nimbus)

### Problem
Claude Code session transcripts in `~/.claude/projects` (~5.7 GB) sit on nimbus's small internal disk, and `cleanupPeriodDays: 30` in `~/.claude/settings.json` means Claude Code deletes them after 30 days. Rai wants them kept (voice, 3 Oct 17:57).

### Solution/Fix
Added Impulse job `claude-transcript-archive` (`dot_config/impulse/jobs.json.tmpl`, nimbus branch, before `playlist-sync`): cron `30 3 * * 0` Europe/London, `zsh -lc 'exec node ~/navi/bin/archive-claude-transcripts.mjs --min-age-days 14 >> ~/.logs/archive-claude-transcripts.stdout.log 2>&1'`, timeout 1800, skip-if-running. 14 days so nothing reaches the 30-day cleanup unarchived. The script writes verified tar.gz to `/Volumes/ExternalNVMe/archive/claude-transcripts/` and trashes originals only after verification; it probes NVMe writability (20 s timeout, child process) on every run and exits 2 loudly if the job context cannot write there. Same `zsh -lc` spawn pattern as `perch-tripwires`, which writes to the NVMe from the worker every 10 min. Logs internal (`~/.logs`). Applied with `chezmoi apply ~/.config/impulse/jobs.json` (no secrets in this file) and registered via `tsx src/main.ts sync-crons` (`synced ... (navi/claude-transcript-archive) -> 30 2 * * 0 UTC`). Doc: `~/expedition/Claude Transcript Archive.md`.

## 2026-10-11 -- npm-exempt-update daily job (nimbus)

### Problem
`~/.npmrc` carries `min-release-age=3` (supply-chain rule), so `npm i -g @openai/codex@latest` skips releases younger than 3 days. Rai wants Codex always on the latest version (voice, 11 Oct 15:15) while keeping the rule for everything else.

### Solution/Fix
Added Impulse job `npm-exempt-update` (`dot_config/impulse/jobs.json.tmpl`, nimbus branch, last entry): cron `10 5 * * *` Europe/London, `node ~/navi/bin/npm-exempt-update.mjs`, timeout 300, skip-if-running. The script reads the exemption list `~/.config/npm-age-exempt/packages.txt` (one package per line; starts with `@openai/codex`), compares `npm view <pkg> version` to the installed global version, and installs `<pkg>@latest --min-release-age=0` only for listed packages when newer. Logs old->new to `~/.logs/npm-exempt-update.log`, exits non-zero on any failed install, supports `--dry-run`. `~/.npmrc` is untouched. To exempt another package, add a line to the list. `chezmoi apply` is PENDING (not run by the agent); after apply, register with `launchctl kickstart -k gui/501/com.rai.impulse-worker`.

## 2026-10-27 -- discord-profile-check daily job (nimbus)

### Problem
I promised Rai a new Discord avatar and banner every day, logged in `~/navi/state/discord-profile-log.jsonl`. Nothing scheduled a reminder, so a missed day was silent (bead workspace-83ygv).

### Solution/Fix
Added Impulse job `discord-profile-check` (`dot_config/impulse/jobs.json.tmpl`, nimbus branch, after `tcc-access-check`): cron `30 5 * * *` Europe/London, runs `~/navi/bin/discord-profile-check.mjs`, timeout 120, skip-if-running. If no log entry falls on today's London date it whispers the live session once per date (exit 10); unreadable or garbled log exits 2 (could-not-check, no whisper). Applied with `chezmoi apply ~/.config/impulse/jobs.json` (no secrets), registered by `launchctl kickstart -k gui/501/com.rai.impulse-worker` (`[sync-crons] synced ... (navi/discord-profile-check)`).

## 2026-11-09 -- alarm-gap-check nightly job (nimbus)

### Problem
Four calendar-vs-alarm gaps in one week were found only by hand (an outing with no leave alarm, a TRT dose overlapping a dinner). Rule [rai/outing-ready-alarm] says every fixed-start outing gets alarms the evening before, but nothing checked it (bead workspace-rpkug).

### Solution/Fix
Added Impulse job `alarm-gap-check` (`dot_config/impulse/jobs.json.tmpl`, nimbus branch, after `bind-mount-guard`): cron `15 20 * * *` Europe/London, runs `~/navi/bin/alarm-gap-check.mjs --whisper`, timeout 180, skip-if-running. Read-only on gog calendar and the navi-alarms server; whispers Navi's live session on gaps (exit 10) or could-not-check (exit 2), silent when clear; never DMs Rai. Report: `~/navi/state/alarm-gap-check/latest.json`. Applied with `chezmoi apply ~/.config/impulse/jobs.json` (no secrets), registered with `tsx src/main.ts sync-crons` (`synced ... (navi/alarm-gap-check) -> 15 20 * * * UTC`), proven with `tsx src/main.ts trigger alarm-gap-check` (exit 0, Tue 10 Nov clear) and a `--date 2026-11-15` trigger (exit 10, whisper accepted). Note: sync-crons converts to UTC at sync time, so after the BST change the cron fires 21:15 London until re-synced.

## 2026-11-12 -- todoist-roll-habits nightly job

### Problem
Recurring Todoist habits missed on busy days piled up as overdue (48 on 11 Nov), causing decision paralysis (bead workspace-u45us item 1).

### Solution/Fix
Added Impulse job `todoist-roll-habits` (`dot_config/impulse/jobs.json.tmpl`, nimbus branch, before `playlist-sync`): cron `30 3 * * *` Europe/London, `zsh -lc 'exec node ~/navi/bin/todoist-roll-habits.mjs --apply >> ~/.logs/todoist-roll-habits.out 2>&1'`, timeout 300, skip-if-running. The script re-sends the same due_string on recurring tasks overdue >24h (nothing completed); excludes Conveo, Focused Labs, Therapy Homework, labels private/no-triage. Applied with `chezmoi apply ~/.config/impulse/jobs.json` (no secrets; diff showed only this job) and registered with `tsx src/main.ts sync-crons` (`synced ... (navi/todoist-roll-habits) -> 30 3 * * * UTC`); the worker was NOT restarted. Own log: `~/navi/logs/todoist-roll-habits.log`.

## 2026-11-12 -- todoist-stale-expiry Impulse job (workspace-u45us item 3)

### Problem
One-off Todoist tasks that go stale (overdue more than 21 days, untouched) keep piling into the overdue list.

### Solution/Fix
Added Impulse job `todoist-stale-expiry` (`dot_config/impulse/jobs.json.tmpl`, nimbus branch, after `todoist-roll-habits`): cron `0 18 * * 0` Europe/London, `zsh -lc 'exec node ~/navi/bin/todoist-stale-expiry.mjs --apply >> ~/.logs/todoist-stale-expiry.out 2>&1'`, timeout 300, skip-if-running. Moves non-recurring tasks overdue >21d and not edited for 21d into the "Someday" project with no due date (never closes or deletes). Applied with `chezmoi apply ~/.config/impulse/jobs.json` (no secrets; diff showed only this job) and registered with `tsx src/main.ts sync-crons`; the worker was NOT restarted. Own log with undo data: `~/navi/logs/todoist-stale-expiry.log` (`--undo <date>` reverses a run).

Added Impulse job `todoist-overdue-guard` (`dot_config/impulse/jobs.json.tmpl`, nimbus branch, before `playlist-sync`): cron `0 9-21 * * *` Europe/London, `zsh -lc 'exec node ~/navi/bin/todoist-overdue-guard.mjs --apply >> ~/.logs/todoist-overdue-guard.out 2>&1'`, timeout 300, skip-if-running. When more than 10 non-recurring, non-excluded tasks are overdue it writes a batch digest of the oldest 10 and STAGES it (staged-send.mjs --digest) for 19:30 London (or the next hour before 21:00), at most once a day. Applied with `chezmoi apply ~/.config/impulse/jobs.json` (no secrets) and registered with `tsx src/main.ts sync-crons` (`-> 0 9-21 * * * UTC`; sync-crons converts at sync time, so after the March BST change it fires an hour early London until re-synced); the worker was NOT restarted. Own log: `~/navi/logs/todoist-overdue-guard.log`.

## 2026-11-18 -- bead-triage-weekly job

### Problem
Rai asked (voice, 18 Nov 16:00) for the stale-bead triage to run weekly.

### Solution/Fix
Added Impulse job `bead-triage-weekly` to the nimbus section of `dot_config/impulse/jobs.json.tmpl`: cron `30 4 * * 0` Europe/London, whispers Navi to run the `navi:bead-triage` skill (same whisper shape as life-loop-weekly). No DM to Rai; the skill fans promotes out to Tatls.

## 2026-11-18 -- stale-bead-detector-weekly job

### Problem
Bead workspace-lz6j3: `bin/detect-stale-beads.mjs` (read-only detector, navi d7abc28) existed but was never scheduled, so Rule 51 re-checks stayed manual. It is distinct from `bead-triage-weekly` (LLM Tatl triage that mutates beads); this is the cheap read-only signal sweep.

### Solution/Fix
Added Impulse job `stale-bead-detector-weekly` (`dot_config/impulse/jobs.json.tmpl`, nimbus branch, after `bead-triage-weekly`): cron `20 4 * * 0` Europe/London, `node ~/navi/bin/detect-stale-beads.mjs`, timeout 600, skip-if-running. Runs 10 minutes before the triage so a dated report (`~/dev/expedition/projects/35-autopilot/stale-beads-report-YYYY-MM-DD.md`) exists first. Never mutates beads. Applied with `chezmoi apply ~/.config/impulse/jobs.json` (no onepasswordRead) and registered with `tsx src/main.ts sync-crons`. Manual run proved it: 635 open beads, 517 candidates, report written.

## 2026-11-18 -- majora-todo-feed job

### Problem
Bead workspace-4fjwl: Majora To-Do.md had a reporter but no feed step. Built `navi/bin/majora-todo-feed.mjs` (checkability gate, graduate-to-bead, auto-execute deliberately absent).

### Solution/Fix
Added Impulse job `majora-todo-feed` (`dot_config/impulse/jobs.json.tmpl`, nimbus branch, after `hatchet-session-prune`): cron `40 4 * * *` Europe/London, runs the feed in dry-run mode only. Graduating needs `--apply` plus `graduate: true` in `~/navi/state/majora-research/todo-feed.json` (absent, so off). The Majora engine stays paused.

## 2026-11-18 -- forge-ledger-guard job added (workspace-hc157)

### Problem
The Majora Proposal Forge's 24 proposals (21-24 Jul) all died on `bd create` and were recorded as `filed:false, reason: bd-failed` in forge-ledger.jsonl, which nobody read. They were silently lost for days.

### Fix
New cron job `forge-ledger-guard` (every 6h, 35 past) runs `~/navi/bin/forge-ledger-guard.mjs`: records every bd-failed ledger entry verbatim into the vault note `Project Majora/Forge Proposals Awaiting Triage.md` (idempotent) and exits 1 while any is under 7 days old. Added to the first (non-fallback) branch of dot_config/impulse/jobs.json.tmpl. Not applied to ~/.config/impulse/jobs.json (single-file apply of a template without onepasswordRead is safe; Rai or the next apply picks it up).

## 2026-11-18 -- chrome-clone-reaper job (workspace-q6zau)

### Problem
Chrome leaks ~1.4 GB `code_sign_clone.*` bundle copies under /private/var/folders/*/*/X/com.google.Chrome.code_sign_clone on every launch that does not exit cleanly (27 GB in 2 days on 2026-09-22); nimbus has ~7 GB free. Nothing reaped them.

### Solution/Fix
Added Impulse job `chrome-clone-reaper` (`dot_config/impulse/jobs.json.tmpl`, nimbus branch, after `disk-headroom-measure`): cron `20 * * * *` Europe/London, `node ~/navi/bin/chrome-clone-reaper.mjs`, skip-if-running. The script removes only `code_sign_clone.*` children older than 1 h that `lsof +D` shows no process holding (lsof failure = skip). Test with known-bad control (held clone survives): `navi/bin/chrome-clone-reaper.test.mjs`.

## 2026-11-18 -- expedition-calibration repointed from a missing script to the prompt-file form (workspace-renzj)

### Problem
Job `expedition-calibration` (Sun 19:00 Europe/London, enabled since 2026-05-10) ran `bash ~/.config/impulse/scripts/expedition-calibration.sh`, a file that has never existed in any repo's history. Hatchet ledger showed 4 of 4 Sundays in the retained window FAILED with exit 127. The weekly blog pipeline degrades silently without the calibration document, so nobody noticed. The last calibration artifact was 2026-04-26.

### Solution/Fix
Changed the job in `dot_config/impulse/jobs.json.tmpl` to the same shape as `dream-sources-seed`: `target.kind: ark-spawn` (navi, sonnet), payload prompt "Run the expedition calibration skill.", `promptFile: prompts/expedition-calibration.md` (existing, tells the agent to follow `~/navi/skills/expedition-calibration/SKILL.md` as an outside reader), inputs workingDir `/Users/rai/dev/expedition/blog`, maxTurns 30. Schedule and enabled flag unchanged. No script written. Proof: rendered template loads through the live `loadXdgJobs` loader with the new target. Takes effect when sync-crons next runs (impulse worker not restarted).

## 2026-11-18 -- curator vault-health family moved from launchd to Impulse (workspace-ud7w0, stage 1 of 4)

### Problem
Eight bespoke `com.rai.curator-*` launchd jobs drive `navi/curator/run-curator.sh` (a second scheduler, against Rule 65). The curator writes to Rai's vaults, so the migration must never half-land silently or double-fire.

### Solution/Fix
Staged, one family at a time, least destructive first. Added Impulse jobs `curator-vault-health-expedition` (Sun 07:10) and `curator-vault-health-notes` (Sun 07:40), Europe/London cron, same command and per-run log files as the plists, timeout 3600, skip-if-running. Verified at the destination: with a temporary same-day cron (18:22 and 18:27) each job fired exactly once through Impulse and completed (`[20261118-182200-vault-health-expedition] done (codex exit 0)`, `[20261118-182700-vault-health-notes] done (codex exit 0)` in `~/.logs/curator/launchd-vault-health-*.log`), then the cron was set to the real Sunday schedule and `sync-crons` re-registered (`-> 10 7 * * 0 UTC`, `-> 40 7 * * 0 UTC`). Only then were the two matching launchd jobs unloaded (`launchctl bootout`); the plist files stay in `~/Library/LaunchAgents` as backup (reload: `launchctl bootstrap gui/$(id -u) <plist>`). The other six (vault-triage, distill-and-weave, prune; daily or weekly, next fire not verifiable today) stay on launchd. First real-schedule fire to check: Sun 22 Nov 07:10 London.

## 2026-11-20 -- nocap-health-watch job

### Problem
Agents on spitfire and hogwarts froze on Claude's usage-limit menu when every nocap account passed the 99% ceiling (bead workspace-jue8w).

### Solution/Fix
Added Impulse job `nocap-health-watch` (cron `*/10 * * * *`, Europe/London) running ~/navi/bin/nocap-health-watch.mjs. Applied and armed with sync-crons --prune.

## 2026-11-27 -- e8n-db-dump job (workspace-bu9ur)

### Problem
The nightly pg_dump of pipeline, dispatch and nocodb_meta (navi/bin/e8n-db-dump.sh) had no schedule. It must land before Backblaze's 03:00 pass so the rebuildable colima VM disks can be excluded safely.

### Solution/Fix
Added Impulse job `e8n-db-dump` (nimbus section, cron `45 2 * * *`, Europe/London, zsh -lc login shell for the docker PATH, stdout/stderr to ~/.logs/e8n-db-dump.log, timeout 600, skip-if-running). Same shape as `log-cap`. Applied with chezmoi apply on the one target, armed with sync-crons --prune.

## 2026-11-28 -- bead-triage-weekly now notifies the Sweep thread (workspace-tjt89)

### Problem
The weekly stale-bead triage ran as an ark-spawn session: capped at 30 min (executionTimeout) and its background subagents die with --print.

### Solution/Fix
Job is now `kind: script` running `zsh -lc 'ark-thread notify Sweep --from bead-triage-weekly "<prompt>"'`, cron `30 4 * * 0` Europe/London. Sweep (resident Ark Thread, cwd ~/navi) was reopened. The job only delivers the prompt; Sweep runs the triage.

## 2026-12-02 -- Widen in-process trial 11 to 18 jobs (workspace-0hcok)

### Problem
Next widen batch of the per-job in-process scheduler trial. 66/66 trial runs completed since 28 Nov.

### Solution/Fix
Added claude-transcript-archive, week-plan-daily, bind-mount-guard, alarm-gap-check, curator-vault-health-expedition, curator-vault-health-notes and tokenmaxx-health-guard to `inprocessJobs` in `dot_config/impulse/config.json.tmpl` (all script targets). Applied only `~/.config/impulse/config.json`, kickstarted com.rai.impulse-worker; sync logged 18/18 paused. Rollback: remove the 7 ids, apply, kickstart.

## 2026-12-06 -- Curator vault-triage family registered in Impulse (workspace-ud7w0, stage 2)

### Problem
Rule 65: curator launchd units are a second scheduler. Stage 1 (vault-health) verified green on its first in-process fire (Sun 6 Dec 07:10/07:40, scheduler_run completed rows, one log entry each).

### Solution/Fix
Added curator-vault-triage-expedition (`10 5 * * *`) and curator-vault-triage-notes (`40 5 * * *`), cron only, Europe/London, same shape as the vault-health entries, to `dot_config/impulse/jobs.json.tmpl`, and both ids to `inprocessJobs` in `config.json.tmpl`. Applied both files, kickstarted com.rai.impulse-worker; sync logged 20/20 paused in Hatchet and inprocess cursors exist. launchd units deliberately NOT retired: no in-process fire proven yet, first real fire is Mon 7 Dec 05:10 London. The curator's per-vault lock prevents a double run meanwhile. Rollback: remove the 2 ids from inprocessJobs, apply, kickstart.

## 2026-12-08 -- Curator distill-and-weave family registered in Impulse (workspace-ud7w0, stage 3)

### Problem
Rule 65: curator launchd units are a second scheduler. Stage 2 (vault-triage) verified green on its first in-process fire (Tue 8 Dec 05:10/05:40, scheduler_run completed, one log line each, zero Hatchet rows).

### Solution/Fix
Added curator-distill-and-weave-expedition (`10 4 * * *`) and curator-distill-and-weave-notes (`40 4 * * *`), cron, Europe/London, same shape as vault-triage, to `dot_config/impulse/jobs.json.tmpl`, and both ids to `inprocessJobs` in `config.json.tmpl`. Applied both files, kickstarted com.rai.impulse-worker; sync logged 31/31 confirmed paused (paused 2). launchd units deliberately NOT retired: no in-process fire proven yet and the job path has no run-now; first real fire is Wed 9 Dec 04:10 London. The curator's per-vault lock makes the Impulse :00 run win and the launchd :05 run skip. Rollback: remove the 2 ids from inprocessJobs, apply, kickstart.

## 2026-12-20 -- life-loop-weekly writes into the coming Sunday's review file (workspace-wm5mo)

### Problem
The Sat 19 Dec 14:00 run of `life-loop-weekly` wrote its "## Life Systems (19 Dec)" section into `~/life/docs/weekly-review/2026-12-13.md` (life b883eae1). The prompt said "this week's weekly review file" and pointed at the "newest file", which on any day but Sunday is LAST Sunday's review. The Sunday 18:40 `weekly-review` job only carries sections from the file named after that Sunday (`2026-12-20.md`), so the re-plan would have been missed.

### Solution/Fix
New `~/life/apps/weekly-review/review-date.mjs` prints the path of the review a date belongs to (Mon-Sat -> coming Sunday, Sunday -> same day), with `review-date.test.mjs` (red against the old last-Sunday rule, then green; life aaa609b6, which also moved the 19 Dec section verbatim into 2026-12-20.md). In `dot_config/impulse/jobs.json.tmpl` both prompt copies (payload and inputs) of `life-loop-weekly` now read last Sunday's file for context and write the section to the path that script prints, creating it if missing and keeping every existing section intact. Trigger unchanged (cron `0 14 * * 6`, Europe/London). Applied with `chezmoi apply ~/.config/impulse/jobs.json` (no onepasswordRead), then `impulse sync-crons` (no prune); read back from Hatchet: `navi/life-loop-weekly` recreated 2026-12-20T04:51:22Z with the new prompt.

## 2026-12-25 -- Remove both Totoro ticket watches

### Problem
Rai dropped the Totoro plan (Discord to Malfoy, 25 Dec 20:50), so the two watches had nothing left to do.

### Solution/Fix
Removed totoro-ticket-watch and totoro-resale-watch from dot_config/impulse/jobs.json.tmpl.

## 2026-12-27 -- week-plan-daily rolls finished weeks first

### Problem
Rai's Week Plan note had grown to 985 lines (old weeks and travel research).

### Solution/Fix
The job now runs `week-plan.mjs roll --apply` before it reads the note (bead workspace-bz607).

## 2026-12-27 -- life-loop-weekly runs quiet-stop

### Problem
Rai's gym training stopped for five weeks and nothing noticed.

### Solution/Fix
The weekly job now runs `quiet-stop.mjs` before it sets the week's goals (bead workspace-ylrwz).

## 2026-12-27 -- Watch the nocap login pool on nimbus and latios

### Problem
All agents log in through nocap since 27 Dec, but only the old tokenmaxx guard was watching.

### Solution/Fix
Turned `nocap-health-watch` on again (every 10 min, now nimbus and latios). `tokenmaxx-health-guard` runs once a day at 09:20 until plain `claude` and scripts move too (workspace-hytxa).

## 2026-12-27 -- Daily backup of the agents' memory notes

### Problem
The weekly transcript archive had been taking agents' memory notes for weeks and nobody was told.

### Solution/Fix
New job `agent-memory-backup`, daily 03:05: copies every project memory folder to a git repo on the NVMe and whispers Navi when a folder loses many notes (workspace-5cz70).

## 2026-12-27 -- release-watch job (workspace-514xd)

### Problem
Rai's songs reach the shops in a day or two, and then nobody owned the last steps (words, Spotify loop, wide video, release page).

### Solution/Fix
New job `release-watch`, every 30 min (`10,40 * * * *`, Europe/London), script `~/navi/bin/release-watch.mjs`. It reads DistroKid's mail subjects, keeps `~/navi/state/releases.json`, and gives each new song a page, one follow-up bead and one whisper to Navi. Applied only `~/.config/impulse/jobs.json`, then `sync-crons`.

## 2026-12-29 -- bztransmit-restart back to 8192 MB

### Problem
Raised to 10240 MB on 28 Dec so a long Backblaze pass could finish.

### Solution/Fix
Two passes finished (28 and 29 Dec), so the threshold is 8192 MB again.

## 2026-12-29 -- comedy-returns-watch job (workspace-c8dvl)

### Problem
Rai wants two tickets for "We Saw That" at the Top Secret Comedy Club. Every show to the end of June 2027 is sold out, and returned tickets go fast.

### Solution/Fix
New job `comedy-returns-watch`, every 15 min 08:00-22:45 (`*/15 8-22 * * *`, Europe/London), script `~/navi/bin/comedy-returns-watch.mjs`. It reads the club's own pages and whispers Navi once when tickets are back or a new date is listed. Exits 0 and 10 count as good, 2 is could not check. It does nothing after 30 June 2027, so the job can be removed then. Applied only `~/.config/impulse/jobs.json`, then `sync-crons`.

## 2026-12-29 -- action-mail-watch and comedy-returns-watch run in-process (workspace-0hcok)

### Problem
Next small batch of the move off Hatchet; the first frequent whisper job.

### Solution/Fix
Added both ids to `inprocessJobs` in `config.json.tmpl` (42 to 44 listed). Applied only `~/.config/impulse/config.json`, then restarted `com.rai.impulse-worker`. Rollback: remove the two ids, apply, restart.

## 2026-12-29 -- tokenmaxx-health-guard: an alarm is not a failed run (workspace-hytxa)

### Problem
The guard exits 1 when it has something to report, so every run counted as failed and impulse-job-freshness alarmed on top, daily.

### Solution/Fix
The job maps exit 1 to 0 (the guard whispers by itself). 2 and 3 still count as failed. The job goes away with workspace-hytxa on 3 Jan.

## 2026-12-29 -- streaks-evening asks at most one question

### Problem
The evening batch asked Rai for up to 28 habits, and most nights nobody answered. A tick card sent on 27 and 28 Dec was never tapped.

### Solution/Fix
The job message now says: fill from data, leave the rest unknown, one question at most and only in a live chat, never about porn or no-fap. Changed in both `payload.args` and `inputs.args`.

## 2026-12-30 -- dad-draft-wake job

### Problem
Athena's 15-minute watch was a timer inside her own session. She was auto-parked at 00:24 and nobody looked until 14:26.

### Solution/Fix
New Impulse job `dad-draft-wake` (7,22,37,52 past, 07 to 22 London) runs ~/navi/bin/dad-draft-wake.mjs, which wakes her when something new comes. Ends itself after 8 Jan 2027.

## 2026-12-31 -- claude-week-pace job

### Problem
Claude use counts at half until 4 Jan 2027. At the normal rate our week needs nearly both £180 accounts, and nothing warned before the pool ran dry.

### Solution/Fix
New hourly Impulse job `claude-week-pace` runs ~/navi/bin/claude-week-pace.mjs: logs the weekly limits, forecasts ten days, whispers Navi when a dry stretch is coming.

## 2027-01-01 -- ten more jobs run in-process (bead workspace-0hcok)

### Problem
51 enabled jobs were still on Hatchet, whose engine and Postgres take hundreds of MB on a 16 GB machine. Two jobs per batch was slower than the evidence called for.

### Solution/Fix
Added to `inprocessJobs`: parcels-check, agent-memory-backup, fluxer-prune, bztransmit-restart, claude-week-pace, release-watch, npm-exempt-update, ark-discord-failed-audio-sweep, ark-hop-ready, discord-profile-check. None can message a person. All fire off the busy minutes: the in-process scheduler runs at most 10 jobs at once and drops the eleventh (it does not queue), so the */2, */5 and */15 jobs must wait until that is fixed.

### Rollback
Remove those ten ids from `inprocessJobs`, `chezmoi apply ~/.config/impulse/config.json`, restart com.rai.impulse-worker, expect `resumed 10`.

## 2027-01-01 -- obsidian-latios-check job (workspace-ykxjf)

### Problem
Obsidian on latios stopped syncing ~/notes on 29 Dec about 22:10 and nobody noticed until 1 Jan 12:45. Rai reads his notes there.

### Solution/Fix
New Impulse job `obsidian-latios-check`, every 2 h 07:00 to 23:00 London (`0 7-23/2 * * *`), runs `~/navi/bin/obsidian-latios-check.mjs --repair --whisper`. It compares the vault by content hash and restarts Obsidian on latios when files are over 2 h late and the Mac is idle. Exits 0, 2 (could not check) and 10 (behind) count as good runs, because the script whispers by itself. Applied only `~/.config/impulse/jobs.json`. It is not in `inprocessJobs`, so it runs on Hatchet until it is listed there.

## 2027-01-01 -- morning-show-evening job (workspace-oyx0y)

### Problem
Rai's morning film (First Cup) had no evening trigger; Navi had to remember to start it.

### Solution/Fix
New Impulse job `morning-show-evening`, 19:30 Europe/London daily: one whisper to Navi to make tomorrow's film with the navi:morning-show skill. Applied only `~/.config/impulse/jobs.json`. It is not in `inprocessJobs`: the plan note puts "Rai through Navi" whisper jobs in the last group to move, so it runs on Hatchet. It needs a worker restart (run-worker.sh then runs `sync-crons --prune`) to be armed.
