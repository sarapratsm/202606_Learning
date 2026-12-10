# Modelo cliente-servidor

## ¿Qué es?

Es la forma en la que está organizada casi toda la web: el programa se parte en dos mitades que viven en máquinas distintas. El **cliente** (el navegador de quien usa la aplicación) pide cosas, y el **servidor** (tu programa, en otra máquina) las prepara y responde.

## ¿Por qué existe?

Una app de WPF es **monolítica**: la interfaz, la lógica y a menudo hasta los datos viven en el mismo proceso, en el mismo ordenador. Arrastras un botón en el diseñador, escribes el `Click` en el code-behind y todo ocurre ahí mismo, en memoria.

En la web eso no es posible: quien usa tu aplicación está en otro ordenador, quizá en otro continente, con un navegador que tú no controlas. Por eso el programa se divide: el navegador muestra la interfaz, y tu código (el servidor) hace el trabajo y guarda los datos. Se comunican enviándose mensajes por la red.

> Si vienes de WPF, piensa en el cliente-servidor como separar tu `MainWindow` (que pasa a ser HTML en el navegador de otra persona) de tu lógica de negocio y tus repositorios (que se quedan en el servidor). Ya no comparten memoria: hablan por la red.

## ¿Cuándo y para qué se usa?

Es el modelo por defecto de cualquier aplicación web. Una tienda online es el ejemplo clásico: el navegador muestra el catálogo, pero el precio, el stock y el pago se calculan y guardan en el servidor. Lo mismo con un blog, una app de tareas o un panel de gestión: la pantalla está en un sitio, los datos y las reglas en otro.

En esta colección el ejemplo es el **catálogo de productos** de la [hoja de ruta](Hoja-de-ruta-primera-web.md): una lista de productos con nombre y precio que se consulta y amplía desde el navegador.

---

## Dos mitades que no comparten memoria

En WPF, el `ViewModel` lee una propiedad del repositorio y ya tiene el dato: están en el mismo proceso. En la web, el navegador solo tiene lo que el servidor le haya enviado. Para conseguir algo nuevo, tiene que **pedirlo** por la red y esperar la respuesta:

```text
Navegador (cliente)  ──── GET /productos ─────────►  Servidor (tu C#)
                                                        lee de la base de datos
Navegador (cliente)  ◄──── HTML o JSON con la lista ──  Servidor (tu C#)
```

Comparado con lo que ya conoces:

| En WPF | En la web |
|---|---|
| `var lista = repositorio.ObtenerProductos();` | El navegador envía una petición HTTP y espera |
| La llamada tarda microsegundos | Cada viaje tarda decenas o cientos de milisegundos |
| Si falla, lanza una excepción | Puede fallar, tardar o no responder nunca |
| El objeto `Producto` está en memoria | Viaja convertido en texto (HTML o JSON) |

Lo que viaja entre las dos mitades **no son objetos**, sino texto con un formato acordado. El protocolo que define esos mensajes es [HTTP](HTTP.md).

## Quién hace qué

El reparto de responsabilidades es la primera decisión de diseño de una web:

