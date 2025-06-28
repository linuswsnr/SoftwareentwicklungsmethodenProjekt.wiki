
---

# 📜 Architecture Decision Records (ADR)

| Nummer   | Thema                    | Datum      | Status    |
|----------|--------------------------|------------|-----------|
| ADR-001  | LightGBM als ML Engine   | 27.03.25   | Accepted  |
| ADR-002  | Layered Architecture     | 02.04.25   | Accepted  |

---

## ADR-001: LightGBM als ML Engine

**Context:**  
Wir benötigen einen schnellen Tree-Booster für Tabulardaten.

**Decision:**  
LightGBM bietet das beste Verhältnis von Geschwindigkeit und Genauigkeit und ist unter MIT-Lizenz verfügbar.

**Consequences:**  
- Training ist (optimal) nur auf GPU möglich  
- Zusätzliche Abhängigkeiten (lightgbm, ggf. CUDA)

---

## ADR-002: Layered Architecture

**Context:**  
Das Projekt soll klar strukturierte Schichten für Daten, Logik und Präsentation haben.

**Decision:**  
Wir verwenden eine Layered Architecture (z.B. Data Layer, Logic Layer, UI Layer).

**Consequences:**  
- Bessere Wartbarkeit und Testbarkeit  
- Klare Trennung der Verantwortlichkeiten

---

**Hinweis:**  
Neue Architekturentscheidungen werden als weitere ADRs ergänzt.  
Jede Entscheidung sollte kurz den Kontext, die getroffene Wahl und die Konsequenzen beschreiben.

---
