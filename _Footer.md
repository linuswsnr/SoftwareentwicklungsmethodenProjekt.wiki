<html>
<body>
<!--StartFragment--><html><head></head><body><pre><code class="language-markdown"># Installationsanleitung

Diese Anleitung beschreibt Schritt für Schritt, wie das Projekt lokal eingerichtet, gebaut und gestartet wird.  
*(Bitte `&lt;…&gt;`-Platzhalter durch projektspezifische Werte ersetzen.)*

---

## 1. Systemvoraussetzungen
| Komponente | Empfohlene Version |
|------------|-------------------|
| Betriebssystem | Windows 10 / 11, macOS 13 +, Ubuntu 22.04 LTS |
| Git | ≥ 2.40 |
| &lt;Programmiersprache z. B. Python&gt; | ≥ 3.11 |
| &lt;Weitere Abhängigkeit z. B. Node.js&gt; | ≥ 20.x |

---

## 2. Repository klonen
```bash
git clone https://github.com/&lt;organisation&gt;/&lt;projektname&gt;.git
cd &lt;projektname&gt;
</code></pre>
<hr>
<h2>3. Virtuelle Umgebung &amp; Abhängigkeiten</h2>
<h3>3.1 Python-Abhängigkeiten</h3>
<pre><code class="language-bash">python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install --upgrade pip
pip install -r requirements.txt
</code></pre>
<h3>3.2 Frontend-Abhängigkeiten (falls vorhanden)</h3>
<pre><code class="language-bash">cd frontend
npm ci                            # oder: pnpm install
cd ..
</code></pre>
<hr>
<h2>4. Umgebungsvariablen</h2>
<p>Erstelle eine Datei <strong><code inline="">.env</code></strong> im Projekt-Root und kopiere die Vorlage:</p>
<pre><code class="language-bash">cp .env.example .env
</code></pre>

Variable | Beschreibung | Beispielwert
-- | -- | --
APP_PORT | Port, auf dem der Server läuft | 8000
DB_URL | Verbindungs-String zur Datenbank | postgresql://user:pass@localhost:5432/db


<hr>
<h2>9. Weiterführende Links</h2>
<ul>
<li>
<p><a href="https://chatgpt.com/Projekt%C3%BCbersicht">Projektübersicht</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/Projektentscheidungen">Projektentscheidungen</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/Coding-Guidelines">Coding Guidelines</a></p>
</li>
</ul>
<pre><code>
&gt; **Hinweis:** Diese Struktur deckt die häufigsten Fragen neuer Teammitglieder ab (Umgebung, Build, Start, Tests, Fehlersuche) und verlinkt auf weitere Wiki-Seiten, damit das Wissen zentral, vernetzt und aktuell bleibt.
</code></pre></body></html><!--EndFragment-->
</body>
</html>````markdown
# Installationsanleitung

Diese Anleitung beschreibt Schritt für Schritt, wie das Projekt lokal eingerichtet, gebaut und gestartet wird.  
*(Bitte `<…>`-Platzhalter durch projektspezifische Werte ersetzen.)*

---

## 1. Systemvoraussetzungen
| Komponente | Empfohlene Version |
|------------|-------------------|
| Betriebssystem | Windows 10 / 11, macOS 13 +, Ubuntu 22.04 LTS |
| Git | ≥ 2.40 |
| <Programmiersprache z. B. Python> | ≥ 3.11 |
| <Weitere Abhängigkeit z. B. Node.js> | ≥ 20.x |

---

## 2. Repository klonen
```bash
git clone https://github.com/<organisation>/<projektname>.git
cd <projektname>
````

---

## 3. Virtuelle Umgebung & Abhängigkeiten

### 3.1 Python-Abhängigkeiten

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install --upgrade pip
pip install -r requirements.txt
```

### 3.2 Frontend-Abhängigkeiten (falls vorhanden)

```bash
cd frontend
npm ci                            # oder: pnpm install
cd ..
```

---

## 4. Umgebungsvariablen

Erstelle eine Datei **`.env`** im Projekt-Root und kopiere die Vorlage:

```bash
cp .env.example .env
```

| Variable   | Beschreibung                     | Beispielwert                               |
| ---------- | -------------------------------- | ------------------------------------------ |
| `APP_PORT` | Port, auf dem der Server läuft   | `8000`                                     |
| `DB_URL`   | Verbindungs-String zur Datenbank | `postgresql://user:pass@localhost:5432/db` |

---

## 5. Datenbank einrichten

```bash
docker compose up -d db          # Startet die Datenbank
alembic upgrade head             # Führt alle Migrationen aus
```

---

## 6. Projekt starten

```bash
# Backend
uvicorn app.main:app --reload

# Frontend (falls vorhanden)
cd frontend
npm run dev
```

Der Backend-Server ist nun unter **[http://localhost:8000/](http://localhost:8000)** erreichbar, das Frontend unter **[http://localhost:5173/](http://localhost:5173)**.

---

## 7. Tests ausführen

```bash
pytest -v                         # Backend-Tests
npm test                          # Frontend-Tests
```

---

## 8. Troubleshooting

| Symptom                          | Mögliche Ursache               | Lösung                                 |
| -------------------------------- | ------------------------------ | -------------------------------------- |
| `ModuleNotFoundError` beim Start | Virtuelle Umgebung nicht aktiv | `source .venv/bin/activate`            |
| Port 8000 bereits belegt         | Anderer Prozess nutzt den Port | Prozess beenden oder `APP_PORT` ändern |

---

## 9. Weiterführende Links

* [[Projektübersicht](https://chatgpt.com/Projekt%C3%BCbersicht)](../Projektübersicht)
* [[Projektentscheidungen](https://chatgpt.com/Projektentscheidungen)](../Projektentscheidungen)
* [[Coding Guidelines](https://chatgpt.com/Coding-Guidelines)](../Coding-Guidelines)

```

> **Hinweis:** Diese Struktur deckt die häufigsten Fragen neuer Teammitglieder ab (Umgebung, Build, Start, Tests, Fehlersuche) und verlinkt auf weitere Wiki-Seiten, damit das Wissen zentral, vernetzt und aktuell bleibt.
```