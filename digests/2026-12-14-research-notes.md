# Research Notes — 2026-12-14

Elapsed research time: ~220s (well within 1200s cap).

## Sources checked
- Official changelog: code.claude.com/docs/en/changelog (read Dec 3–11 entries directly)
- GitHub search + aggregators (trendshift, ossinsight, skillselion, mcp.so, skillsllm, etc.)
- Reddit/HN: not directly accessible (network restrictions on hn.algolia.com); fell back to search
- Product Hunt: search only, no Dec 2026 launches found
- Blogs: simonwillison.net not accessible; vandeblaak.com not accessible; releasebot.io not accessible
- Accessible blogs: dev.to, medium.com via search; Firecrawl not accessible

## YouTube coverage (December 2026)

**@charlieautomates:** No confirmed December 2026 videos found in search results. Latest evidence is from Skool community (earlier in 2026).

**@indydevdan:** No December 2026 videos found. Newest confirmed content is Feb 2026.

**@Chase-H-AI:** No December 2026 videos found. Latest confirmed: May 2026 "10 new open-source Claude Code tools" roundup.

**@simonscrapes:** No December 2026 videos found. Last confirmed activity: June 2026.

**@UICollectiveDesign:** No December 2026 videos found in results.

**@DevelopersDigest:** No December 2026 videos found.

**@TechWithTim:** Confirmed a walkthrough of Claude Code setup, customization, and workflow tools; no specific December 2026 date confirmed.

**Result: No items this run receive a creator_buzz boost from confirmed YouTuber coverage.**

## Key findings by category

### Design
- **reanimate** (niazmorshed2007/reanimate): Reverse-engineers web animations frame by frame via headless Playwright. MIT-licensed. Listed on 5+ skill directories. ~3.7K stars per one Oct 2026 source. Featured in Dec 8 roundup as a top new skill.
- **rea-video** (JuneYaooo/rea-video): Reverse-engineers video shot-by-shot to production plan. Apache-2.0. ~12K stars per one aggregator (possibly stale). Also in Dec 8 roundup.

### Cost / Token
- **Community 400K controversy**: Claude Code 2.1.334 moved auto-compact threshold from 1M → 400K tokens. Surge of dev.to posts about "context lobotomization" (constraints dropped, skills forgotten).
- **zivtech/claude-cost-helpers**: Compact Safety — a PreCompact hook that fires before auto-compact. Direct community response to the 400K change.

### Anthropic Official (not yet covered in recent digests)
- **2.1.337** (Dec 4): `/plugin install <git address>` from any git URL/owner-repo shorthand; background skills support.
- **2.1.339** (Dec 7): Haiku 5.5 on Bedrock/Vertex/Foundry; `/background` and `/fork` in Code Mode; VS Code follow-up task suggestions; expanded mods API.

### New/Trending community items
- **alirezarezvani/claude-skills**: 410 skills, v2.14.20 Dec 3, ~29K stars (Nov 2026).
- **skills-mcp/skills-mcp**: Brings Claude's Skills pattern to any MCP-compatible agent.
- **alexaiarchitect/mcp-server-skills**: Audits/migrates MCP servers against pinned spec; 0.3.0 landed Dec 2.
- **Servosity/msp-skills**: 51+ MSP IT tools (PSA, RMM, backup, M365) for Claude Code + MCP.
- **affaan-m/everything-claude-code**: 232K+ stars (Jul 2026), still perennial top-of-ecosystem item.
- **GetBindu/awesome-claude-code-and-skills**: ~212K stars curated list.
- **linny006/trending-claude-skills**: Auto-updated trending leaderboard (15-min refresh).

### Items from Dec 8 roundup (most-starred new skills)
rea-video, pixelfx, opengame, 100x-engineer-skill, teardown, reanimate. URLs for pixelfx, 100x-engineer-skill, teardown not independently confirmed — excluded from JSON to avoid fabrication.

### Items skipped (in submissions.json or recent digests)
- obra-superpowers, hesreallyhim-awesome-claude-code, mattpocock-skills, elementalsouls-claude-bughunter, wshobson-agents, blader-humanizer, heydamir-unslop, nutlope-hallmark, etc.
- claude-code-2-1-346 (in Dec 12 digest), claude-code-2-1-345 (in Dec 11 digest), claude-code-2-1-341/340 (in Dec 10 digest)

## Network restrictions noted
gitstock.org, hn.algolia.com, stackpicks.dev, releasebot.io, maximem.ai, firecrawl.dev, vandeblaak.com not accessible in this cloud session's network policy. All findings are from web search + code.claude.com.
