# What you're installing

```
production-grade-code/
├── SKILL.md                          ← the router (~1 short read, always cheap)
└── references/
    ├── solid.md                      ← loaded only when a SOLID call is needed
    ├── design-patterns.md            ← loaded only when picking a pattern
    ├── architecture-layering.md      ← loaded only for services/APIs
    ├── error-handling.md             ← loaded only for error/validation design
    └── interface-design.md           ← loaded only when designing a contract
```

The token-cost design: **only `SKILL.md` is ever loaded by default.** The
five reference files sit on disk and get pulled in on-demand, one at a time,
only when the current task actually needs that specific topic. A quick bug
fix or small script never touches any of them — it just runs the ~120-line
router and the 7-point checklist.

## Claude.ai / Claude Cowork

1. In a chat, use the "Save skill" option on the delivered `.skill` file (or
   upload the `production-grade-code` folder) — this installs it to your
   profile so it's available in future conversations automatically.
2. It will now trigger any time you ask Claude to write, review, or refactor
   non-trivial code.

## Claude Code (CLI / VS Code / JetBrains / Desktop)

Project-level skills live under `.claude/skills/` in your repo:
```
your-repo/
└── .claude/
    └── skills/
        └── production-grade-code/
            ├── SKILL.md
            └── references/...
```
Copy the folder there. Claude Code will pick it up automatically for that
project — no extra config needed. For a personal skill available across all
your projects, use the equivalent user-level skills directory instead of the
project one (check `claude --help` or your Claude Code settings for the
current path, since this can change between versions).

## Cursor

Cursor doesn't use the same "skill" mechanism, but the same content works as
a **project rule**:
1. Create `.cursor/rules/production-grade-code.mdc` (or add to
   `.cursorrules` if you're on an older Cursor version).
2. Paste in the contents of `SKILL.md` (the router). Keep the reference files
   in `references/` inside the repo and tell Cursor's rule to "consult
   `references/X.md` for deeper guidance on Y" — Cursor will read the file
   when relevant if you point at the path explicitly in the rule text.

## Windsurf

Same idea: put the router content in `.windsurfrules` at the project root,
and keep `references/` alongside it in the repo so Windsurf's file-aware
context can pull them in when your rule text references their paths.

## Cline / Roo Code / other VS Code agent extensions

These typically support a custom instructions file (check the extension's
settings for "custom instructions" or a `.clinerules` file). Same pattern:
router content in the instructions file, `references/` folder in the repo.

## Any other agentic platform (generic recipe)

If a platform doesn't have a formal "skill" concept:
1. Put the `SKILL.md` content into whatever system/custom-instructions field
   it supports.
2. Keep `references/*.md` as real files in your repository.
3. In the router text, explicitly instruct: *"For deeper guidance on X, read
   the file at `references/X.md` before proceeding."* Most coding agents can
   read repo files on request — this preserves the low-token-cost design
   even without a native progressive-disclosure system.

## Tuning it for your team

- If your team already has a style guide, add a `references/team-conventions.md`
  and add one router line pointing to it — don't inline it into `SKILL.md`
  itself, to keep the router cheap.
- If you find the AI over-applying patterns, tighten Step 1's tier signals
  with examples from your actual codebase (e.g. "internal admin scripts =
  Tier 0" if that's a recurring case for your team).
- If you find it under-applying rigor, that's almost always a tier
  miscalibration — add a clarifying signal to the tier table rather than
  making the whole checklist stricter.
