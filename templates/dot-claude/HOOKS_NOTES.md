# Claude Code `settings.json` hooks — before you copy

The example `settings.json.example` does two things on Edit/Write:

1. **Prettier** — Good for JS/TS/CSS/MD if the project has Prettier configured.
2. **`tsc --noEmit`** — Only makes sense for **TypeScript** projects. Passing HTML or random paths will error (the sample used `|| true` to ignore failures, which hides real TS issues too).

## Safer patterns

- Restrict hooks with a **matcher** to `*.ts` / `*.tsx` only if you use TypeScript.
- Or replace `tsc` with **`eslint --fix`** scoped to your stack.
- Test hooks manually once after adding them.

Check current hook syntax in official Claude Code documentation — field names and env vars like `CLAUDE_FILE_PATHS` can change between releases.
