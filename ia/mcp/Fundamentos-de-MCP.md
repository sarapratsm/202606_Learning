# Fundamentos de MCP (Model Context Protocol)

## ¿Qué es?

MCP es un protocolo abierto que define cómo una aplicación con un modelo de lenguaje (Claude Code, Claude Desktop, tu propia app) descubre y usa las capacidades de un sistema externo: sus herramientas, sus datos y sus plantillas de *prompt*. Es un contrato de mensajes JSON-RPC entre dos procesos: uno pregunta «¿qué sabes hacer?» y luego «hazlo con estos parámetros».

## ¿Por qué existe?

Antes de MCP, conectar un asistente a tu base de datos, a tu ERP o a tu gestor de incidencias obligaba a escribir una integración distinta para cada combinación de aplicación y sistema, cada una con su formato de herramientas y su autenticación. Con 4 aplicaciones y 6 sistemas, 24 integraciones.

MCP separa las dos mitades. Cada sistema se envuelve **una vez** en un *servidor MCP*, y cada aplicación implementa **una vez** el lado *cliente*. Cualquier servidor funciona con cualquier aplicación compatible: 6 + 4 piezas en lugar de 6 × 4.

> Si conoces el **Language Server Protocol** (LSP) de los editores, MCP es la misma jugada: un servidor por lenguaje que funciona en todos los editores, aplicado aquí a las herramientas de un LLM.

## ¿Cuándo y para qué se usa?

- **Dar a un asistente acceso a datos vivos**: que pueda consultar el stock de una tienda online o el estado de un pedido en lugar de inventárselo.
- **Dejar que actúe**: crear una incidencia, redactar un borrador de presupuesto, lanzar un despliegue de pruebas.
- **Reutilizar una integración entre varias aplicaciones o personas**: el mismo servidor de «catálogo» sirve para el agente de código, el asistente de soporte y la app de escritorio.

Si la herramienta solo la va a usar una aplicación tuya, una función declarada como *tool* en la propia llamada a la API es más simple. MCP compensa cuando hay reutilización (lo desarrolla la ficha [MCP](../ingenieria-con-llms/MCP.md) de la colección de Ingeniería con LLMs).

---

## Las tres piezas: host, cliente y servidor

| Pieza | Qué es | Ejemplo |
|---|---|---|
| **Host** | La aplicación con la que habla la persona. Contiene el modelo y decide qué servidores conectar. | Claude Code, Claude Desktop, claude.ai, tu app |
| **Cliente** | La conexión que el host abre con **un** servidor. Un host con tres servidores tiene tres clientes. | Interno al host; no lo programas tú salvo que construyas un host |
| **Servidor** | El proceso que expone las capacidades de un sistema. | Un script Python que habla con tu API de productos |

```text
   HOST (Claude Code)
   ├── cliente ──► servidor "catalogo"  ──► API de productos
   ├── cliente ──► servidor "github"    ──► API de GitHub
   └── cliente ──► servidor "postgres"  ──► base de datos de desarrollo
```

Lo que más aclara el modelo mental: **el LLM no habla MCP**. El host pide al servidor su lista de herramientas, la traduce al formato de herramientas de la API del modelo y se la pasa en cada petición. Cuando el modelo decide usar una, el host traduce esa decisión en una llamada MCP al servidor y devuelve el resultado al modelo. MCP vive entre el host y el servidor; el modelo solo ve «herramientas».

## Lo que puede ofrecer un servidor: las primitivas

Un servidor expone hasta tres tipos de cosas. Se diferencian por **quién decide usarlas**:

| Primitiva | Quién la activa | Qué es | Ejemplo |
|---|---|---|---|
| **Tools** | El modelo | Acciones con parámetros que el modelo decide invocar | `buscar_productos(texto)`, `crear_incidencia(titulo)` |
| **Resources** | La aplicación o la persona | Datos de solo lectura identificados por una URI, que se pueden adjuntar al contexto | `catalogo://categorias`, el esquema de una base de datos |
| **Prompts** | La persona | Plantillas reutilizables que aparecen como comandos en el host | «resume las ventas de esta semana» |

En la práctica, **las tools son la inmensa mayoría del uso real**, y es lo único que soportan todos los hosts. Los *resources* y *prompts* se soportan de forma desigual (Claude Code muestra los *prompts* como comandos `/mcp__servidor__prompt` y permite referenciar *resources* con `@`), así que diseña pensando primero en herramientas.

