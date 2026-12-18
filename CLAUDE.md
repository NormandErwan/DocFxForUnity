# CLAUDE.md

## Session Bootstrap

`.claude/CLAUDE.md` and `.claude/skills/` are regenerated automatically at every session start by
`.claude/hooks/session-start.sh`, which pulls them fresh from https://github.com/NormandErwan/Claude.
They are never committed here (see `.gitignore`) - no manual sync step needed.

BEFORE any response, plan or action:

1. Read and follow `.claude/CLAUDE.md`.
   If the file cannot be read, stop and report the error before proceeding.

## Project

A Unity example project whose documentation DocFX builds and GitHub Pages serves. A change is checked by
`docfx Documentation/docfx.json --warningsAsErrors` (after `cp README.md Documentation/index.md`); the CI workflow
`.github/workflows/documentation.yml` runs it for each DocFX and Unity version of the README's Compatibility table.

### Layout

- `Assets/Scripts/`: the example C# scripts whose API DocFX documents.
- `Documentation/`: `docfx.json`, the manual (`manual/`), the table of contents and the filter config.
- `.gitlab-ci.yml`: the GitLab Pages example the README describes.

### Conventions

- PR title in Conventional Commits; a breaking change gets `!` and its PR body says what the user must change. The
  title is the line users read in the changelog and the release notes.
