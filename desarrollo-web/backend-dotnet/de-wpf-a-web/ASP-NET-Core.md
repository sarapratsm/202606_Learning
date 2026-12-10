# ASP.NET Core

## ¿Qué es?

ASP.NET Core es el framework de Microsoft para construir aplicaciones y servicios web con C# y .NET. Es el «motor» que recibe las peticiones HTTP que llegan por la red, las pasa por tu código y devuelve una respuesta.

## ¿Por qué existe?

Una app de WPF tenía su punto de arranque (`App.xaml` y la ventana principal) y el sistema operativo se encargaba de mostrarla. Una app web necesita otra cosa: un programa que esté siempre escuchando en la red, que reciba peticiones de muchos clientes y sepa repartir cada una al código que le corresponde. ASP.NET Core es ese programa: trae resueltos el servidor, el enrutado, la inyección de dependencias, la configuración, el registro de eventos (*logging*) y la seguridad, para que solo escribas tu lógica.

> Si vienes de WPF: ASP.NET Core es el equivalente al `App` y al bucle de mensajes de Windows, pero para la web. En lugar de esperar clics de ratón, espera peticiones HTTP, y en lugar de abrir ventanas, devuelve páginas o datos.

## ¿Cuándo y para qué se usa?

Es la base de casi todo lo que se hace en web con C#: una tienda online, el *backend* de una app de tareas, una API para una aplicación móvil, un panel de administración. Las formas de hacer web con C# de esta colección —[Razor Pages y MVC](Razor-Pages-y-MVC.md), [Web API](Web-API-y-REST.md) y [Blazor](Blazor.md)— se construyen **encima** de ASP.NET Core.

Esta ficha es el mapa para quien llega de WPF. Para el detalle de cada pieza (enrutado, *model binding*, validación, tipos de retorno, despliegue), la colección [ASP.NET Core](../asp-net-core/README.md) va a fondo.

---

## Crear y arrancar un proyecto

Con el SDK de .NET instalado, la plantilla de Razor Pages crea una web completa:

```bash
dotnet new webapp -n Catalogo
cd Catalogo
dotnet watch
```

La consola imprime la dirección en la que escucha (algo como `https://localhost:7001`), y `dotnet watch` reinicia la aplicación cada vez que guardas un cambio. La estructura que genera:

| Carpeta o fichero | Qué contiene | Equivalente en WPF |
|---|---|---|
| `Program.cs` | El arranque: servicios y orden de procesamiento de las peticiones | `App.xaml.cs` |
| `Pages/` | Las páginas (`.cshtml` + `.cshtml.cs`) | Ventanas y vistas con su code-behind |
| `wwwroot/` | Ficheros estáticos: CSS, JavaScript, imágenes | Recursos del proyecto |
| `appsettings.json` | Configuración | `App.config` |
| `Properties/launchSettings.json` | Puertos y entorno al ejecutar en local | Opciones de depuración del proyecto |

## `Program.cs`: el arranque en dos fases

Todo el arranque cabe en un fichero, y siempre tiene dos fases separadas por `builder.Build()`:

```csharp
var builder = WebApplication.CreateBuilder(args);

// Fase 1: registrar servicios (qué piezas existen)
builder.Services.AddRazorPages();
builder.Services.AddSingleton<IProductoRepository, ProductoRepositorioMemoria>();

var app = builder.Build();

// Fase 2: configurar el pipeline (qué le pasa a cada petición, en orden)
if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler("/Error");
    app.UseHsts();
}
app.UseHttpsRedirection();
app.UseStaticFiles();
app.UseRouting();
app.UseAuthorization();
app.MapRazorPages();

app.Run();   // se queda escuchando hasta que se detiene el proceso
```

Qué hace cada fase:

- **Antes de `Build()`** se registran los servicios en el contenedor de [inyección de dependencias](Inyeccion-de-Dependencias.md): las piezas que el resto del código podrá pedir.
- **Después de `Build()`** se monta el *pipeline*: la cadena de pasos (*middleware*) por la que pasa cada petición, en el orden en que se escriben. Lo desarrolla [Routing y middleware](Routing-y-Middleware.md).

Este patrón de *builder* no es exclusivo de la web: las aplicaciones de consola y los servicios en segundo plano arrancan de forma muy parecida ([Hosts y builders](Hosts-y-Builders.md)).

## Un proceso que vive mucho y atiende a muchos

Tu app de WPF vivía mientras la ventana estuviera abierta y la usaba una persona. ASP.NET Core arranca una vez y se queda corriendo en un servidor, atendiendo peticiones día y noche, muchas a la vez y en hilos distintos. De ahí salen tres reglas:

- **Cada petición tiene que ser autosuficiente.** No guardes datos de una persona usuaria en campos estáticos o en servicios compartidos: se mezclarían entre clientes.
- **Lo que toque red o disco es asíncrono.** Un hilo bloqueado esperando a la base de datos es un hilo que no atiende a nadie más.
- **Los errores no pueden tumbar el proceso.** Una excepción no controlada en una petición se convierte en un `500` para esa petición; las demás siguen. Por eso el pipeline empieza con un manejador de excepciones.

