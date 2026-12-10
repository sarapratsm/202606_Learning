# Routing y middleware

## ¿Qué es?

El **routing** (enrutado) es el mecanismo que decide qué trozo de tu código atiende cada petición, según su URL y su verbo. El **middleware** es la cadena de pasos por la que pasa toda petición antes y después de llegar a tu código: manejo de errores, ficheros estáticos, autenticación, autorización.

## ¿Por qué existe?

En WPF, qué código se ejecutaba lo decidía el evento: alguien pulsaba un botón y se disparaba su `Click`. En el servidor no hay botones: llega una petición HTTP con una URL como `/productos/42`. El routing traduce esa URL en «ejecuta este método».

Y como toda petición necesita pasos comunes (¿ha habido un error?, ¿quién la envía?, ¿tiene permiso?), el middleware permite escribir esos pasos **una sola vez** para todas las peticiones, en lugar de repetirlos en cada página.

> Si vienes de WPF: el routing es como el sistema que conecta cada evento con su manejador, pero usando URLs en lugar de controles. El middleware se parece a una tubería de filtros por la que pasa todo antes de llegar a tu lógica, como los manejadores de eventos enrutados que suben por el árbol visual.

## ¿Cuándo y para qué se usa?

El routing aparece en cuanto hay más de una página o *endpoint*: `/`, `/productos`, `/productos/42`, `/productos/crear`. El middleware se usa para todo lo transversal: capturar excepciones para devolver una página de error decente, servir imágenes y CSS, comprobar quién ha iniciado sesión, registrar cada petición.

---

## Routing: de la URL a tu código

ASP.NET Core empareja **URL + verbo** con un *endpoint*. Cómo se declara depende del estilo de aplicación, pero la idea es la misma.

En **Razor Pages**, la ruta sale de la ruta del fichero:

| Fichero | URL |
|---|---|
| `Pages/Index.cshtml` | `/` |
| `Pages/Productos/Index.cshtml` | `/Productos` |
| `Pages/Productos/Crear.cshtml` | `/Productos/Crear` |

Y la directiva `@page` puede añadir parámetros:

```cshtml
@* Pages/Productos/Detalle.cshtml *@
@page "{id:int}"
@model DetalleModel
<h1>@Model.Producto.Nombre</h1>
```

Una petición a `/Productos/Detalle/42` llega a `OnGet(int id)` de esa página con `id = 42`.

En **Minimal APIs**, la ruta se escribe en el registro:

```csharp
app.MapGet("/api/productos/{id:int}", (int id, IProductoRepository repositorio) =>
    repositorio.ObtenerPorId(id) is { } producto ? Results.Ok(producto) : Results.NotFound());
```

Y en **controladores**, con atributos sobre los métodos ([Web API y REST](Web-API-y-REST.md)):

```csharp
[HttpGet("api/productos/{id:int}")]
public ActionResult<Producto> Detalle(int id) { /* ... */ }
```

### Parámetros y restricciones de ruta

En `/api/productos/{id:int}`, `{id}` es un **parámetro de ruta**: un hueco que se rellena con lo que venga en la URL y se pasa al método como argumento. El `:int` es una **restricción**: si la URL no encaja (`/api/productos/abc`), el routing ni siquiera elige ese *endpoint* y responde `404`.

| Restricción | Acepta | Ejemplo |
|---|---|---|
| `:int`, `:long` | Números enteros | `{id:int}` |
| `:guid` | Identificadores GUID | `{codigo:guid}` |
| `:minlength(n)`, `:maxlength(n)` | Texto con esa longitud | `{slug:minlength(3)}` |
| `?` | Parámetro opcional | `{pagina:int?}` |

## Middleware: una tubería ordenada

Cada petición atraviesa los middlewares **en el orden en que se registran** en `Program.cs`, llega al *endpoint* y la respuesta vuelve por el mismo camino en sentido contrario:

```csharp
app.UseExceptionHandler("/Error");  // 1. envuelve todo lo de después: captura errores
app.UseHttpsRedirection();          // 2. redirige http:// a https://
app.UseStaticFiles();               // 3. sirve wwwroot/ y corta aquí si encuentra el fichero
app.UseRouting();                   // 4. decide qué endpoint corresponde a la URL
app.UseAuthentication();            // 5. ¿quién eres? (lee la cookie o el token)
app.UseAuthorization();             // 6. ¿puedes acceder a ese endpoint?
app.MapRazorPages();                // 7. ejecuta la página
```

