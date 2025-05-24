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

### Eignung des Algorithmus für RadarScenes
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
- Nicht gut geeignet für große, komplexe Datensätze, wenn ein nichtlinearer Kernel benötigt wird.

### Eignung des Algorithmus für RadarScenes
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

### Eignung des Algorithmus für RadarScenes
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

### Eignung des Algorithmus für RadarScenes
- Random Forest kombiniert viele Decision Trees, benötigt mehr Speicher und Rechenzeit.
- Schwer nachvollziehbar, warum ein Sample einer bestimmten Klasse zugeordnet wird.
- GPU-Nutzung nicht verfügbar, daher langsames Training bei großen Datensätzen wie RadarScenes.

**Fazit:**  
Random Forest ist für die RadarScenes-Klassifikation denkbar und liefert bessere Performance als einzelne Decision Trees, allerdings auf Kosten von Rechenaufwand und Interpretierbarkeit.

---

## Algorithmus 4: Künstliche Neuronale Netze (ANNs)

### Beschreibung
Künstliche Neuronale Netze bestehen aus mehreren Schichten von verbundenen Neuronen und sind besonders leistungsfähig bei der Erkennung komplexer Muster und nichtlinearer Zusammenhänge in großen Datenmengen.

### Vorteile
- Sehr leistungsfähig bei der Erkennung komplexer Muster.
- Besonders geeignet für große Datenmengen.
- Gut bei der Erkennung nicht-linearer Zusammenhänge.

### Nachteile
- Erfordert viel Rechenleistung und Zeit für das Training.
- Gefahr der Überanpassung (Overfitting) ohne ausreichende Regularisierung.
- Schwierig zu interpretieren, da sie als "Black Box" agieren.

### Eignung des Algorithmus für RadarScenes
- **Erfahrung:** ANNs benötigen Feintuning (z.B. Anzahl der Schichten, Learning Rate, Aktivierungsfunktionen), was Erfahrung voraussetzt.
- **Analysierbarkeit:** Anfangs schwer nachvollziehbar, warum das Modell bestimmte Fehler macht.

**Fazit:**  
Da das Projektteam noch wenig Erfahrung mit Feintuning hat, können andere Algorithmen in kürzerer Zeit bessere Ergebnisse erzielen. Prinzipiell sind ANNs aber gut geeignet für die Klassifizierung der Objekte im RadarScenes-Datensatz.

---

## Algorithmus 5: Convolutional Neural Networks (CNNs)

### Beschreibung
CNNs sind spezielle neuronale Netze, die besonders für die Verarbeitung von Bilddaten oder Daten mit räumlichen Beziehungen entwickelt wurden. Sie erkennen Muster in komplexen Daten und übertreffen oft traditionelle Algorithmen in Genauigkeit.

### Vorteile
- Besonders geeignet für Daten mit räumlichen Zusammenhängen (z. B. Bilder, Heatmaps).
- Sehr leistungsfähig bei der Erkennung von Mustern in komplexen Daten.
- Oft höhere Genauigkeit als traditionelle Algorithmen.

### Nachteile
- Sehr hohe Rechenanforderungen.
- Benötigt große Datenmengen zum Training.
- Komplex in Modellierung und Feinabstimmung.

### Eignung des Algorithmus für RadarScenes
- Die große Datenmenge des RadarScenes-Datensatzes stellt kein Problem dar.
- Feinabstimmung des Modells ist entscheidend für sehr gute Ergebnisse.
- CNNs sind auf 2D-Daten mit räumlichen Mustern optimiert, daher ist eine Umwandlung der Radarpunktwolken in 2D-Raster (z. B. Radar-Gridmap) notwendig.

**Fazit:**  
CNNs sind prinzipiell sehr gut geeignet, sofern die Radardaten als 2D-Raster aufbereitet werden. Erfahrung in der Feinabstimmung ist jedoch notwendig, um das volle Potenzial auszuschöpfen.

---

## Algorithmus 6: LSTM (Long Short-Term Memory)

