# Agent Instructions

Automated n8n job search pipeline for a **Netherlands-based** job search (target location configurable). See `openspec/changes/` for the full spec.

## n8n Local Instance

| URL | Username | Password |
|---|---|---|
| http://localhost:5678/ | sarmista.sami@gmail.com | _(see local secrets — not committed)_ |

## Tools

| Tool | Rule |
|---|---|
| **bd** | ALL task tracking — `bd prime` at session start, never use TaskCreate/TodoWrite |
| **OpenSpec** | Propose before implementing — `/opsx:propose`. Apply one change at a time. Never apply without being asked. |
| **RTK** | Runs automatically (Bash hook). Check savings with `rtk gain`. |
| **Caveman** | Say "caveman mode" to compress prose. Say "stop caveman" to revert. |

## Pipeline — Apply in Order

| # | Change | Covers |
|---|---|---|
| 1 | `n8n-workflow-foundation` | Cron trigger, variables, Notion DB schemas |
| 2 | `n8n-parallel-scrapers` | 5 parallel scraper branches |
| 3 | `n8n-merge-dedup-filter` | Merge, dedup, seen-job filter |
| 4 | `n8n-ai-enrichment-scoring` | Gemini tagging + scoring, top-10 selection |
| 5 | `n8n-hiring-manager-lookup` | Hunter.io + Google Boolean search |
| 6 | `n8n-claude-generation` | Claude cover letters + CV edits + outreach |
| 7 | `n8n-notion-pages-email-digest` | Notion pages + seen-jobs log + Gmail digest |

## Session End (mandatory)

`bd close` finished issues → `git pull --rebase && git push` → verify push succeeded.

<!-- BEGIN BEADS INTEGRATION v:1 profile:minimal hash:7510c1e2 -->
## Beads Issue Tracker

This project uses **bd (beads)** for issue tracking. Run `bd prime` to see full workflow context and commands.

### Quick Reference

```bash
bd ready              # Find available work
bd show <id>          # View issue details
bd update <id> --claim  # Claim work
bd close <id>         # Complete work
```

### Rules

- Use `bd` for ALL task tracking — do NOT use TodoWrite, TaskCreate, or markdown TODO lists
- Run `bd prime` for detailed command reference and session close protocol
- Use `bd remember` for persistent knowledge — do NOT use MEMORY.md files

**Architecture in one line:** issues live in a local Dolt DB; sync uses `refs/dolt/data` on your git remote; `.beads/issues.jsonl` is a passive export. See https://github.com/gastownhall/beads/blob/main/docs/SYNC_CONCEPTS.md for details and anti-patterns.

## Session Completion

**When ending a work session**, you MUST complete ALL steps below. Work is NOT complete until `git push` succeeds.

**MANDATORY WORKFLOW:**

1. **File issues for remaining work** - Create issues for anything that needs follow-up
2. **Run quality gates** (if code changed) - Tests, linters, builds
3. **Update issue status** - Close finished work, update in-progress items
4. **PUSH TO REMOTE** - This is MANDATORY:
   ```bash
   git pull --rebase
   git push
   git status  # MUST show "up to date with origin"
   ```
5. **Clean up** - Clear stashes, prune remote branches
6. **Verify** - All changes committed AND pushed
7. **Hand off** - Provide context for next session

**CRITICAL RULES:**
- Work is NOT complete until `git push` succeeds
- NEVER stop before pushing - that leaves work stranded locally
- NEVER say "ready to push when you are" - YOU must push
- If push fails, resolve and retry until it succeeds
<!-- END BEADS INTEGRATION -->
