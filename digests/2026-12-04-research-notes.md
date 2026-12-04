# Research Notes — 2026-12-04

## YouTube Coverage (last 7 days)

Searched all 8 channels from sources/youtubers.json. No December 2026 videos found for any channel via web search.

- **@charlieautomates**: Last verifiable activity was Dec 1 (charlesdove977/claude-x-jev was attributed to them). No new videos found this week.
- **@Chase-H-AI (Chase AI)**: Last confirmed content was an April–May 2026 roundup. No December 2026 uploads found.
- **@adrienaidesigner**: Not checked individually — no results surfaced.
- **@indydevdan**: No December 2026 videos found. Last referenced content was March 2026.
- **@simonscrapes**: No December 2026 videos found. Last indexed was June 2026 "Team Agentic OS" video.
- **@UICollectiveDesign**: No December 2026 videos found. Last referenced video was March 2026 design workflow.
- **@DevelopersDigest**: Not searched individually.
- **@TechWithTim**: Not searched individually.

**Conclusion**: No new creator buzz to surface this run. Skip `creator_buzz` on all items.

---

## Sources Checked

- **code.claude.com/docs/en/changelog** — Full Dec 2026 changelog extracted (2.1.336, 2.1.335, 2.1.334)
- **github.com/topics/claude-code?o=desc&s=updated** — Recently updated repos (all Dec 4, 2026)
- **github.com/linny006/trending-claude-skills** — Trending tracker (last updated Nov 2, 2026, stale)
- **github.com/trending** — General trending (no claude-code items on today's list)
- **Search: "Skills over MCP"** — Anthropic feature announced Nov 24, 2026, still fresh
- **Search: caveman skill** — ~97–99k stars, strong cost momentum
- **Search: reddit / HN** — No fresh Dec 2026 community threads found

---

## Candidate Items Found

### Anthropic Official
1. **Claude Code 2.1.336** (Dec 3) — Enterprise Admin Console hooks org-level application, Remote Control answers permission prompts, `claude plugin validate`, `$.process.open` and `view.isScrolledBack` for mods, VS Code improvements
2. **Skills over MCP (beta)** (Nov 24) — Skills from MCP servers appear in `/` menu as `server:skill`. Available for Pro/Max/Ultra, requires CC 2.1.331+. Still being adopted.
3. **MCP Tasks + Elicitation GA** (Nov 24) — Reached general availability same day as Skills over MCP beta.

### Cost/Token
4. **JuliusBrussee/caveman** (~99k stars) — Claude Code skill that makes agent answer in terse caveman-style prose; ~65% output token reduction. Verified real with strong community testing.
5. **yetone/magpie** (45.7k stars, go install) — Local gateway that pools Claude, ChatGPT, Copilot, GLM subscriptions; switches when one quota runs out. Privacy masking, usage tracking.

### Viral (high stars, recently active)
6. **stablyai/orca** (156k stars) — Desktop app for running a fleet of bots (Claude Code, Codex, Grok, etc.) with your own subscriptions. MIT, ships mobile app.
7. **pingdotgg/t3code** (89.3k stars) — Open-source control plane for coding agents; run agents on your machine, approve steps from phone. brew/winget install.
8. **paperclipai/paperclip** (119k stars) — Open-source app for managing agents at work.

### New/Novel (last 72h)
9. **eliorpom-cmd/antipode** (43 stars, Dec 4) — Claude Code plugin that uses your unused weekly limit to work on public GitHub projects that asked for help. Delivers PRs to owners.
10. **LemurDaniel/claude-unwire** (0 stars, Nov 2026) — Reverse-engineers a web UI's undocumented HTTP API into OpenAPI spec + CLI.
11. **JlassiRafet/IGris** (6 stars, Dec 4) — Rust terminal orchestrator: one agent builds, another reviews, tests decide the winner.
12. **myrialabs/clopen** (66 stars, Dec 4) — All-in-one workspace for AI coding agents.
13. **incident-io/skills** (3 stars, Dec 2) — Official incident.io MCP + skills marketplace; incident response/on-call skills.

### Recurring Items
14. **cathrynlavery/diagram-design** (~76k stars, Day 7) — Still strong growth.
15. **mvanhorn/last30days-skill** (~80k stars, Day 20) — Still #1 trending.

---

## Dedup Check

None of the above items appear in submissions.json.

Previously covered (do NOT include again unless recurring):
- Dec 3: alibaba-open-code-review, meta-astryx, n8n-nod, google-labs-stitch-skills, kajisho5-ffmpeg-skill, claude-code-2-1-335, chromedevtools-chrome-devtools-mcp, googlechrome-modern-web-guidance, obsidianmd-obsidian-skills, backnotprop-plannotator, dream-num-univer
- Dec 2: dembrandt, graphify, claude-code-2-1-334, reticlehq-reticle, epicgames-unreal-engine-skills, slackapi-slack-skills-plugin, anthropic-claude-code-security-review, qingyuna-answer-me-with-html, rohitg00-awesome-claude-code-toolkit, the911fund-skill-of-skills, daymade-claude-code-skills, michael-denyer-pstack-claude
- Dec 1: obra-superpowers, addyosmani-agent-skills, cathrynlavery-diagram-design (Day 4→7), jeffallan-claude-skills, alirezarezvani-claude-skills, travisjneuman-dot-claude, mcp-experimental-ext-skills, mvanhorn-last30days (Day 17→20), elementalsouls-claude-bughunter, glebis-claude-skills, christian-katzmann-app-it, charlesdove977-claude-x-jev, claude-code-2-1-333

---

## Ranking Decision (top 15)

Rank criteria: (1) Design, (2) Cost/Token, (3) Viral, (4) Anthropic official, (5) general

Final order:
1. claude-code-2-1-336 (Anthropic official, Dec 3 — missed by yesterday)
2. skills-over-mcp-beta (Anthropic feature, still fresh/being adopted)
3. juliusbrussee-caveman (cost, ~99k stars)
4. stablyai-orca (viral, 156k stars)
5. pingdotgg-t3code (viral, 89.3k stars)
6. yetone-magpie (cost, 45.7k stars)
7. paperclipai-paperclip (viral, 119k stars)
8. cathrynlavery-diagram-design (design, recurring Day 7)
9. mvanhorn-last30days (viral/research, recurring Day 20)
10. eliorpom-cmd-antipode (novel, 43 stars but unique concept)
11. LemurDaniel-claude-unwire (utility, reverse-engineers APIs)
12. JlassiRafet-IGris (workflow, Rust orchestrator)
13. incident-io-skills (official integration)
14. myrialabs-clopen (productivity, 66 stars)
15. google-labs-stitch-skills (design, recurring Day 7 — covered Dec 3 so skip; substitute alirezarezvani-claude-skills recurring Day 13)
