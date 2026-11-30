# Schutzkonzept – Notizen-API

Hier steht, welche Sicherheitsmaßnahmen umgesetzt sind, wo sie im Repository liegen und wie man sie nachprüft. Die Gliederung folgt den fünf Bewertungsfeldern.

**Vertiefungen:** Feld 2 (Code Security) und Feld 3 (Build & Supply Chain).

## Überblick

Die Notizen-API ist eine REST-API (Python 3.12, FastAPI, SQLite) zum Verwalten von Notizen. Jeder Benutzer hat eine von drei Rollen (`viewer`, `editor`, `admin`). Nach der Anmeldung mit Passwort gibt es ein Bearer-Token, daneben lassen sich API-Tokens mit eingeschränkten Rechten anlegen. Sicherheitsrelevante Vorgänge landen in einem Audit-Log.

- Bedienung, Endpunkte, Rollen: [README.md](README.md)
- Datenfluss mit allen Prüfstellen: [docs/datenfluss.md](docs/datenfluss.md)
- Ausgeliefert als Container-Image über die GitHub Container Registry

## Angriffsfläche (STRIDE)

| Bedrohung | Beispiel | Maßnahme | Restrisiko |
|---|---|---|---|
| Spoofing | Gestohlenes Passwort oder Token | scrypt-Hashes, Tokens nur als SHA-256 gespeichert, Ablaufzeit | Kein Rate-Limit beim Login. Ein gestohlenes Token kann neue Tokens mit bis zu 90 Tagen Laufzeit erzeugen |
| Tampering | Fremde Notiz ändern, SQL-Injection | Eigentümerprüfung, nur parametrisiertes SQL, SAST | Wer Dateizugriff auf die DB hat, kann alles ändern |
| Repudiation | „Ich habe das nicht gelöscht“ | Audit-Log für alle sicherheitsrelevanten Vorgänge | Audit-Log liegt in derselben, veränderbaren Datei |
| Information Disclosure | Fremde private Notizen, Secrets in Logs | Sichtbarkeit direkt im SQL, 404 statt 403, `response_model`, keine Bodies in Logs | Kein eigenes TLS. Das Bootstrap-Passwort erscheint im Log, wenn `ADMIN_PASSWORD` fehlt |
| Denial of Service | Riesige Eingaben | Längen- und Wertgrenzen (Pydantic), `limit ≤ 100` | Kein Rate-Limit, scrypt kostet CPU je Login |
| Elevation of Privilege | Token mit mehr Rechten | Rechte = Token-Scopes ∩ aktuelle Rolle, letzter Admin geschützt | – |
| Lieferkette | Manipuliertes Paket oder Image | Hash- und Digest-Pinning, SBOM, Schwachstellen-Scan, Dependabot | Image nicht signiert |

## Feld 1 – Building von Artefakten

- **Kriterium:** 2. Ein Skript baut das Artefakt, die Nutzung ist dokumentiert.
- **Umsetzung:** `Dockerfile` (mehrstufig, non-root, Health Check) und `build.sh`, das mit dem Git-Commit taggt. `--smoke` startet den Container und prüft `/health`. Denselben Aufruf führt die CI bei jedem Pull Request aus. Zusätzlich, nicht als Vertiefung gewertet: Ein Merge nach `main` veröffentlicht das Image nach GHCR, sobald die CI grün ist.
- **Nachweise:** `Dockerfile`, `build.sh`, [docs/building.md](docs/building.md). Prüfen mit `./build.sh --smoke`.

## Feld 2 – Code Security (Vertiefung)

| Kriterium | Umsetzung | Werkzeug | Wo |
|---|---|---|---|
| 1 Fail Fast + Type Checker | Jede Eingabe wird vor der Endpunkt-Logik auf Typ, Länge, Muster und Wertebereich geprüft, Verstöße enden mit 422. mypy läuft in der CI. | Pydantic, mypy | `web/app.py` (Schemas `*In`, `Path`, `Query`), `pyproject.toml`, `ci.yml` |
| 2 Sichere Defaults + Fehlerbehandlung | Kein Standardpasswort (Zufallspasswort, wenn `ADMIN_PASSWORD` fehlt). Ein gesetztes `ADMIN_PASSWORD` unter 12 Zeichen bricht den Start ab (Fail Fast, `ConfigError`). Tokens laufen immer ab, 404 statt 403 bei fremden Notizen, einheitliche Login-Fehlermeldung. `/health` liefert 503 statt Stacktrace, bei fehlendem Schema ebenso wie bei nicht erreichbarer Datenbank. Die übrigen Endpunkte antworten dann mit einem generischen 500 ohne Details. Unerwartete Fehler werden als `http.error` geloggt. | – | `web/app.py` |
| 3 SAST + Secret Scanning automatisiert | bandit auf den Anwendungscode, gitleaks über die gesamte Git-Historie mit eigener Regel für `nt_`-Tokens | bandit, gitleaks | `ci.yml`, `.gitleaks.toml`, `.gitleaksignore` |

