# sharadox-closed-source-license: agent guide

Read the workspace guide first, [`../sharadox-tool/AGENTS.md`](https://github.com/Sharadox/sharadox-tool/blob/index/AGENTS.md): its rules are never broken, and its topic files in `../sharadox-tool/agent/topic/` (`license.md` here) hold the details. This file holds only what is particular to this repository.

## What it is for

The Sharadox Closed Source License (Licença de Código Fechado Sharadox): the license of every client repository: the client owns the copyright, Sharadox is always credited (the site's credit line and the source notice stay), and the source is not public. Portuguese is the original and binding text; English is a translation for convenience.

## Layout

The standard layout (see `engineering-standard.md`), and:

- `prettier.config.mjs`: the shared configurations

## Commands

`pnpm install`, then `pnpm verify` runs every quick check (format, lint, type check, unit tests, build); `ship` runs it before pushing. Also:

- **Build:** none; the texts are Markdown.
- **Lint:** `pnpm format:check` (`pnpm format` fixes it).

## Particular to it

- Portuguese is the original and binding text (`source/license/portuguese.md`); the English translation (`source/license/english.md`) must say the same, so change both together.
- Any change to the text is a new version (`sharadox bump --minor`), written in the text, the README's notice and `CHANGELOG.md`; the tool's `source/license` (`LICENSES`) names the version every repository's notice uses.

## Specialist

An agent opened here is this repository's specialist (the workspace guide's "Agents and worktrees"): it changes only this repository, ships with `ship`, `check` and `merge`, and reports back to the orchestrator.

## License

Sharadox Closed Source License (Licença de Código Fechado Sharadox), version 0.2.0 (`LICENSE.md`; see `license.md`).
