# Claude ecosystem playbook

This folder holds **strategy guides**, **quick-reference snippets**, and **copy-paste templates** for Claude Chat, Claude Code, and Cowork.

**Read first:** [docs/SETUP_GUIDE.md](docs/SETUP_GUIDE.md) — when to use each tool, token habits, week-one checklist, troubleshooting.  
**Snippets & prompts:** [docs/QUICK_REFERENCE.md](docs/QUICK_REFERENCE.md) — commands, Cowork task text, prompt library.

## Publish to GitHub (one-time)

If the remote repo does not exist yet:

1. On GitHub: **New repository** → name it **`claude`** (empty, no README).
2. Then run:

```bash
cd ~/Documents/GitHub/claude
git push -u origin main
```

Remote is already set to `https://github.com/jakecook1414-cmd/claude.git`. To use a different account or SSH, run `git remote set-url origin <your-url>`.

## Contents

| Path | Purpose |
|------|---------|
| [docs/SETUP_GUIDE.md](docs/SETUP_GUIDE.md) | **Setup & efficiency guide** — tool roles, integration workflows, checklists, token budget, troubleshooting |
| [docs/QUICK_REFERENCE.md](docs/QUICK_REFERENCE.md) | Command / prompt / Cowork templates (quick lookup) |
| [templates/dot-claude/CLAUDE.md.example](templates/dot-claude/CLAUDE.md.example) | Generic `.claude/CLAUDE.md` for any repo |
| [templates/dot-claude/CLAUDE.kainos-landing.example.md](templates/dot-claude/CLAUDE.kainos-landing.example.md) | Sample `CLAUDE.md` for a Kainos-style landing page |
| [templates/dot-claude/home-claude.json.example](templates/dot-claude/home-claude.json.example) | Copy to **`~/.claude.json`** for default model env vars (verify names in current docs) |
| [templates/dot-claude/settings.json.example](templates/dot-claude/settings.json.example) | Basic Prettier + `tsc` hooks |
| [templates/dot-claude/settings.hooks-skiplib.example.json](templates/dot-claude/settings.hooks-skiplib.example.json) | Hooks variant with `tsc --skipLibCheck` + echo (from setup guide) |
| [templates/dot-claude/HOOKS_NOTES.md](templates/dot-claude/HOOKS_NOTES.md) | Why hooks need per-project tuning |
| [templates/cowork/](templates/cowork/) | Example scheduled-task JSON shapes |

## How to use

1. **Onboarding:** Skim `docs/SETUP_GUIDE.md`, then use `docs/QUICK_REFERENCE.md` as a cheat sheet.
2. **New project:** `mkdir -p .claude && cp templates/dot-claude/CLAUDE.md.example .claude/CLAUDE.md` (or the Kainos landing sample) and edit.
3. **Global Claude Code prefs:** `cp templates/dot-claude/home-claude.json.example ~/.claude.json` — confirm variable names against current Claude Code documentation.
4. **Hooks:** Copy a `settings*.example.json` only if Prettier/TS fit your stack; read `HOOKS_NOTES.md` first.

## Review notes (important)

- **Model CLI flags** (`--model claude-…`) change over time. Confirm names in current [Claude Code](https://code.claude.com/docs) docs before relying on them.
- **Hooks example:** Running `tsc --noEmit` on arbitrary edited paths often fails for non-TS files; Prettier may not apply to all file types. Treat the sample `settings.json` as a starting point, not drop-in config.
- **Cowork / scheduled tasks:** The JSON templates are **illustrative**; wire them up in whatever product UI or config format your setup actually uses.
- **Paths like `~/kainos-landing-page`:** Examples only; point them at your real project directories.

---

Playbook content lives in `docs/`; machine-readable templates live in `templates/`.
