---

# 🧑‍💻 Coding Standards

Diese Seite beschreibt die wichtigsten Konventionen und Regeln für das Schreiben von Code in diesem Projekt.

---

## 1. Allgemeine Prinzipien

- **Lesbarkeit vor Kürze:**  
  Klarer, verständlicher Code ist wichtiger als möglichst kurzer Code.
- **Konsistenz:**  
  Gleiche Probleme werden im ganzen Projekt auf die gleiche Weise gelöst.
- **Dokumentation:**  
  Wichtige Funktionen, Klassen und Module werden mit Docstrings dokumentiert.

---

## 2. Python-Spezifische Regeln

- **PEP8:**  
  Der gesamte Python-Code folgt dem [PEP8-Standard](https://peps.python.org/pep-0008/).
- **Einrückung:**  
  4 Leerzeichen pro Ebene, keine Tabs.
- **Maximale Zeilenlänge:**  
  100 Zeichen pro Zeile (wenn möglich).
- **Variablennamen:**  
  - Funktionen und Variablen: `snake_case`
  - Klassen: `CamelCase`
  - Konstanten: `UPPER_CASE`
- **Importe:**  
  - Standardbibliothek zuerst, dann Drittanbieter, dann eigene Module.
  - Alphabetisch sortiert, jeweils durch eine Leerzeile getrennt.

---

## 3. Kommentare & Docstrings

- **Funktionen und Klassen:**  
  Jede Funktion und Klasse erhält einen kurzen Docstring (in Deutsch oder Englisch).
- **Inline-Kommentare:**  
  Nur wenn der Code nicht selbsterklärend ist.

**Beispiel:**
```python
def lade_daten(pfad: str) -> pd.DataFrame:
    """
    Lädt die Daten aus einer Pickle-Datei.
    Args:
        pfad (str): Pfad zur Pickle-Datei.
    Returns:
        pd.DataFrame: Geladene Daten.
    """
    return pd.read_pickle(pfad)
```

---

## 4. Git-Konventionen

- **Commit-Messages:**  
  - Kurz und prägnant (max. 50 Zeichen in der ersten Zeile)
  - Im Präsens, z.B. „Füge neue Auswertungsfunktion hinzu“
- **Branches:**  
  - Feature-Branches: `feature/feature-name`
  - Bugfix-Branches: `bugfix/bug-description`

---

## 5. Code Reviews

- Jeder Pull Request wird von mindestens einer Person reviewed.
- Feedback wird konstruktiv und respektvoll gegeben.

---

## 6. Tools

- **Linter:**  
  Automatische Code-Prüfung mit `flake8` oder `pylint`.
- **Formatter:**  
  Einheitliche Formatierung mit `black` (optional).

---

**Hinweis:**  
Bei Fragen oder Unsicherheiten bitte im Team oder bei den Maintainer:innen nachfragen.

---
