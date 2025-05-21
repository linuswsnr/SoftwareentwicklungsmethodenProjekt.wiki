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

---

## Algorithmus 2: Support Vector Machine (SVM)

### Beschreibung
Die Support Vector Machine (SVM) ist ein Klassifikator, der versucht, die beste Trennlinie (Hyperplane) zwischen Klassen zu finden. Sie ist besonders effektiv bei hochdimensionalen Daten und kann mit nichtlinearen Trennlinien durch Anwendung des Kernel-Tricks umgehen.

### Vorteile
- Sehr effektiv bei der Klassifikation von hochdimensionalen Daten.
- Kann mit nichtlinearen Trennlinien arbeiten (Kernel-Trick).
- Gute Generalisierungsfähigkeit.

### Nachteile
- Langsame Trainingszeit bei großen Datensätzen.
- Wahl des richtigen Kernels kann schwierig sein.
- Nicht gut geeignet für sehr große Datenmengen ohne Kernel-Trick.

### Ergebnis im Projekt
- **Skalierbarkeit:** Schlecht für große Datensätze, sehr langsames Training.
- **Feature Engineering:** Leistung stark abhängig von den gewählten Features.
- **Interpretierbarkeit:** Kaum interpretierbar bei vielen Features (im Gegensatz zu Decision Trees oder LightGBM, die Feature Importance liefern).
- **GPU-Nutzung:** Kaum beschleunigbar.

**Fazit:**  
Eine SVM ist für das RadarScenes-Projekt nur für kleine, stark vorverarbeitete Datensätze sinnvoll, z.B. für einen Proof of Concept. Für die vollständigen großen Datenmengen ist sie aufgrund der Skalierbarkeit ungeeignet.