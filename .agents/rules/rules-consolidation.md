---
description: Where Antigravity rule files live and the canonical mirror location
alwaysApply: true
---

# Rule-file storage policy

## Canonical mirror: `C:\Projects\project_utility_scripts`

Shared rule files and workspace guidelines are consolidated and version-controlled in one repo:

```text
C:\Projects\project_utility_scripts\.agents\rules\*.md
C:\Projects\project_utility_scripts\AGENTS_DEV_RULES.md
C:\Projects\project_utility_scripts\DEV_RULES.md
C:\Projects\project_utility_scripts\docs\lessons_learned\
```

Treat those paths as the authoritative store for cross-project rules, alongside `AGENTS_DEV_RULES.md`, `DEV_RULES.md`, and `docs\lessons_learned\`.

## Workflow when you create or edit a shared rule

1. Write / edit the rule in the project's local `.agents/rules/<name>.md` so it takes effect immediately in the current Antigravity workspace.
2. **Copy** (not move) shared rules to `C:\Projects\project_utility_scripts\.agents\rules\<name>.md`.
3. Keep project-specific rule filenames unique when archiving alongside other projects' rules.

## PowerShell one-liner to sync after editing

```powershell
Copy-Item -Force `
  "<project-root>\.agents\rules\*.md" `
  "C:\Projects\project_utility_scripts\.agents\rules\"
```
