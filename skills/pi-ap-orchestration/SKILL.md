---
name: "pi-ap-orchestration"
description: "Operate native Pi work packages with runtime-owned sequential execution, structured Pro decisions and independent Flash review."
version: 3
created: "2026-09-08"
updated: "2026-09-08"
---
## When to Use
Für mehrstufige AP-Arbeit mit Root-Planung/Abnahme, Pro-Aufgabenentscheidungen und Flash-Ausführung/Review. Nach Nutzerfreigabe eine fest gesteuerte native Workflow-Kette verwenden; kein Modell besitzt innere Delegations- oder Pollingwerkzeuge.

## Procedure
1. Ausführbare Agenten und Modelle prüfen. Pro bekommt nur gezielten Lesezugriff, keine subagent-/Status-/Shell-Werkzeuge; maxSubagentDepth=1. Modelle, Rollen und frische Kontexte setzt ausschließlich die Laufzeit.
2. Root spezifiziert Auftrag als JSON mit Ziel, Pflichtquellen, Versionen, Schreibgrenzen, einzeln prüfbaren Kriterien, offenen Root-Befunden und Stopbedingungen. Pro liefert einen schema-validierten Auftrag als Daten, keinen auszuführenden Steuerungscode.
3. Root startet genau einen nativen async workflowScript/Path. Das Skript wartet jeden runs.run-Aufruf direkt ab: Pro-Entscheidung → Flash-Worker → frischer Flash-Reviewer. Es führt keine inneren abgekoppelten Abläufe aus. Ein Writer pro Checkout.
4. Prüfergebnisse enthalten alle Pflichtkriterien und eine obligatorische findings-Liste. PASS darf fehlende Kriterien oder offene Pflichtbefunde nicht überstimmen; diese Regel in Code prüfen, nicht nur im Prompt. Erst vollständig geprüfte Inhalte zur Übergabe finalisieren.
5. Höchstens drei begründete Ansätze im Root-Vertrag. Identische Ansatzkennungen nicht nochmals ausführen; begründet verschiedene Namen allein beweisen aber keine sachlich unterschiedlichen Maßnahmen. Laufzeitfehler/fehlende Autorität stoppen ohne automatische Ersatzstarts oder CLI-Fallback.
6. Metadatenfinalisierung erst nach Review; Inhalte danach unverändert lassen. Review/Handoff hashen endgültige Nutzinhalte, niemals sich selbst oder zirkulär. Root prüft reale Artefakte, Hashes, Run-IDs und fachliche Aussagen; Ablaufabschluss ist keine AP-/Empiriefreigabe.
7. Vor Nutzung Kontrolllogik ohne Modell-/Cloudaufrufe testen (Reihenfolge, Korrekturgrenze, fehlende Kriterien, offene Befunde trotz PASS, Infrastrukturfehler). Danach einen kleinen echten Teilauftrag ausführen. Bestehende Ergebnisse bei Wiederaufnahme zuerst prüfen; Cloud-Job-IDs und Zustände vor neuen Berechnungen rekonstruieren.
8. Routineabschluss führt zur Root-Prüfung und zum nächsten bereits genehmigten Schritt, nicht zu einer erneuten Nutzerfreigabe. Nur echte neue Rechte-/Fach-/Ressourcenentscheidungen eskalieren. Native Abschlussmeldungen verwenden, nicht pollen.

## Pitfalls
- Frühere innere async:false-Promptverträge reichten nicht: Pro konnte trotzdem async:true wählen und in Statusschleifen geraten. Dieses alte Delegationsmuster nicht als Standard wiederbeleben.
- Ein äußerer complete-Status kann einen bloßen Start-/Wartetext enthalten. Leere Fleet-Ansicht schließt verwaiste Prozesse/Cloudjobs nicht aus. Tatsächliche Rückgaben und Prozess-/Jobzustände prüfen.
- JSON allein garantiert keine Belegtreue. Ausgelassene Originalquellen, erfundene Fundstellen und fehlende Daten dürfen nicht durch formales PASS oder minor-Etiketten verdeckt werden.
- Scope-limitiert nicht geprüft ist keine globale Nicht-Belegbarkeit. Architekturbelege sind keine Ausführungsbelege; datierte historische Berichte sind keine automatisch aktuellen Live-Daten.
- Kontrolltests mit simulierten Agenten prüfen eigene Steuerlogik, nicht Provider-/Langlauf-/Parallelstabilität. Parallelität braucht eigene Freigabe und isolierte Writer/Cloudziele.
- Keine Kreisabhängigkeit im Review: Der aktuelle Inhaltsreview darf keine bereits erneuerten review/handoff-Kontrollartefakte voraussetzen, die erst nach seiner Rückgabe geschrieben werden. Historische Kontrollhashes sind in dieser Phase erwartbar veraltet. Informative Hinweise ohne Korrekturbedarf getrennt von offenen Pflichtbefunden halten; echte Inhaltsfehler bleiben blockierend. Unabhängige lesende Job-Rekonstruktion nicht unnötig hinter einen redaktionellen Inhaltsgate legen.
## Verification
1. Lokale Kontrolltests bestehen; native workflowScript-Validierung meldet ok.
2. Agenten-Capabilities zeigen Pro ohne Delegationswerkzeug; ein echter Lauf liefert jeden sequenziellen Kindabschluss zurück.
3. Reviewpflichten und offene Befunde werden maschinell vor Übergabe geprüft; Root kontrolliert die tatsächlichen Inhalte und Hashes.
4. Vor Retry sind Teilstände gesichert und bereits ausgeführte Cloudjobs bekannt; kein ungeprüftes Wiederholen.