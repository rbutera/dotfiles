## 2026-07-19

**Problem/motivation:** Chaching's nightly history refresh existed only as a hand-installed, Kinto-specific launch agent, so Latios and Nimbus could not publish their local usage into the shared PostgreSQL pool.

**Changes:** Added a `chaching` host group for Kinto, Latios, and Nimbus, exported `CHACHING_DATABASE_URL` on those hosts from `op://dev/Neon Chaching Connection String/credential`, and added a portable macOS launch agent that resolves the globally installed Chaching CLI from each machine's managed toolchain paths and runs `chaching stats --no-art` nightly at 23:50.

## 2026-12-26: no nightly stats job on nimbus

`com.chaching.nightly-freeze` is ignored on nimbus. Since chaching 1.19.5 the serve process sends the finished day without the "partial" mark: checked on 25 Dec, 8 rows, 0 partial, last written 00:15 UTC, before the 02:20 job. latios keeps its job. Undo: drop the nimbus condition in .chezmoiignore and apply. Beads workspace-e7b0v, workspace-51eos.

## 2026-11-08 -- chaching serve on nimbus, published as chaching.e8n.dev

### Problem
Rai wanted the pooled chaching dashboard reachable off the tailnet.

### Solution/Fix
Added `Library/LaunchAgents/com.chaching.serve.plist.tmpl` (nimbus only, via `.chezmoiignore`): `chaching serve` with HOST=127.0.0.1, PORT=4891 (serve --port is ignored), ORIGIN=https://chaching.e8n.dev, KeepAlive. Needs chaching >= 1.19.1 (scans at boot). Published through the e8n Cloudflare tunnel and Caddy, gated by a Cloudflare Access app (rai@rbutera.com only). Runbook: ~/expedition/Nimbus Operations.md.

## 2026-12-25 -- chaching nightly-freeze moved from :50 to :20

### Problem
`chaching stats` peaks at about 2.2 GB on nimbus and started in the same minute as the hourly Chronicler run (:50). Together they pushed swap up, free disk down, and nimbus-diskguard paused Backblaze.

### Solution/Fix
All eight runs now start at 20 past (02:20, 05:20 ... 23:20). Chronicler stays at :50. The memory use of chaching itself is unchanged; causes and options are in "Nimbus Memory Budget" in the Expedition vault.

## 2026-12-25 -- chaching nightly-freeze runs once a night on nimbus

### Problem
Even alone at :20, `chaching stats` (2.2 GB) made nimbus-diskguard pause Backblaze. `chaching serve` already sends nimbus's usage every 15 minutes. The only thing stats adds is clearing the `partial` mark on the day before, and only the first run after midnight UTC does that.

### Solution/Fix
On nimbus the job runs at 02:20 only. Other hosts keep all eight times. Undo: remove the hostname condition in the template and apply it. Details: "Nimbus Memory Budget" in the Expedition vault, bead workspace-51eos.
