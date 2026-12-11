# Configuración de Claude Code

Copia de la configuración personal de Claude Code. La skill `crear-tutorial` no está aquí: vive en [`.claude/skills/crear-tutorial`](../../.claude/skills/crear-tutorial/SKILL.md), en la raíz del repositorio.

| Fichero | Destino en un equipo nuevo |
|---|---|
| `CLAUDE.md` | `~/.claude/CLAUDE.md` |
| `settings.example.json` | Base para `~/.claude/settings.json` (modelo, tema, interfaz, línea de estado y `TUTORIALES_REPO`) |
| `statusline-command.sh` | `~/.claude/statusline-command.sh` |
| `memory/` | `~/.claude/projects/<carpeta-del-proyecto>/memory/` (la carpeta se llama como la ruta del repositorio, con `-` en lugar de separadores) |

## La skill `crear-tutorial`

El fichero real está en `<repositorio>/.claude/skills/crear-tutorial/`. Cada persona que use el repositorio hace dos cosas en su equipo, ninguna de ellas versionada:

### 1. Configurar la ruta del repositorio

La skill no lleva ninguna ruta escrita: lee la de la variable de entorno `TUTORIALES_REPO`. Añádela al bloque `env` de tu `~/.claude/settings.json` (fichero personal, fuera del repositorio) con la ruta absoluta donde lo hayas clonado:

```json
{
  "env": {
    "TUTORIALES_REPO": "/home/<usuario>/gitRepos/202606_Learning"
  }
}
```

En Windows, con barras dobles: `"C:\\Users\\<usuario>\\Documents\\GitRepos\\202606_Learning"`.

Si la variable no existe, la skill deduce la ruta del enlace del paso 2, y si tampoco puede, la pregunta.

### 2. Hacer la skill global

Para que funcione desde cualquier carpeta, `~/.claude/skills/crear-tutorial` es un enlace a la carpeta de la skill del repositorio. Así solo existe un fichero, versionado en el repositorio.

Linux, macOS o WSL:

```bash
mkdir -p ~/.claude/skills
ln -s "$TUTORIALES_REPO/.claude/skills/crear-tutorial" ~/.claude/skills/crear-tutorial
```

Windows (PowerShell; un *junction* no necesita permisos de administración):

```powershell
New-Item -ItemType Junction `
  -Path "$env:USERPROFILE\.claude\skills\crear-tutorial" `
  -Target "$env:TUTORIALES_REPO\.claude\skills\crear-tutorial"
```

(En el paso 2, `$TUTORIALES_REPO` solo existe en la terminal si también la has exportado ahí; si no, escribe la ruta directamente.)

Cuando se abre Claude Code dentro del propio repositorio, la skill se descubre dos veces (como skill del proyecto y como skill global), pero las dos rutas llevan al mismo fichero.

## Fuera de la copia

- Credenciales, historial de sesiones y permisos locales (`.credentials.json`, `history.jsonl`, `settings.local.json`).
- Las reglas de modo automático y los hooks de `settings.json`, que contienen datos de proyectos de empresa.
- Las skills y comandos de la empresa.
