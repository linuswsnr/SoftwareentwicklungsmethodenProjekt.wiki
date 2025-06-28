
# 🔀 Contribution Workflow

So trägst du zum Projekt bei:

1. **Branch erstellen:**  
   ```bash
   git checkout -b feature/<ticket-id>-kurzer-titel
   ```
2. **Code schreiben & testen:**  
   ```bash
   make lint && pytest
   ```
3. **Commit-Message:**  
   ```
   feat: <Kurzer Satz>
   ```
4. **Pull Request erstellen:**  
   - PR-Template wird automatisch geladen
5. **Review & Merge:**  
   - Mindestens 1 Reviewer
   - CI muss grün sein (alle Checks bestanden)
   - Merge via **Squash**

---

![Git Flow](https://user-images.githubusercontent.com/.../gitflow.png)

---

**Hinweise:**
- Schreibe sauberen, dokumentierten Code.
- Beantworte Review-Kommentare zeitnah.
- Bei Fragen: Issue erstellen oder im Team nachfragen.

---

**Tipp:**  
Das Einhalten dieses Workflows sorgt für einen stabilen und übersichtlichen Code-Stand im Haupt-Branch.

---

