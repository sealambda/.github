# Writing style

A document describes what is true now. Keep prose concise, direct, and grounded
in the current system
([CONTRIBUTING.md](../../CONTRIBUTING.md#current-state-only)).

## Guidelines

- **Current state only.** Describe what exists today. Track plans and open
  questions in issues, and keep rationale for past changes in git history and
  decision records (`docs/decisions/`).
- **Direct prose.** Prefer short sentences in the active voice, plain technical
  words, and one term per concept. Drop filler words that add no fact.
- **Automated checks.** `lib.mkDocsCheck` runs `markdownlint-cli2` for Markdown
  structure and offline `lychee` for relative links and heading anchors.
  `treefmt` runs `typos` for misspellings.

## Line length

Prettier wraps the prose of a Markdown file at 80 columns. Run `nix fmt` to wrap
it. The `formatting` check fails on a file that Prettier would change.
markdownlint checks the structure of a page and not the length of a line.

## Commit messages and pull requests

commitlint checks the form with `@commitlint/config-conventional`. The pull
request title is a Conventional Commit too, as
[CONTRIBUTING.md](../../CONTRIBUTING.md#pull-requests) says. Two checks run the
rules:

- The `commit-msg` hook of `config/lefthook-commit-msg.yml` runs commitlint on
  the message before Git makes the commit. Run `lefthook install` once per
  clone.
- The reusable workflow `.github/workflows/change-text.yml` runs commitlint on
  every commit of a pull request and on its title.
