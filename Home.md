## Push Rules

Orientierung an der [Spezifikation der Conventional Commits](https://www.conventionalcommits.org/)

### Branches rule

Regex Branches: `^(build|chore|ci|docs|feat|fix|perf|refactor|revert|style|test)(\(\w+\)?((:\s)|(!:\s)))?(!)?(\/\S*)?`

Beispiele:

- `feat/ui`
- `fix/error-handling`

### Commits rule

Regex Commits: `^(build|chore|ci|docs|feat|fix|perf|refactor|revert|style|test)(\(\w+\)?((:\s)|(!:\s)))?(!)?(:\s.*)?|^(Merge \w+)`

Beispiele:

- `feat: allow provided config object to extend other configs`
- `chore(api)!: drop support for Node 6`

Quelle Regex: [Stack Overflow](https://stackoverflow.com/questions/58899999/regexp-to-match-conventional-commit-syntax)
## Branch und Commit Rules

Aufbau: `term(component)!: xyz`

- Orientierung an der [Spezifikation der Conventional Commits](https://www.conventionalcommits.org/)
- `term`: Um welche Aktion geht es in dem Commit/ in der Branch?
- `component`: Möglichkeit die betroffene Komponente zu nennen (optional)
- `!`: Ist es ein wichtige Änderung/Anpassung (BREAKING CHANGE)?
- `: oder /`: Trenner für Commits (:) und Branches (/)
- `xyz`: Aussagekräftig aber kurze Beschreibung

| Term       | Beispiel                                   | Beschreibung                                                                                            |
| ---------- | ------------------------------------------ | ------------------------------------------------------------------------------------------------------- |
| `feat`     | `feat(ui)!: add firewall service frontend` | Einführung eines neues Features in den Code (mit `!`: MAJOR; ohne `!` MINOR)                            |
| `fix`      | `fix/CAAS-1234`                            | Beseitigung eines Fehlers/Bugs (PATCH)                                                                  |
| `chore`    | `chore: add temp dir to gitignore`         | Lästige Pflicht                                                                                         |
| `docs`     | `docs/improve-dev`                         | Nur die Dokumentation ändert sich                                                                       |
| `refactor` | `refactor(api)/cluster`                    | Eine Codeänderung, die weder einen Fehler behebt noch ein Feature hinzufügt                             |
| `test`     | `test: add mock test`                      | Fehlende Tests ergänzen oder bestehende Tests korrigieren                                               |
| `build`    | `build: switch from npm to yarn`           | Änderungen, die das Build-System oder externe Abhängigkeiten betreffen                                  |
| `ci`       | `ci/tagging`                               | Änderungen an unseren CI-Konfigurationsdateien (.gitlab-ci.yml), Pipeline und Skripten                  |
| `revert`   | `revert: to #435678`                       | Wenn der Commit einen vorherigen Commit zurücksetzt (beinhaltet zurückgesetzten Commit Hash)            |
| `pref`     | `pref(db): buffer overflow`                | Eine Codeänderung, die die Leistung/ Performance verbessert                                             |
| `style`    | `style: rm leading spaces`                 | Änderungen, die die Bedeutung des Codes nicht beeinflussen (Formatierung, Semikolons, Leerzeichen etc.) |
