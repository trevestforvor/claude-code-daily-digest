# Research Notes — 2026-12-17

**Research window:** Dec 14–17, 2026 (72h)
**Elapsed at checkpoint:** ~3 min of 20 min cap

---

## YouTube Coverage

Checked top 5 curated YouTubers by subscriber count:

| Channel | Subs | Dec 14-17 Coverage |
|---|---|---|
| @TechWithTim | 2M | No confirmed Dec 14-17 videos indexed. Last indexed: beginner tutorial (Feb 2026, 254k views). |
| @indydevdan | 129K | No confirmed Dec 14-17 videos found. Last confirmed: Dec 14 video on post-quantum-cryptography-migrator (covered in Dec 15 digest). |
| @Chase-H-AI | 109K | No confirmed Dec 14-17 videos indexed. Blog last updated Aug 12, 2026. |
| @simonscrapes | 71.8K | No confirmed Dec 14-17 videos. Last indexed: "Claude Code 2.0: Loops, Scheduled Tasks…" (Apr 7, 2026). |
| @DevelopersDigest | 61.5K | No confirmed Dec 14-17 content found. |

**Conclusion:** No YouTuber covered specific new tools this week that could be verified. No `creator_buzz` applied to any item today.

---

## GitHub Trending — Dec 15-17 Snapshots

Source: gitstock.org monthly snapshot (accessed via search), Dec 15-17.

**New repos trending this window (not in past 7 digests):**

- **kajisho5/ffmpeg-skill** — Trending Dec 16-17. 42 FFmpeg tools as Claude Code skill + MCP server. Local, no cloud. Stars: ~15.6k per ox.security Dec 10 scan; other sources show 1-6k (conflict — ox.security figure most recent).
- **arjun988/blender-skills** — Trending Dec 15-17. 94 Blender skills + BlenderMCP pipeline for Claude Code, Cursor, Kiro, Codex. MIT.
- **MengTo/Skills** — Trending Dec 17. 301 agent skills for designers (web design 117, 3D 51, games 46, etc.). By Meng To (Design+Code). MIT. No tagged releases.
- **pingdotgg/t3code** — Trending Dec 15-17 (been on/off since Apr 2026). Control Claude Code + Codex remotely from phone or another computer. brew install. 25k+ stars.

**Recurring trending repos:**

- **elementalsouls/Claude-BugHunter** — All 3 days. Grew from 85→87 skills, 16→17 slash commands Dec 15-17.
- **shanraisshan/claude-code-best-practice** — Dec 15-17. Stars grew from ~69k (Dec 16) to ~71k (Dec 17 per explainx.ai).
- **obra/superpowers** — Continuing. 336k+ stars.
- **google-labs-code/stitch-skills** — Dec 15-17 (was in Dec 15 digest already).

---

## Anthropic Changelog — December 2026

Source: code.claude.com/docs/en/changelog (fetched live)

| Version | Date | Key Changes |
|---|---|---|
| v2.1.349 | Dec 16 | **MCP event subscriptions beta** (opt-in, Pro/Max/Ultra, requires CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS=1); **subagent concurrency raised to 64** (32 for ≤4GB RAM); **Claude Platform plugin** (searches Claude API docs); CLAUDE_CODE_WEB_SEARCH_MODEL env var; /design-sync now publishes only to Design System artifacts. |
| v2.1.348 | Dec 15 | In yesterday's (Dec 16) digest. |
| v2.1.347 | Dec 14 | /eval-builder beta. In Dec 15 digest. |
| v2.1.346 | Dec 11 | sandbox.allowNewRepositories, OTEL_LOG_SYSTEM_PROMPTS. Not yet featured. |
| v2.1.345 | Dec 10 | Resume failed workflows, /release-notes → /changelog, Workforce Identity. Not yet featured. |

---

## HN — High-Signal Items

- **mksglu/context-mode** (HN: 570 points, 107 comments) — MCP that reduces context consumption by 98%. Already in Dec 16 digest.
- `/eval-builder` thread: HN discussion around Dec 14-15. Already in Dec 15 digest.

---

## Dedup Check

**Skip (already in past 7 days):**
- mksglu/context-mode (Dec 16)
- nvlabs/nanolize (Dec 16)
- wrong-nebula/sculta (Dec 16)
- claude-code v2.1.348 (Dec 16)
- KKKKhazix/khazix-skills (Dec 16)
- okimesem1983/blender-ai-mcp-addon (Dec 16)
- QwinkleTee/fastsh (Dec 16)
- shanraisshan/claude-code-best-practice (Dec 13-16)
- forrestchang-andrej-karpathy-skills (Dec 16)
- obra/superpowers (Dec 13-16)
- hesreallyhim/awesome-claude-code (recurring)
- elementalsouls/Claude-BugHunter (Dec 10-16)
- google-labs-code/stitch-skills (Dec 15)
- disler/post-quantum-cryptography-migrator (Dec 15)
- wanshuiyin/ARIS (Dec 15)
- claude-code v2.1.347 (Dec 15)
- bradautomates/claude-video (Dec 15)
- PrathamS1/product-hunt-launch-sprint (Dec 15)
- SRGSSR/agent-skills (Dec 15)
- vargHQ/skills (Dec 15)
- sidharthrajaram/walle (Dec 15)

**Skip (in submissions.json):** openwolf, impeccable, taste-skill, hallmark, refero, browserbase/skills, cocoindex, steno, repomix, etc.

---

## Ranking Decision

1. **MengTo/Skills** — DESIGN priority, 301 skills, viral new entry Dec 17
2. **arjun988/blender-skills** — DESIGN+MCP, 94 skills, 3-day trend
3. **kajisho5/ffmpeg-skill** — TOOLS+MCP, 42 video tools, 2-day trend
4. **Claude Code v2.1.349** — ANTHROPIC, MCP event subscriptions beta, concurrency 64
5. **pingdotgg/t3code** — VIRAL, 25k+ stars, remote agent control
6. **elementalsouls/Claude-BugHunter** — recurring day 8, grew to 87 skills
7. **shanraisshan/claude-code-best-practice** — recurring day 5, 71k stars
8. **obra/superpowers** — recurring day 5, 336k stars #1 ecosystem
9. **hesreallyhim/awesome-claude-code** — recurring day 42
