# Blazor

## ¿Qué es?

Blazor es la tecnología de ASP.NET Core para construir interfaces web interactivas escribiendo **C# en lugar de JavaScript**. La interfaz se organiza en **componentes** que combinan marcado HTML y lógica en C#, con enlace de datos (*data binding*) y eventos muy parecidos a los de WPF.

## ¿Por qué existe?

Es el puente más directo entre WPF y la web. En WPF había componentes (controles y `UserControl`), enlace de datos bidireccional y manejadores de eventos en C#. Blazor da exactamente eso en el navegador: componentes reutilizables, *binding* y eventos, todo en C#, sin tener que aprender JavaScript ni un framework de *frontend* para empezar a ser productivo.

> Si vienes de WPF, Blazor es lo más parecido a casa: un componente `.razor` es como un `UserControl` (marcado y código), `@bind` es el *binding* bidireccional y `@onclick` es el manejador del evento. La diferencia es que el resultado se dibuja en un navegador.

## ¿Cuándo y para qué se usa?

Cuando se quiere una interfaz rica e interactiva sin salir del ecosistema .NET: paneles internos, formularios complejos, cuadros de mando, herramientas de gestión. En el catálogo de productos, un formulario que recalcula el precio con IVA mientras se escribe, o una lista que se filtra al instante, se escriben en C# en lugar de JavaScript.

Para sitios muy públicos que dependen del posicionamiento en buscadores, o cuando el equipo ya trabaja con React, suele encajar mejor [Razor Pages](Razor-Pages-y-MVC.md) o un *frontend* aparte con [Web API](Web-API-y-REST.md).

---

## Un componente: marcado, código y eventos

Un componente vive en un fichero `.razor` con el marcado arriba y el código en un bloque `@code`:

```razor
@* Components/Pages/Contador.razor *@
@page "/contador"
@rendermode InteractiveServer

<h3>Contador</h3>
<p>Llevas @cuenta clics</p>
<button @onclick="Incrementar">Súmame uno</button>

@code {
    private int cuenta = 0;
    private void Incrementar() => cuenta++;
}
```

Qué hace: `@page` le da una ruta, `@onclick` engancha el botón a un método (el `Click` de WPF) y, tras ejecutarse el manejador, Blazor vuelve a pintar el componente y la pantalla muestra el nuevo valor. No hay que notificar el cambio: el equivalente a `INotifyPropertyChanged` lo hace el framework después de cada evento.

## Enlace de datos con `@bind`

Igual que `{Binding ... Mode=TwoWay}` en XAML, `@bind` mantiene sincronizados un campo y lo que se ve en pantalla. Un formulario del catálogo que muestra el precio con IVA mientras se escribe:

```razor
<label>Precio sin IVA <input type="number" @bind="precio" @bind:event="oninput" /></label>
<p>Con IVA (21 %): @((precio * 1.21m).ToString("C"))</p>

@code {
    private decimal precio;
}
```

Por defecto, `@bind` actualiza el campo al salir del `<input>` (evento `onchange`); `@bind:event="oninput"` lo hace con cada pulsación, como `UpdateSourceTrigger=PropertyChanged`.

Para formularios completos, Blazor trae `<EditForm>` con validación por anotaciones, el equivalente a la validación con `IDataErrorInfo`:

```razor
<EditForm Model="entrada" OnValidSubmit="Guardar" FormName="nuevo-producto">
    <DataAnnotationsValidator />
    <InputText @bind-Value="entrada.Nombre" />
    <ValidationMessage For="() => entrada.Nombre" />
    <InputNumber @bind-Value="entrada.Precio" />
    <ValidationMessage For="() => entrada.Precio" />
    <button type="submit">Guardar</button>
</EditForm>
```

## Componentes anidados con parámetros

Como se anidaban `UserControl` en WPF, aquí se anidan componentes y se les pasan datos con **parámetros**:

```razor
@* TarjetaProducto.razor *@
<article class="tarjeta-producto">
    <h4>@Producto.Nombre</h4>
    <p>@Producto.Precio.ToString("C")</p>
    <button @onclick="() => AlAnadir.InvokeAsync(Producto)">Añadir</button>
</article>

@code {
    [Parameter, EditorRequired] public Producto Producto { get; set; } = default!;
    [Parameter] public EventCallback<Producto> AlAnadir { get; set; }
}
```

```razor
@foreach (var producto in productos)
{
    <TarjetaProducto @key="producto.Id" Producto="producto" AlAnadir="AnadirAlCarrito" />
}
```

`[Parameter]` es el equivalente a una *dependency property*: lo que el componente padre le pasa. `EventCallback` es el evento que el hijo lanza hacia el padre, como un evento enrutado que sube.

## Servicios y ciclo de vida

Los componentes piden servicios con `@inject`, usando la misma [inyección de dependencias](Inyeccion-de-Dependencias.md) que el resto de ASP.NET Core, y cargan datos en sus métodos de ciclo de vida:

