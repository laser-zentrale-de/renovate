# renovate

Zentraler [Renovate](https://docs.renovatebot.com/)-Lauf und gemeinsame Konfiguration für die Organisation `laser-zentrale-de`.

## Funktionsweise

- `.github/workflows/renovate.yml` läuft monatlich (1. des Monats, 03:00 UTC) oder manuell per `workflow_dispatch`.
- Renovate authentifiziert sich über eine GitHub App und findet alle Repos der Organisation automatisch.
- Nur Repos mit einer `renovate.json` bekommen Update-PRs. Alle anderen erhalten einmalig einen Onboarding-PR.

## Voraussetzungen

- Organisations-Variable `RENOVATE_APP_ID` und Organisations-Secret `RENOVATE_APP_PRIVATE_KEY`, freigegeben für dieses Repo.
- Die GitHub App hat Zugriff auf die Ziel-Repos mit diesen Rechten:
  - Contents, Pull requests, Issues, Workflows: lesen und schreiben
  - Checks, Commit statuses, Metadata: lesen
- Für Auto-Merge im Ziel-Repo: „Allow auto-merge“ ist aktiviert, und die CI-Checks sind als Required Status Checks eingetragen.

## Gemeinsame Konfiguration

`default.json` enthält die gemeinsame Konfiguration:

- Basis: `config:recommended`
- Minor-, Patch-, Pin- und Digest-Updates werden in einem PR gruppiert und automatisch gemergt.
- Major-Updates kommen als einzelne PRs ohne Auto-Merge.

In einem Ziel-Repo genügt diese `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["local>laser-zentrale-de/renovate"]
}
```

Regeln, die nur ein Repo betreffen, werden dort ergänzt, z. B. `"nix": { "enabled": false }`.

## Konfiguration prüfen

```sh
npx --package renovate renovate-config-validator default.json renovate.json
```
