# Escribir un servidor MCP

## ¿Qué es?

Es construir tú el lado servidor del protocolo: un programa que envuelve un sistema tuyo (una API, una base de datos, un ERP) y lo expone como herramientas, recursos y *prompts* que cualquier host MCP —Claude Code, Claude Desktop, claude.ai— puede usar. Con el SDK oficial de Python, un servidor útil cabe en unas decenas de líneas.

## ¿Por qué existe?

Porque los servidores ya publicados cubren servicios genéricos (GitHub, Slack, Postgres), pero no tu catálogo de productos, tu sistema de reservas ni las reglas de negocio de tu empresa. Escribir el servidor te deja decidir **qué** puede hacer el modelo, con **qué** nombres y **qué** límites, en lugar de darle acceso genérico a una API pensada para otra cosa.

> Si has escrito una API REST con FastAPI o un controlador en ASP.NET, el trabajo se parece mucho: declaras funciones con tipos y un decorador, y el framework se encarga del transporte, la validación y la documentación. La diferencia es que aquí quien lee esa «documentación» es un modelo.

## ¿Cuándo y para qué se usa?

- Dar a un asistente acceso a un sistema interno que no tiene servidor publicado.
- Envolver un servidor de terceros demasiado genérico en herramientas con sentido para tu caso (y menos permisos).
- Exponer operaciones compuestas («dar de alta un cliente con su dirección de envío») que en la API original son varias llamadas.

---

## Puesta en marcha

El SDK oficial de Python incluye **FastMCP**, una capa de alto nivel que convierte funciones decoradas en herramientas:

```bash
pip install "mcp[cli]"
```

El primer servidor completo, con una sola herramienta, para el catálogo de una tienda online:

```python
# servidor_catalogo.py
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("catalogo")

@mcp.tool()
def consultar_stock(sku: str) -> str:
    """Devuelve las unidades disponibles de un producto.

    Úsala cuando pregunten si algo está disponible o agotado.

    Args:
        sku: Código del producto, con formato SKU-1234.
    """
    unidades = {"SKU-1042": 37, "SKU-2001": 0}.get(sku)
    if unidades is None:
        raise ValueError(f"No existe el producto {sku}. Los códigos tienen formato SKU-NNNN.")
    return f"{unidades} unidades disponibles de {sku}"

if __name__ == "__main__":
    mcp.run()   # transporte stdio por defecto
```

Qué hace cada pieza:

- **`FastMCP("catalogo")`** crea el servidor; el nombre es el que verá el host.
- **`@mcp.tool()`** registra la función como herramienta. El nombre de la función es el nombre de la herramienta, **el *docstring* es su descripción** y los tipos de los parámetros generan el JSON Schema de entrada.
- **`raise ValueError(...)`** no tumba el servidor: FastMCP lo convierte en un resultado con `isError: true` y el mensaje como texto, que el modelo lee y puede usar para corregirse.
- **`mcp.run()`** arranca por stdio, listo para que un host lo lance como subproceso.

Para probarlo sin ningún host, el SDK trae el inspector:

```bash
mcp dev servidor_catalogo.py
```

Abre una interfaz web donde ves la herramienta, su esquema generado y puedes invocarla a mano con `SKU-1042` (devuelve `37 unidades disponibles de SKU-1042`) o con `SKU-9999` (devuelve el error). Cuando responde bien aquí, conéctalo a un host como se explica en [Conectar servidores MCP a Claude](Conectar-Servidores-MCP-a-Claude.md).

## Herramientas bien hechas

La calidad de un servidor se decide casi entera en cómo se describen y acotan sus herramientas, porque es lo único que el modelo ve.

### Parámetros con tipo y restricciones

Los tipos de Python se traducen al esquema. Con `Annotated` y `Field` de Pydantic se añaden descripciones y límites por parámetro, y las listas cerradas de valores se expresan con `Literal`:

