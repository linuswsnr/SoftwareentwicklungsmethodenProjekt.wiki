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

---

## Algorithmus 3a: Decision Trees

### Beschreibung
Decision Trees sind baumartige Modelle, die Entscheidungen durch eine Abfolge von Fragen basierend auf den Features treffen. Jeder Knoten entspricht einer Abfrage eines Merkmals, und die Blätter enthalten die Klassenzuweisung.

### Vorteile
- Einfach zu interpretieren und zu visualisieren.
- Schnell in der Vorhersage.
- Keine Datenvorverarbeitung erforderlich.

### Nachteile
- Neigen stark zu Überanpassung (Overfitting).
- Wenig robust gegenüber verrauschten Features.
- Kleine Änderungen in den Daten können zu großen Veränderungen im Baum führen.

### Ergebnis im Projekt
- Einzelner Baum lernt oft „zu einfach“ und hat schlechte Generalisierungsfähigkeit.
- Überanpassung ist ein Problem, da RadarScenes viele Features enthält.
- Robustheit ist gering: kleine Änderungen in den Daten können den Baum stark verändern.

**Fazit:**  
Decision Trees eignen sich maximal als Baseline-Modell für RadarScenes, sind aber aufgrund schlechter Generalisierung und Überanpassung nicht für die finale Klassifikation geeignet.

---

## Algorithmus 3b: Random Forest

### Beschreibung
Random Forest ist ein Ensemble aus vielen Decision Trees, die auf unterschiedlichen zufälligen Stichproben und Feature-Sets trainiert werden. Die Vorhersage erfolgt durch Mehrheitsentscheidung der einzelnen Bäume.

### Vorteile
- Robust gegenüber Ausreißern und fehlenden Werten.
- Bessere Generalisierungsfähigkeit als einzelne Decision Trees.
- Hohe Genauigkeit durch Ensemble-Ansatz.

### Nachteile
- Schwer zu interpretieren, da viele Bäume zusammenwirken.
- Rechenintensiv und speicheraufwendig, besonders bei großen Datensätzen.
- Training läuft nur auf CPU und ist bei großen Datenmengen langsam.

### Ergebnis im Projekt
- Random Forest kombiniert viele Decision Trees, benötigt mehr Speicher und Rechenzeit.
- Schwer nachvollziehbar, warum ein Sample einer bestimmten Klasse zugeordnet wird.
- GPU-Nutzung nicht verfügbar, daher langsames Training bei großen Datensätzen wie RadarScenes.

**Fazit:**  
Random Forest ist für die RadarScenes-Klassifikation denkbar und liefert bessere Performance als einzelne Decision Trees, allerdings auf Kosten von Rechenaufwand und Interpretierbarkeit.