```text
petición ─► Errores ─► HTTPS ─► Estáticos ─► Routing ─► Autenticación ─► Autorización ─► Página
respuesta ◄─────────────────────────────── (vuelve por el mismo camino) ◄──────────────────┘
```

Cada middleware puede hacer tres cosas: **dejar pasar** la petición al siguiente, **modificarla** (añadir la identidad de quien la envía) o **cortarla** y responder él mismo. `UseStaticFiles` corta cuando la URL es un fichero de `wwwroot/`, así que una imagen nunca pasa por la autorización. `UseAuthorization` corta con un `401` o un `403` si no hay permiso, y la página no llega a ejecutarse.

Por eso el orden no es opcional: la autenticación va **antes** que la autorización (primero se sabe quién eres, luego si tienes permiso), y el manejo de errores va **al principio** para envolver todo lo demás.

### Escribir un middleware propio

Un middleware es una función que recibe el contexto de la petición y el siguiente paso de la tubería. Uno que mide cuánto tarda cada petición:

```csharp
app.Use(async (contexto, siguiente) =>
{
    var reloj = Stopwatch.StartNew();
    await siguiente(contexto);                       // el resto de la tubería y la página
    app.Logger.LogInformation("{Ruta} respondió {Estado} en {Ms} ms",
        contexto.Request.Path, contexto.Response.StatusCode, reloj.ElapsedMilliseconds);
});
```

Qué hace: lo que va antes de `await siguiente(...)` ocurre a la ida; lo que va después, a la vuelta, cuando la respuesta ya está decidida. Colocado al principio de la tubería, mide todas las peticiones.

---

## Errores frecuentes

- **`404` en una página que existe**: la URL no coincide con la plantilla (mayúsculas, un parámetro con restricción que no encaja) o falta `MapRazorPages()` / `MapControllers()`.
- **`[Authorize]` no tiene efecto**: `UseAuthorization()` está antes de `UseRouting()` o falta `UseAuthentication()`.
- **`InvalidOperationException: StatusCode cannot be set because the response has already started`**: un middleware intenta cambiar la respuesta después de que se empezara a enviar (ver abajo).

## Buenas prácticas avanzadas

- **Pon restricciones a los parámetros de ruta.** Con `{id:int}`, una petición a `/productos/abc` recibe un `404` del routing sin ejecutar nada más. Sin la restricción, el *model binding* falla ya dentro del *endpoint*, después de recorrer media tubería. Filtrar en la puerta es lo más barato.
- **Una vez empieza a enviarse la respuesta, no hay marcha atrás.** La respuesta HTTP sale en *streaming*: en cuanto el primer byte va hacia el cliente, ya no se pueden cambiar el código de estado ni las cabeceras. Es la causa de la excepción `response has already started`, que suele delatar un middleware que intenta «arreglar» la respuesta demasiado tarde, como un manejador de errores colocado al final en vez de al principio.
- **El cuerpo de la petición solo se puede leer una vez.** `Request.Body` es un *stream* de un solo sentido: si un middleware lo lee (para registrarlo, por ejemplo), la página recibe un cuerpo vacío y el enlace de datos falla de forma desconcertante. Si de verdad hace falta leerlo antes, `Request.EnableBuffering()` y rebobinar al terminar.
- **Corta pronto lo que no necesita la tubería entera.** Peticiones frecuentes y triviales, como el *health check* que el balanceador llama cada pocos segundos, no necesitan pasar por autenticación ni sesión. Mapearlas al principio, o en una rama aparte con `app.Map(...)`, ahorra trabajo en miles de peticiones y limpia los registros.

## Documentación oficial

- [Microsoft Learn: routing en ASP.NET Core](https://learn.microsoft.com/aspnet/core/fundamentals/routing) — plantillas de ruta, restricciones y cómo se elige un *endpoint* cuando varios encajan.
- [Microsoft Learn: middleware en ASP.NET Core](https://learn.microsoft.com/aspnet/core/fundamentals/middleware/) — el orden recomendado de los middlewares integrados, con un diagrama de la tubería, y cómo escribir uno propio.

## Recursos didácticos

- [Enrutado y verbos](../asp-net-core/Enrutado-y-Verbos.md) — la ficha de la colección de ASP.NET Core que desarrolla el enrutado por atributos de una API de controladores.

---

*En resumen: el routing traduce cada URL en una llamada a tu código, y el middleware es la tubería ordenada de pasos comunes —errores, ficheros estáticos, autenticación, autorización— por la que pasa toda petición antes y después de tu lógica.*
