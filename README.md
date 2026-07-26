# commit-lint-fix

> Fix the commit message instead of just rejecting it.

**Status:** 🚧 In development

## Overview

Rewrite non-conventional commit messages interactively before push, inferring type and scope from the diff instead of only rejecting the message.

## Features

- Infers `type` from the diff — tests only means `test`, docs only means `docs`, a dependency bump means `chore(deps)`
- Infers `scope` from the dominant changed path, using the repo's own directory layout
- Interactive rewrite of the unpushed range, with a preview of every before/after message
- Detects breaking changes in the diff and offers to add the `!` marker and `BREAKING CHANGE:` footer
- Installable as a `prepare-commit-msg` and `pre-push` hook, with a non-interactive `--check` mode for CI
- Never rewrites commits already on the remote

## Stack

Go + `cobra` for the CLI, `go-git` for history rewriting and diff inspection, `charmbracelet/bubbletea` for the interactive editor.

## Usage

```bash
commit-lint-fix rewrite --range origin/main..HEAD --interactive
```

## License

MIT
