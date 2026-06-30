# Changelog — paperclip-development-stack

Notable changes to this superproject (the submodule workspace). Per-application changes live in each
submodule's own `CHANGELOG.md` (e.g. `paperclip-mcp/CHANGELOG.md`). Submodule **pointer bumps** are
recorded here. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Maintain the
`[Unreleased]` section from git commits (`git log --oneline`).

## [Unreleased]

### Added
- `paperclip-mcp` submodule implemented: a spec-driven MCP server exposing the full Paperclip REST API
  (see `paperclip-mcp/CHANGELOG.md`). Superproject pointer to be bumped on commit.
- Root `CHANGELOG.md` (this file).

### Changed
- `CLAUDE.md`: note that `paperclip-mcp/` has its own `CLAUDE.md`; reflect that the MCP server is
  implemented (no longer scaffolding-only).

## Project history
- Update `CLAUDE.md` workspace layout for submodule superproject.
- Configure paperclip-development-stack workspace with submodules (`paperclip`, `companies`,
  `paperclip-docs`, `paperclip-mcp`).
