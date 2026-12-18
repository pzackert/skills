---
name: "subagent-analysis-orchestration"
description: "Orchestrate this thesis via runtime-owned native workflows: Root acceptance, Pro decisions, Flash execution/review, GCP evidence and safe pause/recovery."
version: 4
created: "2026-09-07"
updated: "2026-09-08"
---
## When to Use
Bei Planung, Wiederaufnahme, Review oder Abschluss von Arbeitspaketen dieser Masterarbeit. Zuerst aktuellen Pause-/Abnahmestand prüfen; keine alten Transporttests oder Quellenrunden automatisch wiederholen.

## Procedure
1. Zuerst analysis/tiefenplan/steuerung/SESSION-HANDOFF.md, ARBEITSSTAND.md und auftragsstatus.json lesen; Fachverträge/U01–U29 im Abschlussplan. Pausen respektieren, AP-Nachfolger nur nach Root-Abnahme freigeben.
2. Rollen in .pi/agents/ und ausführbare Capabilities prüfen. Root plant/prüft; thesis-orchestrator nutzt azure-models/DeepSeek-V4-Pro mit read ohne Delegationswerkzeug; Worker und frische Reviewer ausschließlich azure-models/DeepSeek-V4-Flash-0731. Modelle im Workflow explizit setzen.
3. Root erstellt eng begrenzte JSON-Aufträge mit Pflichtquellen, Ziel, Schreib-/Cloudscope, Kriterien und Stopbedingungen. Die native asynchrone Workflow-Kette erwartet jeden runs.run-Aufruf direkt; Pro liefert Aufgabenentscheidungen als Daten. Keine inneren Pro-Workflows, keine Pollings, ein Writer.
4. Eigene Reviewer-Schemas statt widersprüchlicher generischer acceptanceReport-Injektion verwenden. Bei outputSchema muss structured_output wirklich aufgerufen werden. Vollständige Kriterien und offene Pflichtbefunde maschinell prüfen; natürliche Schlussprosa reicht nicht.
5. Nur aktuelle Nutzinhalte prüfen, nicht bereits erneuerte historische Kontrollartefakte voraussetzen. Review/Handoff nach Inhaltsprüfung erzeugen, keine Self-/Zirkelhashes. Root prüft reale Hashes aus strukturiertem Review-Payload; artifacts kann nur eine Pfadliste sein.
6. Produktdatenrechnung in genehmigtem GCP-Scope, lokal nur Steuerung/Metadaten/Integrität/Darstellung. Job-ID und SQL-Version sichern, vorhandene Jobs zuerst prüfen, ersetzte/fehlgeschlagene Ausführungen in Historie/Kosten erhalten. Keine Rohdaten-/IAM-/Importänderungen ohne Freigabe.
7. Höchstens drei begründete Ansätze; dann Root disponiert echte Fehler, falsche Reviewerbefunde oder Scopefragen. Fehler/Teilstände sichern; Prozess-/Jobzustand und Resumierbarkeit prüfen, keine blinden Resume-/CLI-Fallbacks. Kleine Korrekturen nicht zu vollständigen Neuanalysen aufblasen.
8. Bei Übergabe aktuelle Statusdateien und Checklisten pflegen. Temporäre, PII-bereinigte Übergabe verweist auf diese Artefakte statt sie zu duplizieren. Fortschritt als belegte Erkenntnisse/Abnahmen berichten, nicht als Agenten-/Tokenanzahl.

## Pitfalls
- Alte Projekttexte setzten Input=Topf1 und Output=Topf2; korrekt sind Fashion/Sport als Herkunft, beide mit Input/Output. Aktuelle analysis/AGENTS.md und Fachquellen verwenden.
- Case-Eindeutigkeit beweist keine GTIN-Eindeutigkeit über mehrere Fälle. Ein vorhandener Saisonverweis ist nicht automatisch nicht-leer/eindeutig; Zähleinheit, Leerwertregel und tatsächliche SQL-Kardinalität abgleichen.
- Reviewer-PASS und Hashgleichheit allein garantieren keine fachliche Gültigkeit. Pilot-, kandidat-, hypothesis- und unverified-Grenzen erhalten; technische Abnahme ist keine Nutzer-Empiriefreigabe.
- Leere Fleet ist kein allgemeiner Beweis für fehlende verwaiste Prozesse/Cloudjobs. Bei Recovery konkrete Run-/Prozess-/Jobbelege verwenden; unavailable-Fortsetzungsroute nicht blind resumieren.
- Bestehender AP2-Runner hat dokumentierte offene Wiederanlauf-/Historien-/Allowlist-Risiken; vor neuen Queries den aktuellen M1–M3-Status prüfen. Keine historischen Ergebnisdateien zum Reparieren des Runners überschreiben.
- Parallelität nur für unabhängige lesende Aufgaben oder genehmigte getrennte Worktrees/Cloudziele. Der erfolgreiche serielle Ablauf beweist keinen störungsfreien Parallelbetrieb.

## Verification
1. Pause-/AP-Status, echte Root-Abnahmen und nächste Freigabegrenze stimmen überein.
2. Lokale Kontrolltests unter analysis/tests und native Workflow-Validierung bestehen; ein echter Lauf liefert alle benötigten Kindabschlüsse.
3. Endartefakte und Hashes sind geprüft; Originalbelege, Jobkosten und wissenschaftliche Grenzen nachvollziehbar.
4. Kein Folge-AP oder neue Cloudrechnung bei ungeklärtem Schreibbesitz, Wiederanlaufproblem oder fehlender Autorität.