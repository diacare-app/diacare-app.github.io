# DiaCycle GitHub Pages (`site/`)

Statische, zweisprachige Webseite (Deutsch & Englisch) für die Android-App **DiaCycle** (`de.diacycle.app`) – bestehend aus Startseite, ausführlicher Funktionsanleitung, Datenschutzerklärung und Impressum im *Modern-Medical*-Designsystem inklusive lokaler Light-/Dark-Screenshots (`site/assets/screens/`), ohne Cookies, Tracking oder externe Ressourcen.

## 1. Seitenstruktur & Play-Store-URLs

| Seite | Sprache | Pfad im Ordner `site/` | Zielpfad auf GitHub Pages |
|---|---|---|---|
| Startseite | Deutsch | `index.html` | `/` |
| Anleitung (Funktionsweise) | Deutsch | `anleitung/index.html` | `/anleitung/` |
| Datenschutzerklärung | Deutsch | `datenschutz/index.html` | `/datenschutz/` |
| Impressum | Deutsch | `impressum/index.html` | `/impressum/` |
| Landing Page | Englisch | `en/index.html` | `/en/` |
| App Guide (How It Works) | Englisch | `en/guide/index.html` | `/en/guide/` |
| Privacy Policy | Englisch | `en/privacy/index.html` | `/en/privacy/` |
| Legal Notice | Englisch | `en/imprint/index.html` | `/en/imprint/` |

## 2. Pflichtschritt vor Veröffentlichung: Platzhalter ersetzen

Alle Pflichtangaben nach Art. 13 DSGVO und § 5 DDG (Name, Anschrift, Kontakt-E-Mail und Stand-Datum) sind mit `<span class="todo-placeholder">...</span>` markiert.

Alle offenen Platzhalter lassen sich mit folgendem Befehl auflisten:

```bash
grep -rn "todo-placeholder" site/
```

Ersetze vor dem Go-Live jeden Treffer durch deine realen Angaben und entferne dabei das `<span class="todo-placeholder">...</span>`-Wrapper-Tag. Sofern kein redaktionell-journalistisches Angebot vorliegt, kann der Abschnitt zu § 18 Abs. 2 MStV im Impressum (`impressum/index.html` bzw. `en/imprint/index.html`) entweder ausgefüllt oder entfernt werden.

## 3. Lokale Vorschau prüfen

```bash
python3 -m http.server 8000 --directory site
```

Anschließend im Browser `http://localhost:8000/` öffnen und Navigation, Sprachwechsel (`DE` / `EN`) sowie Hell-/Dunkelmodus prüfen.

## 4. Veröffentlichung auf GitHub Pages (ohne GitHub Actions Workflow)

### Variante A: Im selben Repository über einen `gh-pages`-Branch
Geeignet, wenn das Repository öffentlich ist (oder ein GitHub-Pro-/Enterprise-Tarif für private Pages-Repositories genutzt wird):

```bash
git subtree push --prefix=site origin gh-pages
```

Danach auf GitHub unter **Settings → Pages → Build and deployment** einstellen:
- **Source:** `Deploy from a branch`
- **Branch:** `gh-pages` und Ordner `/ (root)`

Die Play-Store-Datenschutz-URLs lauten anschließend:
- Deutsch: `https://<nutzername>.github.io/<repo>/datenschutz/`
- Englisch: `https://<nutzername>.github.io/<repo>/en/privacy/`

### Variante B: Separates öffentliches Repository (empfohlen bei privatem App-Repository)
1. Neues öffentliches Repository auf GitHub anlegen (z. B. `dia-cycle-pages`).
2. Den **Inhalt** des Ordners `site/` in den `main`-Branch dieses neuen Repositories pushen.
3. Unter **Settings → Pages → Build and deployment** `Deploy from a branch` mit `main` / `/ (root)` aktivieren.