```python
from typing import Annotated, Literal
from pydantic import Field

@mcp.tool()
def buscar_productos(
    texto: Annotated[str, Field(description="Palabras a buscar en el nombre del producto")],
    categoria: Literal["menaje", "textil", "decoracion"] | None = None,
    limite: Annotated[int, Field(ge=1, le=50)] = 20,
) -> list[dict]:
    """Busca productos del catálogo por nombre y, opcionalmente, por categoría."""
    return repositorio.buscar(texto, categoria, limite)
```

El esquema resultante dice al modelo que `categoria` solo admite tres valores y que `limite` va de 1 a 50. Si el modelo envía `limite: 500`, la validación lo rechaza antes de llegar a tu código.

### Salida estructurada

Si la función tiene un tipo de retorno con forma (un `TypedDict`, un modelo Pydantic, una `list[dict]` como arriba), FastMCP genera un `outputSchema` y devuelve el resultado también como `structuredContent`, además del texto. Útil cuando el consumidor es código; para el modelo, lo importante es que el JSON sea **compacto**: devuelve solo los campos que sirven para responder, no el objeto completo de tu base de datos.

### Anotaciones

Las anotaciones de la especificación se declaran en el decorador:

```python
from mcp.types import ToolAnnotations

@mcp.tool(annotations=ToolAnnotations(readOnlyHint=True, openWorldHint=False))
def consultar_stock(sku: str) -> str: ...
```

Los hosts las usan para decidir cuándo pedir confirmación. Marca de forma honesta lo que escribe (`destructiveHint=True` en lo que borra o sobrescribe).

## Recursos y *prompts*

Un **resource** es un dato de solo lectura con una URI. Puede ser fijo o una plantilla con parámetros:

```python
@mcp.resource("catalogo://categorias")
def categorias() -> str:
    """Lista de categorías del catálogo con su descripción."""
    return "menaje: cocina y mesa\ntextil: ropa de casa\ndecoracion: objetos decorativos"

@mcp.resource("catalogo://productos/{sku}")
def ficha_producto(sku: str) -> str:
    """Ficha completa de un producto."""
    return repositorio.ficha(sku)
```

Un **prompt** es una plantilla que la persona invoca desde el host (en Claude Code, como `/mcp__catalogo__revisar_ficha`):

```python
@mcp.prompt()
def revisar_ficha(sku: str) -> str:
    """Revisa la ficha de un producto y propone mejoras de redacción."""
    return f"Lee la ficha de {sku} y propón un título y una descripción más claros, sin inventar datos."
```

Recuerda que el soporte de ambas primitivas varía entre hosts. Si algo es imprescindible para el caso de uso, exponlo también como herramienta.

## Registro, progreso y contexto de la petición

Una herramienta puede recibir un parámetro de tipo `Context` (el SDK lo detecta por el tipo y no lo incluye en el esquema). Da acceso a registros que el host puede mostrar y a avisos de progreso en operaciones largas:

```python
from mcp.server.fastmcp import Context

@mcp.tool()
async def recalcular_precios(categoria: str, ctx: Context) -> str:
    """Recalcula los precios de venta de una categoría según la tarifa vigente."""
    productos = repositorio.de_categoria(categoria)
    for i, producto in enumerate(productos):
        repositorio.recalcular(producto)
        await ctx.report_progress(i + 1, len(productos))
    await ctx.info(f"Recalculados {len(productos)} productos de {categoria}")
    return f"{len(productos)} precios actualizados"
```

Para tus propios registros de depuración usa el módulo `logging` apuntando a `stderr` (es lo que hace por defecto). Nunca `print`: en stdio, la salida estándar es el canal del protocolo.

## De stdio a HTTP

El mismo servidor se sirve por HTTP cambiando el transporte:

```python
if __name__ == "__main__":
    mcp.run(transport="streamable-http")   # escucha en http://127.0.0.1:8000/mcp
```

El código de las herramientas no cambia. Lo que sí cambia es todo lo de alrededor:

- **Ya no hay un único usuario.** Un servidor HTTP lo puede llamar cualquiera que llegue a la URL, así que necesita autenticación antes de exponerse fuera de tu máquina.
- **Las credenciales del sistema de detrás** ya no salen del entorno de quien usa el host, sino del servidor. Decide si el servidor usa una credencial de servicio común o la de cada persona (lo desarrolla [Seguridad en MCP](Seguridad-en-MCP.md)).
- **Despliegue normal de un servicio web**: proxy inverso con HTTPS, registros, reinicios. Para varias réplicas, revisa la opción de modo sin estado (`stateless_http`) del SDK.

