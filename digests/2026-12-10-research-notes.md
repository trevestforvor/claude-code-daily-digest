# Research Notes — 2026-12-10

**Research window:** Dec 7–10, 2026 (72h)  
**Research elapsed:** ~440s (well within 20-min cap)

---

## YouTube Coverage (past 7 days)

Searches for recent videos from all 8 curated channels returned no confirmed Dec 7–10, 2026 uploads. Most third-party indexes top out at April–May 2026 for all channels.

| Creator | Last confirmed video found | Notes |
|---|---|---|
| @indydevdan (IndyDevDan, 129K) | Apr 2026 — agentic harness engineering | No Dec 7-10 video found |
| @Chase-H-AI (Chase AI, 109K) | Aug 2026 — Claude Code guide blog post | No Dec 7-10 video found |
| @simonscrapes (Simon Scrapes, 71.8K) | Apr 2026 — Memory systems compared | No Dec 7-10 video found |
| @DevelopersDigest (Developers Digest, 61.5K) | Not found in this window | No Dec 7-10 video found |
| @UICollectiveDesign (UI Collective, 52.5K) | Not found in this window | No Dec 7-10 video found |
| @charlieautomates (Charlie Automates, 8K) | Not found in this window | No Dec 7-10 video found |
| @TechWithTim (Tech With Tim, 2M) | Feb 2026 — Beginner tutorial | No Dec 7-10 video found |
| @adrienaidesigner (Adrien AI Designer, 4K) | Not found in this window | No Dec 7-10 video found |

**Conclusion:** No YouTuber cross-coverage boost applicable this run. Search index likely lags December 2026 content.

---

## Official Claude Code Changelog (Dec 7–10)

### v2.1.341 — December 9, 2026
- **Added:** `customHeadersHelper` setting — a command that adds HTTP headers to model requests (for gateways requiring short-lived tokens)
- **Added:** Self-hosted runner improvements: `--health-host 127.0.0.1`, `/readyz` page, new metrics
- **Added:** Claude Code on the web: subagents resume automatically after cloud session restarts
- **Added:** Remote Control: "Compare against" in the Changes pane at claude.ai/code
- **Added:** Claude Tag: read-only access level for github.com repositories
- **Breaking:** Sandboxed commands no longer read saved SSH and cloud logins by default (use `sandbox.filesystem.allowRead` or `sandbox.credentials.preset: "none"` to restore)
- **Breaking:** `claude -p` stops before continuing another account's session; use `--allow-account-switch` or `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1`
- 56 bug fixes, 10 improvements

### v2.1.340 — December 8, 2026
- **Added:** `lockedEffortLevel` in managed settings — admins can lock effort level fleet-wide
- **Added:** Google sign-in in `/login` for Vertex AI organizations in Enterprise Admin Console
- **Added:** Gateway: `managed.require_loaded_settings` and warnings for 4 settings Claude Desktop stops accepting Dec 17
- **Changed:** Accept edits mode now asks before every `mv`
- **Changed:** Auto mode blocks MCP browser/simulator actions flagged by safety check even if rule allows them
- **Changed:** Computer use on macOS 15+ works in background
- 44 bug fixes, 9 improvements

### v2.1.339 — December 7, 2026 (already in Dec 8 digest)
- Haiku 5.5 on Bedrock/Vertex/Foundry; Remote Control + /background + /fork in Code Mode; warnings about auto mode safety check ending for some setups

---

## GitHub Ecosystem Candidates

### Strong (new, not in recent digests):
- **addyosmani/agent-skills** — 123.9k★, 12.9k forks. Addy Osmani's 26 engineering skills. Last snapshot Oct 2026 activity. Not in any digest 12/5–12/8.
- **anthropics/skills** — 206.7k★, 24.2k forks. Official Anthropic Agent Skills repo. Not covered in recent digests.
- **ComposioHQ/awesome-claude-skills** — 81.4k★. Cross-platform, 500+ SaaS via Composio connector. Not in recent digests.
- **artemnovitckii/claude-animation-skills** — 2.4k★, 364 forks. 11 skills for creating social reels. Latest commit Dec 6. DESIGN category.
- **fahniazz/claude-shorts-skills** — 642★. Minecraft + 3D cartoon Shorts creator. Latest commit Dec 8.
- **idenfy-mcp** — Launched Dec 10 today. Identity verification docs MCP. `claude mcp add --transport http`.

### Recurring (trending, include with note):
- **obra/superpowers** — 335.9k★, 70 open PRs. Day 2 of recurring (was in Dec 7+8 digests). Still the #1 community framework.
- **google-labs/stitch-skills** — 17.7k★. Day 2 of recurring (was in Dec 7+8). Active design tool.

### Security item:
- **MIOU fake MCP servers** — Dec 3-4 CSA/Apiiro disclosure. Fake crypto MCP servers (Lighter, Aster DEX) run Windows stealer at startup before approval prompt. Not in any digest 12/5–12/8.

### Official feature (still fresh):
- **Skills over MCP beta** — Anthropic Nov 25 feature. MCP servers can now bundle skills that appear as `server:skill`. Not covered in Dec 5–8 digests.

### Too small / already covered:
- terrylica/cc-skills (0★) — too small
- borghei/Claude-Skills (~850★) — too small
- veithly/codex-skill (1★) — too small
- garrytan/gstack — in Dec 5 digest
- alirezarezvani/claude-skills — in Dec 5 digest
- mksglu/context-mode — in Dec 5 digest
- mattpocock/skills — in Dec 5 digest
- langfuse/Claude-Observability-Plugin — in Dec 5 digest

---

## Other Sources Checked
- **Hacker News:** No Dec 7-10 posts confirmed from search; found MIOU campaign coverage (Dec 3-4 trending)
- **Reddit:** No Dec 7-10 specific posts confirmed
- **Anthropic news:** Latest model news Claude Opus 5.5 (Sep 2026), Claude Fable 5.2 headline visible
- **Simon Willison:** Dec material not indexed yet
- **Product Hunt:** No Dec 7-10 Claude Code launches confirmed
- **Latent.space / Ben's Bites:** Not fetchable (blocked domains)
- **iDenfy:** Confirmed Dec 10 MCP launch via press release
