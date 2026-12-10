# Web API y REST

## ¿Qué es?

Una **Web API** es una aplicación de servidor que no devuelve páginas para mirar, sino **datos** (normalmente en JSON) para que otro programa los consuma. **REST** es el estilo más extendido para diseñar esas API: organiza todo en torno a **recursos** (productos, pedidos, clientes) a los que se accede con los verbos de [HTTP](HTTP.md).

## ¿Por qué existe?

Cuando la interfaz la pinta otra cosa —una aplicación de React, una app móvil, otro sistema—, el servidor ya no necesita generar HTML: solo tiene que entregar los datos. La Web API es eso: la pieza del servidor que expone los datos y las reglas de negocio para que cualquier cliente pueda pedirlos. Es lo que sustituye, a través de la red, a las llamadas a métodos en memoria que hacías en WPF.

> Si vienes de WPF: una Web API es tu capa de servicios, pero accesible por HTTP. Donde antes llamabas `servicio.ObtenerProductos()` en el mismo proceso, ahora el cliente hace `GET /api/productos` por la red y recibe la misma lista en JSON.

## ¿Cuándo y para qué se usa?

Cuando hay un cliente que no es el propio servidor: un *frontend* en React o Angular, una app móvil, un sistema externo que se integra con el tuyo. En una tienda online moderna, la web y la app del móvil comparten **la misma** API: las dos piden `GET /api/productos` y muestran los datos a su manera.

Si solo necesitas una web con formularios y la interfaz la genera el propio servidor, [Razor Pages](Razor-Pages-y-MVC.md) es más sencillo.

---

## Un controlador de API

En el estilo con controladores, la clase hereda de `ControllerBase` (sin vistas) y lleva el atributo `[ApiController]`. Sus métodos devuelven objetos que ASP.NET Core convierte en JSON:

```csharp
[ApiController]
[Route("api/productos")]
public class ProductosController(IProductoRepository repositorio) : ControllerBase
{
    [HttpGet]
    public IReadOnlyList<Producto> ObtenerTodos() => repositorio.ObtenerTodos();

    [HttpGet("{id:int}")]
    public ActionResult<Producto> ObtenerPorId(int id) =>
        repositorio.ObtenerPorId(id) is { } producto ? producto : NotFound();
}
```

Y en `Program.cs`:

```csharp
builder.Services.AddControllers();
// ...
app.MapControllers();
```

Qué responde: `GET /api/productos/1` devuelve `200 OK` con `{"id":1,"nombre":"Teclado mecánico","precio":79.90}`; `GET /api/productos/999` devuelve `404 Not Found`. `ActionResult<Producto>` permite devolver o el dato o un resultado HTTP, como `NotFound()`.

> **Minimal APIs.** La misma API se puede escribir sin controladores, con `app.MapGet("/api/productos", ...)` directamente en `Program.cs`. Es más corta para API pequeñas; los controladores organizan mejor las grandes. La diferencia la desarrolla [Modelos de programación web](../asp-net-core/Modelos-de-programacion-web.md).

## REST: recursos y verbos

El diseño REST consiste en nombrar **recursos** con sustantivos en la URL y expresar la acción con el **verbo**, en lugar de inventar nombres de métodos:

| Petición | Acción | Respuesta habitual |
|---|---|---|
| `GET /api/productos` | Listar | `200` con la lista |
| `GET /api/productos/42` | Obtener uno | `200` con el producto, o `404` |
| `POST /api/productos` | Crear (datos en el cuerpo) | `201 Created` con la URL del nuevo |
| `PUT /api/productos/42` | Reemplazar | `204 No Content`, o `404` |
| `DELETE /api/productos/42` | Borrar | `204 No Content`, o `404` |

Lo que **no** es REST: `POST /api/crearProducto` o `GET /api/borrarProducto?id=42`. Además de inconsistente, el segundo rompe la promesa de que un `GET` no modifica nada ([HTTP](HTTP.md)).

## Recibir datos: el enlace del cuerpo

Cuando el cliente envía JSON en un `POST`, ASP.NET Core lo convierte en un objeto C#. Con `[ApiController]`, además, valida las anotaciones automáticamente y responde `400` si fallan, sin que el método llegue a ejecutarse:

```csharp
public record CrearProductoDto(
    [property: Required, StringLength(80)] string Nombre,
    [property: Range(0.01, 10_000)] decimal Precio);

[HttpPost]
public ActionResult<Producto> Crear(CrearProductoDto entrada)
{
    var creado = repositorio.Crear(entrada.Nombre, entrada.Precio);
    return CreatedAtAction(nameof(ObtenerPorId), new { id = creado.Id }, creado);
}
```

