
# 📊 Projektübersicht

Diese Seite bietet einen Überblick über das Projekt, seine Ziele, die wichtigsten Komponenten und den aktuellen Stand.

---

## 1. Projektziel

Das Ziel dieses Projekts ist die Entwicklung eines Machine-Learning-Systems zur Klassifikation von Radarszenen. Das System soll verschiedene Verkehrsteilnehmer (z.B. Autos, Fußgänger, Zweiräder) anhand von Radardaten erkennen und klassifizieren.

---

## 2. Hauptfunktionen

- **Datenvorverarbeitung:** Automatisches Einlesen, Bereinigen und Aufteilen der Rohdaten.
- **Modelltraining:** Training eines Klassifikationsmodells (z.B. LightGBM) auf den vorbereiteten Daten.
- **Modellbewertung:** Auswertung der Modellleistung mit Metriken, Konfusionsmatrix und automatischer Textauswertung.
- **Visualisierung:** Darstellung der Ergebnisse als Plots und Textbilder.
- **GUI:** Grafische Benutzeroberfläche zur einfachen Bedienung und Visualisierung.

---

## 3. Projektstruktur

```
SoftwareentwicklungsmethodenProjekt/
│
├── dataset/                  # Rohdaten und vorbereitete Daten
├── models/                   # Gespeicherte Modelle und Encoder
├── results/                  # Alle Ergebnisdateien (Plots, Metriken, Textbilder)
├── scripts/                  # Ausführbare Skripte (Training, Test, Datenvorbereitung)
├── radarscenes_classifier/   # Zentrale Modullogik (Preprocessing, Training, Evaluation, Textauswertung)
├── gui/                      # GUI-Komponenten
├── tests/                    # Unittests
├── main.py                   # Startpunkt für die GUI
└── README.md                 # Projektbeschreibung
```

---

## 4. Workflow

1. **Daten vorbereiten:**  
   Rohdaten in `dataset/radar_scenes/data/` ablegen und `scripts/prepare_data.py` ausführen.

2. **Modell trainieren:**  
   `scripts/train_model.py` ausführen.

3. **Modell testen:**  
   `scripts/test_model.py` ausführen.

4. **Ergebnisse analysieren:**  
   Plots und Textauswertungen im Ordner `results/` ansehen.

5. **GUI starten:**  
   `python main.py` ausführen.

---

## 5. Aktueller Stand

- [x] Datenvorverarbeitung implementiert
- [x] Trainings- und Testskripte verfügbar
- [x] Automatische Textauswertung und Visualisierung
- [x] GUI-Prototyp vorhanden
- [ ] Erweiterte Optimierung und weitere Features in Arbeit

---

## 6. Weiterführende Links

- [Installationsanleitung](./Installationsanleitung)
- [Projektentscheidungen](./Projektentscheidungen)
- [User Interface](./User%20Interface)

---

**Hinweis:**  
Für Details zu einzelnen Komponenten siehe die jeweiligen Wiki-Seiten oder das README im Hauptverzeichnis.

---

