# CLAUDE.md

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
