# El método create

## ¿Qué es?

`create` es el método del ORM de Odoo que **inserta registros nuevos** en la base de datos. Recibe los
valores de los campos en un diccionario (o en una lista de diccionarios) y devuelve un *recordset* con
los registros creados.

## ¿Por qué existe?

Escribir un `INSERT` a mano obliga a acordarse de todo lo que rodea a una fila: rellenar los valores por
defecto, comprobar permisos, calcular los campos derivados, crear las filas hijas de las relaciones,
validar las restricciones. `create` concentra todo eso en un único punto de entrada, de modo que **cada
vez que se crea un registro —desde la interfaz, una importación, la API externa o tu propio código— pasa
por la misma tubería**.

> Si vienes de Django, `create` es parecido a `Model.objects.create(...)` y a `bulk_create(...)` a la vez:
> la misma llamada sirve para uno o para muchos registros.

## ¿Cuándo y para qué se usa?

Siempre que el código necesita dar de alta algo: un pedido cuando se confirma un presupuesto, una tarea de
seguimiento tras cerrar una incidencia, un contacto nuevo desde un formulario web. Los ejemplos de esta guía
usan un modelo `shop.order` (pedido de una tienda online) con líneas `shop.order.line`. Se asume que ya
conoces los [recordsets](Recordsets.md).

## Uso básico: uno o varios registros

Un diccionario crea un registro; una lista de diccionarios crea varios con **un solo `INSERT`** (por lotes si
son muchísimos):

```python
# Un registro
order = self.env["shop.order"].create({
    "partner_id": partner.id,
    "note": "Entrega por la tarde",
})

# Varios registros en una sola llamada
orders = self.env["shop.order"].create([
    {"partner_id": partner_a.id},
    {"partner_id": partner_b.id},
])
```

En ambos casos devuelve un recordset: `order` tiene un registro, `orders` tiene dos, y puedes leer
`order.id`, `order.name` o lo que necesites sin volver a buscarlo. Una lista vacía devuelve un recordset
vacío, sin error.

> **Crear en bucle es el error de rendimiento más común.** Llamar a `create` dentro de un `for` ejecuta un
> `INSERT` y una pasada completa de la tubería por iteración. Construye la lista de diccionarios y llama a
> `create` **una vez**.

```python
# Mal: N llamadas
for line in lines_data:
    self.env["shop.order.line"].create(line)

# Bien: una llamada
self.env["shop.order.line"].create(lines_data)
```

## Qué valores se aceptan según el tipo de campo

Para campos simples (`Char`, `Integer`, `Boolean`, `Date`, `Selection`...) se pasa el valor directamente.
Para los relacionales hay una forma por tipo:

| Campo | Qué se pasa |
|---|---|
| `Many2one` | El `id` (un entero), nunca el recordset: `"partner_id": partner.id` |
| `One2many` / `Many2many` | Una lista de **comandos** (ver abajo) |

Los comandos viven en `odoo.fields.Command` y describen qué hacer con la relación:

| Comando | Efecto |
|---|---|
| `Command.create(vals)` | Crea un registro nuevo y lo enlaza |
| `Command.link(id)` | Enlaza uno existente |
| `Command.set([ids])` | Sustituye el conjunto entero por esos ids |
| `Command.update(id, vals)`, `delete(id)`, `unlink(id)`, `clear()` | Solo tienen sentido al editar con `write`, no al crear |

Es habitual crear la cabecera y sus líneas **en la misma llamada**:

```python
from odoo.fields import Command

order = self.env["shop.order"].create({
    "partner_id": partner.id,
    "tag_ids": [Command.set([tag_a.id, tag_b.id])],   # Many2many: etiquetas existentes
    "line_ids": [                                      # One2many: líneas nuevas
        Command.create({"product_id": book.id, "qty": 2}),
        Command.create({"product_id": pen.id, "qty": 10}),
    ],
})
```

Esto crea el pedido, dos líneas con `order_id` apuntando a él y las dos relaciones de etiquetas. Verás en
código antiguo la forma de tuplas, `(0, 0, vals)` en vez de `Command.create(vals)`: es equivalente, pero
los comandos con nombre se leen mejor.

