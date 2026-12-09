# Spread y propiedades abreviadas

## ¿Qué es?

Son dos atajos de sintaxis de JavaScript para construir objetos. La **sintaxis de propagación** (*spread syntax*), `...objeto`, copia todas las propiedades de un objeto dentro de otro que estás creando. Las **propiedades abreviadas** (*shorthand properties*), `{ nombre }`, permiten escribir una propiedad una sola vez cuando la variable y la propiedad se llaman igual.

## ¿Por qué existe?

Construir un objeto a partir de otro es de las operaciones más habituales en JavaScript: añadir un campo a un producto, aplicar unos ajustes del usuario sobre los valores por defecto, devolver una versión modificada de un dato sin tocar el original. Sin estos atajos, había que copiar propiedad a propiedad:

```js
const producto = { id: 17, nombre: "Taza", precio: 8.5 };

const productoConStock = {
    id: producto.id,
    nombre: producto.nombre,
    precio: producto.precio,
    stock: stock
};
```

Cuatro líneas de copia mecánica, y si mañana `producto` tiene un campo nuevo, este código lo pierde en silencio. Antes de 2018 la alternativa era `Object.assign({}, producto, { stock: stock })`, que funciona pero se lee peor. Con los dos atajos:

```js
const productoConStock = { ...producto, stock };
```

Una línea, y copia cualquier propiedad que `producto` tenga ahora o en el futuro.

> Si vienes de C#, `{ ...producto, stock }` hace un papel parecido a la expresión `with` de los `record` (`producto with { Stock = stock }`): un objeto nuevo igual al anterior, con algún campo añadido o cambiado.

## ¿Cuándo y para qué se usa?

Aparecen en casi cualquier código JavaScript moderno, sobre todo en estos casos:

- **Añadir datos a un objeto que devuelve otra función**: una función calcula la posición `{ x, y }` y tú le añades el tamaño.
- **Valores por defecto con ajustes encima**: la configuración de una tienda online con las opciones que ha elegido cada cliente.
- **Actualizar sin modificar el original** (*inmutabilidad*): en React, Redux y similares, el estado no se cambia directamente, sino que se crea una copia con el cambio.
- **Devolver varios valores desde una función**: `return { total, impuestos };` en lugar de `return { total: total, impuestos: impuestos };`.

---

## Propiedades abreviadas: `{ nombre }`

Empezamos por la más sencilla. Cuando una propiedad tiene el mismo nombre que la variable que guarda su valor, basta con escribirla una vez:

```js
const nombre = "Taza";
const precio = 8.5;

const producto = { nombre, precio };
// Es exactamente lo mismo que:
const producto2 = { nombre: nombre, precio: precio };

console.log(producto);   // { nombre: 'Taza', precio: 8.5 }
```

El nombre de la variable pasa a ser el nombre de la propiedad. Se pueden mezclar en el mismo objeto con propiedades normales:

```js
const producto = { nombre, precio, moneda: "EUR" };
```

Es especialmente cómodo al devolver resultados desde una función:

```js
function calcularTotal(lineas) {
    const subtotal = lineas.reduce((suma, linea) => suma + linea.precio * linea.cantidad, 0);
    const impuestos = subtotal * 0.21;
    return { subtotal, impuestos, total: subtotal + impuestos };
}
```

El mismo atajo existe para los métodos: `{ calcular() { ... } }` en lugar de `{ calcular: function () { ... } }`.

## Spread en objetos: copiar y añadir

`...objeto` dentro de unas llaves significa **"copia aquí todas las propiedades de este objeto"**. Después puedes añadir las que quieras:

```js
const producto = { id: 17, nombre: "Taza", precio: 8.5 };

const productoEnCarrito = { ...producto, cantidad: 2 };

console.log(productoEnCarrito);  // { id: 17, nombre: 'Taza', precio: 8.5, cantidad: 2 }
console.log(producto);           // { id: 17, nombre: 'Taza', precio: 8.5 }  ← no ha cambiado
```

Fíjate en que `producto` sigue igual: el spread crea un objeto **nuevo**.

Lo que va detrás de los tres puntos puede ser cualquier expresión que dé un objeto, también la llamada a una función. Combinado con las propiedades abreviadas, esto resuelve el caso típico de "añadir un dato a lo que devuelve otra función":

