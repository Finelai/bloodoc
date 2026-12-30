# Contributing to Bloodoc

Thank you for your interest in Bloodoc. The project is in its initial research and planning stage, so its toolchain, architecture, and development commands are still being established.

## Getting started

1. Check the [existing issues](https://github.com/Finelai/bloodoc/issues) and pull requests for related work.
2. For a bug, provide steps to reproduce and the expected and actual results. For an idea or a substantial change, open an issue to discuss the scope before starting implementation.
3. Fork the repository, create a branch from `develop` for your change, and open a pull request against `develop`. Explain the change and how you verified it.
4. Respond to review feedback and keep the pull request focused on one change where practical.

All changes go through `develop`. Maintainers promote changes to `main` using a pull request from `develop` to `main`.

Documentation and research contributions are welcome, as well as code. Build and test instructions will be added when a toolchain and workflow have been verified. Until then, describe any checks you performed and their limitations in the pull request.

## Git hooks and conventions

After cloning, enable the repository's local Git hooks:

```sh
git config --local core.hooksPath .githooks
```

The `commit-msg` hook checks the first line of each commit message. Use the
[Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)
format `type(scope)!: description`. The scope and `!` are optional; a breaking
change can also be indicated with a `BREAKING CHANGE:` footer. The project restricts types to
lowercase and the scope to non-whitespace characters without parentheses. The
supported types are `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`,
 `build`, `ci`, `chore`, and `revert`. The description must not be empty.

Examples:
```text
feat(cli): add conversion command
fix: reject invalid input
refactor(ast)!: change document structure
```

The `pre-push` hook checks the names of remote branches being pushed. Use
[Conventional Branch 1.0.0](https://conventionalbranch.org/v1.0.0/) names in
the form `type/short-description`, with a type of `feature`, `feat`, `bugfix`,
`fix`, `hotfix`, `release`, or `chore`. Use lowercase Latin letters and digits
in the description, separating segments with single hyphens or dots.

For example: `feat/add-converter`, `fix/invalid-input`, or `release/v1.2.0`.

The names `main`, `master`, and `develop` also pass the branch-name check.
The hook blocks direct pushes to remote `main` and `develop`, including their
deletion; use a pull request instead.

## Third-party material

Only submit material you have the right to contribute under the project's [MIT license](LICENSE). Before including or adapting third-party code, tests, documentation, or other assets, check their individual licenses and record their source, version, license, and any required notices in the pull request. Discuss uncertain cases before copying material. Pandoc can be used as a behavioral reference, but do not copy GPL-licensed code or fixtures into this MIT-licensed project.

Do not include private documents or personal information in issues, pull requests, or test fixtures.
