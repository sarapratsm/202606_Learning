# Conectar servidores MCP a Claude

## ¿Qué es?

Es la parte de configuración de MCP: decirle a una aplicación de Claude (Claude Code, Claude Desktop, claude.ai o tu propio código mediante la API) qué servidores MCP debe arrancar o a qué URL conectarse, con qué credenciales y para quién.

## ¿Por qué existe?

Porque un servidor MCP no hace nada por sí solo: alguien tiene que lanzarlo y conectarlo. Cada producto de Claude es un *host* distinto, con su fichero de configuración, sus ámbitos (solo para ti, para todo el equipo) y sus limitaciones (algunos solo aceptan servidores remotos). Saber dónde va cada cosa evita el error más habitual: configurar el servidor en un sitio y buscarlo en otro.

> Si has configurado *language servers* o extensiones en VS Code, la idea es la misma: el editor lee una lista de procesos que arrancar, y cada uno aporta capacidades nuevas.

## ¿Cuándo y para qué se usa?

- Conectar un servidor que ya existe (GitHub, una base de datos, el ERP de la empresa) a la herramienta con la que trabajas.
- Compartir con el equipo la misma configuración de servidores a través del repositorio.
- Probar en un host real un servidor que acabas de escribir.
- Hacer que tu aplicación, llamando a la API de Claude, use herramientas de un servidor MCP remoto sin implementar el bucle de herramientas.

---

## Qué host acepta qué

| Host | Servidores locales (stdio) | Servidores remotos (HTTP) | Dónde se configura |
|---|---|---|---|
| **Claude Code** | Sí | Sí | Comando `claude mcp` o fichero `.mcp.json` |
| **Claude Desktop** | Sí | Sí | `claude_desktop_config.json` o la pantalla de conectores |
| **claude.ai (web y móvil)** | No | Sí | Ajustes → Conectores |
| **API de Claude** (*MCP connector*) | No | Sí | Parámetro `mcp_servers` de la petición |

La regla que se deduce: **un servidor stdio solo sirve en hosts que corren en tu máquina.** Si quieres usarlo desde claude.ai o desde la API, tiene que estar desplegado como servicio HTTP accesible desde internet.

## Claude Code

### Añadir un servidor con el comando `claude mcp`

Para un servidor local, todo lo que va después de `--` es el comando que Claude Code ejecutará para arrancarlo:

```bash
claude mcp add catalogo -e CATALOGO_API_URL=http://localhost:5000 -- python servidor_catalogo.py
```

Qué hace: registra un servidor llamado `catalogo` que se lanza con `python servidor_catalogo.py` y recibe la variable de entorno `CATALOGO_API_URL`. La próxima vez que abras Claude Code en ese proyecto, el servidor arrancará solo y sus herramientas estarán disponibles.

Para un servidor remoto se indica el transporte y la URL:

```bash
claude mcp add --transport http incidencias https://mcp.ejemplo.com/mcp
```

Si el servidor remoto usa OAuth, dentro de la sesión ejecuta `/mcp`: verás el estado de cada servidor y la opción de autenticarte en el navegador.

Comandos de mantenimiento: `claude mcp list` (todos los servidores y si conectan), `claude mcp get <nombre>` (detalle de uno) y `claude mcp remove <nombre>`.

### Ámbitos: para quién es el servidor

La opción `--scope` decide dónde se guarda la configuración, y por tanto quién la ve:

| Ámbito | Dónde se guarda | Quién lo usa | Úsalo para |
|---|---|---|---|
| `local` (por defecto) | Tu configuración de usuario, asociada a este proyecto | Solo tú, solo en este proyecto | Pruebas, servidores con credenciales personales |
| `project` | `.mcp.json` en la raíz del repositorio | Todo el que clone el repositorio | Servidores que el equipo entero necesita |
| `user` | Tu configuración de usuario, global | Solo tú, en todos tus proyectos | Utilidades personales que quieres siempre |

### El fichero `.mcp.json`

Con `--scope project` se crea o actualiza un `.mcp.json` versionado. También puedes escribirlo a mano:

```json
{
  "mcpServers": {
    "catalogo": {
      "command": "python",
      "args": ["servidor_catalogo.py"],
      "env": { "CATALOGO_API_URL": "${CATALOGO_API_URL:-http://localhost:5000}" }
    },
    "incidencias": {
      "type": "http",
      "url": "https://mcp.ejemplo.com/mcp",
      "headers": { "Authorization": "Bearer ${INCIDENCIAS_TOKEN}" }
    }
  }
}
```