Con datos válidos, la respuesta es `201 Created`, con una cabecera `Location: /api/productos/3` que apunta al recurso nuevo y el producto en el cuerpo. Con un precio negativo, `[ApiController]` responde por su cuenta con un `400` en formato *Problem Details*:

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": { "Precio": ["The field Precio must be between 0,01 and 10000."] }
}
```

## Documentar y probar: OpenAPI

ASP.NET Core genera una descripción de la API en formato **OpenAPI** (un JSON que lista *endpoints*, parámetros y respuestas) con `builder.Services.AddOpenApi()` y `app.MapOpenApi()`. Herramientas como Swagger UI o Scalar la convierten en una página interactiva desde la que probar cada *endpoint*, y otras generan clientes tipados en C# o TypeScript a partir de ella. Es el «manual de uso» de la API, siempre actualizado. Cómo diseñarla y mantenerla como contrato lo desarrolla [Contratos de API](../../../arquitectura-de-software/contratos-de-api/README.md).

---

## Errores frecuentes

- **`415 Unsupported Media Type`**: el cliente envía JSON sin la cabecera `Content-Type: application/json`.
- **El objeto llega con todas las propiedades a `null` o `0`**: los nombres del JSON no coinciden con los de la clase, o el cuerpo no es JSON válido.
- **`A possible object cycle was detected`**: se devuelve una entidad de Entity Framework con relaciones que se apuntan entre sí. Devuelve un DTO (ver abajo).

## Buenas prácticas avanzadas

- **Expón DTO, nunca tus entidades de base de datos.** Devolver la entidad de Entity Framework acopla el contrato público al esquema (renombras una columna y rompes la app móvil), expone campos que no querías y provoca ciclos de serialización. Clases pequeñas de entrada y salida, como `CrearProductoDto`, y un mapeo explícito.
- **Ninguna colección sin paginar.** `GET /api/productos` que devuelve todo funciona con 50 productos de prueba y tumba servidor y cliente con 200.000. Pagina desde el primer día (`?pagina=2&tamano=50`), con un tamaño máximo que impone el servidor. Es caro de arreglar tarde porque cambia el contrato.
- **Versiona la API antes de necesitarlo.** Los clientes de una API no se actualizan cuando despliegas: una app móvil antigua seguirá llamando con el formato viejo durante meses. Un `/api/v1/...` desde el principio da la salida para introducir cambios incompatibles en `v2` sin romper a nadie.
- **Un único formato de error: *Problem Details*.** Que cada *endpoint* invente su JSON de error obliga a cada cliente a adivinar. `[ApiController]` y `return Problem(...)` ya usan el formato estándar; úsalo también en los errores propios.
- **Haz seguros los reintentos en operaciones críticas.** Si la app envía `POST /api/pedidos`, pierde la conexión y reintenta, ¿hay dos pedidos? El patrón profesional es una clave de idempotencia (cabecera `Idempotency-Key`) generada por el cliente: si llega dos veces, el servidor devuelve el resultado original.

## Documentación oficial

- [Microsoft Learn: crear API web con ASP.NET Core](https://learn.microsoft.com/aspnet/core/web-api/) — controladores, `[ApiController]`, tipos de retorno y la respuesta automática de validación. Empieza por aquí y sigue con el tutorial.
- [Microsoft Learn: OpenAPI en ASP.NET Core](https://learn.microsoft.com/aspnet/core/fundamentals/openapi/overview) — cómo se genera el documento OpenAPI y cómo se muestra con una interfaz interactiva.

## Recursos didácticos

- [ASP.NET Core](../asp-net-core/README.md) — la colección de este repositorio que desarrolla cada pieza de una API de controladores ([ApiController](../asp-net-core/ApiController.md), [model binding](../asp-net-core/Model-Binding.md), [tipos de retorno](../asp-net-core/Tipos-de-Retorno-de-una-Accion.md)).
- [REST](../../../arquitectura-de-software/tipos-de-apis/REST.md) — el estilo REST explicado en profundidad y comparado con otras formas de diseñar una API.

---

*En resumen: una Web API expone tus datos y reglas como recursos accesibles por HTTP en JSON, y REST es la convención de usar los verbos HTTP sobre esos recursos; es el backend cuando la interfaz la pone otra cosa.*
