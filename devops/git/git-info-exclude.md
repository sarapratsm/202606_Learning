# .git/info/exclude

## ¿Qué es?

`.git/info/exclude` es un archivo de patrones de ignore que vive **dentro** de la carpeta `.git` de un repositorio. Funciona exactamente igual que un `.gitignore` (misma sintaxis, mismo efecto), pero nunca se versiona: solo afecta a tu copia local de ese repositorio.

## ¿Por qué existe?

El [`.gitignore`](gitignore.md) es un archivo compartido: lo que se pone ahí lo hereda todo el equipo con el siguiente `pull`. Eso está bien para lo que ignora *el proyecto* (compilación, dependencias, `.env`), pero no para lo que solo te molesta *a ti*: un fichero de notas, un script de pruebas, un volcado de base de datos que has dejado en la raíz para depurar. Meter esas líneas en el `.gitignore` ensucia un archivo común con manías personales y obliga a explicarlas en un pull request.

`.git/info/exclude` resuelve ese hueco: un `.gitignore` privado, por repositorio, que nadie más ve.

> Si ya conoces la configuración de Git, la relación es la misma que entre la configuración del repositorio (`.git/config`) y un archivo versionado: lo que está dentro de `.git` es de tu clon y no viaja con `push`.

## ¿Cuándo y para qué se usa?

Para exclusiones **personales y de un solo repositorio**. En el repositorio `tienda` (con los servicios `pedidos`, `pagos`, `inventario` y `emails`), casos típicos:

- Un `notas-personales.md` o `TODO.local.md` en la raíz.
- Un `scratch/` donde guardas scripts de prueba o peticiones HTTP sueltas.
- Un `pedidos/dump.sql` que has bajado para reproducir un error.
- Ficheros que genera una herramienta que solo usas tú en este proyecto.

