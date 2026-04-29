# Agent instructions

This repository contains the **`portfolio`** skill — a structured set of Markdown files that teach an AI coding agent how to work with [Portfolio](https://github.com/cjohansen/portfolio), the ClojureScript visual REPL for developing UI components in isolation.

**Any agent that understands this `AGENTS.md` convention should:**

1. Treat `skills/portfolio/SKILL.md` as the entry point — it contains a decision table pointing to the right reference file for the task.
2. Load reference files on demand based on that table:
   - `setup.md` — installation, `ui/start!`, shadow-cljs `:portfolio` target, REPL `tap>`, disabling in production
   - `defscene.md` — `defscene` syntax, framework adapters, params, atoms, lifecycle hooks, docstrings
   - `organization.md` — packages, folders, `configure-scenes`, `register-collection!`, custom collections, icons
   - `customize-ui.md` — background, viewport, grid, CSS, canvas HTML, split windows, compare tool
   - `anti-patterns.md` — common mistakes and correct alternatives
3. Prefer the shadow-cljs `:portfolio` build target for new projects.
4. Always confirm the framework adapter (Reagent, React, Replicant, Rum, Dumdom, etc.) before suggesting `defscene` require forms.

This file follows the [agents.md](https://agents.md/) convention and is honored by OpenAI Codex CLI, Cursor, Aider, Zed, Amp, Gemini CLI, Google Jules, Windsurf, Factory, RooCode, and many others.

For Claude Code, the richer native format is `.claude-plugin/` + `skills/portfolio/SKILL.md`.
