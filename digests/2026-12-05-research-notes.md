# Research Notes — 2026-12-05

## YouTube coverage

Searched all 8 curated channels for December 2026 content:

- **@charlieautomates** — No December 2026 content found (search only returned skool.com mirrors and older content).
- **@Chase-H-AI** — No December 2026 content found. Most recent indexed Chase AI content is from May 2026 (10 new open-source Claude Code tools roundup) and August 2026 blog post.
- **@adrienaidesigner** — Not searched (time constraint); would search next run.
- **@indydevdan** — No December 2026 content found. Most recent was February 9, 2026 (Claude Code Multi-Agent Orchestration with Opus 4.6).
- **@simonscrapes** — No December 2026 content found. Most recent indexed content is April 2026.
- **@UICollectiveDesign** — Not searched (time constraint).
- **@DevelopersDigest** — Not searched (time constraint).
- **@TechWithTim** — Not searched (time constraint).

**Conclusion:** No confirmed YouTuber coverage from curated channels this week (Dec 2–5). No creator_buzz fields added to digest items.

---

## Anthropic Changelog

Confirmed from code.claude.com/docs/en/changelog:

- **2.1.337 (Dec 4, 2026):** `/plugin install` now accepts `git@`, `https://`, or `owner/repo` directly; background skills support; mod UI gains picture cards and `overflowY="scroll"`.
- **2.1.336 (Dec 3):** Already in Dec 4 digest. Enterprise Admin Console hooks/status line, Bedrock sign-in, plugin validate `--strict`.
- **2.1.335 (Dec 3):** Already in Dec 3 digest. `claude mcp add --web`, Interrupt hook, `/access` command.
- **2.1.334 (Dec 1):** Already in Dec 2 digest. Auto-compact lowered to ~400K on 1M models, `/model` search box, REVIEW.md support in `/code-review`.

---

## High-Signal Sources Summary

### GitHub — Confirmed new items (not in recent digests or submissions.json):

| Repo | Stars | Category | Note |
|---|---|---|---|
| mattpocock/skills | 340.2k | skill | Never appeared despite being #2 by stars |
| garrytan/gstack | 142.6k | cost | Dec 2 release (v1.106.4.0, Core-10) |
| nextlevelbuilder/ui-ux-pro-max-skill | 159.3k | design | Not previously digested |
| mksglu/context-mode | 34.9k | cost/mcp | 99.4% context reduction, active Dec 5 |
| langfuse/Claude-Observability-Plugin | 32 | mcp | Official Langfuse partnership |

### Recurring items (still trending):

| Repo | Last appeared | Note |
|---|---|---|
| cathrynlavery/diagram-design | Dec 4 (Day 7) | Day 8, ~80k stars |
| juliusbrussee/caveman | Dec 4 (new) | Day 2, 99k stars |
| mvanhorn/last30days-skill | Dec 4 (Day 20) | Day 21, ~80k stars |
| alirezarezvani/claude-skills | Dec 4 (Day 13) | Day 14, v2.14.20 Dec 3 |

### Items fading / dropped:

- elementalsouls/Claude-BugHunter (was Nov 28–Dec 1, dropped 4 days)
- obra/superpowers (was Nov 28–Dec 1, dropped 4 days)
- thedotmack/claude-mem (was Nov 30, dropped)
- reticlehq/reticle, QingYunA/answer-me-with-html, michael-denyer/pstack-claude (was Dec 2, dropped Dec 3–4)

### Reddit/HN:

Reddit (r/ClaudeAI, r/ClaudeCode): search engine returned no actual threads. hn.algolia.com not accessible (outside allowed domains).

HN via web search: found reference to "MCP server that reduces Claude Code context consumption by 98%" with 538+ points — confirmed as mksglu/context-mode (34.9k stars).

### Product Hunt / Blogs:

No December 2026 Product Hunt launches confirmed. releasebot.io and gradually.ai not accessible.

simonwillison.net: most recent Claude Code post was Nov 17, 2026.

### HyperFrames exclusion:

heygen-com/hyperframes (96.1k stars, AI video editor, HTML→MP4) is in submissions.json — SKIP.

---

## Sources accessed

- code.claude.com/docs/en/changelog ✓
- github.com/mattpocock/skills ✓
- github.com/garrytan/gstack ✓
- github.com/nextlevelbuilder/ui-ux-pro-max-skill ✓
- github.com/mksglu/context-mode ✓
- github.com/langfuse/Claude-Observability-Plugin ✓
- github.com/elementalsouls/Claude-BugHunter ✓
- github.com/reticlehq/reticle ✓
- linny006/trending-claude-skills (data from Nov 2, 2026)
- Multiple web searches for YouTube, Reddit, HN, GitHub trending
