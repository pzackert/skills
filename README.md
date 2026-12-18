# Skills – Zentrale Agent-Skills-Sammlung

Persönliche Sammlung von Agent Skills für verschiedene KI-Coding-Assistenten (Pi Agent, Claude Code, Codex, Cursor, Hermes etc.).

## Struktur

```
skills/                  # Alle Skills (Agent Skills Standard: SKILL.md pro Verzeichnis)
├── borghei-*            # Data Analytics Skills von Amin Borghei
├── azure-*              # Azure-Cloud-Skills
├── (weitere 100+ Skills)
├── ...
agents/                  # Agent-Definitionen (gemeinsam genutzt)
commands/                # Custom Slash-Commands
mcp/                     # MCP-Server-Konfigurationen
prompts/                 # Prompt-Templates
scripts/                 # Utility-Skripte
.claude-plugin/          # Claude Code Marketplace-Integration
```

## Installation

### Lokale Einrichtung (Symlinks)

```bash
# Pi Agent & Agent Skills Standard
ln -sf ~/Workspace/skills/skills ~/.agents/skills

# Claude Code
ln -sf ~/Workspace/skills/skills ~/.claude/skills

# Codex
ln -sf ~/Workspace/skills/skills ~/.codex/skills
```

### Claude Code Marketplace

```bash
claude plugins install pzackert/skills
```

## Skills-Kategorien

| Kategorie | Beispiele |
|-----------|----------|
| **Azure Cloud** | azure-kubernetes, azure-deploy, azure-diagnostics, ... |
| **Data Analytics** | borghei-data-analyst, borghei-data-scientist, ... |
| **Engineering** | tdd, code-review, diagnosing-bugs, prototype, retro, ... |
| **Design** | logo-design, banner-design, apple-design, ui-ux-pro-max, ... |
| **Produktivität** | teach, wait-what, fable-mode, grilling, ... |
| **Custom (DE)** | vermenschlichen, humanizer, review-scientific-work, ... |

## Quellen

- [Matt Pocock Skills](https://github.com/mattpocock/skills)
- [Amin Borghei Claude Skills](https://github.com/borghei/Claude-Skills)
- Microsoft Azure Skills
- Eigene Entwicklungen

## Agent Harness Kompatibilität

| Harness | Standard | Pfad |
|---------|----------|------|
| Pi Agent | Agent Skills | `~/.agents/skills/` |
| Claude Code | Agent Skills + Plugin | `~/.claude/skills/` |
| Codex (OpenAI) | Agent Skills | `~/.codex/skills/` |
| Hermes | Agent Skills | `~/.hermes/skills/` |
| Cursor | Agent Skills | `~/.cursor/skills-cursor/` |
