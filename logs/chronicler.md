# chronicler config changes log

## 2026-12-09 -- summary-backfill job bypasses nx (workspace-u0m4r)

### Problem
A run of `chronicler-summary-backfill` exited 1 after the chronicler itself succeeded, because nx printed "DB transaction operation error: FOREIGN KEY constraint failed" on its way out. The same nx error is in the impulse worker stderr log after narrate and chronicler runs; the nx workspace-data DB passes integrity_check and foreign_key_check.

### Solution/Fix
`chronicler-summary-backfill` (`dot_config/impulse/jobs.json.tmpl`, both `payload.args` and `inputs.args`) now runs the nx target's own command directly: `cd apps/chronicler && NODE_OPTIONS=--conditions=lumiere-source ./node_modules/.bin/tsx src/main.ts summary-backfill ...`. Cron and timezone unchanged. Needs an impulse-worker restart to be read.

## 2026-11-18 -- Weekly refresh of stale topic dossiers

### Problem
23 of 25 topic dossiers were last refreshed April to August 2026; only `love` had a refresh job, so recall of Ark, Cortex, Impulse and Continuity returned a months-old picture (bead workspace-9kfmq).

### Solution/Fix
Added Impulse job `chronicler-topic-refresh-weekly` (`dot_config/impulse/jobs.json.tmpl`, after `chronicler-monthly-rollup`): cron `15 5 * * 1` Europe/London, runs `topic-refresh --agent navi --max 3 --time-budget-minutes 60` (stalest dossiers with new mention days, `love` skipped, one at a time), timeout 9000, skip-if-running. Applied with `chezmoi apply ~/.config/impulse/jobs.json` (no secrets). Pairs with lumiere `topic-freshness` and `topic-refresh`.

## 2026-10-17 — Model to gpt-6-astra (silent 3-day outage)

### Motivation

From 14 Oct afternoon the ChatGPT Codex backend returned HTTP 400 "The 'gpt-5.5' model is not supported when using Codex with a ChatGPT account" on every request. The hourly job still exited 0, so no day files appeared for 15 to 17 Oct (bead workspace-y1b7g).

### Changes

- **`dot_chronicler.json.tmpl`**: model `openai-codex/gpt-5.5` -> `openai-codex/gpt-6-astra` (the model `~/.codex/config.toml` uses). Paired with lumiere 241a9d5f, which registers the model in openai-json routing, fixes the EXDEV profile sync, and makes the wrapper exit non-zero on failure.

## 2026-04-26 — Bump chronicler model to gpt-5.5

### Changes

- **`dot_chronicler.json.tmpl`**: Updated model from `openai-codex/gpt-5.4` to `openai-codex/gpt-5.5`, aligning with the Codex CLI model bump from 2026-04-24.

## 2026-04-19 — Fix navi.md path in .chronicler.json template

### Problem

The `dot_chronicler.json.tmpl` template referenced `navi.md` at `~/navi/agents/navi.md` (derived from `$pluginRoot`), but the actual file lives at `~/dev/lumiere/apps/ark/plugin/agents/navi.md`.

### Solution

Added a dedicated `$naviAgentFile` variable pointing to the correct path and updated both `$agentSummaryContextFiles` and `$summaryContextFiles` lists to use it instead of `joinPath $pluginRoot "agents" "navi.md"`.

## 2026-12-07 -- Summary backfill job and qmd ignores (workspace-yh4kv)

### Problem
Chronicler summary gaps never closed on their own, and the qmd `chronicler` collection indexed day digests and the legacy summary ranges that `summaries-canonicalise` moves to `summaries/legacy/`, so recall saw duplicate accounts of the same week.

### Solution/Fix
- `dot_config/impulse/jobs.json.tmpl`: new job `chronicler-summary-backfill` after `chronicler-weekly-summary`, cron `30 6 * * 1` Europe/London, `summary-backfill --agent navi --max 2 --budget-min 60`, added with `enabled: false` (Hatchet registers jobs after an impulse-worker restart; flip it on deliberately, it costs LLM quota).
- `dot_config/qmd/index.yml`: chronicler collection ignores `summaries/legacy/**` and `summaries/day-digests/**`. Applied that file only and ran `qmd update` (no re-embed): chronicler files 525 -> 370.

## 2026-12-26 -- Personal skip words for `chronicler deal`

### Problem
`chronicler deal` picks small light moments from the chat record. Its built-in list covers hard subjects in general, but not names and personal words, which stay out of the lumiere repo.

### Solution/Fix
Added a top-level `dealSkipWords` list to `dot_chronicler.json.tmpl`. Whole words or phrases, any case, `*` at the end for any ending. A malformed list makes `deal` exit 2.
