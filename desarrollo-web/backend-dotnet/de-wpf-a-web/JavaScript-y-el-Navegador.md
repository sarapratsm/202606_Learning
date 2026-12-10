# JavaScript y el navegador

## ¿Qué es?

JavaScript es el lenguaje de programación que se ejecuta **dentro del navegador**, en el ordenador de quien usa la web. Es el que hace que una página reaccione a clics, valide formularios sin recargar o actualice una parte de la pantalla sin pedir una página nueva al servidor.

## ¿Por qué existe?

En WPF, el código que respondía a un clic (el code-behind o un comando del `ViewModel`) corría en la misma máquina que la interfaz. En la web, la interfaz vive en el navegador de otra persona, y ahí tu C# **no se ejecuta**: el navegador solo sabe ejecutar JavaScript (y WebAssembly, que es lo que aprovecha Blazor). Por eso cualquier interactividad que ocurra sin ir al servidor —abrir un menú, mostrar un error al instante, filtrar una lista mientras se escribe— la hace JavaScript.

> Si vienes de WPF: JavaScript es el «code-behind del cliente». Es el código que se ejecuta junto a la interfaz para reaccionar a lo que hace la persona usuaria, igual que tus manejadores de eventos en escritorio.

## ¿Cuándo y para qué se usa?

Aparece siempre que la página tiene que reaccionar al instante, sin recargarse. En el catálogo de esta colección: filtrar la lista de productos mientras se escribe en un buscador, mostrar «el precio debe ser positivo» antes de enviar el formulario, o añadir un producto al carrito sin recargar la página.

Si la página solo muestra datos y envía formularios, puede no necesitar JavaScript en absoluto: con [Razor Pages](Razor-Pages-y-MVC.md) y formularios HTML ya tienes una web funcional.

---

## La frontera: C# en el servidor, JavaScript en el navegador

Es la idea que ordena todo lo demás:

```text
Servidor (tu C#)        → genera el HTML, guarda datos, aplica las reglas
     │  HTTP
     ▼
Navegador (JavaScript)  → reacciona a clics, valida, actualiza la pantalla
```

El servidor prepara y envía la página. A partir de ahí, lo que cambia en pantalla **sin recargar** lo maneja JavaScript. Y lo que JavaScript necesite del servidor lo pide por [HTTP](HTTP.md), igual que el navegador pide una página.

## El DOM: la página como árbol de objetos

Cuando el navegador recibe el HTML, construye un árbol de objetos que representa la página: el **DOM** (*Document Object Model*). Es el equivalente al árbol visual de WPF, y JavaScript puede leerlo y modificarlo en caliente.

Un buscador que filtra las tarjetas del catálogo mientras se escribe:

```html
<input id="buscador" placeholder="Buscar producto..." />
<div id="listado">
  <article class="tarjeta-producto">Teclado mecánico</article>
  <article class="tarjeta-producto">Ratón inalámbrico</article>
</div>

<script type="module">
  const buscador = document.querySelector("#buscador");
  buscador.addEventListener("input", () => {
    const texto = buscador.value.toLowerCase();
    for (const tarjeta of document.querySelectorAll(".tarjeta-producto")) {
      tarjeta.hidden = !tarjeta.textContent.toLowerCase().includes(texto);
    }
  });
</script>
```

Qué hace: cada vez que cambia el texto del buscador (evento `input`), recorre las tarjetas y oculta las que no contienen ese texto. No hay petición al servidor: todo pasa en el navegador. Las piezas son las de siempre en el DOM: **seleccionar** elementos (`querySelector`), **escuchar** eventos (`addEventListener`) y **modificar** propiedades (`hidden`, `textContent`).

| En WPF | En el navegador |
|---|---|
| `FindName("buscador")` | `document.querySelector("#buscador")` |
| `buscador.TextChanged += ...` | `buscador.addEventListener("input", ...)` |
| `tarjeta.Visibility = Visibility.Collapsed` | `tarjeta.hidden = true` |

## Pedir datos al servidor: `fetch`

Cuando JavaScript necesita datos frescos, hace una petición HTTP en segundo plano a tu API ([Web API y REST](Web-API-y-REST.md)) y actualiza solo la parte de la página que hace falta:

