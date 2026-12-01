# Research Notes — 2026-12-01

## YouTube Coverage

Checked all 8 curated creators. No confirmed Dec 2026 uploads found for any channel via web search (site: searches returned third-party aggregators, not YouTube directly). Last confirmed content per creator:

- **@charlieautomates (Charlie Automates):** Nov 29 — claude-x-jev skill (408x cost reduction via Jev decision model). This was already in the Nov 29 digest.
- **@indydevdan (IndyDevDan):** Last confirmed Feb 2026 — Multi-agent Orchestration with Opus 4.6, Tmux and Agent Sandboxes.
- **@Chase-H-AI (Chase AI):** Last confirmed April 2026 — Top 10 Claude Code Skills, Plugins & CLIs roundup.
- **@TechWithTim (Tech With Tim):** Last confirmed Aug 2026 — AI Agent Builders course announcement.
- **@simonscrapes (Simon Scrapes):** Last confirmed June 3, 2026 — Team Agentic OS architecture.
- **@UICollectiveDesign (UI Collective):** No recent content confirmed.
- **@DevelopersDigest (Developers Digest):** No recent content confirmed. Site does have Claude Code content in highlights.
- **@adrienaidesigner (Adrien AI Designer):** No recent content confirmed.

**Creator buzz this run:** No multi-creator viral signals. Single-creator confirmation: @charlieautomates covered claude-x-jev (from Nov 29 digest).

## Key Findings

### Official (Anthropic)

**Claude Code 2.1.333 — Nov 30, 2026** (confirmed from official changelog at code.claude.com)
- 32 improvements, 163 bug fixes
- `/code-review` now follows root `REVIEW.md` on default branch
- Workflow stop-one-agent-while-others-continue feature
- Scheduled tasks now run up to **30 days** (up from 7)
- New Built-in plugin tab + `claude plugin validate` Runs list
- OpenTelemetry: mods can send `claude_code.plugin_event` records
- `computer-use` is now a reserved skill name on Macs
- VS Code: `claudeCode.newLook` setting, voice dictation timeout 60s (up from 15s), session limit 10 min (up from 2)
- Notable fixes: git status hang (now continues after 30s), memory growth on Linux file churn, many WIndows/WSL fixes

### High-Momentum Carryovers from Nov 29 (not in Nov 30 digest)

- **cathrynlavery/diagram-design**: ~76.2k stars (blockchain.news Nov 25: 72.7k; GitHub page shows ~76.2k). Still #1 momentum skill. Day 4 since first appearance Nov 28.
- **obra/superpowers**: ~310k+ stars. Day 12. Steady.
- **mvanhorn/last30days-skill**: 75.6k stars. Day 17. Very popular.
- **charlesdove977/claude-x-jev**: Day 3. Cost skill @charlieautomates.
- **christian-katzmann/app-it**: Day 3. Mac app wrapper for local web projects.
- **addyosmani/agent-skills**: 106k stars. Day 4. Google Chrome lead.
- **jeffallan/claude-skills**: 12.6k stars. Day 3. v0.5.0 spec-driven workflow.
- **alirezarezvani/claude-skills**: 30.6k stars. Day 10. 434 skills mega-collection.
- **travisjneuman/.claude**: Day 5. 183 skills.
- **google-labs-stitch-skills**: ~8k stars. Day 4. Design-to-code MCP.
- **mcp-experimental-ext-skills**: 840 stars. Day 5. Official MCP Skills reference.
- **elementalsouls/Claude-BugHunter**: 24.2k stars. Day 17. Bug bounty.
- **glebis/claude-skills**: 416 stars. Day 5.
- **rdmgator12/awesome-claude-plugins**: 535-entry directory. Day 5.

### Dedup against Nov 30 digest

Nov 30 contained: alchaincyf-huashu-design, google-elephant-goldfish-model, anthropic-skills-over-mcp-nov24, thedotmack-claude-mem, egonex-ai-understand-anything, ayghri-i-have-adhd, coreyhaines31-marketingskills, k-dense-ai-scientific-agent-skills, obsidianmd-obsidian-skills, alchaincyf-nuwa-skill, voltagent-awesome-agent-skills, nanocoai-nanoclaw, othmanadi-planning-with-files, internet-court-skill, tradermonty-claude-trading-skills.

No conflicts with today's planned items.

### GitHub Trending (Dec 1 2026)

GitHub trending today is dominated by general OSS (rustdesk, n8n, svelte) — no Claude-specific tools trending today. PostHog (18 stars/day) mentions MCP. No new Claude ecosystem entries.

### Other Signals

- **Claude Code Advent Calendar:** A Dec 2025 "#claude_code_advent_calendar" on X by user oikon48 is confirmed but no Dec 2026 edition found yet.
- **jeremylongshore/claude-code-plugins-plus-skills v4.13.0**: "12 SaaS skill packs (288 skills)" listed as "6 hours ago" on newreleases.io — could be Dec 1 release, but v4.14.0 already exists so date unclear. Not included; could not verify exact release date.
- **HN direct access:** news.ycombinator.com and hn.algolia.com not accessible from this cloud session's network policy. Could not check past 72h HN threads directly.

## Items Dropped from Prior Digests

- **opus-4-8-fast-mode-eol**: Deadline was yesterday (Nov 30). Now past, removed.
- **claude-install-as-app**: Day 7+ on Nov 29. Aging, dropped for today.
