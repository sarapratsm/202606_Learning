# Builds en Odoo.sh

## ¿Qué es?

Un *build* es **una base de datos cargada por un servidor Odoo con una revisión concreta de tu código**, dentro de un contenedor aislado. Cada vez que haces push a una rama, Odoo.sh intenta producir uno y te dice, con un color, si ha salido bien.

Fuentes: documentación de Odoo.sh 20.0, páginas [Builds](https://www.odoo.com/documentation/20.0/administration/odoo_sh/getting_started/builds.html), [Branches](https://www.odoo.com/documentation/20.0/administration/odoo_sh/getting_started/branches.html), [Settings](https://www.odoo.com/documentation/20.0/administration/odoo_sh/getting_started/settings.html) y [Advanced](https://www.odoo.com/documentation/20.0/administration/odoo_sh/advanced.html), consultadas el 2026-12-14. Los comandos y el test de ejemplo están **sin ejecutar** en Odoo.sh.

## ¿Por qué existe?

Que el código compile no dice gran cosa en Odoo. Un módulo puede ser Python impecable y fallar al instalarse porque una vista hereda de otra que ya no existe, o romper una base real porque un campo pasa a ser obligatorio y hay registros vacíos. La única prueba válida es **arrancar Odoo con ese código sobre una base**, y eso es un build.

> Si vienes de CI/CD, un build de Odoo.sh es el *pipeline* y el entorno desplegado a la vez: no solo te dice si pasa, sino que te deja entrar a probarlo. La idea general está en [Entornos efímeros en CI](../../../devops/ci-cd/Entornos-Efimeros-en-CI.md).

## ¿Cuándo y para qué se usa?

- Saber si un commit rompe la instalación o los tests antes de fusionarlo.
- Entrar en una base con tu cambio y probarlo a mano.
- Pedir una copia fresca de producción cuando staging se ha quedado vieja.
- Averiguar qué revisión está corriendo de verdad en producción.

## Leer la vista *Builds*

Cada **fila** es una rama y cada **celda**, un build de esa rama. Producción va siempre la primera y las demás se ordenan por su último build. El color resume el resultado:

| Color | Estado | Significado |
|---|---|---|
| Verde | Correcto | Ni errores ni avisos durante la creación. |
| Amarillo | Casi correcto | Hay avisos (*warnings*), pero ningún error. |
| Rojo | Fallido | Hubo errores. En desarrollo, también si falla un test. |

El color habla de la **creación** del build, no de lo que pase después. Un build verde puede dar errores en cuanto alguien pulse un botón: esos se ven en los [logs](Logs-en-Odoo-sh.md).

Desde aquí puedes hacer lo siguiente:

- **En cada rama**: *Connect* (entrar en el último build), *Github* (ver el código) y *Rebuild* (crear otro build con la última revisión).
- **En cada build**: *Connect as*, para entrar con otro usuario y comprobar sus permisos, además de los logs, la shell, el editor, los correos capturados y, en producción y staging, la descarga de la base.

Cada build tiene un número que aparece en su dirección, como `25004381` en `tienda-staging-25004381.dev.odoo.com`. Si se crea otro build, cambia la dirección y también el [comando de SSH](Shell-y-SSH-en-Odoo-sh.md#conectarse-por-ssh).

## Qué hace un build en cada etapa

### Desarrollo: instalar de cero y pasar los tests

Crea una base vacía, carga los datos de demostración, instala los módulos de tu rama y ejecuta los tests. Si uno falla, el build sale en rojo.

Por eso un test propio es la forma de que Odoo.sh vigile tu función en cada push. Este comprueba que la nota de entrega del módulo `sale_delivery_note` no se copia al duplicar un pedido:

```python
# sale_delivery_note/tests/test_delivery_note.py
from odoo.tests import TransactionCase, tagged


@tagged('post_install', '-at_install')
class TestDeliveryNote(TransactionCase):

    def test_note_is_not_copied(self):
        partner = self.env['res.partner'].create({'name': 'Cliente de prueba'})
        order = self.env['sale.order'].create({
            'partner_id': partner.id,
            'delivery_note': 'Entregar por la puerta trasera',
        })
        self.assertFalse(order.copy().delivery_note)
```

Para que Odoo lo encuentre, la carpeta `tests/` necesita un `__init__.py` que lo importe (`from . import test_delivery_note`). Si alguien quita el `copy=False` del campo, el siguiente push sale en rojo, y `install.log` muestra el test que ha fallado.

La documentación avisa de que, según cuántos módulos instales y pruebes, un build de desarrollo puede tardar hasta una hora. Limitar los módulos y las etiquetas de test en los [ajustes de la rama](Ramas-en-Odoo-sh.md#ajustes-de-la-rama-que-de-verdad-se-tocan) es lo que más lo acorta.

### Staging: base nueva o la misma, actualizada

Carga tu código sobre una copia neutralizada de producción. Aquí hay un detalle que confunde, porque **las dos páginas oficiales no dicen lo mismo**:

- *Builds* dice que cada push usa una copia fresca de producción y que las bases no se reutilizan.
- *Branches* dice que, por defecto, un push a staging **actualiza el build anterior**, y que la copia fresca se obtiene eligiendo *New build*.

No lo des por supuesto: mira qué tiene tu rama en *Settings → Behavior upon new commits*. La elección importa:

| Opción | Qué ocurre con cada push | Cuándo conviene |
|---|---|---|
| Actualizar el build anterior | Conservas la configuración y los datos de prueba que hayas metido. | El cliente está validando y ha preparado casos en esa base. |
| *New build* | Copia nueva de producción; se pierde lo que hubiera. | Quieres ensayar el despliegue tal como ocurrirá. |
| *Do nothing* | Nada. | Necesitas congelar la base mientras alguien la usa. |

En cualquier caso, *Rebuild* te da una copia nueva cuando la necesites; el detalle está en [Rebuild en Odoo.sh](Rebuild-en-Odoo-sh.md).

### Producción: actualizar la base real

No crea una base: arranca el servidor con la revisión nueva e intenta cargar con él la base de producción. Si sale verde o amarillo, producción pasa a funcionar con ese build.

## Qué pasa cuando un build falla

En desarrollo y staging, nada grave: la rama queda en rojo y lo corriges con otro push.

En producción, Odoo.sh **recupera el último build correcto**: vuelve al código anterior y restaura el estado previo de la base. El sistema sigue funcionando, y eso tiene una trampa:

```text
main en GitHub:        A ── B ── C   ← tu último push
producción ejecuta:         B        ← C falló y se descartó
```

El repositorio dice `C`, pero la clientela está usando `B`. Si nadie mira el color, el equipo cree que el cambio está desplegado. En la vista *Builds*, el primero de la fila de producción es siempre el que está en uso; el fallido se coloca detrás.

Para salir de ahí, lee el `update.log` del build fallido y haz un commit que lo arregle. Si no es inmediato, revierte `C`, para que `main` vuelva a reflejar lo que hay en producción:

```bash
git revert --no-edit <hash-de-C>
git push
```

Si `C` es un commit de fusión, `git revert` necesita además `-m 1`. Los detalles están en [Deshacer cambios](../../../devops/git/Deshacer-cambios.md).

## Dependencias de Python

Si tu módulo necesita una librería que Odoo no trae, decláralo en un `requirements.txt` en la raíz del repositorio:

```text
Unidecode==1.3.8
```

Odoo.sh la instala en el contenedor, y el resultado queda en `pip.log`. También tiene en cuenta los `requirements.txt` de los submódulos. Lo que **no** puedes instalar son paquetes del sistema (`apt`) ni extensiones de PostgreSQL, como PostGIS: si una librería los necesita, compruébalo antes de basar una función en ella.

## Errores frecuentes

| Síntoma | Causa y dónde mirar |
|---|---|
| Build de desarrollo en rojo | Un error al instalar o un test fallido. `install.log`. |
| Build de producción en rojo | Falló la actualización de un módulo. `update.log`. |
| `ModuleNotFoundError` al arrancar | Falta la librería en `requirements.txt` o no se pudo instalar. `pip.log`. |
| Todo está verde, pero tus tests no se han ejecutado | Falta importarlos en `tests/__init__.py`, o las etiquetas de la rama los excluyen. |
| *Connect* ya no abre la base de desarrollo | Duran unos tres días. Pulsa *Rebuild*. |
| La base de staging ha desaparecido | Se borran al mes. Pulsa *Rebuild*. |
| *Rebuild* no está disponible | Ya hay un build en curso en esa rama. |

## Buenas prácticas avanzadas

- **No normalices el amarillo.** Producción acepta un build con avisos, así que es fácil convivir con él. Pero si la rama siempre está en amarillo, el aviso nuevo, el que sí importa, pasa desapercibido. Corrige los avisos propios en cuanto aparezcan.
- **Ensaya el despliegue con un build nuevo de staging, no con uno reutilizado.** Sobre una base actualizada cinco veces, la sexta actualización no prueba el salto real desde producción. Justo antes de desplegar, pulsa *Rebuild* y mira el resultado.
- **Lleva el resultado a GitHub.** Con un token con permiso de escritura en *commit statuses*, configurado en los ajustes del proyecto, Odoo.sh publica el estado de cada build en su commit. Se ve en el *pull request*, y puedes exigirlo con las reglas de protección de la rama.
- **No uses *Allow public access* a la ligera.** Hace pública la página de builds y deja entrar a cualquiera en los de desarrollo, con sus logs, su shell y sus correos. La shell da acceso al código del proyecto.

## Documentación oficial

- [Odoo.sh: Builds](https://www.odoo.com/documentation/20.0/administration/odoo_sh/getting_started/builds.html): los estados, el comportamiento por etapa y las acciones de cada build.
- [Odoo.sh: Branches, *Settings*](https://www.odoo.com/documentation/20.0/administration/odoo_sh/getting_started/branches.html): qué hace cada push, los módulos que se instalan y los tests que se ejecutan.
- [Odoo.sh: Advanced](https://www.odoo.com/documentation/20.0/administration/odoo_sh/advanced.html): qué hay dentro del contenedor y cómo se gestionan las dependencias.
- [Testing Odoo code](https://www.odoo.com/documentation/20.0/developer/reference/backend/testing.html): cómo escribir tests y cómo se seleccionan con etiquetas.

---

*En resumen: un build es tu código puesto a prueba sobre una base de verdad; mira el color antes de darlo por desplegado, porque en producción un build fallido no rompe nada, pero tampoco publica nada.*