```js
function posicionAleatoria(ancho, alto) {
    return { x: Math.random() * ancho, y: Math.random() * alto };
}

const tamano = 12;
const marcador = { ...posicionAleatoria(800, 600), tamano };
// { x: 431.7, y: 102.4, tamano: 12 }
```

### Tres formas de hacer lo mismo

Las tres formas siguientes acaban con un objeto igual. La diferencia está en cómo se leen y en qué pasa por el camino:

```js
// 1. Propiedad a propiedad
const pos = posicionAleatoria(800, 600);
const marcador1 = { x: pos.x, y: pos.y, tamano };

// 2. Spread
const marcador2 = { ...posicionAleatoria(800, 600), tamano };

// 3. Añadir la propiedad después
const marcador3 = posicionAleatoria(800, 600);
marcador3.tamano = tamano;
```

| Forma | Ventajas | Inconvenientes |
|---|---|---|
| Propiedad a propiedad | Muy explícita: se ve qué campos tiene el objeto | Larga; si el origen gana un campo, se pierde |
| Spread | Corta; el objeto nace completo; copia también los campos futuros | No se ve de un vistazo qué campos hay |
| Añadir después | Simple; no crea un objeto extra | Modifica el objeto; pasa un momento "a medias" |

La tercera forma funciona aunque `marcador3` sea `const`: `const` impide *reasignar* la variable, no cambiar el contenido del objeto. El problema llega cuando el objeto que modificas lo comparte otra parte del programa, que verá el cambio sin esperarlo.

## Orden y sobrescritura: gana el último

Un objeto no puede tener dos propiedades con el mismo nombre. Si el spread y una propiedad escrita a mano coinciden, **se queda el valor que aparece más tarde**:

```js
const producto = { id: 17, nombre: "Taza", precio: 8.5 };

const rebajado = { ...producto, precio: 6 };
// { id: 17, nombre: 'Taza', precio: 6 }

const sinEfecto = { precio: 6, ...producto };
// { precio: 8.5, id: 17, nombre: 'Taza' }  ← el spread ha pisado el 6
```

Esta regla es la base del patrón **valores por defecto + ajustes**:

```js
const opcionesPorDefecto = { moneda: "EUR", idioma: "es", envioGratisDesde: 50 };
const opcionesCliente = { idioma: "ca" };

const opciones = { ...opcionesPorDefecto, ...opcionesCliente };
// { moneda: 'EUR', idioma: 'ca', envioGratisDesde: 50 }
```

Primero los valores por defecto, después lo que debe ganar.

Dos comportamientos útiles más:

- **Hacer spread de `null` o `undefined` en un objeto no da error**: simplemente no añade nada. Eso permite añadir propiedades solo si se cumple una condición:

  ```js
  const pedido = { id: 4711, ...(esUrgente && { prioridad: "alta" }) };
  // Si esUrgente es false → { id: 4711 }
  // Si esUrgente es true  → { id: 4711, prioridad: 'alta' }
  ```

- **Un `undefined` explícito sí sobrescribe**: `{ ...opcionesPorDefecto, ...{ idioma: undefined } }` deja `idioma: undefined`, no `"es"`. Lo vemos en las buenas prácticas.

## La trampa: es una copia superficial

El spread copia las propiedades **de primer nivel**. Si una propiedad contiene otro objeto (o un array), lo que se copia es la **referencia** a ese objeto, no el objeto en sí. Las dos copias comparten el mismo objeto interior:

```js
const producto = { id: 17, nombre: "Taza", medidas: { alto: 10, ancho: 8 } };
const copia = { ...producto };

copia.nombre = "Taza grande";     // solo cambia la copia
copia.medidas.alto = 15;          // ¡cambia también el original!

console.log(producto.nombre);       // 'Taza'
console.log(producto.medidas.alto); // 15
```

A esto se le llama **copia superficial** (*shallow copy*), frente a la **copia profunda** (*deep copy*), que duplica también los objetos interiores.

Si necesitas cambiar algo anidado, haz spread también en ese nivel:

```js
const copia = { ...producto, medidas: { ...producto.medidas, alto: 15 } };
```

Y si necesitas una copia profunda completa, JavaScript tiene `structuredClone(producto)`, disponible en los navegadores modernos y en Node.js 17+.

## Spread en arrays, y su contrario: rest

Los tres puntos también funcionan con arrays, con la misma idea de "despliega aquí el contenido":

