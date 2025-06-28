
---

# 🏗️ Software-Architektur

```mermaid
graph LR
  UI -->|REST| Service
  Service --> Repo
  Repo --> DB[(PostgreSQL)]
```

---

## Layer-Übersicht

| Layer       | Verantwortung                | Haupt-Module         |
|-------------|-----------------------------|----------------------|
| **UI**      | Qt-Frontend                 | `ui/`                |
| **Service** | Business-Logik & API        | `src/service/`       |
| **Repo**    | Datenbank-Zugriff           | `src/repo/`          |
| **DB**      | Persistenz (PostgreSQL)     | -                    |

---

## Beschreibung

- **UI:**  
  Die grafische Benutzeroberfläche (GUI) basiert auf Qt und ermöglicht die Interaktion mit dem System.

- **Service:**  
  Enthält die Geschäftslogik und stellt eine REST-API bereit, über die die UI und andere Clients kommunizieren.

- **Repository:**  
  Kapselt den Zugriff auf die Datenbank (CRUD-Operationen).

- **DB:**  
  Persistente Speicherung aller relevanten Daten in einer PostgreSQL-Datenbank.

---

**Hinweis:**  
Diese Schichtenarchitektur sorgt für eine klare Trennung der Verantwortlichkeiten und erleichtert Wartung, Test und Erweiterung des Systems.

---
