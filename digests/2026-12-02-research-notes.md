# Research Notes — 2026-12-02

## YouTube Coverage

YouTube direct fetch was blocked (not in allowed network domains). Searched via web search instead.

### @charlieautomates
- Nov 3, 2026: Short on using Claude Code on phone
- Nov 2, 2026: Short on "5 Claude Skills That Create Videos"
- Earlier (Jun 23): "Start Looping Claude Code" short
- No confirmed December 2026 uploads found

### @Chase-H-AI (Chase AI)
- No December 2026 video found via search
- Last confirmed coverage: May 2026 roundup of 10 new open-source Claude Code tools
- chaseai.io has blog posts on skills/plugins

### @indydevdan
- No December 2026 video found
- Last confirmed: Feb 9, 2026 — Claude Code Multi-Agent Orchestration with Opus 4.6

### @simonscrapes, @UICollectiveDesign, @DevelopersDigest, @TechWithTim
- No December 2026 coverage confirmed from these channels

**Conclusion:** No YouTuber coverage confirmed for specific items this week. YouTube domain is blocked for direct fetch.

---

## Official Anthropic Sources

### Claude Code 2.1.334 (December 1, 2026)
- `/model` command gets search box when >25 models
- Auto-compact default window changed on most current 1M models
- VS Code "new look": Mermaid diagram rendering, "Try again" button, "Review Session Changes" command
- Claude Code on the web: Git providers setting for organizations, one-time scheduled tasks, Rewind confirmation
- 201 bug fixes
- Source: https://code.claude.com/docs/en/changelog

### Claude Code 2.1.333 (November 30, 2026) — ALREADY IN SKIP LIST
- /code-review supports REVIEW.md files

### Claude Code 2.1.332 (November 25, 2026) — ALREADY IN SKIP LIST
- Skills from MCP servers (beta)

### Claude Code Security Review (GitHub Actions)
- Launched August 2025 but surfaced again with "blocks vulnerable code" framing (GBHackers Dec 2026)
- Scans PRs automatically for vulnerabilities
- Repo: https://github.com/anthropics/claude-code-security-review
- Available to all Claude Code users on paid plans

---

## GitHub — Verified New/Trending Items

### Graphify-Labs/graphify — ~156k stars
- Codebase → queryable knowledge graph
- /graphify skill works in Claude Code, Cursor, Codex, Gemini CLI
- Local AST parsing (tree-sitter), no LLM, no data leaves machine
- YC S26, confirmed trending since mid-2026
- Last commit: Nov 28, 2026
- Install: `uv tool install graphifyy && graphify install`

### dembrandt/dembrandt-skills — 251 stars (DESIGN item)
- 45 UX/design-system skills for agents
- Brand identity, design tokens, layout, components, accessibility (WCAG 2.2 AA)
- Works via `npx skills add dembrandt/dembrandt-skills --all` or /plugin
- Available on Claude Code, Cursor, Codex, Copilot

### EpicGames/unreal-engine-skills-for-claude-code-plugin — 2.1k stars
- Official Epic Games plugin (June 2026 launch)
- MCP-driven Unreal Editor control, 30+ toolsets, Blueprints, Niagara, Sequencer
- Install: `/plugin install unreal-engine-skills-for-claude-code@claude-plugins-official`

### slackapi/slack-skills-plugin — 177 stars
- Official Slack API organization plugin
- 9 skills + 5 slash commands + Slack MCP server
- Updated Nov 27, 2026
- Install: `/plugin marketplace add slackapi/slack-skills-plugin && /plugin install slack@slack`

### reticlehq/reticle — 1.3k stars
- AI agent verification tool — drives real browser/desktop apps, returns pass/fail/unknown verdicts
- CI gate for saved flows
- Install: `npx @reticlehq/server init`

### rohitg00/awesome-claude-code-toolkit — 2.9k stars, 1.2k forks
- 135 agents, 35 skills, 42 commands, 176+ plugins, 20 hooks, 15 rules
- Access to 400k+ skills through SkillKit marketplace
- Licensed Apache-2.0

### QingYunA/answer-me-with-html — ~4,490 stars
- Skill that converts AI answers to single readable HTML visual explainers
- Multiple directories list it, last updated 2026-10-26
- 87% faster comprehension cited by AlphaSignal review

### the911fund/skill-of-skills — 91 stars
- Quality-ranked discovery engine for skills, plugins, MCP servers
- Covers Claude Code, Codex, Cursor, Windsurf, Cline
- Site: skills.911fund.io

### daymade/claude-code-skills — ~1.1k stars
- Professional skills marketplace
- Commit dated Dec 2, 2026 per web search results
- Marketplace add: `claude plugin marketplace add https://github.com/daymade/claude-code-skills`

### michael-denyer/pstack-claude — 3,733 stars (from linny006 trending leaderboard, Nov 2)
- Versions of Poteto's pstack for Claude Code, Codex, Copilot, Gemini CLI, and other agents
- Context/stack inspection for coding agents

---

## Items SKIPPED (in existing digest or submissions)
- claude-code-v2-1-332-mcp-skills (in skip list)
- claude-code-2-1-333 (in skip list)
- elementalsouls-claude-bughunter (in skip list)
- czlonkowski-n8n-skills (in skip list)
- rdmgator12-awesome-claude-plugins (in skip list)
- oh-my-openagent — skipped due to Anthropic ToS concerns, custom license, and account issues
- Claude-Guardian (DUNHKpcc) — skipped (promotes proxy/VPN services and paid partner referrals)

---

## Other Sources Checked
- HN Algolia: domain blocked
- Reddit: no direct access, general coverage only
- Product Hunt: domain blocked
- dev.to: domain blocked
- simonwillison.net: domain blocked
- trendshift.io: domain blocked
- YouTube direct: domain blocked
- Latent.space / Ben's Bites: no December 2026 issues found in search results
