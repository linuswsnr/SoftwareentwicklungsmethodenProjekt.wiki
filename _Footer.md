<html>
<body>
<!--StartFragment--><html><head></head><body><pre><code class="language-markdown"># Installationsanleitung

Diese Anleitung beschreibt Schritt für Schritt, wie unser Projekt lokal eingerichtet, gebaut und gestartet wird.  
*(Zuletzt aktualisiert: &lt;TT.MM.JJJJ&gt; von &lt;Dein Name&gt;)*

---

## 1. Systemvoraussetzungen
| Komponente             | Empfohlene Version          |
|------------------------|-----------------------------|
| Betriebssystem         | Windows 10 / 11, macOS 13+, Ubuntu 22.04 LTS |
| Git                    | ≥ 2.40                      |
| &lt;Programmiersprache&gt;   | ≥ &lt;Version&gt;                 |
| &lt;Weitere Abhängigkeit&gt; | ≥ &lt;Version&gt;                 |

&gt; **Tipp:**  
&gt; • Unter Windows empfehlen wir [Git Bash](https://gitforwindows.org/).  
&gt; • Unter Linux/macOS kann `pyenv` (bzw. ein ähnlicher Manager) für mehrere Python-Versionen genutzt werden.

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
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install --upgrade pip
pip install -r requirements.txt
</code></pre>
<h3>3.2 Frontend-Abhängigkeiten (optional)</h3>
<pre><code class="language-bash">cd frontend
npm ci                         # alternativ: pnpm install
cd ..
</code></pre>
<hr>
<h2>4. Umgebungsvariablen</h2>
<p>Erstelle eine Datei <strong><code inline="">.env</code></strong> im Projekt-Root und kopiere die Vorlage:</p>
<pre><code class="language-bash">cp .env.example .env
</code></pre>

Variable | Bedeutung | Beispielwert
-- | -- | --
APP_PORT | Port, auf dem der Server läuft | 8000
DB_URL | Verbindungs-String zur Datenbank | postgresql://user:pass@localhost:5432/db


<hr>
<h2>9. Weiterführende Links</h2>
<ul>
<li>
<p><a href="https://chatgpt.com/Projekt%C3%BCbersicht">Architekturübersicht</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/Projektentscheidungen">Entscheidungsprotokoll</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/Coding-Guidelines">Coding Guidelines</a></p>
</li>
</ul>
<pre><code>
*(Alle Platzhalter `&lt; … &gt;` bitte durch projektspezifische Werte ersetzen.)*
</code></pre></body></html><!--EndFragment-->
</body>
</html>````markdown
# Installationsanleitung

Diese Anleitung beschreibt Schritt für Schritt, wie unser Projekt lokal eingerichtet, gebaut und gestartet wird.  
*(Zuletzt aktualisiert: <TT.MM.JJJJ> von <Dein Name>)*

---

## 1. Systemvoraussetzungen
| Komponente             | Empfohlene Version          |
|------------------------|-----------------------------|
| Betriebssystem         | Windows 10 / 11, macOS 13+, Ubuntu 22.04 LTS |
| Git                    | ≥ 2.40                      |
| <Programmiersprache>   | ≥ <Version>                 |
| <Weitere Abhängigkeit> | ≥ <Version>                 |

> **Tipp:**  
> • Unter Windows empfehlen wir [Git Bash](https://gitforwindows.org/).  
> • Unter Linux/macOS kann `pyenv` (bzw. ein ähnlicher Manager) für mehrere Python-Versionen genutzt werden.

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
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install --upgrade pip
pip install -r requirements.txt
```

### 3.2 Frontend-Abhängigkeiten (optional)

```bash
cd frontend
npm ci                         # alternativ: pnpm install
cd ..
```

---

## 4. Umgebungsvariablen

Erstelle eine Datei **`.env`** im Projekt-Root und kopiere die Vorlage:

```bash
cp .env.example .env
```

| Variable  | Bedeutung                        | Beispielwert                               |
| --------- | -------------------------------- | ------------------------------------------ |
| APP\_PORT | Port, auf dem der Server läuft   | `8000`                                     |
| DB\_URL   | Verbindungs-String zur Datenbank | `postgresql://user:pass@localhost:5432/db` |

---

## 5. Datenbank einrichten

```bash
docker compose up -d db        # Startet die Postgres-Instanz
alembic upgrade head           # Führt alle Migrationen aus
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

* Backend erreichbar unter **[http://localhost:8000/](http://localhost:8000)**
* Frontend erreichbar unter **[http://localhost:5173/](http://localhost:5173)**

---

## 7. Tests ausführen

```bash
pytest -v            # Backend-Tests
npm test             # Frontend-Tests
```

---

## 8. Troubleshooting

| Symptom                          | Mögliche Ursache                   | Lösung                                 |
| -------------------------------- | ---------------------------------- | -------------------------------------- |
| `ModuleNotFoundError` beim Start | Virtuelle Umgebung nicht aktiv     | `source .venv/bin/activate`            |
| Port 8000 bereits belegt         | Anderer Prozess verwendet den Port | Prozess beenden oder `APP_PORT` ändern |

---

## 9. Weiterführende Links

* [[Architekturübersicht](https://chatgpt.com/Projekt%C3%BCbersicht)](../Projektübersicht)
* [[Entscheidungsprotokoll](https://chatgpt.com/Projektentscheidungen)](../Projektentscheidungen)
* [[Coding Guidelines](https://chatgpt.com/Coding-Guidelines)](../Coding-Guidelines)

```

*(Alle Platzhalter `< … >` bitte durch projektspezifische Werte ersetzen.)*
```