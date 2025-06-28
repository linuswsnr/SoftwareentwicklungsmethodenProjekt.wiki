
# 📊 Data-Pipeline & Klassifikator

## Übersicht

```mermaid
flowchart TD
  A[Raw RadarScenes] --> B[preprocess.py]
  B --> C{Clean CSV}
  C -->|train| D[LightGBM]
  C -->|val| E[Metrics]
  D --> F[model.pkl]
```

---

## Pipeline-Skripte

| Script           | Input                | Output                | Beschreibung                                 |
|------------------|----------------------|-----------------------|----------------------------------------------|
| preprocess.py    | *.h5                 | clean.csv             | Entfernt Outlier, normalisiert Features      |
| train_model.py   | clean.csv            | model.pkl             | LightGBM, GridSearchCV                      |
| evaluate.py      | model.pkl & Test-Set | report.json, confusion.png | Classification Report, Konfusionsmatrix |

---

## Training & Ausführung

**Training erneut starten:**

```bash
make data   # ruft preprocess.py auf
make train  # ruft train_model.py auf
```

---

**Hinweis:**  
- Die Datenpipeline sorgt für saubere, normalisierte Trainingsdaten.
- Das Modell wird mit LightGBM trainiert und automatisch bewertet.
- Alle Ergebnisse (Metriken, Plots) werden im Ordner `results/` gespeichert.

---

