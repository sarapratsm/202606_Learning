# SignalR

## ¿Qué es?

SignalR es una librería de ASP.NET Core para comunicación **en tiempo real**: permite que el servidor **empuje** datos al cliente en cuanto ocurren, sin que el cliente tenga que preguntar una y otra vez. Mantiene una conexión viva entre navegador y servidor para enviar mensajes en los dos sentidos al instante.

## ¿Por qué existe?

[HTTP](HTTP.md) funciona por pregunta-respuesta: el cliente pide y el servidor responde, pero el servidor **no puede iniciar** la conversación. Para mostrar algo que acaba de pasar (un mensaje nuevo, un pedido entrante, un cambio de stock), con HTTP normal solo queda preguntar cada pocos segundos «¿hay novedades?», que es ineficiente y llega con retraso. SignalR mantiene un canal abierto por el que el servidor avisa en el momento.

> Si vienes de WPF, esto suena a eventos y al patrón observador: cuando un dato cambiaba, se disparaba `PropertyChanged` y la interfaz reaccionaba al instante. SignalR trae esa idea a la web: el servidor «lanza un evento» y los navegadores conectados reaccionan, aunque estén en otra máquina.

## ¿Cuándo y para qué se usa?

Siempre que la pantalla deba actualizarse sola: un chat, notificaciones, un marcador en directo, un panel con pedidos entrantes, varias personas editando algo a la vez. En el catálogo: avisar a todas las pantallas abiertas de que un producto se ha quedado sin stock, en lugar de que la página muestre datos viejos hasta que alguien recargue.

---

## El hub: el punto de encuentro

Un **hub** es una clase con métodos que los clientes pueden llamar, y desde la que el servidor llama a los clientes:

```csharp
public class CatalogoHub : Hub
{
    public Task SeguirProducto(int productoId) =>
        Groups.AddToGroupAsync(Context.ConnectionId, $"producto-{productoId}");
}
```

Se registra y se publica en una ruta como el resto de ASP.NET Core ([Routing y middleware](Routing-y-Middleware.md)):

```csharp
builder.Services.AddSignalR();
// ...
app.MapHub<CatalogoHub>("/hubs/catalogo");
```

## Empujar mensajes desde el servidor

La potencia frente a HTTP es que el servidor decide a quién avisa y cuándo. Desde fuera del hub (una página, un servicio, una tarea en segundo plano) se usa `IHubContext<T>`, que se pide por [inyección de dependencias](Inyeccion-de-Dependencias.md):

```csharp
public class StockService(IProductoRepository repositorio, IHubContext<CatalogoHub> hub)
{
    public async Task ActualizarStockAsync(int productoId, int unidades)
    {
        repositorio.ActualizarStock(productoId, unidades);
        if (unidades == 0)
        {
            await hub.Clients.All.SendAsync("ProductoAgotado", productoId);
        }
    }
}
```

Qué hace: tras guardar el cambio, envía el mensaje `ProductoAgotado` con el id a todos los navegadores conectados. Los destinatarios posibles:

| Destinatarios | Código | Uso típico |
|---|---|---|
| Todos | `Clients.All` | Avisos generales |
| Un grupo | `Clients.Group("producto-42")` | Quien sigue un producto, una sala de chat |
| Una persona | `Clients.User(usuarioId)` | Notificación personal (necesita autenticación) |
| Una conexión | `Clients.Client(connectionId)` | Una pestaña concreta |
| Todos menos quien llama | `Clients.Others` (dentro del hub) | Reenviar lo que acaba de escribir alguien |

## El cliente: suscribirse y reaccionar

En el navegador, con el paquete `@microsoft/signalr`, el cliente abre la conexión y declara qué hacer con cada tipo de mensaje:

```javascript
const conexion = new signalR.HubConnectionBuilder()
  .withUrl("/hubs/catalogo")
  .withAutomaticReconnect()
  .build();

conexion.on("ProductoAgotado", (productoId) => {
  document.querySelector(`#producto-${productoId}`)?.classList.add("agotado");
});