### Beschreibung
LSTM-Netzwerke sind eine spezielle Form von rekurrenten neuronalen Netzen (RNNs), die langfristige zeitliche Abhängigkeiten lernen können. Sie speichern Informationen über längere Zeiträume und sind ideal für sequenzielle Daten.

### Vorteile
- Erfassung langfristiger Abhängigkeiten in sequenziellen Daten.
- Versteht Sequenzen → Ideal, wenn einzelne Radaraufnahmen zu wenig Informationen bieten, aber Bewegungen über die Zeit Klarheit schaffen.
- Flexibel einsetzbar.
- Erkennt Trends wie „Beschleunigung“ oder „Richtungsänderung“ von Objekten.

### Nachteile
- Komplexer Aufbau → Sequenzen müssen korrekt vorbereitet werden (z. B. pro Track-ID als Folge von Zeitstempeln).
- Langsames Training, vor allem ohne GPU.
- Braucht große Datenmengen, um effektiv zu lernen.
- Schwer zu interpretieren, wie viele Deep-Learning-Modelle.

### Eignung des Algorithmus für RadarScenes
- Speichert Kontext über Zeit → Kann z. B. Bewegung eines Autos über mehrere Frames verfolgen.
- Hohe Anzahl an Sequenzen pro Objektklasse sollte im RadarScenes-Datensatz gegeben sein.
- Trainingszeit wird für den RadarScenes-Datensatz groß sein.
- LSTM ist komplexer, daher dauert die Entwicklung eines Prototyps länger als z. B. bei Gradient Boosting.
- Vorteilhaft, wenn Objekte über mehrere Zeitpunkte klassifiziert werden sollen; für einzelne Zeitstempel bietet LSTM keinen Mehrwert.

**Fazit:**  
LSTMs sind besonders geeignet für die Verarbeitung von Zeitfolgen und langfristigen Abhängigkeiten. Für einzelne Radar-Snapshots ist der Mehrwert gering. Falls gewünscht, können mit LSTM Objekte über mehrere Zeitpunkte klassifiziert werden.

---

## Algorithmus 7: Transformer

### Beschreibung
Transformer-Modelle sind besonders leistungsfähig bei der Verarbeitung von Sequenzen. Durch Self-Attention erfassen sie beliebige zeitliche Abhängigkeiten innerhalb einer Sequenz, unabhängig vom Abstand der Elemente. Sie verarbeiten die gesamte Sequenz parallel, was sie effizient für lange Sequenzen und große Datenmengen macht.

### Vorteile
- Bessere Langzeitabhängigkeitserfassung als LSTMs.
- Höhere Rechenleistung, aber durch Parallelisierung oft schneller als LSTM.
- Effizient bei langen Sequenzen und großen Datenmengen.

### Nachteile
- Meist höherer Datenbedarf als LSTMs.
- Höherer Rechenaufwand.

### Eignung des Algorithmus für RadarScenes
- Der RadarScenes-Datensatz bietet ausreichend große Datenmengen für Transformer.
- Kann Kontext über längere Zeiträume besser erfassen als LSTM.
- Vorteilhaft nur, wenn mehrere aufeinanderfolgende Radar-Snapshots (Sequenzen) verarbeitet werden.
- Für einzelne Zeitstempel bietet Transformer keinen signifikanten Vorteil.
- Falls gewünscht, können Transformer zur Analyse komplexer Bewegungsmuster über mehrere Zeitpunkte genutzt werden.

**Fazit:**  
Transformer sind hervorragend für sequenzielle Daten geeignet, insbesondere bei langen Zeitreihen. Mithilfe von Self-Attention können sie beliebige zeitliche Abhängigkeiten innerhalb einer Sequenz erfassen – unabhängig vom zeitlichen Abstand. Anders als LSTMs verarbeiten sie die gesamte Sequenz parallel, was sie bei großen Datenmengen und langen Sequenzen besonders effizient macht. Für die Klassifikation einzelner Radar-Snapshots bieten Transformer keine Vorteile. Ihr Potenzial zeigt sich erst bei der Analyse mehrerer aufeinanderfolgender Zeitpunkte, etwa zur Erkennung komplexer Bewegungsmuster. Damit könnten sie für eine Mehrzeitpunkt-Klassifikation im RadarScenes-Projekt sehr nützlich sein - falls dies im weiteren Projektverlauf gefordert wird. 

