# Claude ecosystem playbook

This folder holds your **Quick Reference & Templates** in one place so you can version it, search it, and copy snippets into projects.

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
| [docs/QUICK_REFERENCE.md](docs/QUICK_REFERENCE.md) | Full command / prompt / template reference (your document) |
| [templates/dot-claude/CLAUDE.md.example](templates/dot-claude/CLAUDE.md.example) | Generic `.claude/CLAUDE.md` — copy to any repo and fill in |
| [templates/dot-claude/settings.json.example](templates/dot-claude/settings.json.example) | Example Claude Code hooks — **tune per project** (see notes below) |
| [templates/cowork/](templates/cowork/) | Example scheduled-task JSON shapes for Cowork-style workflows |

## How to use

1. **Reference only:** Open `docs/QUICK_REFERENCE.md` when you need prompts or bash one-liners.
2. **New project:** `mkdir -p .claude && cp templates/dot-claude/CLAUDE.md.example .claude/CLAUDE.md` then edit.
3. **Hooks:** Copy `settings.json.example` only if the project already has Prettier / TypeScript set up; adjust matchers and commands (see `templates/dot-claude/HOOKS_NOTES.md`).

## Review notes (important)

- **Model CLI flags** (`--model claude-…`) change over time. Confirm names in current [Claude Code](https://code.claude.com/docs) docs before relying on them.
- **Hooks example:** Running `tsc --noEmit` on arbitrary edited paths often fails for non-TS files; Prettier may not apply to all file types. Treat the sample `settings.json` as a starting point, not drop-in config.
- **Cowork / scheduled tasks:** The JSON templates are **illustrative**; wire them up in whatever product UI or config format your setup actually uses.
- **Paths like `~/kainos-landing-page`:** Examples only; point them at your real project directories.

---

*Original content preserved in `docs/QUICK_REFERENCE.md`.*
