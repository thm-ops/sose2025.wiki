# ✅ Code Review Guidelines (nach IT-Grundschutz & PCI:DSS)

Diese Seite beschreibt den standardisierten Ablauf von Code Reviews im Projekt. Ziel ist es, Qualität, Sicherheit und Nachvollziehbarkeit der Softwareentwicklung sicherzustellen. Die Anforderungen orientieren sich an **BSI IT-Grundschutz** und **PCI:DSS**.

---

## 🧭 Allgemeiner Ablauf eines Code Reviews

1. **Pull Request (PR) erstellen**  
   - Beschreibung des Ziels und der Änderung.  
   - Verweis auf die zugehörige Issue.

2. **Reviewer zuweisen**  
   - Mind. **1 Entwickler**. 

3. **Review durchführen**  
   - PR-Inhalt durchlesen und lokal testen (falls möglich).  
   - Review-Checkliste (siehe unten) durchgehen.  
   - Kommentare oder Verbesserungsvorschläge direkt im PR schreiben.

4. **Änderungen anfordern oder Freigabe geben**  
   - Reviewer markiert Kommentare als „resolved“ oder fordert Änderungen an.  
   - Nach Freigabe wird der PR gemerged.

5. **Merge & Dokumentation**  
   - Merge nur, wenn alle offenen Punkte geklärt sind.  
   - Merge erfolgt durch den PR-Ersteller oder das Team nach dem 4-Augen-Prinzip.

---

## ✅ Checkliste für Reviewer

| Punkt | Beschreibung |
|-------|--------------|
| ✅ | **Code-Funktionalität** ist korrekt und verständlich |
| ✅ | **Keine sensiblen Daten** (Passwörter, API Keys) im Code |
| ✅ | **Input-Validierung & Error Handling** vorhanden |
| ✅ | **Unit Tests** (falls nötig) vorhanden oder angepasst |
| ✅ | **Keine ungenutzten Dateien/Imports** |
| ✅ | **Datenbankzugriffe sicher**|
| ✅ | **Logs und Debug-Code entfernt** |

---

## 🔐 Anforderungen laut IT-Grundschutz & PCI:DSS

| Standard | Relevante Punkte |
|----------|------------------|
| **IT-Grundschutz** | - Nachvollziehbarkeit durch Pull Requests  <br> - Trennung von Entwicklung & Review  <br> - 4-Augen-Prinzip |
| **PCI:DSS 6.x** | - Code Reviews sind verpflichtend  <br> - Reviews müssen sicherheitsrelevante Aspekte abdecken  <br> - Ergebnisse müssen nachvollziehbar dokumentiert sein (PR-Historie) |

---

## 📌 Best Practices

- Nutze **sprechende Branch-Namen** (`feature/xyz`, `fix/bug-123`).
- Schreibe **klare Commit Messages**.
- Antworte **auf alle Kommentare** im Review – auch wenn du sie nicht umsetzt.
- Kleine Änderungen → schnelleres Review.

---

## ❗ Was **nicht** erlaubt ist

- Direktes Pushen auf den `main`-Branch ohne Review.
- PRs ohne Beschreibung oder Kontext.
- Mergen mit offenen Reviewer-Kommentaren.
