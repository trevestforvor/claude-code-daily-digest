# Research Notes — 2026-12-15

Research window: Dec 12–15, 2026 (past 72h)
Time budget: 20 min | Actual elapsed at write: ~6 min

---

## YouTube Coverage

Checked all 8 channels from sources/youtubers.json.

| Channel | Subs | Dec 12–15 content? | Notes |
|---|---|---|---|
| @indydevdan | 129k | **YES** | Dec 14: "Post-quantum migration with Claude Code" — covers `disler/post-quantum-cryptography-migrator` |
| @TechWithTim | 2M | No | Last Claude Code content Feb 2026 (254k-view beginner tutorial) |
| @Chase-H-AI | 109k | No | Last confirmed content May–Jun 2026 |
| @simonscrapes | 71.8k | No | Last indexed video ~Sep 18, 2026 |
| @DevelopersDigest | 61.5k | No | No Dec 2026 content found |
| @UICollectiveDesign | 52.5k | No | No Dec 2026 content found |
| @charlieautomates | 8k | No | Most recent posts ~40–70 days old (Remotion, HyperFrames, Higgsfield) |
| @adrienaidesigner | 4k | No | No Dec 2026 content found |

**Key YouTuber signal:**
- @indydevdan (Dec 14): `disler/post-quantum-cryptography-migrator` — `/pq-migrate` skill. At least 4 community forks appeared the same week: `gupta799/pqc-migration`, `sujalmallick/pqc-migration-skill`, `Factory-AI/migrate-post-quantum`, `harness/post-quantum-crypto-migration-skill`. Strong viral cluster.

---

## Anthropic Official

### Claude Code v2.1.347 (Dec 14, 2026) — MAJOR RELEASE
- `/eval-builder` (beta, paid plans): tests `/code-review` against repo past bug-introducing PRs; builds test sets, scores recall + noise, helps tune REVIEW.md rules; also evaluates custom Approvals classifiers
- `rm` safety guard: refuses deletes targeting home dir, full disk, or top-level system folders
- `/desktop` and `claude --desktop` for API key + Console users
- Company SSO via device management (`inferenceIdpOidc` + `ANTHROPIC_BASE_URL`)
- **Skills from MCP servers (beta)** on Bedrock, Vertex, Foundry (GitHub MCP server bundles 18 workflow skills since v2.2.0)
- MCP tasks (long-running tool calls) in forks, VS Code/Desktop subagents, all three clouds
- Auto-mode blocked-action prompt: `ctrl+x y` allows, `ctrl+x o` allows once
- 3 breaking changes: `CLAUDE_CONFIG_DIR` stops loading `~/.claude`; stricter TLS CA; `Bash(rm *)` rules no longer cover `xargs rm`

---

## New Design Skills

### cathrynlavery/diagram-design
- Editorial-quality HTML+SVG diagrams, self-contained, no CDN deps
- Trended #1 GitHub daily Dec 2, +1,600 stars in one day
- Confirmed 37k+ stars (Sep 10 snapshot); aggregator estimates 61k
- Not in any prior digest

### Vincentwei1021/video-shotcraft
- Motion design studio for Remotion-based promo/demo videos
- 124 shot recipe cards, 150 motion previews, beat sync, sound design
- Motion Workbench + JianYing export; +1,182 stars this week (GhTrends, Dec 14). Apache 2.0.

### mankidev/antialgorithm
- Forces Claude to name its "first pick" before departing — kills safe/predictable creative output
- Ranked #1 trending new repo Dec 13; MIT, v1.0.0, ~1.4k stars

### google-labs-code/stitch-skills
- Official Google Labs skills for Stitch MCP server
- 3 bundles: stitch-design, stitch-build, stitch-utilities
- Indexed Dec 9, 2026 on agenticskills.io
- Note: one aggregator flagged potential prompt-injection risk in upload-to-stitch

### vargHQ/skills
- 73+ AI video agent skills: Seedance 2.5, Kling 4, Veo 3.1, ElevenLabs
- Companion: vargHQ/awesome-ai-video-agents; last confirmed activity Nov 2026

---

## New Cost/Utility Tools

### sidharthrajaram/walle
- macOS CLI that cleans disk exhaust from Claude Code and Codex sessions
- Learns from session records, targets dead git packs and orphaned caches
- Security-scanned A-grade (100/100) on Dec 5, 2026; no telemetry; logs to ~/.walle/

---

## New Viral Items

### wanshuiyin/Auto-claude-code-research-in-sleep (ARIS)
- Autonomous ML research pipeline skill
- idea-discovery → cross-model adversarial review (executor + reviewer from different families, enforced) → paper draft
- 20,866 stars, last push Dec 2, 2026, +52 stars on Dec 14; MIT-licensed

### bradautomates/claude-video
- /watch command: yt-dlp + ffmpeg + Whisper pipeline
- Download, transcribe, and query any video from Claude Code terminal
- ~16–23k stars (aggregator estimates vary)

---

## New General Tools

### PrathamS1/product-hunt-launch-sprint
- Uses Product Hunt MCP (mcp.producthunt.com) to analyze leaderboards + hourly curves
- Writes LAUNCH_SPRINT.md playbook for product launches
- Listed on Product Hunt Dec 10, 2026; works with Claude Code, Codex, Antigravity, Cursor

### SRGSSR/agent-skills
- Official Swiss Broadcasting Corp skills
- project-phase: adapts behavior per dev stage (prototype/production/maintenance)
- work-journal: per-branch terse log + handoff doc
- Enterprise provenance; indexed on skillsdirectory.com

---

## Recurring Items Still Trending

- elementalsouls/Claude-BugHunter: Day 6, still #2 on GitHub monthly trending Dec 14 — keep
- hesreallyhim/awesome-claude-code: Day 39, 52k+ stars — still top reference index — keep
- obra/superpowers: Day 2 (was in Dec 13), 336k stars — keep

---

## Sources Not Reachable
- gitstock.org, trendoday.com (data reached via search snippets only)
- YouTube didn't surface new Dec 12–15 videos for 7/8 channels (indexing lag)