```js
const categorias = ["tazas", "platos"];
const todas = [...categorias, "vasos"];   // ['tazas', 'platos', 'vasos']

Math.max(...[3, 9, 4]);                   // 9 → como Math.max(3, 9, 4)
```

Con una diferencia importante respecto a los objetos: en un array solo se puede hacer spread de algo **iterable** (arrays, cadenas, `Set`, `Map`...). Un objeto normal no lo es:

```js
const producto = { id: 17 };
[...producto];   // TypeError: producto is not iterable
```

Los mismos tres puntos en el lado izquierdo de una asignación hacen lo contrario: **recogen** lo que sobra en lugar de desplegarlo. Se llama *rest*:

```js
const { id, ...resto } = { id: 17, nombre: "Taza", precio: 8.5 };
// id → 17
// resto → { nombre: 'Taza', precio: 8.5 }
```

Es la forma habitual de "quitar" una propiedad sin modificar el objeto original.

## Buenas prácticas avanzadas

- **Nunca hagas spread de datos externos después de tus campos protegidos.** `{ id, rol: "cliente", ...datosDelFormulario }` permite que quien envía el formulario añada `rol: "admin"` y pise el tuyo, porque gana el último. Es la versión JavaScript de la vulnerabilidad de *mass assignment*. Pon los campos que no deben poder cambiarse **al final**, o mejor, copia solo los campos permitidos de forma explícita: `{ nombre: datos.nombre, email: datos.email }`.
- **`undefined` no es "no tocar".** `{ ...opcionesPorDefecto, ...opcionesCliente }` sobrescribe con `undefined` cualquier opción que el cliente tenga presente pero vacía, por ejemplo un campo de formulario sin rellenar. Si quieres que "vacío" signifique "usa el valor por defecto", filtra antes las propiedades `undefined`, o usa `??` campo a campo.
- **El spread devuelve objetos planos: pierde la clase y lo que no sea propio y enumerable.** `{ ...instanciaDeClase }` copia sus campos pero no sus métodos (viven en el prototipo), e `instanceof` deja de cumplirse. `{ ...new Date() }` y `{ ...new Map() }` dan `{}`. Los *getters* se ejecutan una vez y se copian como valores fijos. Para clonar una instancia sin perder su clase, dale un método propio o usa `structuredClone` cuando aplique.
- **No hagas spread del acumulador dentro de un bucle.** `lista.reduce((acc, p) => ({ ...acc, [p.id]: p }), {})` copia el acumulador entero en cada vuelta: con 10 000 elementos son unos 50 millones de copias de propiedades (coste cuadrático). Dentro de una función que ya crea su propio objeto, modificarlo directamente (`acc[p.id] = p; return acc;`) es seguro y lineal.
- **Spread define, `Object.assign` asigna.** `Object.assign(destino, origen)` llama a los *setters* que tenga `destino`; el spread siempre crea propiedades nuevas en un objeto nuevo y no ejecuta ninguno. Si un objeto valida sus datos en un *setter*, el spread se la salta.

## Documentación oficial

- [MDN · Spread syntax](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax): la referencia completa, con las diferencias entre objetos, arrays y llamadas a funciones. Su apartado sobre `Object.assign` explica el detalle de los *setters*.
- [MDN · Object initializer](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Object_initializer): toda la sintaxis de los literales de objeto, incluidas las propiedades abreviadas, los métodos abreviados y los nombres de propiedad calculados (`[clave]: valor`).
- [Propuesta TC39 de Object Rest/Spread](https://tc39.es/proposal-object-rest-spread/): la propuesta que llevó el spread de objetos al estándar en ES2018. Útil para entender por qué *define* propiedades en lugar de *asignarlas*.

## Recursos didácticos

- [javascript.info · Object references and copying](https://javascript.info/object-copy): explica con dibujos por qué una copia superficial comparte los objetos interiores. Es la mejor forma de fijar la sección de la trampa.
- [javascript.info · Rest parameters and spread syntax](https://javascript.info/rest-parameters-spread): el spread visto desde las funciones y los arrays, con ejercicios cortos.
- [MDN · structuredClone()](https://developer.mozilla.org/en-US/docs/Web/API/Window/structuredClone): qué tipos sabe clonar en profundidad y cuáles no (funciones, nodos del DOM).

---

*En resumen: `{ ...origen, extra }` crea un objeto nuevo con todo lo de `origen` y algo más; `{ nombre }` es `{ nombre: nombre }`; gana siempre la última propiedad, y la copia es solo de primer nivel.*