## Configuración: `appsettings.json` y entornos

Los ajustes van en `appsettings.json`, con variantes por entorno que se superponen (`appsettings.Development.json` en tu máquina):

```json
{
  "ConnectionStrings": {
    "Catalogo": "Data Source=catalogo.db"
  },
  "Catalogo": {
    "ProductosPorPagina": 20
  }
}
```

Y se leen desde cualquier parte a través del sistema de configuración:

```csharp
var cadena = builder.Configuration.GetConnectionString("Catalogo");
var porPagina = builder.Configuration.GetValue<int>("Catalogo:ProductosPorPagina");
```

El **entorno** lo marca la variable `ASPNETCORE_ENVIRONMENT` (`Development`, `Staging`, `Production`), y decide qué fichero se superpone y qué ramas del arranque se ejecutan, como el `if (!app.Environment.IsDevelopment())` del ejemplo. Las variables de entorno y los secretos de usuario sobrescriben al fichero, así que el mismo código lee valores distintos en cada máquina sin cambiar una línea. Para configuración con tipos, en lugar de cadenas como `"Catalogo:ProductosPorPagina"`, está el [patrón Options](../../../lenguajes/csharp-dotnet/Microsoft-Extensions-Options.md).

## Logging integrado

Cualquier clase puede pedir un `ILogger<T>` por el constructor y escribir eventos que salen por consola en desarrollo y hacia donde se configure en producción:

```csharp
public class IndexModel(IProductoRepository repositorio, ILogger<IndexModel> logger) : PageModel
{
    public void OnGet()
    {
        var productos = repositorio.ObtenerTodos();
        logger.LogInformation("Listado de {Cantidad} productos", productos.Count);
    }
}
```

La plantilla `{Cantidad}` no es una interpolación: convierte el valor en un campo estructurado por el que luego se puede buscar ([Observabilidad](../../../devops/observabilidad/README.md)).

---

## Errores frecuentes

- **El puerto ya está en uso** (`address already in use`): otra instancia sigue corriendo. Ciérrala o cambia el puerto en `launchSettings.json`.
- **`Unable to resolve service for type 'IProductoRepository'`**: se pide un servicio que no se registró antes de `builder.Build()`.
- **Un middleware que «no hace nada»**: está en el orden equivocado del pipeline (por ejemplo, `UseAuthorization` antes de `UseRouting`).

## Buenas prácticas avanzadas

- **Async de arriba abajo, y jamás `.Result` ni `.Wait()`.** En WPF, bloquear una `Task` congelaba la ventana; en ASP.NET Core bloquea un hilo del *thread pool* que debería atender a otros clientes. Bajo carga, unos cuantos `.Result` bastan para que el servidor se quede sin hilos y deje de responder (*thread pool starvation*), algo que nunca aparece en desarrollo con una sola persona probando.
- **Los secretos no van en `appsettings.json`.** Ese fichero acaba en el repositorio. Las cadenas de conexión y claves reales van en `dotnet user-secrets` en desarrollo y en variables de entorno o un almacén de secretos en producción ([Gestión de secretos en desarrollo](../../../seguridad/secretos/gestion-de-secretos-en-desarrollo/README.md)). El código no cambia: el sistema de configuración los fusiona.
- **Que el comportamiento dependa del entorno, y solo de él.** La página de errores detallada solo en `Development` (en producción enseña trazas internas a cualquiera); datos de prueba, igual. Ese `if` del arranque no es decorativo, y es el único sitio donde debería decidirse.
- **Registra logs con plantillas, nunca con interpolación.** `LogInformation("Pedido {PedidoId} creado", id)` genera un campo consultable; `$"Pedido {id} creado"` genera texto plano. Es la diferencia entre buscar a mano en un fichero y consultar los logs como una base de datos.

## Documentación oficial

- [Microsoft Learn: fundamentos de ASP.NET Core](https://learn.microsoft.com/aspnet/core/fundamentals/) — arranque, configuración, entornos, *logging* e inyección de dependencias, cada uno con su página. Es la referencia de todo lo que aparece en `Program.cs`.
- [Tutorial: introducción a Razor Pages](https://learn.microsoft.com/aspnet/core/tutorials/razor-pages/razor-pages-start) — el recorrido oficial paso a paso, complementario de la [hoja de ruta](Hoja-de-ruta-primera-web.md).

## Recursos didácticos

- [ASP.NET Core](../asp-net-core/README.md) — la colección de este repositorio que desarrolla en profundidad cada pieza de una API de controladores y el despliegue.

---

*En resumen: ASP.NET Core es el motor web de C# —el «App» de tu aplicación web— que arranca una vez, escucha peticiones HTTP, las pasa por un pipeline de pasos y las reparte a tu código, con servicios, configuración y logging ya integrados.*
