---
name: review-scientific-work
description: |
  Startet den orchestrierten Review für wissenschaftliche LaTeX-Arbeiten
  (master-review Workflow). Prüft Quellen (source-reviewer), Stil/Layout
  (style-review), Rechtschreibung/Grammatik (spellcheck-review) und glättet
  optional textuell (write-review, Terra/vermenschlichen). Global in jedem
  Projekt aufrufbar. TRIGGER: "review kapitel", "review wissenschaftlich",
  "review masterarbeit", "review abschnitt", "quellen+stil+rechtschreibung prüfen".
---

# Review wissenschaftliche Arbeiten

Startet den orchestrierten Review über ein oder mehrere LaTeX-Kapitel einer
wissenschaftlichen Arbeit. Die Agents dafür sind global registriert (User
Scope): `master-review`, `source-reviewer`, `style-review`,
`spellcheck-review`, `write-review`.

## Agents

| Agent | Rolle | Modell |
|-------|-------|--------|
| `master-review` | Orchestrator, konsolidiert | azure-models/DeepSeek-V4-Flash-0731 |
| `source-reviewer` | Quellen-/Belegprüfung | azure-models/DeepSeek-V4-Flash-0731 |
| `style-review` | Stil/Layout/Formatierung | azure-models/DeepSeek-V4-Flash-0731 |
| `spellcheck-review` | Rechtschreibung/Grammatik/Groß-Klein | azure-models/DeepSeek-V4-Flash-0731 |
| `write-review` | Textuelles Glätten (vermenschlichen) | azure-openai/gpt-5.6-terra |

## Aufruf

Im Projektverzeichnis (arbeit mit LaTeX-Kapiteln) den Workflow starten.
Pfade über args, sofern sie nicht Standard (`chapters/`, `review/...`) sind.

```js
subagent({
  workflowScriptPath: "/Users/patrick.zackert/.agents/workflows/master-review.workflow.js",
  args: {
    chapter: "02_Grundlagen",                    // oder "*"
    // chapter_dir: "Masterarbeit/chapters",     // ggf. anpassen
    // chapter_list: ["01_Einleitung", "02_Grundlagen"],  // bei >>all<<
    // report_dir: "Masterarbeit/review/reports",
    // diff_dir: "Masterarbeit/review/diffs",
    // glätten: true                              // write-review inkludieren
  }
})
```

Kapitel-"alle": `chapter_list` mit allen Kapitelnamen (ohne `.tex`) übergeben.
Bei einem einzelnen Kapitel `chapter` verwenden.

## Hinweise

- Die unabhängigen Reviews (source/style/spellcheck) laufen parallel.
- `write-review` läuft erst NACH den drei Reviews (nicht parallel) und nur,
  wenn `glätten: true` oder der Orchestrator es wählt.
- `source-reviewer` nutzt ein projektspezifisches Quellen-CLI (z. B. `tsa`),
  falls konfiguriert; sonst arbeitet er mit begrenzter Suche und kennzeichnet
  Empfehlungen als ungeprüft.