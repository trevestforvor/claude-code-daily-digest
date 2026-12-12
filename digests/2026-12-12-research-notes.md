# Research Notes — 2026-12-12

## YouTube coverage
Searched all 8 curated YouTubers for December 2026 uploads. No confirmed December 2026 video found from any of the following channels:
- @charlieautomates — no Dec 2026 results
- @Chase-H-AI — no Dec 2026 results (last confirmed: April 2026 "Top 10 Claude Code Skills, Plugins & CLIs")
- @adrienaidesigner — no Dec 2026 results
- @indydevdan — no Dec 2026 results (last confirmed: earlier 2026)
- @simonscrapes — no Dec 2026 results
- @UICollectiveDesign — no Dec 2026 results
- @DevelopersDigest — no Dec 2026 results
- @TechWithTim — no Dec 2026 results

**Non-curated coverage found:** AICodeKing covered mattpocock/skills on 2026-12-06 (openclawdatabase.com). mattpocock/skills was already covered in Dec 5 digest.

## Sources consulted
- github.com (trending, specific repos)
- search results for GitHub trending topics: claude-code, claude-skill, mcp-server, anthropic
- Reddit: search returned no specific r/ClaudeAI or r/ClaudeCode threads (site filter blocked)
- HN: hn.algolia.com not accessible from this session; web search surfaced older items only
- Anthropic: code.claude.com/docs/en/changelog (read full), claude.com/blog announcements
- Product Hunt: not accessible (network policy)
- linny006/trending-claude-skills (last updated Nov 2, stale)
- datnguyenquy94/news-radar issue #1367 (Claude Code v2.1.346 release details)
- plado.pages.dev/trending — not accessible
- dev.to — not accessible  
- skillselion.com — not accessible

## Key findings

### Claude Code releases (Dec 9–12)
- v2.1.346 (Dec 11): sandbox.allowNewRepositories for macOS, MCP results >50K chars saved to file (cost saving), `claude mcp get` hides secret tokens, OTEL_LOG_SYSTEM_PROMPTS env var, exit code 1 for skill build failures, fixed "Unknown skill" errors
- v2.1.345 (Dec 10): workflow resume with 'p', plan mode auto-decides explore/plan agents (already in Dec 11 digest)
- v2.1.341 (Dec 9): customHeadersHelper, /changelog rename, faster plugin loading (already in Dec 10 digest)

### New tools (never in any prior digest)
- heydamir/unslop: 29.4k stars, 2.0k forks. Turns vibecoded AI UI into designed interfaces. Design multi-pass: spacing → color → icons → copy → type → layout → motion. React, Vue, Svelte, Next.js, Tailwind, plain HTML/CSS.
- firebase/agent-skills: 546 stars (official Firebase). firebase-security-rules-auditor skill + others. Red-team approach to security rule auditing.
- cloudflare/skills: official Cloudflare, 25 skills. Workers, R2, D1, KV, Turnstile, web perf, Cloudflare One.
- workload-authorization-grant: Anthropic Dec 8 blog. OAuth-based agent identity standard. Co-authors: Anthropic, Okta, OpenAI, Ping Identity. IETF draft-carleton-workload-authz-grant.
- mohitagw15856/pm-claude-skills: 1.7k stars, 1,868 skills for PM/business workflows. 21 skills for always-on agents (Duet-ready). v90.0.0.
- makenotion/claude-code-notion-plugin: ~400 stars, official Notion plugin. notion-spec-to-implementation, notion-knowledge-capture, notion-workspace-plugin.

### Recurring items (still trending / significant update)
- thedotmack/claude-mem: 119.2k stars, v16.1.0 (Nov 2026). Last in digest Nov 30 (12 days). Persistent memory SQLite + Chroma. Now supports Claude Code, Gemini CLI, OpenCode, Codex, OpenClaw, Copilot.
- blader/humanizer: ~64k stars. Last in digest Nov 24 (18 days). Removes AI writing patterns.
- wshobson/agents: ~42k stars. Last in digest Nov 22 (20 days). 94 plugins, 199 agents, 7-harness adapter.
- hesreallyhim/awesome-claude-code: 52k+ stars (Aug 2026). Last in digest Nov 5 (37 days). 30+ categories curated list.

### Skipped (already covered in past 7 days)
- juliusbrussee/caveman (Dec 4, 5, 7, 8)
- mattpocock/skills (Dec 5)
- nextlevelbuilder/ui-ux-pro-max-skill (Dec 5)
- mvanhorn/last30days (Dec 5, 7, 8)
- cathrynlavery/diagram-design (Dec 5, 7, 8)
- obra/superpowers (Dec 7, 8, 10)

### Not included
- Claude Duet GA (Dec 10): claude.ai consumer feature, not Claude Code ecosystem
- Claude Managed Agents for Amazon Bedrock (Dec 2): enterprise cloud, not Claude Code specific
- anthropics/skills merged PRs (proofcore-contract-auditor, delivery-verification, notion-spec): could not confirm merges via API access denied

## Elapsed: ~700s / 1200s budget