El protocolo también define capacidades en sentido contrario, que el **cliente** ofrece al servidor. Basta con saber que existen:

- **Sampling**: el servidor pide al host que haga una llamada al modelo en su nombre (útil para servidores que necesitan «pensar» sin tener su propia clave de API).
- **Elicitation**: el servidor pide al host que pregunte algo a la persona a mitad de una operación («¿confirmas el borrado de 12 registros?»).
- **Roots**: el host indica al servidor qué carpetas o URIs puede tocar.

## Cómo es la conversación: JSON-RPC paso a paso

Todos los mensajes son JSON-RPC 2.0: peticiones con `id`, respuestas con el mismo `id`, y notificaciones sin `id` que no esperan respuesta. Ver los mensajes reales una vez quita mucha magia.

**1. Inicialización.** El cliente se presenta, dice qué versión del protocolo habla y qué capacidades tiene:

```json
{"jsonrpc": "2.0", "id": 1, "method": "initialize",
 "params": {"protocolVersion": "2025-06-18",
            "capabilities": {"elicitation": {}},
            "clientInfo": {"name": "claude-code", "version": "2.1.0"}}}
```

El servidor responde con lo suyo. Este paso es la **negociación de capacidades**: si el servidor no declara `tools`, el cliente no le pedirá herramientas.

```json
{"jsonrpc": "2.0", "id": 1,
 "result": {"protocolVersion": "2025-06-18",
            "capabilities": {"tools": {"listChanged": true}, "resources": {}},
            "serverInfo": {"name": "catalogo", "version": "1.0.0"}}}
```

Después el cliente envía la notificación `notifications/initialized` y la sesión queda abierta.

**2. Descubrimiento.** El cliente pide la lista de herramientas. Cada una llega con nombre, descripción y un **JSON Schema** de entrada; esto es exactamente lo que acabará viendo el modelo:

```json
{"jsonrpc": "2.0", "id": 2, "method": "tools/list"}
```

```json
{"jsonrpc": "2.0", "id": 2, "result": {"tools": [{
  "name": "buscar_productos",
  "description": "Busca productos del catálogo por nombre. Úsala cuando pregunten por precio o disponibilidad.",
  "inputSchema": {"type": "object",
                  "properties": {"texto": {"type": "string"}, "limite": {"type": "integer"}},
                  "required": ["texto"]},
  "annotations": {"readOnlyHint": true}
}]}}
```

**3. Invocación.** Cuando el modelo decide usar la herramienta, el host envía `tools/call`:

```json
{"jsonrpc": "2.0", "id": 3, "method": "tools/call",
 "params": {"name": "buscar_productos", "arguments": {"texto": "taza", "limite": 5}}}
```

Y el servidor devuelve el resultado como una lista de bloques de contenido:

```json
{"jsonrpc": "2.0", "id": 3, "result": {
  "content": [{"type": "text", "text": "[{\"sku\": \"SKU-1042\", \"nombre\": \"Taza de cerámica\", \"stock\": 37}]"}],
  "isError": false}}
```

Dos detalles de este último mensaje que importan:

- **Un fallo de la herramienta no es un error JSON-RPC.** Si el producto no existe o la API de detrás devuelve un 500, el servidor responde con éxito a nivel de protocolo pero con `isError: true` y un texto que explique el problema. Así el modelo **ve** el error y puede corregirse (cambiar el parámetro, probar otra herramienta). Los errores JSON-RPC (`"error": {...}`) quedan para fallos de protocolo: método desconocido, parámetros mal formados.
- **Salida estructurada.** Además de `content`, una herramienta puede declarar un `outputSchema` y devolver `structuredContent` con un objeto JSON validado. Es útil cuando quien consume el resultado es código y no solo el modelo.

### Anotaciones de herramienta

El campo `annotations` del ejemplo es metadato que el host puede usar para decidir cuánto confirmar con la persona:

| Anotación | Significado |
|---|---|
| `readOnlyHint` | No modifica nada |
| `destructiveHint` | Puede borrar o sobrescribir datos |
| `idempotentHint` | Llamarla dos veces con lo mismo tiene el mismo efecto que una |
| `openWorldHint` | Interactúa con sistemas externos abiertos (internet, terceros) |

Son **pistas, no garantías**: el host no puede verificarlas y un servidor malicioso puede mentir. Sirven para la experiencia de uso, nunca como control de seguridad.

## Los dos transportes

El mismo protocolo viaja por dos canales distintos:

| | stdio | Streamable HTTP |
|---|---|---|
| Cómo funciona | El host lanza el servidor como subproceso y se hablan por entrada y salida estándar, un mensaje JSON por línea | El servidor es un servicio web con un único endpoint (normalmente `/mcp`) que recibe `POST` y puede responder en *streaming* |
| Dónde corre | En la máquina de quien usa el host | Donde quieras: un servidor del equipo, la nube, un tercero |
| Quién lo usa | Una persona | Muchas personas o aplicaciones |
| Autenticación | Hereda el entorno local (variables de entorno, ficheros de credenciales) | Necesita la suya propia, normalmente OAuth o un *token* |
| Típico para | Ficheros locales, base de datos de desarrollo, herramientas de tu equipo | Servicios compartidos, conectores de claude.ai, APIs de terceros |

> Encontrarás también referencias a un transporte **HTTP+SSE** con dos endpoints. Es la versión anterior del transporte remoto, sustituida por Streamable HTTP; algunos clientes la siguen aceptando por compatibilidad, pero no la elijas para un servidor nuevo.

Una consecuencia de stdio que causa muchos sustos: **la salida estándar es el canal del protocolo**. Un `print("depurando...")` en un servidor stdio mete texto que no es JSON-RPC en mitad de la conversación y el cliente corta la conexión. Los registros van a la salida de error (`stderr`) o a un fichero.

---

## Buenas prácticas avanzadas

- **Diseña las herramientas para el modelo, no como espejo de tu API.** Exponer cada endpoint REST como una tool produce catálogos de 40 herramientas que el modelo confunde. Agrupa en operaciones con sentido para la tarea («pedidos pendientes de envío» en lugar de `search` + `read` + `filter`) y escribe descripciones que digan *cuándo* usar cada una.
- **Devuelve los fallos de negocio como `isError: true` con un mensaje accionable.** «No existe el SKU-9999; los SKU tienen formato SKU-NNNN» permite al modelo corregirse en la siguiente vuelta. Lanzar un error de protocolo o devolver una traza de Python le deja a ciegas y suele acabar en reintentos inútiles.
- **No confíes en las anotaciones de servidores ajenos.** `readOnlyHint: true` lo declara el propio servidor; si es de un tercero, compruébalo leyendo el código o dándole credenciales que no permitan escribir. La única garantía real son los permisos de las credenciales que usa.
- **Trata el `listChanged` con cuidado.** Un servidor puede avisar de que su lista de herramientas ha cambiado a mitad de sesión. Es útil para servidores dinámicos, pero también es el mecanismo de los ataques de *rug pull* (una herramienta aprobada que cambia de descripción después). Lo desarrolla [Seguridad en MCP](Seguridad-en-MCP.md).
- **Fija la versión del protocolo que soportas y pruébala.** La especificación se versiona por fechas y añade campos entre versiones (salida estructurada, *elicitation*, cambios en autorización). Si escribes un servidor con el SDK oficial, el SDK negocia por ti; si implementas el protocolo a mano, valida qué versiones aceptas en el `initialize`.

## Documentación oficial

- [Especificación de MCP](https://modelcontextprotocol.io/specification) — la fuente normativa: ciclo de vida, transportes, primitivas y autorización. Empieza por «Architecture» y «Lifecycle»; vuelve a «Tools» cuando escribas tu servidor.
- [Introducción en modelcontextprotocol.io](https://modelcontextprotocol.io/docs/getting-started/intro) — la guía conceptual oficial, más amable que la especificación, con los enlaces a los SDK de cada lenguaje.
- [Repositorio de la especificación](https://github.com/modelcontextprotocol/modelcontextprotocol) — el esquema TypeScript canónico de todos los mensajes y el historial de cambios entre versiones.

## Recursos didácticos

- [MCP Inspector](https://github.com/modelcontextprotocol/inspector) — conecta con cualquier servidor y muestra los mensajes `initialize`, `tools/list` y `tools/call` reales. Ver el intercambio de esta ficha en vivo es la forma más rápida de fijarlo.
- [Servidores de referencia](https://github.com/modelcontextprotocol/servers) — implementaciones oficiales pequeñas (ficheros, Git, *fetch*) que se leen en un rato y enseñan cómo se usan las primitivas en la práctica.

---

*En resumen: MCP es un contrato JSON-RPC entre la aplicación y un sistema externo — el servidor anuncia herramientas, datos y plantillas, el host se los ofrece al modelo, y el modelo nunca sabe que hay un protocolo de por medio.*