---

## Algorithmus 8: PointNet / PointNet++

### Beschreibung
PointNet und PointNet++ sind neuronale Netzwerke, die speziell für die Verarbeitung von rohen 3D-Punktwolken entwickelt wurden. Sie lernen direkt aus den Punktwolken ohne vorherige Feature-Extraktion und können die räumliche Struktur der Daten effektiv nutzen.

### Vorteile
- Direkte Verarbeitung roher Punktwolken ohne manuelle Feature-Extraktion.
- Effektive Nutzung der räumlichen Struktur von 3D-Daten (PointNet++ verbessert lokale Strukturen).
- Gut geeignet für 3D-Objekterkennung und Segmentierung.

### Nachteile
- Komplexe Modelle, die viel Rechenleistung benötigen.
- Erfordern umfangreiche Trainingsdaten und sorgfältiges Feintuning.

### Eignung des Algorithmus für RadarScenes
- Im RadarScenes-Projekt sind bereits Features extrahiert.
- PointNet und PointNet++ sind daher überflüssig, da sie darauf ausgelegt sind, direkt mit rohen Punktwolken zu arbeiten.

**Fazit:**  
Da die Daten im RadarScenes-Projekt bereits vorverarbeitet und mit Features versehen sind, sind PointNet und PointNet++ für dieses Projekt nicht sinnvoll einzusetzen.

---

## Algorithmus 9a: XGBoost

### Beschreibung
XGBoost (Extreme Gradient Boosting) ist ein leistungsfähiger und weit verbreiteter Gradient Boosting Algorithmus, der Entscheidungsbäume als Basis verwendet. Er kombiniert schwache Lernmodelle iterativ, um eine starke Vorhersage zu erzielen. XGBoost ist bekannt für seine gute Performance, flexible Modellierung und viele Tuning-Optionen, die es erlauben, das Modell an verschiedene Datensituationen anzupassen.

### Vorteile
- Sehr leistungsfähig bei strukturierten Daten.
- Gut geeignet für Datensätze mit vielen Merkmalen.
- Weniger anfällig für Überanpassung als einzelne Decision Trees.
- Feature Importance kann ausgegeben werden.

### Nachteile
- Kann bei großen Datensätzen rechenintensiv sein.
- Erfordert meist mehr Parameteranpassung (Tuning), um optimale Ergebnisse zu erzielen.
- Weniger erklärbar im Vergleich zu einfachen Algorithmen.

### Eignung des Algorithmus für RadarScenes
- RadarScenes liefert extrahierte Features wie Geschwindigkeit, Entfernung, RCS – ideal für XGBoost.
- Hunderte Merkmale pro Punkt sind kein Problem
- Boosting kann irrelevante Merkmale automatisch „aussortieren“.
- Hilfreich zur Analyse, welche Sensormerkmale besonders relevant für die Klassifikation sind
- Ideal für Einzelpunkt- oder Einzelbildklassifikation, keine zeitliche Abhängigkeit nötig.
-RadarScenes enthält >10 Millionen Punkte – Training kann viel Zeit und Speicher beanspruchen.
- Ohne gezieltes Hyperparameter-Tuning (z. B. mit Optuna) evtl. nicht optimale Ergebnisse.

**Fazit:** 
Der Algorithmus eignet sich hervorragend für strukturierte Daten mit vielen Merkmalen, wie sie bei RadarScenes vorkommen. Aufgrund seiner Fähigkeit, komplexe Zusammenhänge zu modellieren und dabei vergleichsweise robust gegenüber Überanpassung zu sein, kann XGBoost präzise Ergebnisse liefern. Besonders hilfreich ist auch die Möglichkeit, Feature-Wichtigkeiten auszugeben, was zusätzliche Einblicke in die Entscheidungsfindung des Modells ermöglicht. 

---

## Algorithmus 9b: LightGBM

