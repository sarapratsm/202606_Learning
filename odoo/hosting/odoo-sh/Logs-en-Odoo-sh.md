# Logs en Odoo.sh

## ¿Qué es?

Los logs son los ficheros de texto donde cada build va anotando lo que hace: la instalación de dependencias, la creación de la base, las actualizaciones y cada petición que atiende el servidor. En Odoo.sh se ven en el navegador, en la pestaña *Logs* de la rama, o desde la consola, en la carpeta `~/logs`.

Fuentes: documentación de Odoo.sh 20.0, páginas [Branches](https://www.odoo.com/documentation/20.0/administration/odoo_sh/getting_started/branches.html), [Settings](https://www.odoo.com/documentation/20.0/administration/odoo_sh/getting_started/settings.html) y [Advanced](https://www.odoo.com/documentation/20.0/administration/odoo_sh/advanced.html), y el código de las ramas `19.0` y `20.0` de `odoo/odoo` para el formato de las líneas, todo consultado el 2026-12-14. Los comandos `grep` y `awk` se han probado con un **log de muestra inventado**, que es el que aparece en los ejemplos; no con un proyecto real.

## ¿Por qué existe?

Cuando algo falla en Odoo, quien lo usa ve una ventana genérica de error y quien desarrolla recibe un «no me deja confirmar el pedido». El log guarda lo que falta: la hora exacta, el mensaje y el *traceback*, con el fichero y la línea que fallaron.

En un servidor propio suele haber un solo fichero. Odoo.sh los separa **por fase**, así que la mitad del diagnóstico consiste en abrir el adecuado.

> Si conoces Docker, `odoo.log` es el equivalente a `docker logs -f` sobre el contenedor de Odoo. Los demás son los logs de la construcción de la imagen y de las migraciones.

## ¿Cuándo y para qué se usa?

- Un build ha salido en rojo y hay que saber por qué.
- Alguien informa de un error que no consigues reproducir en local.
- Una pantalla va lenta y sospechas de una consulta.
- Acabas de desplegar y quieres comprobar que no aparecen errores nuevos.

## Qué fichero mirar

| Fichero | Qué contiene | Ábrelo cuando... |
|---|---|---|
| `odoo.log` | El servidor en marcha: peticiones, acciones planificadas y errores de uso. | Algo falla **usando** Odoo. |
| `install.log` | La creación de la base. En desarrollo incluye los tests. | El build de **desarrollo** está en rojo. |
| `update.log` | Las actualizaciones de módulos. | Falla un despliegue en **producción** o una actualización en staging. |
| `pip.log` | La instalación de dependencias de Python. | Aparece un `ModuleNotFoundError`. |
| `pg_slow_queries.log` | Consultas SQL que tardan más de lo normal. | Algo va **lento**. |
| `neutralize.log` | La neutralización de la copia. Solo en staging. | Dudas de si staging está neutralizada. |
| `odoosh-import-database.log` | La última importación de una base. | Falla *Import Database*. |
| `sh_webshell.log`, `sh_editor.log` | Lo que se ha hecho desde la shell web y el editor. | Quieres saber quién tocó qué. |

La regla rápida: **si falló al construir, `install.log` o `update.log`; si falló al usar, `odoo.log`**.

## La pestaña *Logs*

Muestra el fichero que elijas en tiempo real. Si bajas hasta el final, sigue las líneas nuevas según llegan. La actualización **se detiene sola a los cinco minutos**: si llevas un rato mirando una pantalla quieta, pulsa *play* antes de concluir que no pasa nada.

La forma más eficaz de usarla es provocar el error con el log delante: abre `odoo.log`, repite la acción en otra pestaña y mira qué aparece.

### Quién puede verlos

No todos los roles del proyecto llegan a todos los logs:

| Etapa | Developer | Tester | Admin |
|---|---|---|---|
| Desarrollo | Sí | Sí | Sí |
| Staging | No | Sí | Sí |
| Producción | No | No | Sí |

## Leer una línea

Todas las líneas empiezan igual:

```text
2026-12-14 10:15:44,907 12 ERROR tienda-prod-31415926 odoo.http: Exception during request handling.
└─ fecha y hora (UTC) ┘ │  │     │                    │          └ mensaje
                        │  │     │                    └ logger: qué parte del código habla
                        │  │     └ base de datos
                        │  └ nivel
                        └ proceso
```

Tres detalles que ahorran tiempo:

- **La hora es UTC.** Si te dicen «falló a las 11:15» desde Madrid, en invierno busca las 10:15 y en verano las 09:15.
- **El logger señala el módulo.** `odoo.addons.sale_delivery_note.models.sale_order` es tu código; `odoo.http` es solo quien recogió el error.
- **El nivel indica la gravedad.** `INFO` es el funcionamiento normal, `WARNING` algo sospechoso y `ERROR` una operación que no terminó.

Las líneas de `werkzeug` son las peticiones HTTP, con su ruta y su código de respuesta. Hasta la 19.0 terminan con tres números: las consultas SQL hechas, los segundos gastados en ellas y los segundos del resto. Así, `41 0.038 0.112` son 41 consultas, 38 ms en SQL y 112 ms en Python.

### El *traceback*, de abajo arriba

Tras un `ERROR` suele venir el rastro de llamadas. Este sale de confirmar un pedido:

```text
Traceback (most recent call last):
  File "/home/odoo/src/odoo/odoo/http.py", line 2100, in _serve_db
    return service_model.retrying(serve_func, env=self.env)
  File "/home/odoo/src/user/sale_delivery_note/models/sale_order.py", line 18, in action_confirm
    note = self.partner_id.delivery_note.strip()
AttributeError: 'bool' object has no attribute 'strip'
```

Empieza por la última línea, que dice **qué** pasó. Después sube hasta la primera ruta que contenga `/src/user/`: es la carpeta de tu repositorio, y te dice **dónde**. Lo que está en `/src/odoo/` y `/src/enterprise/` es código de Odoo y casi siempre solo pasaba por ahí.

Aquí, un campo de texto vacío devuelve `False` en Odoo, no una cadena vacía, y `False` no tiene `strip()`. Se arregla con `(self.partner_id.delivery_note or '').strip()`.

## Buscar desde la consola

La pestaña web sirve para seguir el log en directo; para buscar en horas de registro es mejor la [shell](Shell-y-SSH-en-Odoo-sh.md).

Los errores, con las líneas que siguen a cada uno para ver el *traceback*:

```bash
grep -A 30 " ERROR " ~/logs/odoo.log | less
```

Lo que pasó en un minuto concreto, cuando te han dado la hora:

```bash
grep "^2026-12-14 10:15" ~/logs/odoo.log
```

Y un recuento de errores y avisos por logger, para distinguir lo puntual de lo que se repite:

```bash
awk '$4 == "ERROR" || $4 == "WARNING" {print $4, $6}' ~/logs/odoo.log | sort | uniq -c | sort -rn
```

```text
      2 ERROR odoo.http:
      1 WARNING odoo.addons.sale_delivery_note.models.sale_order:
```

### Navegar con `lnav`

`lnav` es un visor de logs que ya viene instalado. Se abre con `lnav ~/logs/odoo.log` y con pocas teclas se le saca partido:

| Tecla o comando | Qué hace |
|---|---|
| `e` / `Shift+e` | Error siguiente / anterior |
| `w` / `Shift+w` | Aviso siguiente / anterior |
| `/texto` | Buscar; `n` salta al resultado siguiente |
| `:filter-in texto` | Mostrar solo las líneas que lo contienen |
| `q` | Salir |

## Escribir en el log desde tu módulo

Lo que tu código no registra no se puede consultar después. El patrón de Odoo es el módulo estándar `logging`:

```python
import logging

from odoo import models

_logger = logging.getLogger(__name__)


class SaleOrder(models.Model):
    _inherit = 'sale.order'

    def action_confirm(self):
        for order in self:
            if not order.delivery_note:
                _logger.warning("Pedido %s sin nota de entrega", order.name)
        return super().action_confirm()
```

Con `__name__`, el logger lleva el nombre de tu módulo y puedes filtrar por él. El valor se pasa como argumento (`%s`, `order.name`) en vez de con una f-string: así el texto solo se compone si el mensaje se va a escribir, y las herramientas pueden agrupar mensajes iguales.

Si registras una excepción que capturas, usa `_logger.exception("...")` dentro del `except`: añade el *traceback*, que con `_logger.error` se pierde.

Ten en cuenta que un `_logger.warning` durante la instalación pone el build en amarillo, y un `_logger.error`, en rojo.

## Errores frecuentes

| Síntoma | Causa |
|---|---|
| El log no avanza en el navegador | Se detuvo a los cinco minutos. Pulsa *play*. |
| No hay nada a la hora que te han dicho | Estás buscando en hora local. El log va en UTC. |
| El build está en rojo y `odoo.log` no dice nada | El fallo fue al construir: mira `install.log` o `update.log`. |
| No ves la pestaña *Logs* de staging o producción | Tu rol no lo permite. |
| El error está en producción, pero no en el log que miras | Estás en otra rama o en otro build: cada uno tiene sus ficheros. |
| El usuario vio un mensaje de error y el log no tiene ningún `ERROR` | Probablemente era un `UserError`, un aviso intencionado y no un fallo. Ver [Errores y avisos](../../backend/notificaciones/Errores-y-Avisos.md). |

## Buenas prácticas avanzadas

- **Busca el primer error, no el último.** En una instalación fallida, el primer `ERROR` suele provocar una cascada de otros. Arreglar el último es perseguir un síntoma.
- **Cruza el log con la pestaña *Monitor*.** Si hay un pico de CPU o peticiones rechazadas (*HTTP rate limited*), anota la hora y busca ese minuto en `odoo.log` y en `pg_slow_queries.log`. Pon *Monitor* en UTC; si no, compararás horas distintas.
- **Guarda el log antes de reconstruir.** Los ficheros pertenecen al build: si pulsas *Rebuild* para «ver si se arregla», puedes quedarte sin la prueba del fallo. Copia antes el fragmento que te interesa.
- **No escribas datos personales ni secretos.** Un `_logger.info("Respuesta: %s", response.text)` olvidado en una integración deja tokens y direcciones en un fichero que leen otras personas y que se incluye en los backups. Registra identificadores (`order.name`, `partner.id`), no contenidos.

## Documentación oficial

- [Odoo.sh: Branches, *Logs* y *Monitor*](https://www.odoo.com/documentation/20.0/administration/odoo_sh/getting_started/branches.html): la lista de ficheros y las métricas con las que cruzarlos.
- [Odoo.sh: Advanced](https://www.odoo.com/documentation/20.0/administration/odoo_sh/advanced.html): la estructura de carpetas del contenedor y cómo depurar con `pdb`.
- [Módulo `logging` de Python](https://docs.python.org/3/howto/logging.html): niveles y buenas costumbres al escribir mensajes.

## Recursos didácticos

- [Documentación de `lnav`](https://docs.lnav.org/en/latest/): todas las teclas y los filtros. Permite incluso consultar el log con SQL.

---

*En resumen: elige el fichero según la fase que falló, busca la hora en UTC y lee el traceback de abajo arriba hasta la primera línea de `/src/user/`: ahí está tu código.*