Lo importante de este fichero:

- **`${VARIABLE}` se expande desde el entorno** de quien abre el proyecto, y `${VARIABLE:-valor}` aporta un valor por defecto. Así el fichero se versiona sin secretos: cada persona pone su token en su entorno.
- **Claude Code pide aprobación** la primera vez que encuentra servidores en un `.mcp.json` de proyecto. Es deliberado: clonar un repositorio no debería bastar para que se ejecute código arbitrario en tu máquina.

### Comprobar que funciona

Dentro de una sesión, `/mcp` lista los servidores con su estado (conectado, fallido, pendiente de autenticación) y sus herramientas. Las herramientas aparecen con el prefijo `mcp__<servidor>__<herramienta>`, por ejemplo `mcp__catalogo__buscar_productos`; ese mismo nombre es el que se usa en las reglas de permisos para permitir o bloquear una herramienta concreta.

## Claude Desktop

La aplicación de escritorio lee un fichero JSON con la misma forma `mcpServers` que `.mcp.json`:

- **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`
- **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`

Se llega a él desde Ajustes → Desarrollador → Editar configuración.

```json
{
  "mcpServers": {
    "catalogo": {
      "command": "C:\\Python312\\python.exe",
      "args": ["C:\\proyectos\\catalogo\\servidor_catalogo.py"],
      "env": { "CATALOGO_API_URL": "http://localhost:5000" }
    }
  }
}
```

Diferencias con Claude Code que conviene tener presentes:

- **Usa rutas absolutas.** Claude Desktop no arranca el servidor desde la carpeta de tu proyecto, y tampoco carga el `PATH` de tu terminal. `python` a secas puede no encontrarse o ser otro intérprete distinto del de tu entorno virtual.
- **Hay que reiniciar la aplicación** (cerrarla del todo, no solo la ventana) para que lea cambios en el fichero.
- **Los registros están en disco**, en la carpeta `logs` junto al fichero de configuración, con un fichero por servidor. Es el primer sitio donde mirar cuando un servidor «no aparece».

Desktop admite además **extensiones empaquetadas** (`.mcpb`): un servidor con sus dependencias en un solo fichero que se instala con doble clic y pide los valores de configuración en un formulario. Es la forma cómoda de repartir un servidor local a personas que no van a editar JSON.

## claude.ai: conectores remotos

En la web y en el móvil no se pueden lanzar procesos locales, así que solo se conectan servidores **remotos**. Se añaden en Ajustes → Conectores, con la URL del servidor; si el servidor usa OAuth, claude.ai abre el flujo de inicio de sesión. En planes de equipo o empresa, normalmente es una persona con rol de administración quien añade el conector para la organización, y cada persona se autentica después con su propia cuenta.

Para que un servidor propio funcione aquí tiene que cumplir tres cosas: estar accesible por HTTPS desde internet, hablar Streamable HTTP y autenticar a cada persona (lo desarrolla [Seguridad en MCP](Seguridad-en-MCP.md)).

## La API de Claude: el *MCP connector*

Si tu aplicación llama a la API de Claude, puedes indicar servidores MCP remotos en la propia petición y la plataforma de Anthropic se conecta a ellos, lista sus herramientas y ejecuta las llamadas por ti. Es una función en beta, y necesita **dos** parámetros que se referencian por nombre:

```python
import anthropic

client = anthropic.Anthropic()

respuesta = client.beta.messages.create(
    model="claude-opus-5-5",
    max_tokens=4096,
    betas=["mcp-client-2025-11-20"],
    mcp_servers=[{
        "type": "url",
        "url": "https://mcp.ejemplo.com/mcp",
        "name": "catalogo",
        "authorization_token": TOKEN_CATALOGO,   # opcional: se envía como Bearer al servidor
    }],
    tools=[{"type": "mcp_toolset", "mcp_server_name": "catalogo"}],
    messages=[{"role": "user", "content": "¿Cuántas tazas de cerámica quedan en stock?"}],
)
```

