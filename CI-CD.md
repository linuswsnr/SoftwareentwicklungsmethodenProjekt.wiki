
# ✅ CI/CD & Qualitätssicherung

Dieses Projekt verwendet **GitHub Actions** für Continuous Integration (CI) und automatische Qualitätskontrolle.

---

## 1. Was ist CI/CD?

- **Continuous Integration (CI):**  
  Automatisches Testen und Überprüfen des Codes bei jedem Push oder Pull Request.
- **Quality Gate:**  
  Der Code wird nur gemerged, wenn alle Tests und Linting-Prüfungen erfolgreich sind.

---

## 2. GitHub Actions Workflow

![CI](https://github.com/<USER>/<REPO>/actions/workflows/ci.yml/badge.svg)

> **Hinweis:** Ersetze `<USER>` und `<REPO>` im Badge-Link durch deinen GitHub-Benutzernamen und den Repository-Namen.

---

## 3. Workflow-Definition (Kurzfassung)

```yaml
# .github/workflows/ci.yml
name: CI
on: [push, pull_request]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up Python
        uses: actions/setup-python@v5
        with: {python-version: '3.11'}
      - run: pip install -r requirements.txt
      - run: flake8 src tests
      - run: pytest
```

---

## 4. Was wird geprüft?

- **Code-Qualität:**  
  Mit `flake8` wird geprüft, ob der Code den Style-Guidelines entspricht.
- **Automatische Tests:**  
  Mit `pytest` werden alle Unit- und Integrationstests ausgeführt.
- **Schnelles Feedback:**  
  Fehler werden sofort im Pull Request angezeigt.

---

## 5. Vorteile

- Weniger Fehler im Haupt-Branch
- Einheitlicher Code-Stil
- Schnellere Entwicklung durch automatisches Feedback

---

**Tipp:**  
Weitere Informationen zu GitHub Actions findest du in der [offiziellen Dokumentation](https://docs.github.com/en/actions).

---

### 📌 **So fügst du das in die Wiki ein:**
- Erstelle eine neue Seite mit dem Titel **CI/CD & Qualitätssicherung** oder **Continuous Integration**
- Füge den obigen Text ein
- Ersetze `<USER>` und `<REPO>` im Badge-Link durch deinen GitHub-Namen und Projektnamen

---