```javascript
async function cargarProductos() {
  const respuesta = await fetch("/api/productos");
  if (!respuesta.ok) {
    throw new Error(`Error ${respuesta.status} al cargar productos`);
  }
  const productos = await respuesta.json();      // [{ id: 1, nombre: "...", precio: 79.9 }, ...]
  document.querySelector("#listado").innerHTML = productos
    .map(p => `<article class="tarjeta-producto">${p.nombre} — ${p.precio} €</article>`)
    .join("");
}
```

Qué hace: pide la lista de productos en JSON, comprueba que la respuesta fue correcta y reconstruye el listado. El `async`/`await` funciona como en C#: la función cede el turno mientras espera a la red y continúa cuando llega la respuesta.

> **Ojo con `innerHTML` y datos que escribe la gente.** Si el nombre de un producto contiene `<script>`, insertarlo con `innerHTML` lo ejecuta. Para texto que viene de usuarios, crea los elementos y asigna `textContent`, o usa un framework que escape por ti. Es el ataque conocido como XSS.

## Si prefieres no salir de C#: Blazor

[Blazor](Blazor.md) permite escribir esa interactividad de cliente en C#, con componentes y *binding* muy parecidos a WPF. Es la opción más cómoda para quien viene de escritorio y no quiere aprender otro lenguaje de golpe. Aun así, conviene saber leer JavaScript: aparece en cualquier proyecto web, aunque sea en una biblioteca de terceros.

---

## Errores frecuentes

- **`Cannot read properties of null`** al arrancar: el script se ejecuta antes de que exista el elemento que busca. Usa `<script type="module">` o `defer`, que esperan a que el HTML esté cargado.
- **La petición funciona en el navegador pero no desde JavaScript**: un error de CORS si la API está en otro dominio o puerto (lo desarrolla [Comunicación entre frontend y backend](Comunicacion-Frontend-Backend.md)).
- **Los cambios no aparecen**: el navegador sirve el `.js` de la caché. Recarga forzada (Ctrl+F5) y `asp-append-version` en la etiqueta `<script>`.

## Buenas prácticas avanzadas

- **JavaScript tiene un solo hilo, como la interfaz de WPF.** Todo el código de la página corre en el mismo hilo que la dibuja: un bucle pesado congela la pantalla igual que un cálculo largo congelaba tu ventana. La diferencia es que aquí `async`/`await` no crea hilos, solo cede el turno mientras se espera. Lo asíncrono no bloquea; lo intensivo en CPU sí, aunque lo envuelvas en `async`.
- **`fetch` no falla cuando el servidor devuelve un error.** Un `404` o un `500` son respuestas válidas para `fetch`: la promesa solo se rechaza si falla la red. El error clásico es procesar como éxito un error del servidor. Comprueba siempre `respuesta.ok` antes de leer el cuerpo.
- **Carga los scripts sin bloquear la página.** Un `<script>` clásico en el `<head>` detiene el dibujado hasta descargarse y ejecutarse. `<script type="module">` (o `defer`) lo descarga en paralelo y lo ejecuta cuando el HTML ya está listo, lo que además evita los errores de elementos que aún no existen.
- **No metas en JavaScript nada que deba ser secreto o fiable.** Todo el código y los datos del navegador los puede leer y modificar quien usa la página. Claves de API, reglas de precios o comprobaciones de permisos van siempre en el servidor.

## Documentación oficial

- [MDN: JavaScript](https://developer.mozilla.org/es/docs/Web/JavaScript) — la referencia del lenguaje y la [guía de JavaScript](https://developer.mozilla.org/es/docs/Web/JavaScript/Guide), escrita para quien ya programa en otro lenguaje.
- [MDN: introducción al DOM](https://developer.mozilla.org/es/docs/Web/API/Document_Object_Model/Introduction) y [Fetch API](https://developer.mozilla.org/es/docs/Web/API/Fetch_API) — las dos API del navegador que más se usan desde una web hecha con ASP.NET Core.

## Recursos didácticos

- [javascript.info](https://es.javascript.info/) — tutorial moderno y muy completo, en español, que separa el lenguaje de las API del navegador. La parte 1 es la que necesita alguien que viene de C#.
- [Eventos del DOM](../../frontend/eventos-del-dom/README.md) — la colección de este repositorio sobre la jerarquía de eventos del navegador, para cuando el `addEventListener` se complica.

---

*En resumen: JavaScript es el lenguaje del navegador y el responsable de la interactividad en el cliente; tu C# se queda en el servidor, y si no quieres salir de C# para el cliente, Blazor es tu puente.*