Qué hace: `mcp_servers` dice **dónde** está el servidor; la entrada `mcp_toolset` en `tools` dice que sus herramientas se ofrezcan al modelo. Si falta la segunda, la petición se rechaza por validación. En la respuesta verás bloques `mcp_tool_use` y `mcp_tool_result` con lo que se llamó y lo que devolvió, seguidos del texto final.

La entrada `mcp_toolset` admite además `default_config` y `configs` para activar solo algunas herramientas del servidor, por ejemplo deshabilitando todas por defecto y habilitando una lista concreta. Es la forma de no ofrecer al modelo herramientas de escritura que tu caso de uso no necesita.

Limitaciones: solo servidores remotos y solo herramientas (no *resources* ni *prompts*). Si necesitas un servidor local o más control sobre la conexión, el SDK de Python incluye utilidades para convertir las herramientas de un cliente MCP propio en herramientas normales de la API; consulta la documentación del SDK.

---

## Errores frecuentes

| Síntoma | Causa habitual | Qué hacer |
|---|---|---|
| El servidor aparece como *failed* nada más arrancar | El comando no se encuentra o falla al importar dependencias | Ejecuta el mismo comando a mano en una terminal; en Desktop, usa rutas absolutas al intérprete del entorno virtual |
| Conecta y se cae enseguida, o «invalid JSON» | El servidor escribe en `stdout` (un `print`, un *banner* de una librería) | Manda los registros a `stderr` |
| Las herramientas no aparecen | Configurado en otro ámbito o en otro host | `claude mcp list` en Claude Code; revisa qué fichero lee cada host |
| Funciona en tu máquina, no en la de un compañero | La variable de `${...}` no está definida en su entorno | Documenta las variables necesarias junto al `.mcp.json` |
| Servidor remoto en estado «needs authentication» | Falta completar el OAuth | `/mcp` en Claude Code, o reconectar el conector en claude.ai |

## Buenas prácticas avanzadas

- **Versiona `.mcp.json` sin un solo secreto.** Todo lo sensible va como `${VARIABLE}`. Un token escrito en el fichero acaba en el historial de Git para siempre, aunque lo borres en el siguiente commit.
- **Conecta por proyecto, no globalmente.** Cada servidor conectado añade sus herramientas a todas las peticiones: cuesta contexto y añade decisiones que el modelo puede equivocar. Lo que solo necesita un repositorio va en el ámbito `project` o `local` de ese repositorio, no en `user`.
- **Usa los nombres `mcp__servidor__herramienta` en las reglas de permisos.** Puedes permitir sin preguntar las herramientas de lectura de un servidor y dejar que las de escritura pidan confirmación. Es mucho más fino que aprobar o rechazar el servidor entero.
- **En la API, habilita herramientas por lista blanca.** Con `default_config: {"enabled": false}` y una entrada en `configs` por cada herramienta que necesitas, una actualización del servidor que añada herramientas nuevas no las expone sola a tu aplicación.
- **Fija la versión de los servidores de terceros.** `npx -y paquete` o `uvx paquete` sin versión descargan la última cada vez: una actualización maliciosa o simplemente rota entra sin que lo decidas. Usa `paquete@1.4.2` o el equivalente de tu gestor.

## Documentación oficial

- [Claude Code: MCP](https://code.claude.com/docs/en/mcp) — comandos `claude mcp`, ámbitos, expansión de variables en `.mcp.json` y autenticación OAuth. Es la referencia para todo lo de la sección de Claude Code.
- [MCP connector de la API](https://platform.claude.com/docs/en/agents-and-tools/mcp-connector) — los parámetros `mcp_servers` y `mcp_toolset`, el formato de los bloques de respuesta y la cabecera beta vigente.
- [Conectar servidores locales en Claude Desktop](https://modelcontextprotocol.io/docs/develop/connect-local-servers) — guía paso a paso del fichero de configuración de Desktop, con las rutas por sistema operativo y la sección de depuración.

## Recursos didácticos

- [Registro oficial de servidores MCP](https://registry.modelcontextprotocol.io/) — catálogo público de servidores publicados, con su forma de instalación. Útil para ver qué existe antes de escribir el tuyo (que esté listado no significa que esté auditado).

---

*En resumen: un servidor MCP local se conecta en los hosts que corren en tu máquina (Claude Code y Desktop) y uno remoto en cualquiera, incluidos claude.ai y la API — y elegir bien el ámbito y no versionar secretos importa tanto como el propio servidor.*
