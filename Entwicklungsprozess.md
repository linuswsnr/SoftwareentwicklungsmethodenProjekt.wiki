---

# 🔄 Entwicklungsprozess

Diese Seite beschreibt den Entwicklungsprozess, die verwendeten Tools und die Team-Workflows im Projekt.

---

## 1. Vorgehensmodell

- **Agil (z.B. Scrum/Kanban):**  
  Das Team arbeitet iterativ in kurzen Sprints. Aufgaben werden im Kanban-Board verwaltet.
- **Regelmäßige Meetings:**  
  Wöchentliche Abstimmung zur Planung und zum Stand der Entwicklung.

---

## 2. Tools & Technologien

| Zweck                | Tool/Technologie         |
|----------------------|-------------------------|
| Versionskontrolle    | Git, GitHub             |
| Aufgabenmanagement   | GitHub Issues, Projects |
| Dokumentation        | GitHub Wiki             |
| Entwicklung          | Python, PySide6, scikit-learn, LightGBM, matplotlib |
| Testing              | pytest                  |

---

## 3. Branching-Strategie

- **main:** Stabile Version, produktionsbereit
- **feature/*** : Für neue Features oder größere Änderungen
- **bugfix/***  : Für Fehlerbehebungen
- **pull requests:** Änderungen werden über Pull Requests in main gemerged

---

## 4. Code-Review & Qualitätssicherung

- Jeder Pull Request wird von mindestens einer Person reviewed.
- Automatische Tests (sofern vorhanden) werden vor dem Merge ausgeführt.
- Einhaltung von PEP8 und Code-Standards.

---

## 5. Entwicklungszyklus

1. **Issue anlegen:**  
   Neue Aufgabe oder Bug als Issue im GitHub-Board anlegen.
2. **Branch erstellen:**  
   z.B. `feature/neues-ui-element`
3. **Entwicklung & Commit:**  
   Änderungen lokal entwickeln, regelmäßig committen.
4. **Push & Pull Request:**  
   Branch pushen und Pull Request eröffnen.
5. **Review & Merge:**  
   Nach Review wird der Branch in `main` gemerged.
6. **Dokumentation:**  
   Wichtige Änderungen in der Wiki oder im README dokumentieren.

---

## 6. Kommunikation

- Hauptsächlich über GitHub-Issues und Pull Requests.
- Optional: Team-Chat (z.B. Slack, Discord) für schnelle Abstimmungen.

---

## 7. Lessons Learned (optional)

- Was hat im Prozess gut funktioniert?
- Wo gab es Herausforderungen?
- Was würden wir beim nächsten Mal anders machen?

---

**Hinweis:**  
Der Entwicklungsprozess kann je nach Teamgröße und Projektphase angepasst werden.

---

