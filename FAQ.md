
# ❓ FAQ – Häufig gestellte Fragen

Hier findest du Antworten auf häufig gestellte Fragen rund um das Projekt.

---

### **1. Wie installiere ich alle Abhängigkeiten?**
Alle benötigten Pakete sind in der Datei `requirements.txt` bzw. `environment.yaml` aufgelistet.  
Führe einfach aus:
```bash
pip install -r requirements.txt
```
oder (mit Conda):
```bash
conda env create -f environment.yaml
```

---

### **2. Wo finde ich die Ergebnisse nach dem Training/Test?**
Alle Ergebnisdateien (Plots, Metriken, Textauswertungen) werden im Ordner `results/` gespeichert.

---

### **3. Wie starte ich die grafische Benutzeroberfläche (GUI)?**
Mit folgendem Befehl:
```bash
python main.py
```

---

### **4. Was mache ich, wenn ein ImportError auftritt?**
Stelle sicher, dass alle Abhängigkeiten installiert sind und du die virtuelle Umgebung aktiviert hast.  
Siehe auch [Installationsanleitung](./Installationsanleitung).

---

### **5. Wie kann ich eigene Daten verwenden?**
Lege deine Rohdaten im Ordner `dataset/radar_scenes/data/` ab und führe dann das Skript `scripts/prepare_data.py` aus.

---

### **6. Wie kann ich das Modell neu trainieren?**
Führe das Trainingsskript aus:
```bash
python scripts/train_model.py
```

---

### **7. Wie kann ich die Ergebnisse exportieren?**
Im GUI gibt es einen **Export CSV**-Button, der die aktuellen Ergebnisse als CSV-Datei im Projektordner speichert.

---

### **8. Wie kann ich einen Fehler oder ein Problem melden?**
Erstelle ein neues Issue im [GitHub-Issue-Tracker](../issues).

---

### **9. Wie kann ich zum Projekt beitragen?**
- Forke das Repository
- Erstelle einen Feature-Branch
- Implementiere deine Änderungen
- Erstelle einen Pull Request

---

### **10. An wen kann ich mich bei Fragen wenden?**
Bei Fragen oder Problemen kannst du dich an die Maintainer:innen wenden (siehe [README](../README.md)) oder ein Issue erstellen.

---

