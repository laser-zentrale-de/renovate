# AGENTS.md

## Commits

Alle Commits folgen [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>[optional scope]: <description>
```

- Typen: `feat`, `fix`, `docs`, `ci`, `chore`, `refactor`, `test`, `build`, `perf`, `style`, `revert`
- Breaking Changes mit `!` nach dem Typ (z. B. `feat!: ...`) oder mit dem Footer `BREAKING CHANGE: ...` kennzeichnen.
- Beschreibung im Imperativ, kleingeschrieben, ohne Punkt am Ende.
- Ein Commit pro logischer Änderung.

## Prüfen

Nach Änderungen an `default.json` oder `renovate.json`:

```sh
npx --package renovate renovate-config-validator default.json renovate.json
```
