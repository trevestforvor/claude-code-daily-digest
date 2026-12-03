# Research Notes — 2026-12-03

## Timer
Research started at run time. Elapsed at writing: ~310s / 1200s limit.

## YouTube Coverage (Past 7 Days)

Searched all 8 channels. No December 2026 videos confirmed from any channel — the search engine returned mostly cached/third-party aggregate pages rather than live YouTube results. Network policy blocks direct youtube.com and sozai.app/Social fetches.

| Creator | Subscribers | Dec 2026 Content Found |
|---|---|---|
| Tech With Tim | 2M | No Dec 2026 content found |
| IndyDevDan | 129K | Last indexed content Feb 2026 |
| Chase AI | 109K | Last indexed content May 2026 |
| Simon Scrapes | 71.8K | No Dec 2026 content found |
| Developers Digest | 61.5K | No Dec 2026 content found |
| UI Collective | 52.5K | No Dec 2026 content found |
| Charlie Automates | 8.1K | No Dec 2026 content found |
| Adrien AI Designer | 4.1K | Not searched |

**Conclusion:** No YouTuber creator_buzz signals this run — all searches returned pre-Dec content. Skip creator_buzz fields in digest.

## High-Signal Items Found

### New Items (not in past 7-day digests or submissions.json)

1. **Claude Code 2.1.335** (Dec 3, 2026 — today)
   - Source: code.claude.com/docs/en/changelog
   - `claude mcp add --web` — adds remote MCP server as claude.ai connector from terminal
   - New `Interrupt` hook event (fires when turn is interrupted)
   - `/claude-api harness-audit` command
   - File path click to view beside chat (fullscreen/git repos)
   - Tab completion for `/model`, `/effort`, `/mcp`, `/advisor`, `/tui`, `/color`
   - `/access` command (shows verification programs)
   - Linux: `/desktop` and `claude --desktop`
   - Computer use improvements (macOS safer rules, 2h approvals)
   - Windows: `disableWindowsBashCommandSplit` managed setting

2. **n8n-io/nod** — open-source personal agent from n8n team
   - 6.5k stars, +2,709 this week (GitHub trending weekly claude-code topic)
   - Works across Gmail, Calendar, Slack, Notion, real websites
   - Has its own browser + computer; privacy-first (local storage, vault)
   - Approval before sending; model choice (many providers)
   - Apache 2.0, macOS 14+; Windows/Linux in preview
   - Install: clone from https://github.com/n8n-io/nod

3. **GoogleChrome/modern-web-guidance-src** — web platform expertise for coding agents
   - 12.5k stars, +1,420 this week
   - Embeds modern web best practices into agent context
   - 277 modern patterns, 209 real-world use cases
   - CLI: `search`, `retrieve`, `legacy-scan` commands
   - Requires Node.js 22+, Apache 2.0
   - npm: `npx modern-web-guidance` (from README/docs.univer.ai equivalent)

4. **meta/astryx** — Meta's agent-ready open-source design system
   - 34.7k stars, +1,429 this week
   - React 19+, StyleX, 150+ accessible components
   - `init` command writes `AGENTS.md` + `CLAUDE.md` so agents build with it
   - 7 ready-made themes, `swizzle` command to copy component source
   - No styling lock-in (Tailwind, CSS modules, plain CSS compatible)
   - Install: `npm install @meta/astryx`

5. **ChromeDevTools/chrome-devtools-mcp** — Chrome DevTools as MCP server
   - 60.3k stars, +922 this week
   - Performance traces, network analysis, screenshots, console messages
   - Uses Puppeteer for reliable browser automation
   - MCP config: `npx -y chrome-devtools-mcp@latest`
   - Apache 2.0

6. **alibaba/open-code-review** — hybrid AI code review CLI
   - 58k stars, +1,678 this week (from GitHub trending)
   - Deterministic pipelines + LLM agents
   - 5-15x fewer tokens than mainstream coding agents (per paper)
   - Works with GitHub, GitLab, Gerrit, Claude Code, Codex, Cursor
   - Delegation Mode: your coding agent runs the review (no OCR API key needed)
   - npm: `@alibaba-group/open-code-review`, Git 2.41+

7. **dream-num/univer** — AI-enabled office SDK with Claude skills
   - 32.5k stars, +731 this week
   - Office SDK with editing, calculation, collaboration
   - Official Claude Code skills: `univer-cli` for .univer spreadsheet automation
   - Install skill: `npx skills add dream-num/skills --skill univer-cli`

### Recurring Items (still trending strongly)

8. **mvanhorn/last30days-skill** — HIGHEST trending item this week
   - 80k stars, **+4,684 this week** (by far the highest)
   - Previously: Nov 26, Nov 28, Nov 29, Dec 1 digests (4× in 7 days)
   - Researches topics across Reddit, X, YouTube, HN, 15+ sources

9. **google-labs-code/stitch-skills** — still very hot
   - 16k stars, +2,668 this week
   - Previously: Nov 29, Dec 1 digests

10. **kajisho5/ffmpeg-skill** — still gaining strongly
    - 14k stars, +2,675 this week
    - Previously: Nov 28 digest only

11. **obsidianmd/obsidian-skills**
    - 56k stars, +2,082 this week
    - Previously: Nov 26, Nov 30 digests

12. **backnotprop/plannotator**
    - 16k stars, +1,177 this week
    - Previously: Nov 26 digest only

## Also Noted (not included)

- **Claude Code 2.1.334** already in Dec 2 digest
- **Skills over MCP beta** (2.1.332) already in Nov 30 digest as "anthropic-skills-over-mcp-nov24"
- **jiwoochris/artex-global** (penetration testing) — AGPL-3.0, security tool, skip
- **Peekaboo** — no Dec 2026 version confirmed, skip
- **emilkowalski prototype skill** — in submissions.json (emilkowalski-skill)
- **dream-num/skills** — the skills repo linked from dream-num/univer; univer is the primary
- **alibaba/open-code-review** dataviz/APCA — small changelog item, rolled into 2.1.335 note

## Blocked External Sources
- producthunt.com — DNS not resolvable in this environment
- releasebot.io — DNS not resolvable
- simonwillison.net — DNS not resolvable
- sozai.app — DNS not resolvable
- technology.org — DNS not resolvable
- bensbites.com — DNS not resolvable
- hn.algolia.com — DNS not resolvable
