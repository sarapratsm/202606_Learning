# Hosts y builders en .NET

## ¿Qué es?

Es el patrón de arranque común a las aplicaciones .NET modernas: un **builder** en el que se registran servicios y configuración, y un objeto final que se construye a partir de él y ejecuta la aplicación. `WebApplication.CreateBuilder(args)` es solo la variante **web** de ese patrón; hay otras para aplicaciones de consola, servicios en segundo plano y librerías concretas.

## ¿Por qué existe?

Durante años, cada tipo de aplicación .NET arrancaba a su manera: las webs con un `Global.asax`, las de escritorio con `App.xaml`, las de consola con un `Main` sin más. Microsoft unificó el arranque alrededor de dos piezas que hoy están en todas partes:

- **`IServiceCollection`**: la «lista de la compra» donde se registran servicios. Es lo que hay detrás de `builder.Services`, sea cual sea el builder.
- **`IServiceProvider`**: el contenedor ya construido que fabrica y entrega esos servicios ([Inyección de dependencias](Inyeccion-de-Dependencias.md)).

Cualquier builder moderno es un envoltorio alrededor de esas dos piezas. Por eso código que parece de mundos distintos comparte las mismas líneas `builder.Services.AddScoped<...>()`, y por eso entender el patrón una vez sirve para leer el arranque de cualquier proyecto.

> Si vienes de WPF: es como si el arranque de `App.xaml.cs` (donde montabas el contenedor de IoC de Prism o del toolkit de MVVM) se hubiera estandarizado para que todas las aplicaciones .NET lo hagan igual.

## ¿Cuándo y para qué se usa?

En cuanto un proyecto tiene más de una pieza ejecutable. Junto a la web del catálogo suele aparecer, por ejemplo, un proceso nocturno que exporta el catálogo a un fichero para un proveedor, o un servicio que procesa una cola de pedidos. Los tres comparten servicios (el repositorio de productos, la configuración) y arrancan con variantes del mismo patrón.

---

## Los tres sabores del mismo patrón

| Builder | Qué monta | Qué pasa al ejecutar | Para qué |
|---|---|---|---|
| `WebApplication.CreateBuilder(args)` | DI, configuración, *logging*, ciclo de vida **y servidor web** (Kestrel) | `app.Run()` escucha peticiones hasta que se detiene | Webs y API |
| `Host.CreateApplicationBuilder(args)` | DI, configuración, *logging* y ciclo de vida, **sin servidor web** | `host.Run()` ejecuta servicios en segundo plano hasta que se detiene | Consolas serias, *workers*, procesos de colas |
| `new ServiceCollection()` + `BuildServiceProvider()` | Solo el contenedor de DI | Resuelves un servicio, lo ejecutas y el programa termina | Scripts pequeños, pruebas |

## El mismo contenedor en una web y en una consola

Una aplicación de consola que monta el contenedor a mano y la web del catálogo comparten el corazón: `Services` es un `IServiceCollection` en ambas. Lo que cambia es quién construye el contenedor y qué pasa después.

La consola, en modo manual, «ejecuta y termina»:

```csharp
var services = new ServiceCollection();
services.AddSingleton<IProductoRepository, ProductoRepositorioMemoria>();
services.AddTransient<ExportadorDeCatalogo>();

await using var provider = services.BuildServiceProvider();
var exportador = provider.GetRequiredService<ExportadorDeCatalogo>();
await exportador.ExportarAsync("catalogo.csv");   // hace su trabajo y el programa acaba
```

La web: el host construye el contenedor y se queda escuchando:

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddRazorPages();
builder.Services.AddSingleton<IProductoRepository, ProductoRepositorioMemoria>();

var app = builder.Build();
app.MapRazorPages();
app.Run();   // atiende peticiones hasta que se detiene el proceso
```

Las líneas de registro del repositorio son idénticas: la clase `ProductoRepositorioMemoria` no sabe ni le importa en qué tipo de aplicación vive.

Dos ideas que esta comparación deja claras:

- **El código manual no es «más avanzado» por ver toda la fontanería.** Es al revés: hace a mano (logging, configuración, liberar recursos) lo que `WebApplication.CreateBuilder` ya da hecho.
- **El servicio que se resuelve al arrancar es el punto de entrada.** En la consola, `GetRequiredService<ExportadorDeCatalogo>()` + `ExportarAsync()` es el equivalente al `Main` clásico, con las dependencias ya inyectadas. En la web no se hace: el framework resuelve las páginas en cada petición.

## El host genérico: una consola con vida larga

Cuando el proceso tiene que seguir vivo (escuchar una cola, ejecutar algo cada hora) o necesita configuración y *logging*, lo idiomático es el host genérico con un `BackgroundService`:

```csharp
var builder = Host.CreateApplicationBuilder(args);
builder.Services.AddSingleton<IProductoRepository, ProductoRepositorioMemoria>();
builder.Services.AddHostedService<ExportacionNocturna>();
builder.Build().Run();

