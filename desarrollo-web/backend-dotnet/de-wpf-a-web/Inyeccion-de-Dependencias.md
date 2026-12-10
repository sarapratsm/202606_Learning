# Inyección de dependencias

## ¿Qué es?

La inyección de dependencias (DI, por sus siglas en inglés) es una forma de organizar el código en la que una clase **no crea** los objetos que necesita, sino que se los pasan desde fuera, normalmente por el constructor. ASP.NET Core trae un contenedor de DI integrado que fabrica y entrega esos objetos por ti.

## ¿Por qué existe?

En WPF era habitual que un `ViewModel` creara sus dependencias (`var repositorio = new ProductoRepositorio();`) o tirara de un *singleton* global. Eso ata las clases entre sí: cambiar una implementación o probar una clase de forma aislada se vuelve difícil, porque arrastra consigo todo lo que crea.

La DI le da la vuelta: la clase declara **qué** necesita (una interfaz) y otro se encarga de **dárselo** (una implementación concreta). En la web hay además un motivo práctico: el framework necesita controlar cuánto vive cada objeto, porque hay muchas peticiones a la vez y no todos los objetos pueden compartirse entre ellas.

> Si en WPF usaste un contenedor de IoC (como los que traen Prism o el CommunityToolkit.Mvvm con `Microsoft.Extensions.DependencyInjection`), esto te resultará familiar: ASP.NET Core trae el mismo contenedor ya montado.

## ¿Cuándo y para qué se usa?

Para todo lo que sea una «dependencia con lógica»: repositorios, servicios de negocio, clientes de API externas, el acceso a la base de datos. En el catálogo de esta colección, la página que lista productos no crea su repositorio: lo recibe ya listo. Así se puede cambiar el repositorio en memoria por uno con base de datos, o por uno falso en las pruebas, sin tocar la página.

---

## Registrar y pedir

El funcionamiento tiene dos mitades. Primero, en `Program.cs` y antes de `builder.Build()`, se **registra** qué implementación corresponde a cada interfaz:

```csharp
builder.Services.AddSingleton<IProductoRepository, ProductoRepositorioMemoria>();
```

Después, cualquier clase que el framework construya (páginas, controladores, otros servicios) **pide** lo que necesita en el constructor:

```csharp
public class IndexModel(IProductoRepository repositorio) : PageModel
{
    public IReadOnlyList<Producto> Productos { get; private set; } = [];

    public void OnGet() => Productos = repositorio.ObtenerTodos();
}
```

Qué pasa cuando llega una petición a la lista de productos: ASP.NET Core necesita crear un `IndexModel`, ve que su constructor pide un `IProductoRepository`, busca en el registro qué implementación corresponde (`ProductoRepositorioMemoria`) y se la pasa. La página nunca hace `new` ni sabe qué clase concreta recibe.

El ejemplo usa un **constructor primario** de C# 12 (los parámetros junto al nombre de la clase), que es la forma habitual en código nuevo. Equivale al constructor clásico que guarda el parámetro en un campo `private readonly`.

## Los tres tiempos de vida

Al registrar se elige cuánto vive cada objeto. Es la decisión más importante de la DI en web:

| Registro | Cuántas instancias | Uso típico en el catálogo |
|---|---|---|
| `AddSingleton` | Una para toda la aplicación, compartida por todas las peticiones | El repositorio en memoria (los datos tienen que sobrevivir entre peticiones), una caché |
| `AddScoped` | Una por petición HTTP | El `DbContext` de Entity Framework, un servicio de pedidos |
| `AddTransient` | Una nueva cada vez que alguien la pide | Utilidades ligeras y sin estado |

`Scoped` es la opción por defecto para servicios con estado de trabajo: cada petición recibe los suyos y no se mezclan datos entre personas. `Singleton` exige que la clase aguante accesos simultáneos (por eso el repositorio en memoria de la [hoja de ruta](Hoja-de-ruta-primera-web.md) usa `lock`): en WPF había una sola persona delante de la pantalla; aquí hay muchas peticiones a la vez sobre la misma instancia.

## Programar contra interfaces

La DI rinde de verdad cuando se depende de interfaces y no de clases concretas. Pasar del repositorio en memoria a uno con base de datos es cambiar **una línea** del registro:

```csharp
// Antes
builder.Services.AddSingleton<IProductoRepository, ProductoRepositorioMemoria>();

// Después
builder.Services.AddDbContext<CatalogoDbContext>(o => o.UseSqlite("Data Source=catalogo.db"));
builder.Services.AddScoped<IProductoRepository, ProductoRepositorioEf>();
```

