# Vergleich von Algorithmen zur Klassifizierung von Radar-Punktewolken

---

## Algorithmus 1: K-Nearest Neighbors (KNN)

### Beschreibung
KNN ist ein einfacher, instanzbasierter Klassifikator, der ein neues Objekt anhand der Mehrheitsklasse seiner k nächsten Nachbarn im Merkmalsraum klassifiziert. Es werden keine Annahmen über die Verteilung der Daten getroffen.

### Vorteile
- Einfach zu implementieren und zu verstehen.
- Gut geeignet für Probleme mit klar trennbaren Klassen.
- Keine Annahmen über die Verteilung der Daten.

### Nachteile
- Rechenintensiv bei großen Datensätzen, besonders bei vielen Merkmalen.
- Sensibel gegenüber irrelevanten Merkmalen und Ausreißern.
- Schlechte Performance bei hochdimensionalen Daten.

### Ergebnis im Projekt
- **Skalierbarkeit:** Schlecht – hohe Rechenzeit bei vielen Datenpunkten (RadarScenes > 10 Mio Punkte).
- **Trainingsaufwand:** Keiner – speichert nur die Trainingsdaten (Lazy Learner).
- **Vorhersageaufwand:** Sehr hoch – für jede Vorhersage muss die Distanz zu allen Trainingspunkten berechnet werden.
- **Featurebedarf:** Erfordert sorgfältige Vorverarbeitung und Skalierung der Features (z. B. Entfernung, Geschwindigkeit, RCS).
- **Robustheit:** Empfindlich gegenüber Ausreißern und unbalancierten Datenmengen.
- **GPU-Nutzung:** Keine, rein CPU-basiert.
- **Eignung für Punktwolken:** Nicht optimal – nutzt keine Nachbarschafts- oder Sensorstruktur aus.
- **Hohe Dimensionalität:** Problematisch durch Curse of Dimensionality, Abstände werden weniger aussagekräftig.
- **Speicher:** Speichert alle Trainingsdaten, was bei großen Datensätzen wie RadarScenes zu hohen Speicheranforderungen und langsamer Vorhersage führt.

**Fazit:**  
KNN ist für große und hochdimensionale Punktwolken-Datensätze wie RadarScenes nicht geeignet. Es ist eher für kleinere, gut aufbereitete Datensätze praktikabel.