```razor
@page "/productos"
@inject IProductoRepository Repositorio

@if (productos is null)
{
    <p>Cargando...</p>
}
else
{
    <ul>@foreach (var p in productos) { <li>@p.Nombre</li> }</ul>
}

@code {
    private IReadOnlyList<Producto>? productos;

    protected override async Task OnInitializedAsync()
        => productos = await Repositorio.ObtenerTodosAsync();   // como un Loaded asíncrono
}
```

| Método | Cuándo se ejecuta | Equivalente en WPF |
|---|---|---|
| `OnInitialized(Async)` | Al crear el componente | Constructor + `Loaded` |
| `OnParametersSet(Async)` | Cada vez que el padre cambia los parámetros | Cambio de una *dependency property* |
| `OnAfterRender(Async)` | Después de pintar (para interactuar con JavaScript) | `ContentRendered` |
| `Dispose` | Al quitar el componente | `Unloaded` |

## Modos de renderizado: dónde se ejecuta tu C#

Es la decisión clave al empezar. Desde .NET 8, una aplicación Blazor puede elegir el modo **por componente** con `@rendermode`:

| Modo | Dónde corre el C# | Ventajas | Inconvenientes |
|---|---|---|---|
| **Estático (SSR)** | En el servidor, una vez por petición | HTML rápido, sin conexión persistente | Sin interactividad (solo formularios y enlaces) |
| **InteractiveServer** | En el servidor; la pantalla se actualiza por una conexión SignalR | Arranque rápido, acceso directo a la base de datos | Necesita conexión constante; memoria del servidor por cada persona conectada |
| **InteractiveWebAssembly** | Dentro del navegador (.NET compilado a WebAssembly) | Funciona sin servidor tras la carga, escala mejor | Descarga inicial de varios MB; los datos se piden por una API |
| **InteractiveAuto** | Server al principio, WebAssembly cuando ya se descargó | Lo mejor de ambos para la primera visita | Dos modos que mantener y probar |

Para una herramienta interna con pocas personas conectadas, `InteractiveServer` es el más sencillo. En los otros modos, el componente que corre en el navegador no puede tocar la base de datos: necesita una [Web API](Web-API-y-REST.md).

---

## Errores frecuentes

- **El botón no hace nada**: el componente no tiene modo interactivo (`@rendermode`) y se renderiza como HTML estático.
- **La pantalla no se actualiza tras un cambio que viene de un `Timer` o de otro hilo**: falta `await InvokeAsync(StateHasChanged)` (ver abajo).
- **`OnInitializedAsync` carga los datos dos veces**: el prerenderizado ejecuta el componente en el servidor y otra vez al volverse interactivo.

## Buenas prácticas avanzadas

- **Usa `@key` al pintar listas que cambian.** Blazor reutiliza los componentes de una lista por posición: si se inserta o reordena un elemento, el estado interno de una tarjeta puede quedar «pegado» al producto equivocado (el clásico campo que conserva el texto de otra fila). `@key="producto.Id"` le dice qué componente corresponde a qué dato.
- **Cuenta con que `OnInitializedAsync` puede ejecutarse dos veces.** Con el prerenderizado activo, el componente se pinta primero en el servidor para enviar HTML rápido y luego otra vez al volverse interactivo. Si la carga es cara o tiene efectos, conserva el resultado entre los dos con `PersistentComponentState` o desactiva el prerenderizado en ese componente.
- **Desde un hilo de fondo, la interfaz se toca con `InvokeAsync`.** Los eventos de la interfaz ya repintan solos, pero si el cambio llega de un `Timer`, de SignalR o de otro hilo, hay que envolverlo: `await InvokeAsync(StateHasChanged)`. Es el `Dispatcher.Invoke` de WPF, y olvidarlo produce el mismo síntoma.
- **Los componentes también tienen fugas: implementa `IDisposable`.** Un componente que se suscribe a un evento de un servicio singleton o arranca un `Timer` y no lo libera queda retenido en memoria aunque se navegue a otra página. En `InteractiveServer`, multiplicado por cada persona conectada, acaba tumbando el servidor. Es la fuga por eventos de WPF con miles de ventanas a la vez.

## Documentación oficial

- [Microsoft Learn: Blazor en ASP.NET Core](https://learn.microsoft.com/aspnet/core/blazor/) — componentes, enlace de datos, formularios y ciclo de vida. La página de [modos de renderizado](https://learn.microsoft.com/aspnet/core/blazor/components/render-modes) es la que más conviene leer antes de crear el proyecto.
- [Tutorial: compilar la primera aplicación Blazor](https://dotnet.microsoft.com/learn/aspnet/blazor-tutorial/intro) — de la instalación a una lista de tareas funcional en una hora.

## Recursos didácticos

- [Blazor University](https://blazor-university.com/) — guía gratuita que recorre componentes, enlace de datos y ciclo de vida con ejemplos pequeños. Útil como segunda explicación de lo que la documentación oficial cuenta más escueto.

---

*En resumen: Blazor permite construir interfaces web interactivas con componentes, binding y eventos en C# —el puente más natural desde WPF—, y la decisión que más pesa es el modo de renderizado: dónde se ejecuta ese C#.*
