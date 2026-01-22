## 1. PR checks (order & purpose)
* Static analysis: PHPStan / Psalm (optional, before Rector)

* Coding style: Pint (Laravel Pint) — check formatting

* Automated refactoring: Rector (dry run only in PRs or with `--dry-run`)

* Tests: Pest (replaces phpunit)

* Security & dependency scan: `composer audit` / Snyk (optional)

* Linting: PHP linter / PHPStan rules (if used)

* Artifact: Test reports / annotations for PR

2) Empfohlene Composer‑Dev‑Dependencies & Scripts
Füge diese Dev‑Pakete hinzu (Versionen nach Bedarf anpassen):

`bash`
`composer require --dev pestphp/pest pestphp/pest-plugin-laravel nunomaduro/pint rector/rector`
Vorschlag für composer.json scripts:

`json`
`"scripts": {`
  `"test": "pest",`
  `"pint": "pint --test",`
  `"rector:dry": "rector process src --dry-run --ansi",`
  `"rector:fix": "rector process src --ansi"`
`}`
`pint --test` prüft nur, ob Formatierungsfehler existieren (kein Auto‑Fix).

`rector process ... --dry-run` in PRs, um Änderungen vorzuschlagen ohne Code zu verändern.

3) GitHub Actions — PR Checks Job (Beispiel)
Füge diesen Job in deine PR‑Workflow‑YAML ein (nur der Job‑Block):

yaml

name: PR Checks

on:
  pull_request:

jobs:
  pr-checks:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup PHP
        uses: shivammathur/setup-php@v4
        with:
          php-version: '8.5'
          extensions: mbstring, intl, pdo_mysql, redis
          coverage: none

      - name: Cache composer
        uses: actions/cache@v4
        with:
          path: vendor
          key: ${{ runner.os }}-composer-${{ hashFiles('**/composer.lock') }}
          restore-keys: |
            ${{ runner.os }}-composer-

      - name: Install dependencies
        run: composer install --no-progress --no-suggest --prefer-dist --optimize-autoloader

      - name: Run Pint (format check)
        run: vendor/bin/pint --test

      - name: Run Rector (dry-run)
        run: vendor/bin/rector process src --dry-run --ansi

      - name: Run Pest (tests)
        run: vendor/bin/pest --colors=always --min=0

      - name: Composer audit
        run: composer audit --format=json || true
Hinweise

composer audit ist nicht zwingend build‑breaking; passe Verhalten an.

Setze rector in PRs standardmäßig als --dry-run; nur CI/CD‑Job mit manueller Genehmigung darf rector:fix ausführen.

Du kannst zusätzliche Schritte für PHPStan/PSalm oder Security‑Scans ergänzen.

4) Konfigurationsempfehlungen & Best Practices
Pest: Richte pest.php und phpunit.xml (Pest nutzt PHPUnit‑Runner) ein; schreibe Tests im Pest‑Style.

Pint: Lege pint.json oder pint.toml fest, damit Team‑Style konsistent ist. Nutze --test in PRs, pint (ohne --test) in Pre‑commit oder CI‑fix‑Jobs.

Rector: Erstelle rector.php Konfigurationsdatei; verwende rule‑sets gezielt (z. B. php80, laravel), und führe in PRs nur --dry-run. Für automatische Fixes nur in einem separaten, genehmigten Job.

Exit Codes: Alle Tools sollten non‑zero bei Problemen zurückgeben, damit PR‑Checks fehlschlagen. Für nicht‑kritische Checks (z. B. composer audit) kannst du || true verwenden und Ergebnisse als Annotation posten.

Caching: Cache vendor und ggf. Composer cache; das beschleunigt PR‑Checks deutlich.

5) Fehlerbehandlung & Developer Experience
Fehlermeldungen: Gib in CI klare, kopierbare Befehle aus (z. B. composer test, composer pint, composer rector:dry) damit Entwickler lokal reproduzieren können.

Auto‑Fix Job: Optionaler Workflow, der bei Merge oder auf manuellem Trigger pint und rector:fix ausführt, Commit erzeugt und PR öffnet.

Pre‑commit Hooks: Nutze Husky / pre‑commit (PHP) um Pint lokal vor Commits laufen zu lassen.