- **Datenfluss:** [docs/datenfluss.md](docs/datenfluss.md)
- **Positivtests:** [docs/positive-tests.md](docs/positive-tests.md) und `security_examples/run_positive_tests.sh`. Jedes Werkzeug findet ein echtes Problem im Demo-Code und lässt den Lauf scheitern.
- **Mitigiert:** Unsichere Muster und Secrets gelangen nicht unbemerkt in `main`. Ungültige Eingaben erreichen nie Datenbank oder Logik.
- **Verbleibend:** bandit erkennt Muster, aber keine Datenflüsse über mehrere Funktionen (nächster Schritt: CodeQL). Die gitleaks-Ausnahmen in `.gitleaks.toml` gelten für ganze Pfade (README, Tests, Demo-Code), ein echtes Secret dort fiele nicht auf. Enger gefasst ist `.gitleaksignore`: Dort steht ein einzelner Altfund aus der Git-Historie mit seinem Fingerprint.

## Feld 3 – Build & Supply Chain (Vertiefung)

Details, Nachweise und lokale Reproduktion: [docs/supply-chain.md](docs/supply-chain.md).

| Kriterium | Umsetzung | Werkzeug |
|---|---|---|
| 1 Pinning (Pflicht) | Python-Pakete mit `==` und SHA-256-Hash, Basis-Image mit Tag und Digest, Actions mit Commit-SHA | pip-tools |
| 2 SBOM | CycloneDX-SBOM aus dem veröffentlichten Image, als Workflow-Artefakt | Syft |
| 3 Schwachstellen-Scan | Alle Python-Abhängigkeiten bei Push, PR und wöchentlich | pip-audit |
| 4 Updates on-demand | PRs für Python, Docker und Actions, wöchentlich und auf Knopfdruck. Jeder PR baut und startet das Image. Patch- und Minor-Updates werden nach grüner CI automatisch gemergt, Major-Updates von Hand. Versionssprünge des Python-Images nimmt eine begründete `ignore`-Regel aus | Dependabot |
| Zusatz: Veröffentlichung nur nach CI | `build-and-push` hängt per `needs` hinter allen CI-Jobs | GitHub Actions |

- **Mitigiert:** Ausgetauschte Pakete, Images oder Actions brechen den Build ab. Bekannte CVEs fallen auf. Scheitert in der CI ein Test, ein Scan oder der Smoke-Test, wird kein Image veröffentlicht. Schon bei der Einführung fand pip-audit echte Lücken in `anyio` und `idna`, beide sind behoben.
- **Verbleibend:** Das Image ist nicht signiert. Debian-Pakete im Image werden nicht auf CVEs gescannt. Eine Backdoor in einer bereits gepinnten Version erkennt kein Hash. Automatisch gemergte Updates liest kein Mensch, davor steht nur die CI. Der GitHub-Runner (`ubuntu-latest`) und die Patch-Version von Python in der CI lassen sich nicht per Prüfsumme festlegen.

## Feld 4 – Logging & Betrieb

- **Kriterien:** 1 (strukturierte Logs) und 2 (Health Check).
- **Umsetzung:** `web/logging_setup.py` schreibt jede Logzeile als JSON nach STDOUT, auch uvicorns eigene Meldungen (Start, Shutdown, Tracebacks) und das Bootstrap-Passwort. STDERR bleibt leer. Pro Request werden Methode, Pfad, Status und Dauer geloggt, nie Body oder Token. `/health` prüft die Datenbank und liefert 200 oder 503 (fehlendes Schema oder DB nicht erreichbar), das Dockerfile nutzt den Endpunkt als `HEALTHCHECK`.
- **Prüfen:** `docker ps` zeigt `(healthy)`, `docker logs <id> 2>/dev/null | jq .` läuft ohne Parserfehler durch.

## Feld 5 – Dynamisches Testing

- **Kriterium:** 1. 18 pytest-Tests laufen bei jeder Änderung in der CI. `scripts/mutation_demo.py` baut 6 typische Sicherheitsfehler ein und zeigt, dass jeweils ein Test scheitert.
- **Nachweise:** [docs/testing.md](docs/testing.md), Schritt „Tests (pytest)“ in `ci.yml`.
