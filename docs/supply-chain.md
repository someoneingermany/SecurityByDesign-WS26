# Feld 3 – Build & Supply Chain (Vertiefung)

Alle vier Kriterien sind erfüllt. Pro Kriterium steht hier, was umgesetzt ist, wo der Nachweis liegt und wie man es lokal reproduziert.

**Risiko:** Ein Angreifer greift nicht unseren Code an, sondern etwas, dem wir vertrauen: ein PyPI-Paket, das Basis-Image oder eine GitHub Action (Folie 160). Dazu kommen bekannte Schwachstellen in Abhängigkeiten, die niemand bemerkt.

## 1. Pinning mit Release-Tag und Prüfsumme (Immer-Pflicht)

| Was | Wie gepinnt | Datei |
|---|---|---|
| Python-Laufzeitpakete (direkt und transitiv) | `paket==version` + `--hash=sha256:…` | `requirements.txt` (aus `requirements.in`) |
| Python-Werkzeuge der CI (mypy, bandit, pytest, httpx, pip-audit) | wie oben, Laufzeitpakete in identischer Version | `web/requirements-dev.txt` (aus `web/requirements-dev.in`) |
| Basis-Image | `python:3.12-slim@sha256:<digest>` in beiden `FROM`-Zeilen | `Dockerfile` |
| GitHub Actions | 40-stelliger Commit-SHA + Kommentar `# vX.Y.Z` | `.github/workflows/*.yml` |
| Systempakete im Image | keine (Health Check per Python statt `curl`) | `Dockerfile` |

`pip install --require-hashes` bricht ab, wenn eine Datei nicht exakt dem geprüften Stand entspricht. Ein Digest lässt sich im Gegensatz zu einem Tag nicht umbiegen (Folie 164–166).

**Lokal reproduzieren:**
```bash
pip install --require-hashes -r web/requirements-dev.txt      # bricht bei jeder Abweichung ab
grep -n "^FROM" Dockerfile                                     # beide Zeilen mit @sha256:
grep -n "uses:" .github/workflows/*.yml                        # alle mit Commit-SHA
```

Lock-Dateien neu erzeugen (im Python-Image, damit die Auflösung zum Image passt):
```bash
docker run --rm -v "$PWD":/w -w /w python:3.12-slim sh -c "pip install -q pip-tools==7.7.0 && \
  pip-compile --strip-extras --allow-unsafe --generate-hashes --output-file=requirements.txt requirements.in && \
  cd web && pip-compile --strip-extras --allow-unsafe --generate-hashes --output-file=requirements-dev.txt requirements-dev.in"
```

## 2. SBOM (automatisch erzeugt)

**Werkzeug:** Syft über `anchore/sbom-action`, Format CycloneDX JSON (Folie 161–163).

**Wo:** `.github/workflows/build-deploy.yml`, Schritt „SBOM des veröffentlichten Images erzeugen“. Er läuft bei jedem Push nach `main`, direkt nach dem Push des Images und damit erst nach erfolgreicher CI.

Die SBOM entsteht aus dem fertigen Image. Sie enthält deshalb auch die Debian-Pakete des Basis-Images, nicht nur die Python-Pakete.

**Nachweis:** Jeder Lauf von `Build & Publish` → Abschnitt *Artifacts* → `sbom-notizen-api.cdx.json`.

**Lokal reproduzieren:**
```bash
docker build -t notizen-api:local .
syft notizen-api:local -o cyclonedx-json=sbom.cdx.json
```

## 3. Schwachstellen-Scan der Abhängigkeiten

**Werkzeug:** pip-audit gegen die PyPI/OSV-Schwachstellendatenbank.

**Wo:** `.github/workflows/ci.yml`, Schritt „Schwachstellen-Scan der Abhängigkeiten“. Geprüft werden `requirements.txt` und `web/requirements-dev.txt` bei jedem Push, jedem PR und zusätzlich jeden Montag. Der Zeitplan ist nötig, weil neue CVEs auch ohne Code-Änderung erscheinen. Jeder Fund lässt die CI fehlschlagen.

**Echter Fund bei der Einführung:** pip-audit meldete in den transitiven Abhängigkeiten `anyio` 4.11.0 (CVE-2026-63374, CVE-2026-64847) und `idna` 3.11 (CVE-2026-45409). Beide wurden mit `pip-compile --upgrade-package` auf 4.16.0 bzw. 3.20 angehoben.

