# Contributing

## How to contribute

1. Fork the repository
2. Make your changes in a branch
3. Run `python3 scripts/validate_skill.py` to validate locally
4. Open a pull request with a clear description of what changed and why

## What belongs where

- Shared process improvements → `references/vibecode-core.md`
- v0 (Vercel)-specific improvements → `references/platform-v0.md`
- Platform choice guidance → `references/archetypes.md`
- Entry point changes → `SKILL.md` (keep it thin — role + load instructions only)

## Version bump

After any meaningful change, update `metadata.json` version and add a row to `CHANGELOG.md`.

## Before committing

Bump the version, update `CHANGELOG.md` and run `python3 scripts/skill_update.py manifest` last.
CI rejects a stale manifest. `scripts/skill_update.py` is identical in all 11 skills by this
author: change it everywhere or nowhere.
