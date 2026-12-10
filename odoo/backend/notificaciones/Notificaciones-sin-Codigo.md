# Notificaciones sin código: acciones automatizadas

## ¿Qué es?

Es la forma de configurar avisos desde la propia interfaz de Odoo, sin escribir un módulo: una **acción automatizada** (`base.automation`) define *cuándo* (al crear un registro, al cambiar un campo, X días después de una fecha) y una o varias **acciones de servidor** (`ir.actions.server`) definen *qué* (publicar un mensaje, enviar una plantilla, crear una actividad, añadir seguidores, llamar a un *webhook*).

## ¿Por qué existe?

Porque la mayoría de reglas de aviso las decide el negocio y cambian a menudo: «cuando un pedido pase a enviado, manda el correo de seguimiento», «si un pedido lleva tres días confirmado sin enviar, crea una actividad al comercial». Si cada regla exigiera un desarrollo, un despliegue y una actualización de módulo, cambiar un plazo de tres a cinco días costaría una semana.

Las acciones automatizadas ponen esas reglas en manos de quien administra Odoo, usando los mismos mecanismos que el resto de la colección: las plantillas, el chatter, las actividades y los seguidores.

> Si conoces Zapier, Power Automate o las reglas de un gestor de incidencias, es lo mismo dentro del ERP: disparador + condiciones + acciones, sobre los datos de Odoo.

## ¿Cuándo y para qué se usa?

- **Reglas de negocio configurables**: avisos que el equipo quiere ajustar sin pasar por desarrollo.
- **Prototipos**: probar una regla antes de decidir si merece código.
- **Integraciones sencillas**: avisar a otro sistema con un *webhook* cuando algo cambia.

Y cuándo **no**: cuando la lógica tiene ramas complejas, necesita tests o mueve dinero. Una regla que nadie sabe que existe y que se rompe en silencio al cambiar un campo es peor que diez líneas de Python revisadas. Más abajo está el criterio.

---

## Dónde se configura

Las acciones automatizadas están en **Ajustes → Técnico → Automatización → Reglas de automatización** (con el [modo desarrollador](../../entorno/fundamentos/Modo-Desarrollador.md) activado), y requieren el módulo `base_automation`, que en muchas instalaciones ya está instalado como dependencia. Cada regla tiene tres partes:

| Parte | Qué decide | Ejemplo |
|---|---|---|
| **Modelo** | Sobre qué registros actúa | Pedido (`shop.order`) |
| **Disparador** | Cuándo se evalúa | El estado cambia a «Enviado» |
| **Acciones** | Qué hace | Enviar la plantilla de seguimiento al cliente |

Además se puede añadir un **dominio** (las condiciones que debe cumplir el registro antes y después del cambio), escrito con el editor visual de [dominios](../busqueda-y-filtros/Dominios.md).

## Los disparadores

Los más usados para notificar:

| Disparador | Cuándo se ejecuta | Útil para |
|---|---|---|
| Al cambiar el estado / la etapa | Un campo de selección o etapa pasa a un valor concreto | «Pedido enviado» → correo al cliente |
| Al crear | Se crea un registro que cumple el dominio | «Pedido nuevo» → nota y seguidor |
| Al crear o actualizar | Cualquier escritura que haga cumplir el dominio | Cambios en campos concretos |
| Basado en fecha / tiempo | X minutos, horas o días antes o después de un campo fecha | «3 días sin enviar» → actividad |
| Al recibir un *webhook* | Una llamada HTTP externa a la URL que genera la regla | Otro sistema avisa a Odoo |

Los disparadores basados en tiempo no se evalúan en el momento: los revisa periódicamente un cron. Por eso una regla de «3 días después» puede ejecutarse con algo de retraso respecto a la hora exacta.

## Las acciones que notifican

Cada regla ejecuta una o varias acciones de servidor. Estos son los tipos relacionados con avisar, y a qué mecanismo de la colección corresponde cada uno:

| Tipo de acción | Qué hace | Equivale a |
|---|---|---|
| **Enviar correo / publicar mensaje** | Usa una plantilla y la envía como correo o la publica en el chatter como mensaje o nota | [Plantillas de correo](Plantillas-de-Correo.md) y [`message_post`](Chatter-y-Seguidores.md) |
| **Crear actividad** | Programa una actividad de un tipo, con resumen, plazo y responsable | [`activity_schedule`](Actividades.md) |
| **Añadir / quitar seguidores** | Suscribe contactos al registro, para que reciban sus mensajes | Seguidores del [chatter](Chatter-y-Seguidores.md) |
| **Enviar notificación por *webhook*** | Hace un `POST` con los campos elegidos del registro a una URL externa | Una llamada saliente sin código |
| **Ejecutar código** | Ejecuta un fragmento de Python sobre los registros | Cualquiera de los anteriores, sin límites (ni red de seguridad) |

## Ejemplo guiado: el seguimiento de un pedido

Dos reglas que cubren el ciclo de SO0042 sin una línea de Python en un módulo.

**Regla 1: correo al cliente al enviar el pedido.**

- Modelo: Pedido.
- Disparador: el estado cambia a «Enviado».
- Acción: *Enviar correo*, con la plantilla «Pedido enviado» (la misma `mail.template` de [Plantillas de correo](Plantillas-de-Correo.md)), publicada como mensaje en el chatter.