**Lokal reproduzieren:**
```bash
pip-audit --strict --require-hashes --disable-pip -r requirements.txt   # erwartet: No known vulnerabilities found
```

## 4. Automatisierte Updates (Dependabot)

**Konfiguration:** `.github/dependabot.yml` (Folie 169):
- `pip` für `/web`: erkennt die pip-compile-Dateien und erzeugt beide Lock-Dateien inklusive Hashes neu.
- `docker`: aktualisiert Tag und Digest des Basis-Images.
- `github-actions`: aktualisiert die Commit-SHAs.

**Abweichung vom Standard:** Es gibt nur einen `pip`-Eintrag, obwohl die Lock-Dateien an zwei Orten liegen. `web/requirements-dev.in` bindet die Laufzeit-Abhängigkeiten über `-r ../requirements.in` ein. Von `/web` aus hebt Dependabot deshalb `requirements.txt` und `web/requirements-dev.txt` gemeinsam an, wie beim fastapi-Update (PR #11). Ein früherer zweiter Eintrag für `/` schlug wiederholt fehl: Er erfasste auch `web/requirements-dev.in`, rechnete mit Python 3.10 statt 3.12 und konnte die Datei nicht auflösen. Sein einziger PR (#10) hob nur `requirements.txt` an, die CI lehnte ihn ab.

**Was ein Update-PR durchläuft:** Tests, mypy, bandit, pip-audit, gitleaks und den Job `image-smoke-test`, der das Image mit `./build.sh --smoke` baut und startet. Wichtig ist das vor allem bei Updates des Basis-Images. Die übrigen Jobs testen mit dem Python aus `setup-python` und würden ein kaputtes Dockerfile nicht bemerken.

**Umgang mit den PRs:**
- Patch- und Minor-Updates mergt GitHub automatisch, sobald die Pflicht-Checks grün sind. Der Workflow `dependabot-automerge.yml` schaltet dafür am PR den Auto-Merge ein, mehr tut er nicht.
- Major-Updates bleiben offen und werden nach einem Blick in die Release Notes von Hand gemergt (geänderte Eingaben, neue Node-Version). Dasselbe gilt für jeden PR, den Dependabot nicht als Patch- oder Minor-Update einstuft.
- Versionssprünge des Python-Images (etwa 3.12 → 3.15) lehnen wir per `ignore`-Regel ab. Die Python-Version steht an drei Stellen, die zusammenpassen müssen: im `Dockerfile`, in `ci.yml` (`python-version`) und in den Lock-Dateien, die `pip-compile` unter 3.12 erzeugt hat. Den Wechsel machen wir von Hand in einem gemeinsamen PR.

**Voraussetzungen für den Auto-Merge:** In den Repository-Einstellungen ist *Allow auto-merge* aktiv, und die Branch Protection auf `main` verlangt die Checks `test-and-analyze`, `image-smoke-test` und `secret-scanning`. Ohne Pflicht-Checks hätte der Auto-Merge nichts, worauf er wartet.

**Restrisiko des Auto-Merge:** Ein automatisch gemergtes Update hat kein Mensch gelesen. Davor stehen nur die CI und das Hash-Pinning. Bei Paketen mit Version 0.x wie fastapi kann außerdem schon ein Minor-Update inkompatibel sein. Und weil der Merge mit dem `GITHUB_TOKEN` geschieht, startet er `Build & Publish` nicht: Ein automatisch gemergtes Update steckt erst im nächsten veröffentlichten Image, also nach dem nächsten regulären Push oder einem manuellen Start des Workflows.

**Veröffentlichung nur nach CI:** `build-deploy.yml` ruft `ci.yml` als Job auf, `build-and-push` hängt per `needs` dahinter. Ein Update, das die CI bricht, erreicht GHCR nicht.

**On-demand auslösen:** *Insights → Dependency graph → Dependabot* → *Check for updates*. Zusätzlich in *Settings → Code security* die *Dependabot security updates* aktivieren.

**Nachweis:** Tab *Pull requests*, Autor `dependabot`. Gemergt sind #4, #6 bis #9, #11 und #13, begründet abgelehnt #5 (Python 3.15) und #10 (widersprüchliche Lock-Dateien).
