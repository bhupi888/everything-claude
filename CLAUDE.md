# CLAUDE.md

Guidance for AI assistants (Claude Code and others) working in this repository.

## What this repository is

**Everything Claude** is a personal workspace for experimenting with Claude Code.
As of this writing it is an early-stage / starter repository: the only tracked
content is `README.md`. There is no application source, build system, test suite,
or dependency manifest yet.

Treat this file as a living document. As real code, tooling, and conventions land
in the repo, update the relevant sections below so this stays an accurate map of
the codebase.

## Current structure

```
everything-claude/
├── README.md      # Project overview and getting-started notes
└── CLAUDE.md      # This file — guidance for AI assistants
```

The README describes the intended scope: organised notes and scripts, and Claude
Code experiments (all "work in progress").

## Development workflow

Because there is no build tooling yet, workflows are minimal:

- **Cloning / setup:** `git clone <repo-url> && cd everything-claude`. No install
  step is required today.
- **Build / test / lint:** none configured yet. When code is added, wire up the
  appropriate tooling and document the exact commands here (e.g. how to install
  dependencies, run the app, run tests, and lint).
- **When you add tooling,** prefer conventional entry points for the language you
  introduce (for example `package.json` scripts for Node, a `Makefile`, or a
  `pyproject.toml`), and record the canonical commands in this section.

## Conventions

- **Language / spelling:** the README uses British English ("Organised",
  "Licence"). Match the surrounding style when editing existing prose.
- **Licence:** MIT (per the README).
- **Keep changes scoped:** this is an experimentation workspace, so unrelated
  experiments should live in their own directories rather than being intermingled.
- **Documentation-first:** since the repo is primarily notes and experiments,
  keep `README.md` and this file current when structure or workflows change.

## Git conventions

- **Default branch:** `main`.
- **Feature branches:** use short, descriptive, kebab-case names (existing example:
  `fix/readme-typos`). Group by intent with a prefix such as `fix/`, `feat/`, or
  `docs/`.
- **Commit messages:** concise and descriptive, written in the imperative or
  describing the change plainly (existing examples: "Initial README",
  `Fix typo in README heading: "Staretd" → "Started"`).
- **Pull requests:** open a PR from a feature branch; do not commit directly to
  `main`. Only create a PR when it is explicitly requested.

## Notes for AI assistants

- The repo is intentionally sparse — do not assume hidden build steps, frameworks,
  or configuration that are not present in the tree. Verify before relying on them.
- When you introduce a new stack or convention, document it here in the same turn
  so this file never drifts from reality.
- Prefer small, self-contained additions that fit the "experiments and notes"
  nature of the project.
