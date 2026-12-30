# Mica Frame Store

De officiële GitHub-source voor **Mica Frame**.

## Structuur

- `source.json` — metadata van deze source (`name`, `owner`, `description`).
- `apps/*.mica` — alle app-pakketten die door Mica Frame automatisch worden geïndexeerd.

## Een app toevoegen

1. Exporteer een `.mica` bestand vanuit **Mica Frame Studio** (met **Developer-modus** aan).
2. Plaats het bestand in de map `apps/`.
3. Push naar GitHub; Mica Frame detecteert wijzigingen automatisch via de SHA-256 hash en biedt updates aan in de **Bibliotheek**.
