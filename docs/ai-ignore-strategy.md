# AI Ignore Strategy — Alpemix ALV Converter Spec Kit

> Defines which files and folders should be **excluded** from AI context/indexing, and which must be **preserved**.

## Layered Approach

The strategy is applied in three complementary layers:

| Layer | File | Scope |
|-------|------|-------|
| **Universal** | `.gitignore` | All tools; prevents tracking of binaries, build artifacts and sensitive files |
| **IDE / Workspace** | `.vscode/settings.json` | `files.exclude` and `search.exclude` reduce noise in VS Code navigation and search |
| **Instruction-based** | `AGENTS.md`, `.claude/CLAUDE.md` | Tells the three supported AI tools (Claude Code, Codex, Antigravity CLI) explicitly what context to use and what to skip |

Neither Codex nor Claude Code has a repo-level ignore file (Antigravity CLI was not checked). Codex can deny reads only through
`[permissions.filesystem] deny_read` in the user's `~/.codex/config.toml` or an admin's
`requirements.toml`, outside the repo, and on native Windows that rule covers Codex's direct
file tools but not reads made by a shell subprocess. `.cursorignore` was deleted on 2026-11-20
together with Cursor support; it protected nothing for Codex or Claude Code.

## What to Exclude (all layers)

### Build Artifacts
- `*.dcu`, `*.exe`, `*.obj`, `*.pyc`, `__pycache__/`

### IDE / Tool Temporary Files
- `*.local`, `*.identcache`, `*.stat`, `*.~*`, `*.tvsconfig`, `__history/`, `__recovery/`
- `.serena/` — working directory of the Serena MCP coding-agent toolkit (project memory/config it manages itself); exclude from AI context and IDE indexing/search regardless of stack

### Build / Output Directories
- `Win32/`, `Win64/`, `x64/`, `x86/`, `Debug/`, `Release/`, `build/`, `dist/`, `output/`

### Dependencies and Package Caches
- `node_modules/`, `.venv/`, `.pytest_cache/`, `.mypy_cache/`, `modules/`

### Sensitive / Credential Files
- `*.key`, `*.pfx`, `*.p12`, `.env`, `.env.*`

### Large / Noisy Files
- `*.log`, `*.dmp`, `*.bak`, `*.tmp`

## What to Preserve (NEVER exclude)

These files are essential for AI context and must always remain indexed and accessible:

| File / Path | Reason |
|-------------|--------|
| `AGENTS.md` | Codex's project instructions (read from the Git root down to the working directory); also the shared summary Claude Code's `CLAUDE.md` restates |
| `README.md` | Project overview and quick start |
| `src/**/*` | This project's actual generated deliverables (the default output location) |
| `examples/**/*` | Good practice examples |
| `docs/**/*.md` | Documentation |
| `.agents/rules/**/*.md` | **Single source of truth** for per-topic rules — hand-synced into `.claude/rules` |
| `.agents/commands/**/*.md` | Single source of truth for slash-commands — hand-synced into `.claude/commands` |
| `.agents/skills/**/SKILL.md` | Single source of truth for skills — content is never copied; Codex reads `.agents/skills/` directly, Claude Code reaches it through hand-made links under `.claude/skills/` |
| `.claude/CLAUDE.md`, `.claude/rules/**/*.md` (copies), `.claude/commands/**/*.md` (copies) | Claude Code master prompt + hand-synced rule/command copies |

> **Note:** `.claude/rules`, `.claude/commands` and the `.claude/skills` links all derive from `.agents/`; this kit has no `tools/` folder, so they are synced by hand (`.github/workflows/verify.yml` catches drift) — never edit them in place, and never exclude `.agents/` itself from indexing. `.claude/skills/` is additionally gitignored: it holds machine-local junctions/symlinks, not content, and committing it would duplicate every skill. See `.agents/rules/sync-workflow.md` for the full architecture. A given AI session should only load the rule set matching the tool it runs as — see `AGENTS.md`'s "AI Context Policy" for the per-tool table.

## Tool-Specific Support Matrix

| AI Tool | Dedicated Ignore File | Behavior |
|---------|----------------------|----------|
| **Claude Code** | N/A | Uses rules/instructions; respects `.gitignore` and workspace excludes |
| **Codex** | N/A | No repo-level ignore file. Reads can be denied only with `[permissions.filesystem] deny_read` in `~/.codex/config.toml` or a managed `requirements.toml`; on native Windows that does not cover shell subprocess reads (learn.chatgpt.com, Codex managed configuration and permissions, checked 2026-11-20) |
| **Antigravity CLI** | `AGENTS.md`, `.agents/` | Reads both directly, no generated copy needed |

## Maintenance Checklist

When adding new modules or subprojects:

- [ ] Verify build output folders are covered by `.gitignore`
- [ ] Verify essential instruction files are NOT excluded
- [ ] Verify `.vscode/settings.json` excludes are up to date
