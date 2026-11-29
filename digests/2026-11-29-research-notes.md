# Research Notes — 2026-11-29

## Research window
- Start: 2026-11-29T17:10:08Z
- Elapsed at writing: ~365s (~6 min of 1200s budget)

## YouTube coverage
Checked all 8 channels from sources/youtubers.json against November 2026 content.
Sites charlieautomates.com and chaseai.io were blocked by network policy, so coverage is from search results only.

| Channel | November 2026 activity | Tools/repos mentioned |
|---|---|---|
| @charlieautomates (8k subs) | Blog posts confirmed from site search: covered claude-x-jev skill (claudesdove977/claude-x-jev — his own project), "GSD + Claude Code = UI Builder", "SEED + PAUL meta". No specific November video date confirmed (site blocked). | charlesdove977/claude-x-jev |
| @Chase-H-AI (109k subs) | Blog article "17 Best Claude Code Plugins, Skills & CLIs (2026)" dated ~Nov 19, 2026 on chaseai.io — highlighted Skill Creator as top pick. Skill benchmarking article from Nov 17 tested 5 most popular plugins, every one cost more. No specific YouTube video confirmed. | Skill Creator skill |
| @indydevdan (129k subs) | 0 uploads noted in automated watch routine (GitHub issue dated Nov 26). No November 2026 videos found. | None |
| @simonscrapes (71.8k subs) | No November 2026 content found. | None |
| @UICollectiveDesign (52.5k subs) | No November 2026 content found. | None |
| @DevelopersDigest (61.5k subs) | Site blocked; search results suggest regular releases but nothing confirmed. | None |
| @TechWithTim (2M subs) | No November 2026 content found. | None |
| @adrienaidesigner (4k subs) | No November 2026 content found. | None |

**Viral cross-coverage (2+ YouTubers same week):** None confirmed this run. No single repo was covered by 2+ channels in past 7 days.

## Claude Code Official Changelog (Nov 2026)
Full official changelog from code.claude.com/docs/en/changelog — versions present in past 7 days digests already (2.1.326-332 all covered). All major versions already in digest history.

Key features already covered in past 7 days:
- v2.1.332 (Nov 25): Skills from MCP servers (beta) → `claude-code-v2-1-332-mcp-skills`
- v2.1.331 (Nov 23): Code Mode on cloud terminals → `claude-code-v2-1-331`
- v2.1.330 (Nov 20): easel charts mod; /loop up to 30 days → `claude-code-v2-1-330-easel`
- v2.1.328-329 (Nov 19): Auto mode expansions; /tasks improvements → `claude-code-v2-1-328-329`
- v2.1.326-327 (Nov 17): VS Code "Add to Chat"; mcp add-json stdin → `claude-code-v2-1-326-327`

## Claude.ai / Anthropic Official Features
Not Claude Code itself, but from support.claude.com release notes:
- **Nov 24**: "Install artifacts as apps" (beta) — turn any Claude artifact into a Mac or Windows native app. Requires Claude Desktop ≥6.28899.0. Rolls out on all plans. NOT in any past 7-day digest → NEW item.
- **Nov 24**: Monthly Recaps out of beta; can include Claude Code sessions
- **Nov 24**: Send files to connected apps (beta)
- **Nov 20**: Computer use beta on Team/Enterprise
- **Nov 12**: Claude Meetings beta (Google Meet integration)

## Repos researched

### New (not in past 7 days)
- **charlesdove977/claude-x-jev** — 104 stars. Claude Code skill pairing Claude with Jev (TypeSafe's decision model on OpenRouter) for fast, cheap, typed decisions. 408x cheaper than Opus for single-label tasks. 13 slash commands. By Charlie Automates / @charlieautomates. @charlieautomates covered this on their blog. install: `npx claude-x-jev install --with-commands`
- **Christian-Katzmann/app-it** — 217 stars. Claude Code plugin that turns local web projects or hosted web apps (including Claude Artifacts) into Mac Dock apps without Electron/Tauri. Swift WebKit shell, universal binary, no telemetry. install: `claude plugin marketplace add Christian-Katzmann/app-it && claude plugin install app-it@app-it`
- **Jeffallan/claude-skills** — 12.6k stars. 71 specialized skills for full-stack devs. v0.5.0 (recent) added spec-driven workflow: tickets → specs → tests → merged PRs. 12 skill categories, 393 reference files, goal runs (unattended). install: `/plugin marketplace add jeffallan/claude-skills && /plugin install fullstack-dev-skills@fullstack-dev-skills`

### Recurring (in past 7 days, still trending)
- **opus-4-8-fast-mode-eol** — Day 6. Deadline is TOMORROW Nov 30.
- **cathrynlavery/diagram-design** — Day 2 (first in Nov 28). +1,600 stars today. Still #1 daily gainer.
- **obra/superpowers** — Day 10. +890 stars today. 323k total.
- **mvanhorn/last30days** — Day 14. 75.6k stars, +5,302/week. #1 weekly gainer.
- **elementalsouls/Claude-BugHunter** — Day 14. 24.2k+ stars. Security-community word-of-mouth.
- **alirezarezvani/claude-skills** — Day 7. 30.6k stars.
- **mcp-experimental-ext-skills** — Day 3. Official MCP Skills reference impl (SEP-2640).
- **travisjneuman/.claude** — Day 3. Drop-in ~/.claude config.
- **glebis/claude-skills** — Day 3. 416 stars, 100+ skills.
- **addyosmani/agent-skills** — Day 2 (from Nov 28, no recurring_note there → Day 2 today). 106k stars.
- **janestreet/agent_skills** — Day 2 (from Nov 28, no recurring_note → Day 2 today). 383 stars.

### Skipped (too low stars / insufficient signal)
- ydmitry/skill-finder — 1 star
- obeone/claude-skills — 4 stars
- patrickquijano/claude-dev-kit — 0 stars
- Allmight97/agents personal-skills — no star count found

### Already in past 7 days (would be repeat without compelling recurring note)
- ayghri/i-have-adhd — yes, in past 7 days
- Leonxlnx/taste-skill — yes, in past 7 days
- claude-code-v2-1-332 through v2-1-326 — all covered

## Items skipped per guardrails
- claudexia.tech (Russian-language blog) — secondary source only, no unique data
- TikTok — skipped per instructions
- X/Twitter — skipped per instructions
- Facebook — skipped per instructions
