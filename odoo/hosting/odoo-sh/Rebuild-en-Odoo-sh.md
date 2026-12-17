# Rebuild en Odoo.sh

## ¿Qué es?

*Rebuild* es el botón de Odoo.sh que **crea un build nuevo de una rama con su revisión más reciente, sin necesidad de hacer un push**. Lo que sale es una base de datos nueva: la anterior deja de ser la que usa la rama.

Fuentes: documentación de Odoo.sh 20.0, páginas [Builds](https://www.odoo.com/documentation/20.0/administration/odoo_sh/getting_started/builds.html), [Branches](https://www.odoo.com/documentation/20.0/administration/odoo_sh/getting_started/branches.html) y [Settings](https://www.odoo.com/documentation/20.0/administration/odoo_sh/getting_started/settings.html), consultadas el 2026-12-17. La documentación no detalla algunos comportamientos (se señalan en el texto como «no documentado»); el ejemplo está **sin ejecutar** en Odoo.sh.

## ¿Por qué existe?

Una base de desarrollo o de staging no dura para siempre ni se mantiene limpia: caduca, se llena de datos de prueba y, con el tiempo, deja de parecerse a producción. Hace falta una forma de **empezar de cero con el mismo código** sin tener que inventar un commit solo para provocar un build.

> Si vienes de Docker, *Rebuild* se parece a destruir un contenedor y levantar otro desde la misma imagen: el código es el mismo, el estado interno es nuevo.

## ¿Cuándo y para qué se usa?

- Volver a una copia limpia de producción cuando la base de staging se ha ensuciado con datos de prueba.
- Recuperar una rama cuya base ha caducado: *Connect* ya no abre la de desarrollo o la de staging ha desaparecido.
- Ensayar un despliegue sobre una base que no haya pasado por varias actualizaciones.
- Repetir un build que ha fallado por algo ajeno al código (un fallo puntual de red, por ejemplo), sin ensuciar el historial de Git con un commit vacío.

## Dónde está y cuándo no se puede usar

Está en la vista *Builds*, en la fila de cada rama, junto a *Connect* y *Github*. Hay una sola restricción documentada: **no está disponible mientras haya un build en curso en esa rama**. Si el botón no responde, espera a que termine el build.

Usa siempre la revisión más reciente de la rama. Si quieres probar otro código, hay que subirlo (un `git push`); *Rebuild* no admite elegir revisión.

Sobre la rama de producción, la documentación **no describe** ninguna reconstrucción: el código llega por un push (o una fusión) y Odoo.sh actualiza la base real. No lo consideres una herramienta para producción.

## Qué reconstruye en cada etapa

El resultado depende de la etapa de la rama, porque cada etapa construye su base de una manera distinta (ver [Builds en Odoo.sh](Builds-en-Odoo-sh.md#qué-hace-un-build-en-cada-etapa)):

| Etapa | Qué base tienes tras *Rebuild* | Tests |
|---|---|---|
| **Desarrollo** | Una base nueva desde cero, con datos de demostración y tus módulos instalados. | Se ejecutan, y el build sale en rojo si uno falla. |
| **Staging** | Una copia nueva de la base de producción (neutralizada), cargada con el código de la rama. | No se ejecutan. |

En los dos casos, **todo lo que hubiera en la base anterior se pierde**: pedidos de prueba, usuarios creados a mano, ajustes tocados desde la interfaz. La documentación lo dice así sobre staging: los cambios hechos directamente en una base de staging no estarán en el siguiente build de esa rama.

### *Rebuild* frente a *New build*

En los ajustes de la rama, *Behavior upon new commits* decide qué hace un push. Con *New build* (el valor por defecto en desarrollo), cada push produce una base nueva, igual que *Rebuild*. La diferencia está en el disparador:

| Gesto | Qué lo provoca | Cuándo conviene |
|---|---|---|
| Push con *New build* | Un commit nuevo. | Cada cambio de código merece una base limpia. |
| Push con la opción de actualizar el build anterior (el valor por defecto en staging) | Un commit nuevo. | Quieres conservar los datos de prueba entre pushes. |
| *Rebuild* | Tú, a mano, sin commit. | Quieres una base limpia **ahora**, con el código que ya hay. |

Por eso *Rebuild* es la salida natural de una rama de staging en modo «actualizar»: te permite reiniciar la base cuando tú decides, sin cambiar el comportamiento de los pushes.

## Ejemplo guiado: ensayar un despliegue sobre una copia limpia

Escenario: la rama `feature-delivery-note` lleva dos semanas en staging. Se han hecho cinco pushes que actualizaron la misma base, y mañana se fusiona en `main`. Antes, conviene comprobar que la actualización funciona **partiendo de producción tal como está hoy**, no de una base que ha pasado por cinco actualizaciones.

1. Abre *Builds* y comprueba que la rama no tiene un build en curso.
2. Pulsa *Rebuild* en la fila de `feature-delivery-note`. Odoo.sh duplica producción y la carga con el código de la rama.
3. Espera a que el build termine y mira el color. Si es rojo o amarillo, abre `install.log` o `update.log` ([Logs en Odoo.sh](Logs-en-Odoo-sh.md)) antes de fusionar.
4. Si está en verde, prueba el flujo a mano entrando con *Connect* y repite el caso que se quiere desplegar.

Qué cambia tras el paso 2: el build tiene un número nuevo, así que **cambian la dirección web y el comando de SSH**:

```bash
# antes del Rebuild
ssh 25004381@tienda-staging-25004381.dev.odoo.com

# después: otro identificador y otro dominio; copia el comando del panel
ssh 25012977@tienda-staging-25012977.dev.odoo.com
```

Cualquier marcador, script o herramienta que tuviera la dirección vieja deja de apuntar a la base de la rama.

## Qué pasa con lo que rodeaba al build anterior

- **Los logs pertenecen al build.** Si pulsas *Rebuild* para «ver si se arregla», puedes quedarte sin la prueba del fallo. Copia antes el fragmento que te interesa.
- **Los datos de prueba, los correos capturados y la sesión abierta no se trasladan.** Empiezas con lo que traiga la copia nueva.
- **Un dominio propio cambiado en los ajustes** se refleja en las URL de staging y desarrollo solo tras un *rebuild* (según la página *Settings*).
- **El build antiguo no es una copia de seguridad.** En desarrollo y staging no hay backups automáticos (según *Branches*), y tampoco manuales en desarrollo. Si necesitas conservar algo de la base vieja, hazlo antes: en staging puedes descargar la base, como se explica en [Descargar y restaurar un backup](Descargar-y-Restaurar-un-Backup-de-Odoo-sh.md).

## Errores frecuentes

| Síntoma | Causa y qué hacer |
|---|---|
| El botón *Rebuild* no responde | Hay un build en curso en esa rama. Espera a que termine. |
| Tras el *Rebuild* faltan los datos de prueba | Es lo esperado: la base es nueva. Vuelve a crearlos, o usa datos de demostración en desarrollo. |
| La rama se ha reconstruido pero el cambio que esperabas no está | *Rebuild* usa la revisión más reciente **de la rama en GitHub**. Comprueba que has hecho push. |
| *Rebuild* sale en rojo en staging, y el mismo código funcionó la semana pasada | La copia nueva de producción tiene datos distintos. El fallo es real: revisa `update.log`. |
| *Connect* ya no abre la base | Las de desarrollo duran unos tres días y las de staging se borran al mes. Pulsa *Rebuild*. |

## Buenas prácticas avanzadas

- **Reconstruye staging justo antes de ensayar un despliegue, no después de una racha de pushes.** Una base actualizada cinco veces no prueba el salto real desde producción; una copia nueva sí.
- **Copia los logs y los datos que te interesen antes de pulsar.** El build anterior se sustituye, y con él sus logs. Un fallo intermitente que «se arregla al reconstruir» sin dejar rastro se queda sin diagnosticar.
- **No uses *Rebuild* como remedio para un build rojo sin leer el log.** Si el error está en el código, saldrá igual y habrás perdido el log del primer intento.
- **Recuerda que la copia de staging contiene datos reales de producción.** Está neutralizada, pero sigue siendo información de personas: no la compartas ni la descargues sin necesidad. La neutralización está en [Pruebas seguras](../../pruebas-seguras/README.md).
- **No esperes que arregle una configuración que solo vive en la base.** Si staging funciona tras un *Rebuild* y producción no, la diferencia está en los datos o en la configuración, no en el código: la [fusión solo lleva código](Ramas-en-Odoo-sh.md#lo-que-la-fusión-no-lleva-la-base-de-datos).

## Documentación oficial

- [Odoo.sh: Builds](https://www.odoo.com/documentation/20.0/administration/odoo_sh/getting_started/builds.html): dónde está *Rebuild*, cuándo no está disponible y qué construye cada etapa.
- [Odoo.sh: Branches](https://www.odoo.com/documentation/20.0/administration/odoo_sh/getting_started/branches.html): cuánto duran las bases de desarrollo y staging, y el ajuste *Behavior upon new commits*.
- [Odoo.sh: Settings](https://www.odoo.com/documentation/20.0/administration/odoo_sh/getting_started/settings.html): los cambios de configuración que solo se aplican tras reconstruir.

---

*En resumen: *Rebuild* te da una base nueva con el código que ya hay en la rama, sin commit de por medio; úsalo para empezar de cero a propósito, y guarda antes lo que quieras conservar, porque la base y los logs anteriores no vuelven.*
