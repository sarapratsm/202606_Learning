# Configuración de Claude Code

Copia de la configuración personal de Claude Code. La skill `crear-tutorial` no está aquí: vive en [`.claude/skills/crear-tutorial`](../../.claude/skills/crear-tutorial/SKILL.md), en la raíz del repositorio.

| Fichero | Destino en un equipo nuevo |
|---|---|
| `CLAUDE.md` | `~/.claude/CLAUDE.md` |
| `settings.example.json` | Base para `~/.claude/settings.json` (modelo, tema, interfaz y línea de estado) |
| `statusline-command.sh` | `~/.claude/statusline-command.sh` |
| `memory/` | `~/.claude/projects/<carpeta-del-proyecto>/memory/` (la carpeta se llama como la ruta del repositorio, con `-` en lugar de separadores) |

## La skill `crear-tutorial`

El fichero real está en `<repositorio>/.claude/skills/crear-tutorial/`. Para que funcione desde cualquier carpeta del equipo, `~/.claude/skills/crear-tutorial` es un enlace (*junction* de Windows, que no necesita permisos de administración) a esa carpeta. Así solo existe un fichero, versionado en el repositorio.

Recrear el enlace en un equipo nuevo (PowerShell):

```powershell
New-Item -ItemType Junction `
  -Path "$env:USERPROFILE\.claude\skills\crear-tutorial" `
  -Target "$env:USERPROFILE\Documents\GitRepos\202606_Learning\.claude\skills\crear-tutorial"
```

Cuando se abre Claude Code dentro del propio repositorio, la skill se descubre dos veces (como skill del proyecto y como skill global), pero las dos rutas llevan al mismo fichero.

## Fuera de la copia

- Credenciales, historial de sesiones y permisos locales (`.credentials.json`, `history.jsonl`, `settings.local.json`).
- Las reglas de modo automático y los hooks de `settings.json`, que contienen datos de proyectos de empresa.
- Las skills y comandos de la empresa.
