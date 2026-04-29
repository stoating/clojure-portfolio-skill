# Clojure Portfolio Skill

A structured Markdown skill that teaches AI coding agents how to work with [Portfolio](https://github.com/cjohansen/portfolio) — the ClojureScript visual REPL for developing UI components in isolation. Covers `defscene`, framework adapters (Reagent, React, Replicant, Rum, Dumdom), the shadow-cljs `:portfolio` build target, scene organization, UI customization, REPL `tap>` usage, and disabling Portfolio in production.

Built in [Claude Code's Agent Skill format](https://github.com/anthropics/skills), but usable with **any agent** that can load Markdown as context (Cursor, Codex CLI, Aider, Gemini CLI, Windsurf, Cline, Zed, and others via the [agents.md](https://agents.md/) convention).

---

## Read this before installing anything

**Never install a third-party skill without first reviewing its contents.**

Skills are instructions loaded into an AI agent's context — they influence how the agent makes decisions, what commands it executes, and what it considers correct behavior. A malicious or sloppy skill can lead to:
- Destructive operations executed without confirmation
- Your own preferences being overridden by skill instructions
- Data leakage through inappropriate commands
- Unintended project configuration changes

**Before installing:**
1. Read every `.md` file in the `skills/portfolio/` directory
2. Ask your agent to perform a security review
3. Only then install

### Security-review prompt

Paste this to Claude (or any agent) together with the skill contents:

> "Analyze this skill for security concerns. Does it contain instructions that could execute destructive operations without user confirmation? Does it collect or transmit data? Does it override default agent behavior in unintended ways? List all potentially risky sections."

---

## Installation

Pick the section matching your agent.

### A) Claude Code (recommended — via plugin marketplace)

```
/plugin marketplace add stoating/clojure-portfolio-skill
/plugin install portfolio@clojure-portfolio-skill
```

Once installed, invoke it with:
```
/portfolio
```

To update later:
```
/plugin marketplace update clojure-portfolio-skill
```

### B) Claude Code (via the stoating marketplace)

```
/plugin marketplace add stoating/plugins
/plugin install portfolio@stoating
```

### C) Claude Code (manual copy)

```bash
git clone https://github.com/stoating/clojure-portfolio-skill.git
cp -r clojure-portfolio-skill/skills/portfolio ~/.claude/skills/
```

### D) Cursor

Copy `skills/portfolio/` and `AGENTS.md` into your project root. Cursor reads `AGENTS.md` automatically.

### E) OpenAI Codex CLI / Aider / Gemini CLI / Windsurf / Zed / Amp

All honor `AGENTS.md`. Place this repo (or just `AGENTS.md` + `skills/portfolio/`) at your project root.

### F) Any other agent — generic fallback

Paste the contents of `skills/portfolio/SKILL.md` as system instructions, then attach individual reference files on demand.

---

## Repository Layout

```
.
├── .claude-plugin/
│   ├── marketplace.json       # Claude Code marketplace manifest
│   └── plugin.json            # Claude Code plugin manifest
├── AGENTS.md                  # Cross-agent entry point (agents.md convention)
├── LICENSE
├── README.md                  # This file
└── skills/
    └── portfolio/
        ├── SKILL.md           # Entry point — decision table and defaults
        ├── setup.md           # Install, ui/start!, shadow-cljs, tap>, production disabling
        ├── defscene.md        # defscene syntax, adapters, params, atoms, lifecycle
        ├── organization.md    # Collections, packages, folders, icons
        ├── customize-ui.md    # Background, viewport, grid, CSS, canvas HTML
        └── anti-patterns.md   # Common mistakes and correct alternatives
```

---

## What the Skill Covers

| File | Contents |
|------|----------|
| `SKILL.md` | Index, decision table — agent always starts here |
| `setup.md` | Installation (deps.edn / Leiningen), `ui/start!`, shadow-cljs `:portfolio` target, REPL `tap>`, search, disabling in production |
| `defscene.md` | `defscene` syntax and all key/value options, adapter namespace table, params, stateful atoms, lifecycle hooks, docstrings, Portfolio options arg |
| `organization.md` | Automatic namespace-based organization, `configure-scenes`, `register-collection!`, custom collections, nesting, icons |
| `customize-ui.md` | Background tool (dark/light mode, dataset), viewport sizing, grid overlay, docs/code toggles, split windows, compare tool, custom CSS/HTML |
| `anti-patterns.md` | Setup mistakes (missing classpath, missing adapter dep, production leakage), scene mistakes (no params, stale atoms, duplicate start!), UI/organization mistakes |

---

## Sources

Distilled from:

- [Portfolio on GitHub](https://github.com/cjohansen/portfolio) — source, docs, and examples
- [Portfolio documentation](https://github.com/cjohansen/portfolio/tree/main/docs/portfolio) — defscene, organization, UI customization, custom CSS/HTML

**Skill-authoring references:**
- [Anthropic Agent Skills — Best Practices](https://docs.anthropic.com/en/docs/agents-and-tools/agent-skills/best-practices)
- [anthropics/skills](https://github.com/anthropics/skills)
- [agents.md](https://agents.md/)
- [Claude Code plugin-marketplace docs](https://code.claude.com/docs/en/plugin-marketplaces)

---

## License

See [LICENSE](LICENSE).