### Beschreibung
LightGBM (Light Gradient Boosting Machine) ist eine moderne und effiziente Implementierung von Gradient Boosted Decision Trees, die speziell für Geschwindigkeit und Speichereffizienz bei großen Datenmengen optimiert wurde. Durch Techniken wie Gradient-based One-Side Sampling (GOSS) und Exclusive Feature Bundling (EFB) kann LightGBM große Datensätze schneller als viele andere Boosting-Algorithmen verarbeiten.

### Vorteile
- Sehr schnelle Trainingszeiten, besonders bei großen Datensätzen.
- Speichereffiziente Architektur, benötigt weniger RAM als XGBoost.
- Liefert auch ohne aufwändiges Tuning sehr gute Ergebnisse.
- Gut geeignet für Datensätze mit vielen Merkmalen.
- Weniger anfällig für Überanpassung als einzelne Decision Trees.
- Feature Importance kann ausgegeben werden.

### Nachteile
- Weniger erklärbar im Vergleich zu einfachen Algorithmen.
- Kann bei bestimmten Datenarten weniger stabil sein als XGBoost.

### Eignung des Algorithmus für RadarScenes
- Schnelleres Training und effizientere Verarbeitung großer Datenmengen als XGBoost.
- Hyperparameter-Tuning mit Optuna oder Grid Search möglich.
- Robust gegenüber irrelevanten Features, was bei hochdimensionalen Daten (RadarScenes mit vielen Merkmalen) hilfreich ist.
- Einfache Integration von Feature Importance – unterstützt Analyse und Modellverständnis
- Sehr gute Basis-Performance bereits ohne aufwendiges Tuning.

### Fazit
LightGBM ist eine ausgezeichnete Wahl für die Klassifikation von Radarpunkten, wenn die Punktwolken bereits in strukturierte Features (z. B. Geschwindigkeit, RCS, Entfernung) umgewandelt wurden. Das Modell ist extrem schnell, speichereffizient und liefert bereits ohne aufwändiges Tuning sehr gute Ergebnisse.

---

## Finale Entscheidung
Die finale Wahl trifft auf **LightGBM** aufgrund seiner hohen Effizienz, starken Basisperformance bei strukturierten Daten, geringen Speicheranforderungen und der Fähigkeit, große Mengen an vorverarbeiteten Radarpunkten schnell und zuverlässig zu klassifizieren. Durch gezieltes Feature-Tuning mit Tools wie Optuna lässt sich zudem weiteres Leistungspotenzial ausschöpfen.



## Quellen
KNN: https://scikit-learn.org/stable/modules/neighbors.html | https://www.geeksforgeeks.org/k-nearest-neighbours/

SVM: https://scikit-learn.org/stable/modules/svm.html | https://www.geeksforgeeks.org/k-nearest-neighbours/

Decision Trees: https://scikit-learn.org/stable/modules/tree.html | https://www.geeksforgeeks.org/k-nearest-neighbours/

Random Forests: https://scikit-learn.org/stable/modules/ensemble.html#random-forests | https://arxiv.org/abs/1407.7502

ANNs: https://medium.com/@nerminhafeez2002/deep-dive-into-neural-networks-192f2ddc2d46 | https://en.wikipedia.org/wiki/Neural_network_(machine_learning)#Advantages_and_disadvantages

CNNs: https://www.geeksforgeeks.org/convolutional-neural-network-cnn-in-machine-learning/

LSTM: https://www.geeksforgeeks.org/deep-learning-introduction-to-long-short-term-memory/ | https://colah.github.io/posts/2015-08-Understanding-LSTMs/

Transformer: https://arxiv.org/abs/2012.12556 | https://arxiv.org/abs/2306.02896 | https://www.geeksforgeeks.org/getting-started-with-transformers/

Pointnet / Pointnet++: https://datascienceub.medium.com/pointnet-implementation-explained-visually-c7e300139698

XGBoost: https://xgboost.readthedocs.io/en/release_3.0.0/ | https://www.geeksforgeeks.org/k-nearest-neighbours/

LightGBM: https://lightgbm.readthedocs.io/en/stable/ | https://www.geeksforgeeks.org/lightgbm-light-gradient-boosting-machine/
