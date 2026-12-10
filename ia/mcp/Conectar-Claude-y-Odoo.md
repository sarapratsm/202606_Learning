# Conectar Claude y Odoo con MCP

## ¿Qué es?

Es montar un servidor MCP que hable con la API externa de Odoo y conectarlo a Claude, de modo que puedas preguntarle cosas como «¿qué envíos llevan más de tres días retrasados?» o «prepárame un presupuesto para este cliente» y Claude consulte y actúe sobre los datos reales del ERP, con los permisos de un usuario de Odoo concreto.

## ¿Por qué existe?

Un ERP guarda justo la información sobre la que más preguntas se hacen a diario: clientes, pedidos, stock, facturas. Sin conexión, la alternativa es exportar a una hoja de cálculo y pegarla en la conversación: datos desfasados, trabajo manual y ninguna posibilidad de que el asistente actúe.

Odoo ya tiene una API externa que expone su ORM por HTTP, y MCP es el estándar para ofrecer herramientas a Claude. Esta ficha une las dos piezas: un servidor MCP pequeño que traduce herramientas con sentido de negocio en llamadas a la API de Odoo.

> Si has leído la colección de [Integración de Odoo con sistemas externos](../../odoo/backend/integracion-con-sistemas-externos/README.md), piensa en el servidor MCP como una integración más: un cliente de la API externa con su usuario y su clave, solo que quien decide qué llamar es un modelo en lugar de un script.

## ¿Cuándo y para qué se usa?

- **Consultas puntuales sin informe previo**: «¿qué clientes de Valencia han comprado este trimestre?», «¿cuánto stock queda de la taza de cerámica?».
- **Soporte y atención**: localizar el pedido de un cliente y su estado de envío a partir de un correo pegado en la conversación.
- **Borradores**: preparar un presupuesto o una actividad que una persona revisa y confirma en Odoo.
- **Desarrollo**: mientras programas un módulo con Claude Code, que pueda consultar campos y datos de una base de pruebas.

**No** es la herramienta para sincronizaciones masivas ni procesos periódicos (importar 5.000 pedidos cada noche): eso es un script o un módulo con la API externa, determinista y sin modelo de por medio.

---

## La arquitectura

```text
  Claude (Claude Code / Desktop)
        │  MCP (stdio)
        ▼
  servidor_odoo.py  ──── herramientas: buscar_clientes, envios_retrasados,
        │                              resumen_pedido, crear_presupuesto_borrador
        │  HTTPS · JSON-2 · Authorization: bearer <clave>
        ▼
  Odoo  ──── usuario de integración "Asistente IA" con permisos mínimos
```

Tres decisiones de diseño que recorren toda la ficha:

1. **Un usuario de Odoo propio para el asistente**, con su clave de API. Lo que Claude puede ver y tocar en Odoo es exactamente lo que puede ese usuario: ni más, ni menos.
2. **Herramientas de dominio**, no un «ejecuta cualquier método de cualquier modelo». Cuatro operaciones con nombres de negocio y parámetros acotados.
3. **Escribir solo borradores.** El asistente puede crear un presupuesto en estado borrador; confirmarlo, facturarlo o borrar algo sigue siendo cosa de una persona en Odoo.

## Dos caminos: un servidor existente o uno propio

| | Servidor publicado por la comunidad | Servidor propio (esta ficha) |
|---|---|---|
| Esfuerzo inicial | Instalar y configurar | Escribir unas 100 líneas de Python |
| Herramientas | Genéricas: buscar, leer, crear o modificar en cualquier modelo permitido | Las que diseñes, con nombres de negocio |
| Control de lo que puede hacer el modelo | El que dé el servidor (algunos permiten limitar modelos o un modo de solo lectura) más los permisos del usuario | Total |
| Fiabilidad de las respuestas | El modelo tiene que conocer el esquema de Odoo (`sale.order`, `partner_id`...) | El conocimiento del esquema vive en tu código |
| Mantenimiento | Del proyecto que lo publica | Tuyo |