Resultado: cuando Jordi marca SO0042 como enviado, Marina recibe el correo con la referencia de seguimiento, y en el chatter queda constancia de que se envió. Si la plantilla cambia de texto, la regla no se toca.

**Regla 2: actividad si un pedido confirmado no sale en tres días.**

- Modelo: Pedido.
- Disparador: basado en tiempo, **3 días después** de la fecha de confirmación.
- Dominio: el estado sigue siendo «Confirmado».
- Acción: *Crear actividad* de tipo «Por hacer», resumen «Revisar el envío pendiente», plazo de 1 día, asignada al comercial del pedido.

Resultado: si el pedido sigue sin enviar al tercer día, Jordi tiene una actividad pendiente en su lista. Si se envió antes, el dominio deja de cumplirse y no pasa nada.

> El dominio de la regla 2 es lo que la hace correcta. Sin él, la actividad se crearía a los tres días de cualquier pedido confirmado, también de los ya enviados. Revisar el dominio es la primera comprobación de cualquier regla basada en tiempo.

## *Webhooks*: avisar a otro sistema

La acción de *webhook* envía un `POST` con un JSON que contiene los campos elegidos del registro. Por ejemplo, para avisar al sistema del transportista cuando un pedido pasa a «Confirmado»:

```json
{
  "_action": "Send Webhook Notification(#42)",
  "_id": 42,
  "_model": "shop.order",
  "name": "SO0042",
  "carrier_tracking_ref": false,
  "amount_total": 129.9
}
```

Qué hace: en cada disparo, Odoo hace la petición a la URL configurada con esos datos. No hay reintentos sofisticados ni cola de pendientes: si el otro sistema está caído, el aviso se pierde y el error queda en el registro del servidor. Para integraciones que no pueden perder mensajes, el camino es el de [Integración con sistemas externos](../integracion-con-sistemas-externos/README.md).

## Configuración o código: el criterio

| Situación | Mejor con regla automatizada | Mejor con código |
|---|---|---|
| Quién la cambia | El equipo de negocio, a menudo | Desarrollo, rara vez |
| Lógica | Disparador + condición + 1-3 acciones | Ramas, cálculos, varios modelos |
| Si falla | Se nota enseguida y no es grave | Tiene que estar cubierto por tests |
| Dinero o stock | No | Sí |
| Necesita versionarse y revisarse | No | Sí |

Una regla que empezó siendo configuración y ha acumulado código Python dentro de una acción de tipo *Ejecutar código* es la señal de que toca pasarla a un módulo.

---

## Buenas prácticas avanzadas

- **Exporta las reglas que importan a un módulo de datos.** Una regla creada a mano vive solo en esa base de datos: no está en git, no pasa por revisión y desaparece si se reinstala. Cuando una regla se vuelve crítica, declárala en XML dentro de un módulo (`base.automation` e `ir.actions.server` son registros normales), con un [ID externo](../../entorno/configuracion-parametros/Referencias-por-ID-Externo.md) estable.
- **Vigila los disparos en cascada.** Una regla que escribe en el registro puede disparar otra regla «al actualizar», que escribe a su vez... Odoo evita los bucles infinitos sobre el mismo registro y regla, pero no las cadenas largas entre reglas distintas. Documenta qué campos escribe cada regla y evita que una regla de notificación modifique datos.
- **Prueba las reglas basadas en tiempo en una copia, adelantando las fechas.** Esperar tres días para ver si funciona no es una estrategia. En una base de pruebas, cambia la fecha de confirmación de un pedido a hace cuatro días y ejecuta a mano el cron de reglas: verás en minutos si el dominio es el correcto.
- **Prefiere plantillas a texto escrito en la regla.** Una acción que envía una `mail.template` se traduce, se previsualiza y se edita en un solo sitio. Un texto pegado dentro de una acción de código no se traduce y nadie lo encuentra cuando hay que cambiarlo.
- **No pongas lógica de seguridad en una regla.** Si algo debe impedirse, no se resuelve avisando después: va en el código del modelo con una [excepción](Errores-y-Avisos.md). Una regla se puede desactivar con un clic, y con ella la «protección».

## Documentación oficial

- [Odoo: acciones automatizadas](https://www.odoo.com/documentation/18.0/applications/studio/automated_actions.html) — los disparadores y tipos de acción tal como se ven en la interfaz, con capturas. Empieza por la lista de disparadores.
- [Odoo Developer Documentation — Actions](https://www.odoo.com/documentation/18.0/developer/reference/backend/actions.html) — la referencia de `ir.actions.server` y sus tipos, para declarar las reglas en un módulo.

## Recursos didácticos

- [Runbot de Odoo](https://runbot.odoo.com/) — una instancia desechable donde crear reglas automatizadas y ver qué hacen sin miedo a romper nada.

---

*En resumen: las acciones automatizadas conectan disparadores con los mismos mecanismos de aviso de siempre —plantillas, chatter, actividades, seguidores y webhooks— sin escribir código, y son la herramienta correcta mientras la regla sea simple, la cambie el negocio y no proteja nada.*