Si la exclusión vale para **todos** tus repositorios (`.idea/`, `.DS_Store`, `*.swp`), su sitio es el ignore global; si vale para **todo el equipo**, el `.gitignore`. La tabla completa de los tres alcances está en [.gitignore](gitignore.md#tres-lugares-donde-ignorar-tres-alcances).

---

## Dónde está y qué contiene de serie

`git init` y `git clone` crean el archivo a partir de una plantilla. Recién creado solo tiene comentarios:

```bash
cat .git/info/exclude
```

```
# git ls-files --others --exclude-from=.git/info/exclude
# Lines that start with '#' are comments.
# For a project mostly in C, the following would be a good set of
# exclude patterns (uncomment them if you want to use them):
# *.[oa]
# *~
```

Ninguna línea está activa: todas empiezan por `#`. Las reglas que añadas van debajo, una por línea, con la misma [sintaxis de patrones](gitignore.md#sintaxis-de-patrones) que `.gitignore`.

### Cuando `.git` no es una carpeta

En un repositorio normal la ruta es literalmente `.git/info/exclude`. Pero en dos situaciones comunes `.git` es un **archivo** que apunta a otro sitio, y la ruta cambia:

- **Submódulos**: el `.git` del submódulo contiene `gitdir: ../../.git/modules/libs/copia`, y su `exclude` vive ahí.
- **Worktrees** (`git worktree add`): todos los worktrees de un repositorio comparten el `exclude` del repositorio principal.

Para no tener que recordarlo, pregunta a Git:

```bash
git rev-parse --git-path info/exclude
```

En un repositorio normal devuelve `.git/info/exclude`; en un submódulo, algo como `/home/usuario/tienda/.git/modules/libs/copia/info/exclude`. Es la ruta que hay que editar.

## Añadir una exclusión y comprobarla

Partimos de un `tienda` con un archivo de notas que no queremos ver en cada `git status`:

```bash
git status -s
```

```
?? notas-personales.md
?? pedidos/
```

Se añade el patrón al final del archivo:

```bash
echo "notas-personales.md" >> .git/info/exclude
git status -s
```

```
?? pedidos/
```

`notas-personales.md` desaparece de la lista y no lo recogerá un `git add .`. Como el archivo está dentro de `.git`, el cambio no aparece como pendiente: no hay nada que confirmar ni que subir.

Para confirmar que la regla responsable es la tuya, `git check-ignore -v` indica el archivo de origen y el número de línea:

```bash
git check-ignore -v notas-personales.md
```

```
.git/info/exclude:7:notas-personales.md	notas-personales.md
```

Y `git status --ignored` lista lo que está excluido en ese momento (marcado con `!!`):

```bash
git status -s --ignored
```

```
?? pedidos/
!! notas-personales.md
```

Si alguna vez quieres versionar de todos modos un archivo excluido, `git add` avisa (el mensaje menciona `.gitignore` aunque la regla venga de `exclude`) y `git add -f` lo fuerza:

```
The following paths are ignored by one of your .gitignore files:
notas-personales.md
hint: Use -f if you really want to add them.
```

## Quién gana cuando hay varias reglas

Git consulta las fuentes de patrones en este orden de prioridad, de mayor a menor:

| Prioridad | Fuente | Alcance |
|---|---|---|
| 1 | Patrones pasados por línea de comandos (`--exclude`) | Solo ese comando |
| 2 | `.gitignore` del directorio del archivo, luego los de directorios superiores | Equipo |
| 3 | `.git/info/exclude` | Tu clon |
| 4 | Ignore global (`core.excludesFile`) | Todos tus repositorios |

Dentro de un mismo archivo gana la última línea que coincide; entre archivos, gana la fuente de mayor prioridad. La consecuencia práctica: **`.gitignore` manda sobre `exclude`**. Puedes ignorar más cosas desde `exclude`, pero no puedes «des-ignorar» lo que el equipo ignora:

```bash
echo '*.tmp' > .gitignore
echo '!pedidos/importante.tmp' >> .git/info/exclude
git check-ignore -v pedidos/importante.tmp
```

```
.gitignore:1:*.tmp	pedidos/importante.tmp
```

El archivo sigue ignorado: la negación de `exclude` tiene menos prioridad que el `*.tmp` del `.gitignore`. Al revés sí funciona: un `!` en el `.gitignore` rescata algo que tu `exclude` ignoraba.

## Lo que no puede hacer: archivos ya rastreados

Igual que `.gitignore`, `exclude` solo afecta a archivos que Git **aún no rastrea**. Si añades un archivo versionado, Git lo sigue vigilando:

```bash
echo "pagos/appsettings.Development.json" >> .git/info/exclude
echo "// cambio local" >> pagos/appsettings.Development.json
git status -s
```

```
 M pagos/appsettings.Development.json
```

Esto lleva a una tentación habitual: usar `git update-index --assume-unchanged` o `--skip-worktree` para que Git «no vea» los cambios locales de un archivo rastreado. La documentación de Git desaconseja expresamente ese uso: son ajustes pensados para rendimiento y *sparse checkout*, y pueden perder tus cambios en un `pull` o un cambio de rama. La solución correcta es la misma que con `.gitignore`: versionar una plantilla (`appsettings.example.json`) y excluir el archivo real.

## Errores frecuentes

| Síntoma | Causa |
|---|---|
| La regla no tiene efecto en un submódulo o worktree | No existe `.git/info/exclude` ahí: `.git` es un archivo. Editar la ruta que devuelve `git rev-parse --git-path info/exclude`. |
| Desde Windows PowerShell se añadió la línea con `>>` y no funciona | Windows PowerShell 5.1 escribe con `>>` en UTF-16; Git no reconoce el patrón y `check-ignore` no devuelve nada. Usar `Add-Content .git\info\exclude "notas.md" -Encoding utf8` o un editor. |
| El archivo sigue apareciendo como modificado (`M`) | Ya estaba rastreado. `exclude` no afecta a lo versionado. |
| Una negación `!archivo` en `exclude` no rescata nada | El `.gitignore` tiene más prioridad. Comprobar con `git check-ignore -v` qué regla gana. |
| Tras volver a clonar, los archivos personales reaparecen en `git status` | `exclude` no viaja con `clone`: el clon nuevo parte de la plantilla vacía. |

## Buenas prácticas avanzadas

- **Excluye la intención, no el archivo concreto** — un patrón como `*.local.*` o `scratch/` en `exclude` cubre todo lo que crees después con esa convención, en vez de añadir una línea cada vez que generas un fichero temporal.
- **Piensa dos veces antes de mover algo a `exclude`** — si un compañero va a generar el mismo archivo (lo crea una herramienta del proyecto, un test, el IDE que usa todo el equipo), su sitio es el `.gitignore`. `exclude` esconde el problema en tu máquina y lo deja abierto para los demás.
- **Revisa `exclude` antes de un `git clean -fdx`** — `-x` borra también lo ignorado, y eso incluye tus notas y scripts personales. `git ls-files --others --ignored --exclude-standard` lista exactamente qué se perdería.
- **Lleva tus exclusiones a los clones nuevos con una plantilla** — `git config --global init.templateDir ~/.git-template` hace que `init` y `clone` copien `~/.git-template/info/exclude` en cada repositorio nuevo. Útil si siempre excluyes lo mismo (`scratch/`, `*.local.*`) pero no quieres que se aplique a todos tus repositorios existentes como haría el ignore global.
- **En scripts, usa `git rev-parse --git-path`** — un script que escriba en `.git/info/exclude` a mano falla en submódulos y worktrees; con `--git-path` funciona en todos los casos.

## Documentación oficial

- [gitignore](https://git-scm.com/docs/gitignore) — la referencia canónica: describe `$GIT_DIR/info/exclude`, el orden de prioridad entre fuentes y la sintaxis de patrones. Lee primero el apartado «Description».
- [git-update-index: Notes](https://git-scm.com/docs/git-update-index#_notes) — por qué `assume-unchanged` y `skip-worktree` no sirven para ignorar cambios en archivos rastreados.
- [git-init: Template directory](https://git-scm.com/docs/git-init#_template_directory) — de dónde sale el `exclude` inicial y cómo cambiar la plantilla.

---

*En resumen: `.git/info/exclude` es tu `.gitignore` privado para un solo repositorio — ideal para lo que solo te molesta a ti, pero con menos prioridad que el `.gitignore` del equipo y sin poder tocar lo que ya está versionado.*
