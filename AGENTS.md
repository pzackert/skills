# AGENTS.md – Arbeitsregeln für dieses Repository

## Git

Patrick committet, pusht und mergt selbst. Agents ändern Dateien, prüfen
und berichten, führen aber kein `git commit`, `git push`, `git merge`
ohne ausdrückliche Freigabe aus.

## Struktur

- `skills/` – Skills im Agent Skills Standard (SKILL.md pro Verzeichnis)
- `agents/` – Gemeinsame Agent-Definitionen
- `commands/` – Custom Slash-Commands für verschiedene Harnesses
- `mcp/` – MCP-Server-Konfigurationen
- `prompts/` – Prompt-Templates
- `scripts/` – Utility-Skripte
- `.claude-plugin/` – Claude Code Marketplace-Integration

## Neuen Skill hinzufügen

1. Verzeichnis unter `skills/<skill-name>/` anlegen
2. `SKILL.md` mit YAML-Frontmatter (`name`, `description`) erstellen
3. Optionale Dateien: `scripts/`, `references/`, `assets/`, `agents/`

## Qualitätsregeln

- Jeder Skill braucht ein aussagekräftiges `description`-Feld
- `name` in Kleinbuchstaben mit Bindestrichen
- Keine leeren Skill-Verzeichnisse
