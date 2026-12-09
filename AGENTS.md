# AGENTS.md — Dev Rules

## Git Workflow

- Commit directly to `main` and push; no feature branches or pull requests (since 9 Dec 2026; see ~/.claude/CLAUDE.md)
- Before every push run what CI runs (lint, type check, tests, build for code changes); CI runs on `main` after the push, and a failure is fixed in the next commit
- Commit messages: a `feat:`/`fix:`/`refactor:`/`chore:` prefix, a short summary, and a body saying what changed and why
- Batch related changes into one push (a push to `main` deploys); never force-push `main`

## Code Standards

- TypeScript strict mode
- Next.js App Router
- Tailwind CSS for styling
- Run `npm run lint` before committing
- Run `npm run build` to verify no type errors
