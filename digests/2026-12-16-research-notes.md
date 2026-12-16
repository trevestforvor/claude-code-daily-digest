# Research Notes — 2026-12-16

Research window: Dec 13–16, 2026 (72h). Elapsed at write time: ~345s.

---

## YouTube coverage (past 7 days)

Searched all 8 channels from sources/youtubers.json:

- **@charlieautomates** — No December 2026 videos found in search results. Search indexing appears to lag for this channel. Skip this run.
- **@Chase-H-AI** — No December 2026 videos found. Last confirmed content: April 2026 "Top 10 Claude Code Skills, Plugins & CLIs." Skip this run.
- **@indydevdan** — No December 2026 video found. Most recent indexed: Feb 2026 (multi-agent orchestration with Opus 4.6). Skip this run.
- **@adrienaidesigner** — Not searched (time/domain constraints).
- **@simonscrapes** — simonwillison.net domain not resolving in this environment. Skip.
- **@UICollectiveDesign** — Not searched.
- **@DevelopersDigest** — Not searched.
- **@TechWithTim** — Not searched.

**Conclusion:** No YouTuber coverage confirmed for this 72h window. No `creator_buzz` signals available.

---

## GitHub trending (Dec 14–16, 2026)

### Star-catcher week of Dec 14 (from pahadiji/star-catcher/issues/72)
23 repos appeared that week. Top 10:
- **wrong-nebula/sculta** — 25k stars. Rust 3D modeling engine + MCP server for AI agents. Replaces headless Blender.
- **RitOnchain/awesome-claude-trading** — 4.5k stars. Claude trading resources list.
- **okimesem1983/blender-ai-mcp-addon** — 1.6k stars. Blender add-on with AI chat + MCP server for multi-agent workflows.
- **rinbayconra1977/mit-institute-free-ai-api** — 1.5k stars. Claims free API (suspicious MIT name, skip as unverifiable).
- **EL4CTEO/rust-blender-mcp** — 1.4k stars. Rust Blender MCP server.
- **erkamyaman/sleepytoken** — 1.4k stars. Uses leftover tokens overnight to build from notes.
- **NVlabs/nanolize** — 1.2k stars. NVIDIA Research: rewrites repos with 45-99% fewer tokens.
- **QwinkleTee/fastsh** — 1k stars. Rust MCP server + Windows command runner for AI agents.
- **mikutyan4/P-Accept** — 995 stars. ML paper acceptance estimator (not Claude-specific).

### Additional trending signals
- **KKKKhazix/khazix-skills** — ~24k stars, +1k this week (explainx.ai Dec 16). 7 skills for Claude Code + 40 other runtimes.
- **shanraisshan/claude-code-best-practice** — 69k+ stars, +160 on Dec 16 (kongchang.com). Day 4 trending.
- **NVlabs/nanolize** — Paper arXiv:2612.10354, submitted Dec 7. Getting attention this week. 45.3% average token reduction.

---

## Anthropic official

- **Claude Code v2.1.348** — Released Dec 15, 2026.
  - `UserPromptSubmit` hooks receive `attachments` (file paths for images/docs).
  - `CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP` for config recovery.
  - `Shift+Left` / `Ctrl+]` fullscreen navigation.
  - Copy conversation button (some cloud sessions).
  - `/memory` in some cloud sessions shows loaded CLAUDE.md files.
  - VS Code: Bash changes in auto/bypass mode show in Review Session Changes.
  - Breaking: auto memory no longer presents MEMORY.md as strict instructions.
  - Breaking: `/code-review` on Opus 5.5/Fable below max effort hides nits.

- **Claude Code v2.1.347** — Dec 14 (already in Dec 15 digest).

---

## Other high-signal items

- **mksglu/context-mode** — MCP plugin reducing context usage. Claims 99.96% reduction in one scenario (1M bytes → 393 bytes). 2.6k stars. 121k npm downloads/month.
- **forrestchang/andrej-karpathy-skills** — 205k stars, 24 skills. Not in past 7-day digests. Packages Karpathy LLM coding guidelines into CLAUDE.md + plugin.
- **NVlabs/nanolize** — Full install: `claude plugin marketplace add https://github.com/NVlabs/nanolize.git` + `claude plugin install nanolize@nanolize`. Run: `/nanolize:nanolize path/to/repo`. Token reductions: −19.8% to −99.2% across 23 repos.

---

## Recurring items still trending

- **obra/superpowers** — 336k stars. Day 4 (in Dec 10, 13, 15). Top by star count.
- **hesreallyhim/awesome-claude-code** — 52k stars. Day 41. The reference index.
- **elementalsouls/Claude-BugHunter** — 37.5k stars. Day 7. #2 GitHub monthly trending.

---

## Items skipped (dedup)

Already in past 7-day digests:
- addyosmani/agent-skills (Dec 10)
- shanraisshan/claude-code-best-practice (Dec 11, 13) — but resurfacing today; kept as recurring.
- google-labs-stitch-skills (Dec 10, 15)
- nutlope-hallmark (Dec 11, 13)
- claude-code-2-1-347 (Dec 15)
- Multiple others from Dec 10-15

Skipped as unverifiable or too low signal:
- rinbayconra1977/mit-institute-free-ai-api (fake MIT affiliation)
- erkamyaman/sleepytoken (237 stars)
- RitOnchain/awesome-claude-trading (niche, 4.5k)
