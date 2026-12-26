# v0-prompt-builder

Prompt and workflow skill for the current v0 by Vercel.

The old repository described v0 as a UI generator without backend. That model became obsolete. The current skill covers full-stack apps, existing Git repositories, Vercel Sandbox, terminal permissions, databases, integrations, UI/design-system work and release safety.

## What is new in 2026.12.26

- Per-command `ask`/`deny` rules, open sandbox network by default, and secrets within reach of any agent in the terminal.
- Imported design systems, database and sign-in defaults for new apps, v0 CMS (beta) and refreshed official links.
- Updates are now scripted (`scripts/skill_update.py`): cached check, consented update and rollback, pinned origin and integrity manifest.

## Updating

```bash
python3 scripts/skill_update.py check                      # read-only
python3 scripts/skill_update.py apply --version X --yes    # after you approve
python3 scripts/skill_update.py rollback --yes             # undo (copied installs)
```

Copies older than this version need one last manual update (`git pull` or a fresh download),
because the script did not exist in them. Details in
[references/version-check.md](references/version-check.md).

## Core sequence

```text
inspect -> project knowledge -> plan -> atomic change -> verification -> PR -> approved release
```

It does not force Next.js, database, authentication or deployment when the project does not need them. For existing repositories, observed stack and conventions win.

## Files

- `SKILL.md` — entry point;
- `references/vibecode-core.md` — shared proportional workflow;
- `references/platform-v0.md` — current v0 adapter;
- `references/archetypes.md` — platform choice;
- `references/version-check.md` — consent-gated updates;
- `scripts/validate_skill.py` — structural and drift checks.

## Verification

```bash
python3 scripts/validate_skill.py
```