Las páginas no cambian. Y en las pruebas se puede pasar a mano una implementación falsa, sin arrancar nada:

```csharp
var pagina = new IndexModel(new ProductoRepositorioFalso([new(1, "Teclado", 79.90m)]));
pagina.OnGet();
Assert.Single(pagina.Productos);
```

Es la base de una [arquitectura limpia](../../../arquitectura-de-software/clean-architecture/README.md), donde las capas internas definen interfaces y la infraestructura las implementa.

## Servicios que ya vienen registrados

El contenedor no solo tiene tus servicios. El framework registra los suyos y se pueden pedir igual:

| Servicio | Para qué |
|---|---|
| `ILogger<T>` | Escribir en el registro de eventos |
| `IConfiguration` | Leer la configuración |
| `IOptions<T>` | Configuración con tipos ([patrón Options](../../../lenguajes/csharp-dotnet/Microsoft-Extensions-Options.md)) |
| `IHttpClientFactory` | Crear `HttpClient` bien gestionados (con `AddHttpClient()`) |
| `IWebHostEnvironment` | Saber el entorno y las rutas de la aplicación |

---

## Errores frecuentes

- **`Unable to resolve service for type 'IProductoRepository' while attempting to activate 'IndexModel'`**: la interfaz no está registrada, o está registrada en otro proyecto que no se ejecuta en el arranque.
- **`Cannot consume scoped service 'CatalogoDbContext' from singleton 'ProductoCache'`**: un singleton pide algo scoped (la «dependencia cautiva» de abajo). En desarrollo el contenedor lo detecta al arrancar.
- **Datos que «aparecen» en la sesión de otra persona**: un servicio con estado de una persona registrado como `Singleton`.

## Buenas prácticas avanzadas

- **Vigila la dependencia cautiva: un singleton no debe recibir un scoped.** Si un `Singleton` recibe en su constructor algo `Scoped` (un `DbContext`, por ejemplo), esa instancia queda atrapada para siempre en el singleton y se comparte entre todas las peticiones: datos mezclados y errores de concurrencia intermitentes. Si el contenedor lo señala al arrancar, no cambies tiempos de vida al azar: decide quién debe vivir cuánto.
- **Fuera de una petición no hay ámbito: créalo tú.** En un `BackgroundService` o una tarea programada no existe la petición que delimita los `Scoped`. Inyecta `IServiceScopeFactory` y crea el ámbito a mano:

  ```csharp
  using var scope = scopeFactory.CreateScope();
  var repositorio = scope.ServiceProvider.GetRequiredService<IProductoRepository>();
  ```

- **No inyectes `IServiceProvider` para ir pidiendo cosas sueltas.** Pedir servicios con `GetService<T>()` desde cualquier parte (el antipatrón *Service Locator*) esconde las dependencias reales: ya no basta mirar el constructor para saber qué necesita la clase, y las pruebas dejan de avisar cuando falta algo.
- **Un constructor con siete dependencias es un aviso, no un trámite.** La DI hace tan fácil añadir «una dependencia más» que las clases engordan sin fricción. Cuando el constructor no cabe en una línea, la clase casi seguro tiene demasiadas responsabilidades: divídela.

## Documentación oficial

- [Microsoft Learn: inyección de dependencias en ASP.NET Core](https://learn.microsoft.com/aspnet/core/fundamentals/dependency-injection) — registro, tiempos de vida, validación de ámbitos y los servicios que registra el framework. La tabla de tiempos de vida y la sección de «servicios con ámbito en singletons» son las que más se consultan.
- [Microsoft Learn: directrices de inyección de dependencias](https://learn.microsoft.com/dotnet/core/extensions/dependency-injection-guidelines) — las recomendaciones de diseño y los antipatrones, válidas también fuera de la web.

## Recursos didácticos

- [Tiempos de vida de los servicios explicados con ejemplos](https://learn.microsoft.com/dotnet/core/extensions/dependency-injection-usage) — un programa de consola que imprime los identificadores de cada instancia y hace visible la diferencia entre `Singleton`, `Scoped` y `Transient`.

---

*En resumen: la inyección de dependencias hace que tus clases pidan lo que necesitan en lugar de crearlo; ASP.NET Core trae el contenedor integrado y tú solo registras qué implementación entregar y cuánto debe vivir.*