| Lado | Responsabilidades | Ejemplo en el catálogo |
|---|---|---|
| **Cliente** (navegador) | Mostrar la interfaz, recoger lo que escribe la persona, dar respuesta inmediata | Pintar la lista, avisar de que el precio está vacío antes de enviar |
| **Servidor** (tu C#) | Guardar los datos, aplicar las reglas de negocio, decidir quién puede hacer qué | Comprobar que el precio es positivo, guardar el producto, rechazar a quien no tiene permiso |

La regla que se deduce: **el servidor es quien manda con los datos y las reglas**. El navegador lo controla quien lo usa, que puede modificar el HTML, desactivar el JavaScript o fabricar peticiones a mano con una herramienta como `curl`. Cualquier comprobación que solo esté en el cliente se puede saltar.

```bash
# Nada impide enviar al servidor lo que la interfaz nunca permitiría
curl -X POST https://localhost:7001/productos -d "Nombre=Teclado&Precio=-50"
```

Si el servidor no valida el precio, el catálogo acaba con un teclado de precio negativo, aunque el formulario tuviera `min="0"`.

## Un servidor, muchos clientes

Tu app de WPF tenía una sola persona usuaria: la que estaba delante de la pantalla. Un servidor web atiende a cientos a la vez, y cada petición puede venir de cualquiera de ellas. Dos consecuencias directas:

- **No puedes guardar el estado de una persona en una variable global.** Un campo `static` con «el carrito actual» lo compartirían todas las personas conectadas. El estado de cada una se guarda en una base de datos, en una *cookie* o en una sesión ([Autenticación y estado web](Autenticacion-y-Estado-Web.md)).
- **El código tiene que aguantar concurrencia.** Dos peticiones pueden ejecutar el mismo método a la vez en hilos distintos. Lo que en escritorio era seguro por tener un solo hilo de interfaz, aquí no lo es.

## La interfaz viaja como HTML

El navegador no entiende XAML. La interfaz llega como [HTML y CSS](HTML-y-CSS.md), y hay dos formas de producirla, que dan lugar a las distintas formas de hacer web con C#:

| Dónde se genera el HTML | Cómo | Ficha |
|---|---|---|
| En el **servidor**, en cada petición | Razor Pages o MVC devuelven la página completa | [Razor Pages y MVC](Razor-Pages-y-MVC.md) |
| En el **cliente**, con JavaScript o WebAssembly | El servidor solo devuelve datos (JSON) | [Web API y REST](Web-API-y-REST.md), [Blazor](Blazor.md) |

En los dos casos se mantiene el reparto anterior: los datos y las reglas viven en el servidor.

---

## Errores frecuentes al venir de escritorio

- **Muchas llamadas pequeñas.** Trasladar el estilo de escritorio (leer propiedades una a una) produce pantallas que hacen quince peticiones para pintarse. Cada viaje cuesta decenas de milisegundos: agrupa en una petición lo que la pantalla necesita.
- **Validar solo en el formulario.** La validación del navegador mejora la experiencia, pero no protege nada. La que cuenta es la del servidor.
- **Guardar datos en memoria del proceso.** Funciona en desarrollo y falla en producción, cuando hay varias copias del servidor o se reinicia.

## Buenas prácticas avanzadas

- **Diseña asumiendo que la red fallará.** En WPF una llamada a un método o funcionaba o lanzaba excepción; en la red hay un tercer estado: no saber qué pasó (enviaste la petición y nunca llegó respuesta). Los diseños que aguantan en producción ponen tiempos límite a toda llamada remota y responden en el servidor a «¿qué pasa si el cliente reintenta?»: que un reintento no cree el pedido dos veces.
- **Trata cada viaje de ida y vuelta como un coste de diseño.** La latencia entre cliente y servidor no se arregla con mejor código, sino con menos viajes. Una petición que trae todo lo que la pantalla necesita gana siempre a diez que traen una parte cada una.
- **Valida dos veces, confía una.** La validación en el cliente existe para avisar al instante; la del servidor es la única real. Duplicarlas no es código repetido: son dos responsabilidades distintas.
- **El «estado global» cambia de casa: de variables a base de datos o caché.** En producción suele haber varias copias del servidor detrás de un balanceador, y dos peticiones de la misma persona pueden caer en máquinas distintas. Lo que deba sobrevivir a la petición vive en una base de datos o una caché compartida, nunca en memoria del proceso.
- **Protege al servidor de sus clientes.** Un servidor atiende a desconocidos: limita el tamaño de las peticiones, el ritmo de llamadas y los valores de entrada, igual que un local pone aforo. En escritorio, el peor cliente era quien usaba el programa; en la web puede ser un script haciendo mil peticiones por segundo.

## Documentación oficial

- [MDN: visión general de HTTP y el modelo cliente-servidor](https://developer.mozilla.org/es/docs/Web/HTTP/Overview) — la explicación de referencia de cómo se reparten el trabajo navegador y servidor, con los mensajes que se intercambian.
- [Microsoft Learn: elegir una interfaz web en ASP.NET Core](https://learn.microsoft.com/aspnet/core/tutorials/choose-web-ui) — compara Razor Pages, MVC, Blazor y API con frontend aparte, es decir, dónde se genera el HTML en cada caso.

## Recursos didácticos

- [How the Web Works (Mozilla)](https://developer.mozilla.org/es/docs/Learn_web_development/Getting_started/Web_standards/How_the_web_works) — explicación ilustrada y sin código de qué pasa entre que escribes una dirección y ves la página.

---

*En resumen: en la web tu programa deja de ser una sola pieza en un ordenador y pasa a ser dos mitades —navegador y servidor— que se hablan por la red; el servidor es quien guarda los datos y pone las reglas.*