## Qué hace Odoo por ti al crear

Antes y después del `INSERT`, `create` hace por su cuenta (en este orden aproximado):

1. **Comprueba permisos:** que el usuario puede crear en el modelo y escribir en cada campo que le pasas
   (`AccessError` si no).
2. **Rechaza campos inexistentes:** un nombre de campo mal escrito lanza
   `ValueError: Invalid field 'qtty' in 'shop.order.line'`.
3. **Completa los valores por defecto** de los campos que no pasaste (ver siguiente sección).
4. **Descarta los campos de auditoría:** `id`, `create_uid`, `create_date`, `write_uid` y `write_date` se
   ignoran aunque los pases; Odoo pone los suyos.
5. **Inserta la fila** y deja los valores en la caché.
6. **Ejecuta los `inverse`** de los campos calculados editables que pasaste y marca para recalcular los
   campos calculados almacenados que dependen de lo nuevo.
7. **Valida las restricciones** (`@api.constrains`, `required`, SQL) sobre los campos almacenados.

Dos consecuencias prácticas: no hace falta calcular a mano un campo `compute` almacenado después de crear
(ya está calculado al recibir el recordset), y **si una restricción falla, no queda nada creado** porque la
excepción deshace la transacción.

## Valores por defecto y contexto

Lo que no pasas, lo rellena `default_get`: el `default=` del campo y, con prioridad sobre él, cualquier clave
`default_<campo>` del contexto. **Lo que pasas explícitamente siempre gana** a ambos.

```python
Order = self.env["shop.order"]

Order.create({"partner_id": partner.id})                    # state = default del campo
Order.with_context(default_state="draft").create({...})     # el contexto cambia el defecto
Order.with_context(default_state="draft").create({"state": "sent"})  # gana "sent"
```

Esto explica un fallo clásico: un `default_*` que llegó en el contexto desde una acción de ventana y se
cuela al crear registros de **otro** modelo que casualmente tiene un campo con el mismo nombre.

## Sobrescribir create

Sobrescribir `create` en tu módulo es la manera estándar de engancharse al alta de un modelo: asignar un
valor derivado, rechazar un caso, disparar un efecto. El método se declara siempre con
`@api.model_create_multi` y recibe **una lista**, aunque el llamador pasara un diccionario:

```python
from odoo import api, models


class ShopOrder(models.Model):
    _inherit = "shop.order"

    @api.model_create_multi
    def create(self, vals_list):
        # 1. Antes: tocar los valores
        for vals in vals_list:
            if not vals.get("reference"):
                vals["reference"] = self.env["ir.sequence"].next_by_code("shop.order")

        # 2. Crear (siempre super, siempre con la lista)
        orders = super().create(vals_list)

        # 3. Después: efectos que necesitan el registro ya creado
        orders._notify_warehouse()

        # 4. Devolver el recordset
        return orders
```

Qué hay que respetar:

- **Decorador y lista.** Sin `@api.model_create_multi`, o iterando como si `vals_list` fuera un diccionario,
  se rompen las creaciones por lotes (`create([...])`).
- **Llamar siempre a `super()`** y **devolver su resultado**. Olvidar el `return` hace que quien llamó reciba
  `None`.
- **Antes de `super()` modificas valores; después, registros.** Lo que necesita un `id`, el `name` calculado
  o las líneas ya creadas, solo existe tras `super()`.
- Si solo quieres reaccionar a un cambio de campo, mejor un campo `compute` o un `@api.constrains` que otro
  `create`: sobrescribir `create` afecta a **todas** las vías de alta, incluidas las importaciones.

## Otras formas de llegar a create

- **`name_create(name)`**: crea un registro dándole solo el nombre (lo que hace el «Crear "X"» de un campo
  `Many2one` en la interfaz). Internamente llama a `create({_rec_name: name})`, así que respeta defaults y tu
  override.
- **`copy()`** duplica un registro y termina también en `create`.
- **Herencia por delegación (`_inherits`)**: si el modelo delega en otro, `create` crea (o actualiza) también
  la fila del modelo padre. Ver `res.users` y su `res.partner`.
