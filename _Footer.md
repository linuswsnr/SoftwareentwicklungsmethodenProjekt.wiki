حتماً! در اینجا یک ساختار حرفه‌ای و تمیز برای بخش **Installationsanleitung** (راهنمای نصب) ویکی گیت‌هاب پروژه شما به زبان آلمانی آماده کرده‌ام. این متن را می‌توانید مستقیماً کپی و در ویکی گیت‌هاب خود قرار دهید.

---

# 🛠️ Installationsanleitung

Diese Anleitung beschreibt die Schritte zur Installation und zum Starten des Projekts.

---

## 1. Voraussetzungen

- **Betriebssystem:** Windows, Linux oder macOS
- **Python:** Version 3.8 oder höher
- **Git:** Installiert
- **Optional:** Virtuelle Umgebung (empfohlen)

---

## 2. Repository klonen

```bash
git clone https://github.com/linuswsnr/SoftwareentwicklungsmethodenProjekt.git
cd SoftwareentwicklungsmethodenProjekt
```

---

## 3. Virtuelle Umgebung einrichten

**Mit venv:**
```bash
python -m venv venv
# Windows:
venv\Scripts\activate
# Linux/Mac:
source venv/bin/activate
```

**Mit Conda (optional):**
```bash
conda env create -f environment.yaml
conda activate SoftwareentwicklungsmethodenProjekt
```

---

## 4. Abhängigkeiten installieren

```bash
pip install -r requirements.txt
```
oder (bei Conda):
```bash
conda env update -f environment.yaml
```

---

## 5. Daten vorbereiten

- Rohdaten im Ordner `dataset/radar_scenes/data/` ablegen.
- Datenvorbereitungsskript ausführen:
```bash
python scripts/prepare_data.py
```

---

## 6. Modell trainieren

```bash
python scripts/train_model.py
```

---

## 7. Modell testen

```bash
python scripts/test_model.py
```

---

## 8. Ergebnisse ansehen

- Alle Resultate (Plots, Metriken, Textauswertungen) befinden sich im Ordner `results/`.
- Die grafische Benutzeroberfläche (GUI) kann mit folgendem Befehl gestartet werden:
```bash
python main.py
```

---

## 9. Hinweise & Troubleshooting

- Bei Problemen mit fehlenden Paketen: Stelle sicher, dass alle Abhängigkeiten installiert sind.
- Weitere Informationen findest du auf den anderen Wiki-Seiten (z.B. **Projektübersicht**, **User Interface**).

---

**Viel Erfolg beim Ausprobieren des Projekts!**

---

این ساختار را می‌توانید مستقیماً در ویکی گیت‌هاب خود قرار دهید و هر بخش را به دلخواه ویرایش کنید.  
اگر بخش خاصی نیاز به توضیح بیشتر دارد، فقط کافی است بگویید!