Existen varios servidores comunitarios (busca «odoo mcp» en PyPI o GitHub). Por ejemplo, [`mcp-server-odoo`](https://pypi.org/project/mcp-server-odoo/) se apoya en un módulo de Odoo que se instala en el servidor y desde el que se eligen qué modelos quedan accesibles, y [`odoo-simple-mcp`](https://pypi.org/project/odoo-simple-mcp/) habla JSON-RPC con Odoo 17-18 y JSON-2 con Odoo 19 y ofrece un modo de solo lectura. Su configuración típica es la misma de este documento (URL, base de datos y clave de API en variables de entorno), pero los nombres exactos de variables y opciones cambian entre proyectos y versiones: consúltalos en el README de la versión que instales.

Si eliges uno, aplica el criterio de una dependencia con credenciales: revisa el código, fija la versión y dale el mismo usuario acotado que se describe abajo. El resto de la ficha construye el servidor propio, que además es la mejor forma de entender qué hace cualquiera de ellos.

## Paso 1: el usuario de integración y su clave

En Odoo, crea un usuario interno dedicado (por ejemplo «Asistente IA», `asistente-ia@ejemplo.com`) y dale solo los grupos que necesitan las herramientas:

| Herramienta | Qué toca | Permiso mínimo |
|---|---|---|
| `buscar_clientes` | Leer `res.partner` | Cualquier usuario interno |
| `envios_retrasados` | Leer `stock.picking` | Inventario: usuario |
| `resumen_pedido` | Leer `sale.order` y sus líneas | Ventas: usuario (todos los documentos) |
| `crear_presupuesto_borrador` | Crear `sale.order` | Ventas: usuario (todos los documentos) |

Sin Contabilidad, sin Ajustes, sin permisos de administración. Después, con la sesión de ese usuario, genera una clave en Preferencias → Seguridad de la cuenta → Nueva clave de API, y guárdala fuera del código. El detalle (caducidad, rotación, reglas de registro) está en [Claves de API y usuarios de integración](../../odoo/backend/integracion-con-sistemas-externos/Claves-de-API-y-Usuarios-de-Integracion.md).

> **Prueba primero contra una copia.** Conecta el servidor a una base de pruebas neutralizada antes que a producción: ahí verás qué pregunta el modelo y qué hace, sin consecuencias. Cómo prepararla: [Pruebas seguras](../../odoo/entorno/pruebas-seguras/README.md).

## Paso 2: el cliente de Odoo dentro del servidor

Todo el acceso a Odoo pasa por una función. Así, las herramientas no saben nada de HTTP, y cambiar de API (por ejemplo, a XML-RPC en un Odoo antiguo) toca un solo sitio:

```python
# servidor_odoo.py
import os
import requests
from mcp.server.fastmcp import FastMCP

ODOO_URL = os.environ["ODOO_URL"].rstrip("/")
CABECERAS = {
    "Authorization": f"bearer {os.environ['ODOO_API_KEY']}",
    "Content-Type": "application/json",
}
if os.environ.get("ODOO_DB"):                       # solo si el servidor aloja varias bases
    CABECERAS["X-Odoo-Database"] = os.environ["ODOO_DB"]

mcp = FastMCP("odoo")

def odoo(modelo: str, metodo: str, **argumentos):
    """Llama a un método del ORM mediante JSON-2 y devuelve su resultado."""
    r = requests.post(f"{ODOO_URL}/json/2/{modelo}/{metodo}",
                      headers=CABECERAS, json=argumentos, timeout=15)
    if r.status_code >= 400:
        try:
            mensaje = r.json().get("message", r.text)
        except ValueError:
            mensaje = r.text
        raise RuntimeError(f"Odoo respondió {r.status_code}: {mensaje}")
    return r.json()
```

Qué hace: `odoo("res.partner", "search_read", domain=[...], fields=[...])` se convierte en un `POST /json/2/res.partner/search_read` con esos argumentos en el cuerpo. Si Odoo devuelve un error (clave inválida, falta de permisos, dominio mal formado), se lanza una excepción con el mensaje de Odoo; FastMCP la convertirá en un resultado con `isError: true` que el modelo puede leer.

Fíjate en que el `debug` de la respuesta de error (la traza completa del servidor) **no** se reenvía: al modelo le basta el `message`, y la traza puede revelar detalles internos.

## Paso 3: las herramientas

### Lectura: clientes y envíos

```python
from datetime import datetime, timedelta
from typing import Annotated
from pydantic import Field
from mcp.types import ToolAnnotations

SOLO_LECTURA = ToolAnnotations(readOnlyHint=True, openWorldHint=False)

@mcp.tool(annotations=SOLO_LECTURA)
def buscar_clientes(
    texto: Annotated[str, Field(description="Nombre, parte del nombre o correo del cliente")],
    limite: Annotated[int, Field(ge=1, le=25)] = 10,
) -> list[dict]:
    """Busca clientes por nombre o correo. Úsala antes de cualquier operación que
    necesite el id de un cliente, o cuando pregunten por sus datos de contacto."""
    return odoo("res.partner", "search_read",
                domain=["|", ["name", "ilike", texto], ["email", "ilike", texto]],
                fields=["name", "email", "phone", "city"],
                limit=limite, order="name")

@mcp.tool(annotations=SOLO_LECTURA)
def envios_retrasados(
    dias: Annotated[int, Field(ge=0, le=90, description="Días de retraso mínimos")] = 3,
) -> list[dict]:
    """Lista los envíos a clientes que siguen sin entregarse y cuya fecha prevista
    pasó hace al menos `dias` días. Úsala cuando pregunten por retrasos o pedidos atascados."""
    limite_fecha = (datetime.utcnow() - timedelta(days=dias)).strftime("%Y-%m-%d %H:%M:%S")
    return odoo("stock.picking", "search_read",
                domain=[["picking_type_code", "=", "outgoing"],
                        ["state", "not in", ["done", "cancel"]],
                        ["scheduled_date", "<", limite_fecha]],
                fields=["name", "origin", "partner_id", "scheduled_date", "state"],
                limit=50, order="scheduled_date")
```

Qué devuelven: listas JSON compactas, solo con los campos útiles. Un detalle de Odoo que el modelo entiende sin problema, pero conviene conocer: los campos relacionales *many2one* llegan como pares `[id, nombre]`:

```json
[{"id": 41, "name": "WH/OUT/00123", "origin": "S00087",
  "partner_id": [7, "Tienda Ejemplo S.L."],
  "scheduled_date": "2026-12-02 09:00:00", "state": "assigned"}]
```

Las fechas del ORM van en UTC y con formato `AAAA-MM-DD HH:MM:SS`, por eso el filtro se construye así.

### Lectura compuesta: el resumen de un pedido

Esta herramienta hace dos llamadas a Odoo y devuelve una sola respuesta. Es el tipo de operación en la que un servidor propio gana a uno genérico: el modelo no necesita saber que las líneas viven en otro modelo.

```python
@mcp.tool(annotations=SOLO_LECTURA)
def resumen_pedido(
    referencia: Annotated[str, Field(description="Referencia del pedido, por ejemplo S00087")],
) -> dict:
    """Devuelve cabecera y líneas de un pedido de venta a partir de su referencia."""
    pedidos = odoo("sale.order", "search_read",
                   domain=[["name", "=", referencia]],
                   fields=["name", "partner_id", "date_order", "state", "amount_total"],
                   limit=1)
    if not pedidos:
        raise ValueError(f"No hay ningún pedido con referencia {referencia}. "
                         "Las referencias tienen la forma S00087.")
    pedido = pedidos[0]
    pedido["lineas"] = odoo("sale.order.line", "search_read",
                            domain=[["order_id", "=", pedido["id"]]],
                            fields=["product_id", "product_uom_qty", "price_subtotal"])
    return pedido
```

### Escritura: solo borradores

La única herramienta que escribe crea un presupuesto en estado borrador. No confirma, no envía nada al cliente y no factura:

```python
from typing import TypedDict

class Linea(TypedDict):
    producto_id: int
    cantidad: float

@mcp.tool(annotations=ToolAnnotations(readOnlyHint=False, destructiveHint=False))
def crear_presupuesto_borrador(
    cliente_id: int,
    lineas: Annotated[list[Linea], Field(min_length=1, max_length=20)],
) -> str:
    """Crea un presupuesto de venta en estado borrador para que una persona lo revise
    y lo confirme en Odoo. Obtén antes el cliente_id con buscar_clientes. Nunca
    confirma el pedido ni lo envía al cliente."""
    ids = odoo("sale.order", "create", vals_list=[{
        "partner_id": cliente_id,
        "order_line": [[0, 0, {"product_id": l["producto_id"],
                               "product_uom_qty": l["cantidad"]}] for l in lineas],
    }])
    pedido = odoo("sale.order", "read", ids=ids, fields=["name", "amount_total"])[0]
    return (f"Presupuesto {pedido['name']} creado en borrador por "
            f"{pedido['amount_total']:.2f}. Revísalo y confírmalo en Odoo.")

if __name__ == "__main__":
    mcp.run()
```

Qué hace: `[0, 0, {...}]` es el comando del ORM para «crear una línea nueva dentro de este pedido» (la forma en lista de `Command.create`). Odoo calcula precios, impuestos y total como si lo hubiera creado una persona desde la interfaz, porque se ejecuta la misma lógica de negocio. La herramienta devuelve la referencia y el importe para que el modelo pueda contárselo a quien pregunta.

> **¿Odoo 18 o anterior?** JSON-2 llegó con Odoo 19. En versiones anteriores, cambia solo la función `odoo()` para que use `execute_kw` de XML-RPC (los argumentos con nombre van en el diccionario final); las herramientas no cambian. La sintaxis está en [API externa de Odoo](../../odoo/backend/integracion-con-sistemas-externos/API-Externa-de-Odoo.md).

## Paso 4: probarlo y conectarlo

Primero, sin Claude, con el inspector:

```bash
pip install "mcp[cli]" requests
# PowerShell: $env:ODOO_URL="https://odoo-pruebas.ejemplo.com"; $env:ODOO_API_KEY="..."
export ODOO_URL=https://odoo-pruebas.ejemplo.com ODOO_API_KEY=...
mcp dev servidor_odoo.py
```

Llama a `buscar_clientes` con un nombre que exista. Si devuelve la lista, la cadena clave → usuario → permisos funciona. Si devuelve un error, la tabla de la sección siguiente dice qué significa.

Después, en **Claude Code**, con un `.mcp.json` en la raíz del proyecto que no contiene la clave:

```json
{
  "mcpServers": {
    "odoo": {
      "command": "python",
      "args": ["servidor_odoo.py"],
      "env": {
        "ODOO_URL": "${ODOO_URL}",
        "ODOO_DB": "${ODOO_DB:-}",
        "ODOO_API_KEY": "${ODOO_API_KEY}"
      }
    }
  }
}
```

O en **Claude Desktop**, en `claude_desktop_config.json` y con rutas absolutas (Desktop no arranca desde tu carpeta ni conoce tu entorno virtual):

```json
{
  "mcpServers": {
    "odoo": {
      "command": "C:\\proyectos\\asistente-odoo\\.venv\\Scripts\\python.exe",
      "args": ["C:\\proyectos\\asistente-odoo\\servidor_odoo.py"],
      "env": { "ODOO_URL": "https://odoo-pruebas.ejemplo.com", "ODOO_API_KEY": "..." }
    }
  }
}
```

Este fichero vive solo en tu equipo, pero contiene la clave en claro: protégelo como cualquier credencial. El detalle de cada host está en [Conectar servidores MCP a Claude](Conectar-Servidores-MCP-a-Claude.md).

Con eso, una conversación como esta:

> ¿Hay envíos retrasados más de una semana? Para el cliente del más antiguo, prepárame un presupuesto con 10 unidades del producto 52.

lleva a Claude a llamar a `envios_retrasados(dias=7)`, leer el `partner_id` del primero y llamar a `crear_presupuesto_borrador(cliente_id=7, lineas=[{"producto_id": 52, "cantidad": 10}])`. En Claude Code, la segunda llamada pedirá tu aprobación si no la has permitido de forma automática, y es buena idea dejarlo así.

## Errores frecuentes

| Mensaje que verás | Causa | Solución |
|---|---|---|
| `Odoo respondió 401: Invalid apikey` | Clave mal copiada, revocada o caducada | Genera una nueva; en Odoo 19 las claves caducan y necesitan rotación |
| `Odoo respondió 403: You are not allowed to ... (sale.order)` | El usuario de integración no tiene ese permiso | Concede **solo** el grupo que nombra el mensaje, no administración |
| `Odoo respondió 404` en todas las llamadas | Odoo anterior a la 19 (no hay `/json/2`) o URL con una ruta de más | Usa XML-RPC en la función `odoo()`, o corrige `ODOO_URL` |
| Error indicando que no se encuentra la base de datos | Servidor con varias bases y sin `X-Odoo-Database` | Define `ODOO_DB` |
| El servidor se desconecta al arrancar en Desktop | Intérprete sin `requests` o `mcp` instalados | Ruta absoluta al Python del entorno virtual |
| El modelo inventa ids de producto | No tiene ninguna herramienta para buscarlos | Añade una `buscar_productos` y dilo en la descripción de la de presupuestos |

## Pasar a remoto (claude.ai y equipo)

Para usarlo desde claude.ai o compartirlo con más personas, el servidor tiene que desplegarse como servicio Streamable HTTP (`mcp.run(transport="streamable-http")` detrás de HTTPS) **y con autenticación**. Un servidor HTTP sin autenticar con una clave de Odoo dentro equivale a publicar esa clave.

La decisión de diseño importante es con qué usuario de Odoo actúa cada persona:

- **Un único usuario de integración para todo el equipo.** Simple, pero todas las personas ven lo mismo y en el *chatter* de Odoo todo aparece hecho por «Asistente IA».
- **El usuario de Odoo de cada persona.** El servidor autentica a la persona (OAuth) y usa una credencial asociada a su usuario de Odoo, de modo que se respetan sus permisos y reglas de registro y la auditoría de Odoo es real. Es más trabajo y es lo adecuado en cuanto haya datos con permisos distintos por persona.

Los detalles de autenticación están en [Seguridad en MCP](Seguridad-en-MCP.md).

---

## Buenas prácticas avanzadas

- **Codifica el conocimiento del esquema en el servidor, no en el *prompt*.** Qué modelo guarda los envíos, que `picking_type_code = 'outgoing'` significa «a clientes», que las fechas van en UTC: todo eso va en el código de la herramienta. Un servidor genérico obliga al modelo a deducirlo en cada conversación, y ahí es donde aparecen los dominios inventados y los campos que no existen.
- **Que lo irreversible no tenga herramienta.** Confirmar pedidos, validar facturas, cancelar o borrar no se exponen; el asistente prepara borradores y la persona los confirma en Odoo. Es más robusto que cualquier confirmación en la conversación, porque una inyección indirecta (un correo pegado con instrucciones ocultas) no puede ejecutar algo que no existe.
- **Fija `context` cuando los resultados dependan de él.** Idioma, zona horaria y compañía activa cambian nombres de productos, fechas y totales. Si trabajas con varias compañías, pasa un `context` explícito con `allowed_company_ids` en la función `odoo()` en lugar de depender de la configuración del usuario de integración.
- **Pon un tope de filas en cada lectura y devuélvelo explícito.** Un `search_read` sin `limit` sobre `sale.order` puede devolver miles de registros y llenar la conversación. Además del límite, si el resultado viene cortado, dilo en la respuesta («mostrando 50 de 312») para que el modelo no presente un resultado parcial como completo.
- **Registra qué hizo el asistente desde el lado de Odoo.** Usar un usuario dedicado ya deja rastro en el *chatter* y en los campos de creación y modificación. Combínalo con un registro en el servidor MCP de cada `tools/call` y sus argumentos para reconstruir qué pidió la persona y qué ejecutó el modelo.

## Documentación oficial

- [External API de Odoo 19](https://www.odoo.com/documentation/19.0/developer/reference/external_api.html) — el contrato de JSON-2 que usa la función `odoo()`: cabeceras, formato de argumentos y errores. Consulta la sección de errores cuando el servidor devuelva algo inesperado.
- [ORM API de Odoo](https://www.odoo.com/documentation/19.0/developer/reference/backend/orm.html) — los métodos (`search_read`, `create`, `read`) y los comandos de relaciones como `Command.create`, para cuando añadas herramientas nuevas.
- [SDK de Python de MCP](https://github.com/modelcontextprotocol/python-sdk) — FastMCP, anotaciones, salida estructurada y el paso a HTTP.

## Recursos didácticos

- [`mcp-server-odoo` en PyPI](https://pypi.org/project/mcp-server-odoo/) — un servidor comunitario completo, con un módulo de Odoo para elegir los modelos accesibles. Leer cómo resuelve permisos y paginación es un buen contraste con el servidor de esta ficha.

---

*En resumen: conectar Claude con Odoo es escribir un cliente de la API externa con forma de servidor MCP — un usuario de integración con lo mínimo, unas pocas herramientas que ya conocen el esquema de Odoo y una regla firme: el asistente consulta y prepara borradores, y las personas confirman.*
