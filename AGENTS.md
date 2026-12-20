# AGENTS.md

## Commits

All commits follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>[optional scope]: <description>
```

- Types: `feat`, `fix`, `docs`, `ci`, `chore`, `refactor`, `test`, `build`, `perf`, `style`, `revert`
- Mark breaking changes with `!` after the type (e.g. `feat!: ...`) or with a `BREAKING CHANGE: ...` footer.
- Description in imperative mood, lowercase, no trailing period.
- One commit per logical change.

## Validation

After changing `default.json` or `renovate.json`, run:

```sh
npx --package renovate renovate-config-validator default.json renovate.json
```