---

## Errores frecuentes

- **El host dice que el servidor se ha cerrado al arrancar.** Casi siempre es una excepción al importar (dependencia que falta en el intérprete que usa el host). Lanza a mano exactamente el comando configurado y mira la traza.
- **«Unexpected token» o JSON inválido en el cliente.** Algo escribe en `stdout`: un `print`, una librería que muestra un *banner*, un aviso de deprecación. Redirígelo a `stderr`.
- **El modelo nunca usa la herramienta, o usa otra.** El servidor funciona (compruébalo en el inspector), pero la descripción no dice cuándo usarla, o dos herramientas se solapan. Reescribe los *docstrings* en términos de la tarea de quien pregunta.
- **Respuestas enormes que llenan el contexto.** Una herramienta que devuelve 2.000 filas consume la conversación entera. Pon un `limite` con tope en el esquema y pagina.

## Buenas prácticas avanzadas

- **Escribe la descripción pensando en la decisión del modelo.** «Devuelve las unidades disponibles» dice qué hace; «Úsala cuando pregunten si algo está disponible o agotado» dice cuándo. La segunda frase es la que hace que se elija bien entre diez herramientas, y es la que casi todo el mundo omite.
- **Pocas herramientas de dominio mejor que una genérica.** Una `ejecutar_sql(consulta)` o `llamar_api(endpoint, cuerpo)` es tentadora porque «lo cubre todo», pero traslada al modelo todo el conocimiento del esquema y elimina cualquier límite. Tres herramientas con nombres de negocio y parámetros acotados son más fiables y mucho más seguras.
- **Valida y limita en el servidor, no en el texto.** «Máximo 50 resultados» en la descripción es una sugerencia; `Field(le=50)` es una garantía. Lo mismo con permisos: comprueba en el código que la operación está permitida, aunque la descripción ya lo diga.
- **Haz los mensajes de error accionables para el modelo.** Incluye qué estaba mal y cómo arreglarlo («formato SKU-NNNN», «la fecha debe ser posterior a hoy»). Con eso, el modelo se corrige en una vuelta; con una traza, reintenta a ciegas.
- **Prueba con el inspector antes que con un agente.** Separa «el servidor devuelve algo mal» de «el modelo no entiende cuándo usar la herramienta». A través de un agente ambos fallos se ven igual y diagnosticarlos cuesta diez veces más.

## Documentación oficial

- [SDK de Python de MCP](https://github.com/modelcontextprotocol/python-sdk) — el README es la referencia de FastMCP: herramientas, recursos, *prompts*, `Context`, salida estructurada y transportes. Empieza por la sección «Quickstart» y vuelve a «Running your server» al pasar a HTTP.
- [Construir un servidor (modelcontextprotocol.io)](https://modelcontextprotocol.io/docs/develop/build-server) — tutorial oficial de principio a fin, con la versión equivalente en TypeScript, Java, Kotlin y C#.
- [Especificación: Tools](https://modelcontextprotocol.io/specification/latest/server/tools) — el contrato exacto de `tools/list` y `tools/call`, incluidos `outputSchema`, anotaciones y el tratamiento de errores.

## Recursos didácticos

- [MCP Inspector](https://github.com/modelcontextprotocol/inspector) — la misma herramienta que lanza `mcp dev`, con su documentación propia para usarla contra servidores HTTP.
- [Servidores de referencia](https://github.com/modelcontextprotocol/servers) — leer el servidor `fetch` o `git` enseña cómo se describen herramientas reales y cómo devuelven errores.

---

*En resumen: un servidor MCP es una función con tipos y un buen docstring por cada cosa que quieres que el modelo pueda hacer — y casi toda su calidad está en elegir pocas herramientas con sentido de negocio, describirlas para el modelo y poner los límites en el código.*