await conexion.start();
await conexion.invoke("SeguirProducto", 42);   // llama a un método del hub
```

Qué hace: cuando el servidor empuja `ProductoAgotado`, la tarjeta de ese producto se marca como agotada sin recargar. `invoke` llama a un método del hub, como una llamada a un método remoto. Desde [Blazor](Blazor.md) se hace lo mismo en C#, con el paquete `Microsoft.AspNetCore.SignalR.Client`.

Por debajo, SignalR usa **WebSockets** cuando el entorno lo permite (un canal bidireccional permanente) y, si no, recurre a otras técnicas de forma transparente. Se trabaja con hubs y mensajes; el transporte lo gestiona la librería.

---

## Errores frecuentes

- **`Failed to start the connection: Error: WebSocket failed to connect`** en producción: el proxy inverso no reenvía las cabeceras de actualización a WebSocket (`Upgrade` y `Connection`).
- **Los mensajes no llegan a algunas personas**: hay varios servidores y cada uno solo conoce sus conexiones (ver *backplane* abajo).
- **Un campo del hub «pierde» su valor**: el hub se crea de nuevo en cada llamada (ver abajo).

## Buenas prácticas avanzadas

- **El hub es efímero: no guardes estado en sus campos.** SignalR crea una instancia nueva del hub para cada invocación. Un campo `private List<string> conectados` se vacía entre llamada y llamada, y el fallo es traicionero porque a veces parece funcionar. El estado compartido va en grupos, en un servicio singleton o en un almacén externo.
- **La reconexión no restaura los grupos.** `withAutomaticReconnect()` es imprescindible (las conexiones se caen: wifi, proxies, un portátil que se suspende), pero al reconectar el cliente recibe un `connectionId` nuevo y pierde sus grupos. Suscríbete a `onreconnected` y vuelve a unirte; si no, tras el primer corte de red se dejan de recibir avisos en silencio.
- **Con más de un servidor hace falta un *backplane*.** Cada servidor solo conoce sus conexiones: si el cambio de stock entra por el servidor A y la pantalla está conectada al B, el `Clients.All` de A no le llega. Con varias instancias detrás de un balanceador se necesita un *backplane* (Redis) o Azure SignalR Service. Funciona en local con una instancia y «pierde mensajes» en producción: este es el motivo.
- **Empuja avisos, no datos: «notifica y consulta».** El patrón robusto es que SignalR envíe mensajes pequeños («el producto 42 ha cambiado») y el cliente pida el detalle a la [Web API](Web-API-y-REST.md) de siempre. Los mensajes perdidos importan menos (la siguiente consulta trae la verdad) y toda la lógica de datos sigue en un único sitio.

## Documentación oficial

- [Microsoft Learn: introducción a SignalR en ASP.NET Core](https://learn.microsoft.com/aspnet/core/signalr/introduction) — hubs, clientes, grupos y transportes. La sección de [escalado](https://learn.microsoft.com/aspnet/core/signalr/scale) explica el *backplane* y la configuración del proxy.
- [Microsoft Learn: cliente de JavaScript](https://learn.microsoft.com/aspnet/core/signalr/javascript-client) — conexión, reconexión automática y gestión de errores en el navegador.

## Recursos didácticos

- [Tiempo real con el bus](../../../odoo/backend/notificaciones/Tiempo-Real-con-el-Bus.md) — la misma idea resuelta en otro framework (Odoo), útil para ver qué problemas son del tiempo real en sí y no de SignalR: canales, permisos y mensajes que se pierden si nadie está conectado.

---

*En resumen: SignalR lleva el patrón de eventos del escritorio a la web —el servidor empuja mensajes a los navegadores conectados en tiempo real—, y la forma robusta de usarlo es enviar avisos pequeños y dejar que el cliente consulte los datos por la API de siempre.*