public class ExportacionNocturna(IServiceScopeFactory scopes, ILogger<ExportacionNocturna> logger)
    : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken cancelacion)
    {
        while (!cancelacion.IsCancellationRequested)
        {
            using var scope = scopes.CreateScope();
            var exportador = scope.ServiceProvider.GetRequiredService<ExportadorDeCatalogo>();
            await exportador.ExportarAsync("catalogo.csv");
            logger.LogInformation("Catálogo exportado");
            await Task.Delay(TimeSpan.FromHours(24), cancelacion);
        }
    }
}
```

Qué hace: el host arranca, lee `appsettings.json` y las variables de entorno, configura el *logging* y ejecuta `ExecuteAsync`. Al pulsar Ctrl+C (o al parar el servicio en el servidor), cancela el `CancellationToken` y espera a que la exportación en curso termine antes de salir: el **apagado ordenado** que el modo manual no da. El `CreateScope()` es necesario porque fuera de una petición HTTP no hay un ámbito que delimite los servicios `Scoped`.

## Los builders de librerías

Muchas librerías exponen su propio builder con el mismo patrón: `MauiApp.CreateBuilder()` en .NET MAUI, `Kernel.CreateBuilder()` en Semantic Kernel. Léelos como «un `IServiceCollection` con los servicios de la librería ya registrados». Por eso se pueden mezclar en ellos registros propios (`AddSingleton`, `AddLogging`...) exactamente igual que en `WebApplication.CreateBuilder`.

---

## Buenas prácticas avanzadas

- **Para una consola de verdad, prefiere el host genérico al contenedor manual.** `Host.CreateApplicationBuilder()` da gratis `appsettings.json`, *logging*, variables de entorno y el apagado ordenado. El `BuildServiceProvider()` manual está bien para un script pequeño; en cuanto la aplicación tiene configuración o vida larga, se acaba reescribiendo el host a trozos.
- **Si construyes el contenedor a mano, libéralo.** `BuildServiceProvider()` devuelve un objeto `IDisposable`: sin `await using`, los servicios que abren conexiones no se cierran nunca. Los hosts lo hacen por ti; el modo manual, no.
- **Activa la validación que los hosts traen de serie.** En desarrollo, los hosts comprueban que ningún singleton capture un servicio scoped (la «dependencia cautiva» de [Inyección de dependencias](Inyeccion-de-Dependencias.md)); un `BuildServiceProvider()` sin opciones, no. Pásale `new ServiceProviderOptions { ValidateScopes = true, ValidateOnBuild = true }` para no perder esa red.
- **Decide qué es «una unidad de trabajo» fuera de la web.** En una web, la petición delimita los `Scoped`. En una consola o un *worker* no existe: un `AddScoped` sin ámbitos explícitos se comporta casi como un singleton. Crea un ámbito por cada mensaje de la cola o cada ejecución, no copies los tiempos de vida de un ejemplo web sin pensarlo.

## Documentación oficial

- [Microsoft Learn: host genérico de .NET](https://learn.microsoft.com/dotnet/core/extensions/generic-host) — qué monta `Host.CreateApplicationBuilder`, el orden de las fuentes de configuración y el ciclo de vida, incluido el apagado ordenado.
- [Microsoft Learn: servicios de trabajo (*workers*)](https://learn.microsoft.com/dotnet/core/extensions/workers) — la plantilla `dotnet new worker` y el uso de `BackgroundService`, con el patrón de ámbitos para servicios scoped.

## Recursos didácticos

- [Microsoft Learn: `WebApplication` y `WebApplicationBuilder`](https://learn.microsoft.com/aspnet/core/fundamentals/minimal-apis/webapplication) — lo que añade la variante web sobre el host genérico, para comparar las dos piezas lado a lado.

---

*En resumen: en .NET moderno todo arranca igual —un builder donde se registran servicios y algo que se construye y ejecuta—; lo que distingue una consola de una web no es el contenedor, que es el mismo, sino quién lo construye y si el proceso termina tras su tarea o se queda escuchando.*
