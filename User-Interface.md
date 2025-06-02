<html>
<body>
<!--StartFragment--><html><head></head><body><h1>User Interface</h1>
<blockquote>
<p><strong>Zweck der Seite</strong><br>
Diese Dokumentation erklärt Aufbau und Bedienung des interaktiven User Interfaces unseres Radar-Klassifikationsprojekts.<br>
Sie richtet sich an Entwickler:innen ohne Vorerfahrung mit PySide / Qt.</p>
</blockquote>
<hr>
<h2>1. Überblick</h2>

Bereich | Kurzbeschreibung
-- | --
Start-Screen | Datenquelle wählen, Modell laden
Analyse-Panel | Ergebnisse (Konfusionsmatrix, Accuracy-Plot) in Echtzeit sehen
Einstellungs-Sidebar | Parameter (FFT-Länge, Schwellwerte …) anpassen und Speichern


<p>Diese Seite muss <em>nur</em> angepasst werden, wenn <strong>neue Funktionalität</strong> oder <strong>neue UI-Komponente</strong> hinzukommt.<br>
Kleinere Layout- oder Farbänderungen erfordern <strong>keine</strong> Wiki-Aktualisierung.</p>
<hr>
<h2>6. Weiterführende Links</h2>
<ul>
<li>
<p><a href="https://doc.qt.io/qtforpython/">PySide-Doku</a></p>
</li>
<li>
<p><a href="https://matplotlib.org/stable/gallery/user_interfaces/embedding_in_qt_sgskip.html">Matplotlib – Embedding in Qt</a></p>
</li>
<li>
<p><a href="https://scikit-learn.org/stable/auto_examples/model_selection/plot_confusion_matrix.html">Konfusionsmatrix-Grundlagen</a></p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html>
# User Interface

> **Zweck der Seite**
> Diese Dokumentation erklärt Aufbau und Bedienung des interaktiven User Interfaces unseres Radar-Klassifikationsprojekts.
> Sie richtet sich an Entwickler\:innen ohne Vorerfahrung mit PySide / Qt.

---

## 1. Überblick

| Bereich                  | Kurzbeschreibung                                               |
| ------------------------ | -------------------------------------------------------------- |
| **Start-Screen**         | Datenquelle wählen, Modell laden                               |
| **Analyse-Panel**        | Ergebnisse (Konfusionsmatrix, Accuracy-Plot) in Echtzeit sehen |
| **Einstellungs-Sidebar** | Parameter (FFT-Länge, Schwellwerte …) anpassen und Speichern   |

Diagramm der Hauptfensterstruktur:

```
(MainWindow)
├─ MenuBar
├─ ToolBar
├─ CentralWidget
│  ├─ Left: ParameterSidebar
│  └─ Right: ResultTabs
└─ StatusBar
```

---

## 2. Verwendete UI-Elemente

| Element-Typ | PySide-Klasse     | Zweck/Funktion                             | Platzierung      |
| ----------- | ----------------- | ------------------------------------------ | ---------------- |
| Button      | `QPushButton`     | **Run Inference** – startet Klassifikation | ToolBar          |
| Dropdown    | `QComboBox`       | Modell- oder Datenwahl                     | Start-Screen     |
| Tabelle     | `QTableWidget`    | Detail-Ergebnisse pro Klasse               | Tab *"Details"*  |
| Heatmap     | Matplotlib-Canvas | Konfusionsmatrix anzeigen                  | Tab *"Overview"* |
| Textlabel   | `QLabel`          | Infotexte und Tool-Tipps                   | überall          |

> ⚠️ **Allgemein halten:** Wenn UI-Element optisch geändert wird (Farbe, Position), muss dieser Eintrag meist *nicht* angepasst werden, solange Name & Aufgabe gleich bleiben.

---

## 3. Bedienhinweise

1. **Modell laden:**
   `Datei → Modell öffnen…` – unterstützt `.pt` & `.onnx`.
2. **Parameter ändern:**
   Links im **ParameterSidebar** ändern; Änderungen wirken sofort nach „Run“.
3. **Konfusionsmatrix ansehen:**
   Reiter *Overview* auswählen; Heatmap aktualisiert sich live nach jedem Lauf.
4. **Ergebnisse exportieren:**
   Button **Export CSV** im ToolBar → legt Datei im Projektordner ab.

---

## 4. Architektur (PySide / Qt)

```
ui/
├─ main_window.py         # QMainWindow-Klasse
├─ widgets/
│  ├─ confusion_plot.py   # Matplotlib-Canvas
│  ├─ parameter_sidebar.py
│  └─ about_dialog.py
└─ resources.qrc          # Icons
```

* **Signal/Slot-Konzept:**
  `run_button.clicked → Controller.start_inference()`
* **Styling:** Qt-Stylesheet in `styles.qss`.

---

## 5. Pflege & Erweiterung

| Aufgabe               | Aufwand | Hinweis                                                                 |
| --------------------- | ------- | ----------------------------------------------------------------------- |
| Neues Modell-Dropdown | gering  | einfach `models.json` ergänzen                                          |
| Zusätzlicher Plot     | mittel  | Unter `widgets/` neue Canvas-Klasse, in `main_window.py` Tab hinzufügen |
| Layout-Refactoring    | hoch    | *Nur* durchführen, wenn Workflow geändert wird                          |

Diese Seite muss *nur* angepasst werden, wenn **neue Funktionalität** oder **neue UI-Komponente** hinzukommt.
Kleinere Layout- oder Farbänderungen erfordern **keine** Wiki-Aktualisierung.

---

## 6. Weiterführende Links

* [[PySide-Doku](https://doc.qt.io/qtforpython/)](https://doc.qt.io/qtforpython/)
* [[Matplotlib – Embedding in Qt](https://matplotlib.org/stable/gallery/user_interfaces/embedding_in_qt_sgskip.html)](https://matplotlib.org/stable/gallery/user_interfaces/embedding_in_qt_sgskip.html)
* [[Konfusionsmatrix-Grundlagen](https://scikit-learn.org/stable/auto_examples/model_selection/plot_confusion_matrix.html)](https://scikit-learn.org/stable/auto_examples/model_selection/plot_confusion_matrix.html)