- **Desde fuera de Python**: la API externa expone `create` con los mismos argumentos (ver
  [API externa de Odoo](../integracion-con-sistemas-externos/API-Externa-de-Odoo.md)).

## Chatter y seguimiento: silenciarlo en cargas masivas

Los modelos que heredan de `mail.thread` añaden trabajo a `create`: mensaje «Registro creado» en el chatter,
suscripción del usuario como seguidor y seguimiento de campos. En cargas grandes suele sobrar, y se apaga
por contexto:

```python
Order.with_context(
    mail_create_nolog=True,        # sin el mensaje "creado"
    mail_create_nosubscribe=True,  # no suscribe al usuario como seguidor
    mail_notrack=True,             # sin rastreo de campos
).create(vals_list)
```

`tracking_disable=True` desactiva todo lo anterior de golpe. Más contexto en
[Chatter, mensajes y seguidores](../notificaciones/Chatter-y-Seguidores.md).

## Errores frecuentes

| Síntoma | Causa habitual |
|---|---|
| `ValueError: Invalid field 'x' in 'modelo'` | Nombre mal escrito, o campo de otro modelo o de otra versión de Odoo |
| `AccessError` al crear | El usuario (o el usuario de integración) no tiene permiso de creación en el modelo, o escritura en algún campo que pasaste |
| El registro creado tiene un valor que no pasaste | Un `default_*` del contexto o el `default=` del campo |
| `create_uid` o `create_date` no son los que enviaste | Son campos de auditoría: Odoo los descarta a propósito |
| Tras sobrescribir, `create` devuelve `None` | Falta el `return` |
| Muy lento al importar miles de filas | `create` dentro de un bucle, o chatter y seguimiento sin silenciar |

## Buenas prácticas avanzadas

- **Crea por lotes, también en tu override.** Si en `create` necesitas consultar algo por cada diccionario,
  agrupa esas consultas fuera del bucle (por ejemplo, un `search` de todos los `partner_id` de la lista) en vez
  de hacer una consulta por registro: un override con una consulta por fila anula la ventaja del `INSERT`
  múltiple.
- **No metas lógica de negocio en el override si basta un `compute` o un `constrains`.** Un override de
  `create` se ejecuta en importaciones, API y sincronizaciones: efectos como enviar un correo o llamar a un
  servicio externo ahí disparan acciones en cargas que nadie esperaba. Si son inevitables, que respeten una
  clave de contexto para poder saltárselos.
- **`create` no es `write`.** Los `inverse` y los comandos (`Command.update`, `delete`...) se comportan distinto
  al crear que al editar. No copies un diccionario de `write` a `create` sin comprobarlo.
- **`id` y campos de auditoría no se fuerzan.** Si necesitas fijar un identificador conocido para poder
  referirte al registro después, no lo pases como `id`: crea un ID externo (XML ID) en `ir.model.data`, como
  explica [Referencias por ID externo](Referencias-por-ID-Externo.md).
- **Un override que traga errores crea datos a medias.** Si capturas una excepción *dentro* de `create` y
  sigues, los registros ya insertados se quedan. Deja que la excepción suba y se deshaga la transacción, o usa
  un `savepoint` explícito.

## Documentación oficial

- [ORM API — Odoo](https://www.odoo.com/documentation/19.0/developer/reference/backend/orm.html) — la
  referencia de `create`, `write`, los comandos de relaciones y los decoradores; empieza por «CRUD».
- [Repositorio de Odoo (`odoo/orm/models.py`)](https://github.com/odoo/odoo) — el método `create` y
  `_prepare_create_values` se leen en pocos minutos y responden casi cualquier duda de orden de ejecución.

## Recursos didácticos

- Prueba cada llamada en la **shell de Odoo** (`odoo-bin shell -d <base>`): `env["res.partner"].create({"name":
  "Prueba"})` devuelve el recordset al instante y permite ver defaults y errores sin tocar código.

---

*En resumen: `create` recibe uno o varios diccionarios, pasa por permisos, defaults, cálculos y restricciones,
y devuelve un recordset; llámalo una vez con una lista, y si lo sobrescribes, recibe una lista, llama a `super()`
y devuelve su resultado.*
