# Ramas en Odoo.sh

## ¿Qué es?

En Odoo.sh, cada rama de tu repositorio de GitHub es también un **entorno**: tiene su servidor, su base de datos y una **etapa** (producción, staging o desarrollo) que decide qué datos carga y qué ocurre al recibir un commit. Mover código entre entornos es, literalmente, fusionar ramas.

Fuentes: documentación de Odoo.sh 20.0, páginas [Branches](https://www.odoo.com/documentation/20.0/administration/odoo_sh/getting_started/branches.html), [Builds](https://www.odoo.com/documentation/20.0/administration/odoo_sh/getting_started/builds.html) y [Create a module](https://www.odoo.com/documentation/20.0/administration/odoo_sh/create_module.html), consultadas el 2026-12-14. Los comandos están **sin ejecutar** contra un proyecto real.

## ¿Por qué existe?

En un servidor propio, desplegar un cambio exige varios pasos a mano: copiar el código, duplicar la base para probar, neutralizarla, actualizar los módulos, reiniciar... Cada paso se puede olvidar. Odoo.sh los ata a algo que ya haces todos los días, `git push`, y deja que la etapa de la rama decida el resto.

> Si has usado Vercel, Netlify o los *review apps* de Heroku, la idea es la misma: cada rama tiene su propio despliegue. La diferencia es que aquí cada despliegue trae también una base de datos.

## ¿Cuándo y para qué se usa?

- **Desarrollar una función** en una rama propia, con una base desechable y los tests en marcha.
- **Enseñar un cambio al cliente** sobre una copia de sus datos, antes de que llegue a producción.
- **Desplegar**: fusionar en la rama de producción es lo que publica el cambio.
- **Corregir una urgencia** sin arrastrar lo que está a medias en otras ramas.

## Las tres etapas y qué hace un push en cada una

Qué datos tiene cada etapa y cuánto duran está en [Entornos: desarrollo, staging y producción](../../pruebas-seguras/Entornos-dev-staging-produccion.md#odoosh-como-alternativa-gestionada). Lo que cambia tu trabajo diario es qué dispara un `git push`:

| Etapa | Al hacer push | Tests | Datos de demostración |
|---|---|---|---|
| **Desarrollo** | Se crea una base nueva desde cero y se instalan tus módulos. | Sí, por defecto | Sí |
| **Staging** | Se prueba el código sobre una copia neutralizada de producción. | No | No |
| **Producción** | Se actualiza el código y se reinicia el servidor, sobre la base real. | No | No |

De la tabla salen dos consecuencias:

- **Los tests solo se ejecutan en desarrollo.** Un cambio que nunca pasó por una rama de desarrollo llega a producción sin que Odoo.sh lo haya probado.
- **Solo staging conoce los datos del cliente.** Un módulo que funciona en desarrollo, con cuatro pedidos de demostración, puede fallar con cien mil pedidos reales.

### Mover una rama de etapa

En la vista *Branches* se arrastra la rama a otra sección. No todos los movimientos valen:

| Desde | A desarrollo | A staging | A producción |
|---|---|---|---|
| **Desarrollo** | — | Sí | No: solo hay una rama de producción |
| **Staging** | Sí | — | No: se fusiona |
| **Producción** | Sí | No: se fusiona | — |

Cuidado con la diferencia entre los dos gestos: soltar una rama sobre el **título de una sección** la cambia de etapa; soltarla **sobre otra rama** las fusiona.

## El recorrido de un cambio, de principio a fin

Partimos de una tienda con una rama de producción `main` y una de staging `staging`. Queremos añadir una nota de entrega al pedido de venta, en un módulo propio `sale_delivery_note`.

### 1. Crear la rama de desarrollo

Sale siempre de producción, para partir del código que está en uso:

```bash
git switch main
git pull
git switch -c feature/delivery-note
# ...cambios en sale_delivery_note/...
git add sale_delivery_note
git commit -m "Añade la nota de entrega al pedido"
git push -u origin feature/delivery-note
```

La rama aparece sola en la sección *Development* y Odoo.sh empieza a construir su base. También puedes crearla con el botón **＋** que hay junto a *Development*. Cuando termina, el botón *Connect* te lleva a un Odoo con datos de demostración y tu módulo instalado.

### 2. Subir la versión del módulo

Este paso es el que más se olvida. Si el cambio toca campos, vistas o datos XML, la base existente necesita **actualizar el módulo**, no solo el código nuevo. Odoo.sh lo hace automáticamente si ve que ha subido la versión del manifest:

```python
# sale_delivery_note/__manifest__.py
{
    'name': 'Sale Delivery Note',
    'version': '20.0.1.1.0',   # antes: '20.0.1.0.0'
    'depends': ['sale'],
    'data': ['views/sale_order_views.xml'],
}
```

En desarrollo no notarás la diferencia, porque la base se crea de cero y el módulo se instala entero. En producción, sin el cambio de versión, el código nuevo arranca sobre una base sin la columna nueva. Qué recarga exactamente una actualización está en [Módulos y Apps](../../fundamentos/Modulos-y-Apps.md#instalar-actualizar-desinstalar).

### 3. Probar con datos reales en staging

```bash
git switch staging
git pull
git merge feature/delivery-note
git push
```

También puedes arrastrar la rama de desarrollo sobre la de staging. Obtienes el módulo sobre una copia de producción: es el momento de que lo valide quien lo va a usar.

Un módulo **nuevo** no se instala solo en staging ni en producción. Hay que ir a *Aplicaciones*, pulsar *Actualizar lista de aplicaciones* (con el [modo desarrollador](../../fundamentos/Modo-Desarrollador.md)) e instalarlo. La documentación lo justifica: staging debe comportarse como lo hará producción.

### 4. Desplegar

```bash
git switch main
git pull
git merge staging
git push
```

Es lo mismo que arrastrar staging sobre producción. El servidor se actualiza y se reinicia; si hay módulos que actualizar, la instancia queda en mantenimiento mientras tanto. Si algo falla, Odoo.sh vuelve a la revisión anterior y deja la base como estaba (se explica en [Builds en Odoo.sh](Builds-en-Odoo-sh.md#qué-pasa-cuando-un-build-falla)).

## Lo que la fusión no lleva: la base de datos

Fusionar staging en producción **solo fusiona código**. Si en staging has creado un campo con Studio, cambiado un ajuste o retocado una vista desde la interfaz, nada de eso llega a producción.

Hay dos formas de pasarlo:

- **Escribirlo en el módulo**, como fichero XML de datos, y subir la versión. Es lo que recomienda la documentación: queda en Git y se repite igual en cada entorno.
- **Repetirlo a mano** en producción. Vale para algo puntual, siempre que vayas apuntando cada paso.

Por ejemplo, este fichero fija un parámetro del sistema que antes se tocaba a mano:

```xml
<!-- sale_delivery_note/data/parameters.xml -->
<odoo>
    <record id="max_length_parameter" model="ir.config_parameter">
        <field name="key">sale_delivery_note.max_length</field>
        <field name="value">250</field>
    </record>
</odoo>
```

Añadido a la clave `data` del manifest, se aplica en todas las bases donde se instale o actualice el módulo.

## Ajustes de la rama que de verdad se tocan

Están en la pestaña *Settings* de cada rama, y cambian según la etapa:

| Ajuste | Dónde | Para qué |
|---|---|---|
| *Behavior upon new commits* | Desarrollo y staging | Qué hace un push: build nuevo, actualizar el que hay o nada. Es el más importante: lo trata [Builds en Odoo.sh](Builds-en-Odoo-sh.md#staging-base-nueva-o-la-misma-actualizada). |
| *Module installation* | Desarrollo | Instalar solo tus módulos (por defecto, sin submódulos), una lista concreta o todo Odoo. |
| *Test suite* | Desarrollo | Desactivar los tests o limitarlos con etiquetas (`custom_tags,at_install`). |
| *Odoo version* | Desarrollo | Probar el código con otra versión de Odoo, por ejemplo antes de migrar. |
| *Custom domains* | Todas | Añadir dominios propios con un registro CNAME. |

Si tu módulo depende de otro que está en un submódulo, recuerda que los submódulos quedan fuera de la instalación por defecto. Cómo añadirlos está en [Submódulos](../../../devops/git/Submodulos.md).

## Errores frecuentes

| Síntoma | Causa |
|---|---|
| Tras desplegar, el error dice que no existe una columna, o la vista no cambia | No se subió la versión en `__manifest__.py` y el módulo no se actualizó. |
| El módulo nuevo no aparece en producción | Los módulos nuevos no se instalan solos: actualiza la lista de aplicaciones e instálalo. |
| La configuración hecha en staging no está en producción | La fusión solo lleva código. |
| Funciona en desarrollo y falla en staging | En desarrollo hay datos de demostración y el módulo se instala de cero; en staging, datos reales y una base que ya existía. |
| Un push no provoca nada | La rama está en *Do nothing*. Odoo.sh pone ese valor al pasar una rama de staging a desarrollo. |
| Ningún push de ninguna rama provoca nada | El *webhook* de GitHub puede estar roto. Se comprueba con *Verify Webhook* en los ajustes del proyecto. |

## Buenas prácticas avanzadas

- **Crea las ramas desde producción, no desde staging.** Staging suele acumular funciones a medio validar. Si tu rama sale de ahí, el día que la despliegues te llevarás también lo que nadie ha aprobado.
- **Fusiona en producción la rama que validaste, no «todo staging», si staging mezcla funciones.** `git merge staging` sube todo lo que haya dentro. Con varias funciones en paralelo, usa una rama de staging por función o fusiona la de la función concreta en `main`. Antes, revisa qué va a entrar con `git log main..staging --oneline`.
- **Sube la versión en la rama de la función, no al desplegar.** Así staging hace la misma actualización que hará producción, y es ahí donde ves si falla. Además, un commit que sube una versión provoca un backup automático antes de actualizar; sin ese cambio no hay backup, y conviene hacer uno manual.
- **Despliega con poco tráfico y sin prisa.** Una actualización de módulos deja la instancia en mantenimiento, y el tiempo depende del tamaño de la base. Mide lo que tarda en staging: es la mejor estimación que vas a tener.

## Documentación oficial

- [Odoo.sh: Branches](https://www.odoo.com/documentation/20.0/administration/odoo_sh/getting_started/branches.html): etapas, fusiones y todos los ajustes de una rama. Es la página de consulta diaria.
- [Odoo.sh: Create a module](https://www.odoo.com/documentation/20.0/administration/odoo_sh/create_module.html): el recorrido completo de un módulo, desde la rama hasta producción, con capturas.
- [Odoo.sh: Settings](https://www.odoo.com/documentation/20.0/administration/odoo_sh/getting_started/settings.html): roles, submódulos privados y la comprobación del *webhook*.

## Recursos didácticos

- [Learn Git Branching](https://learngitbranching.js.org/?locale=es_ES): ejercicios interactivos para ver qué hace cada `merge` antes de practicarlo sobre una rama que despliega.

---

*En resumen: en Odoo.sh la rama es el entorno y la fusión es el despliegue, pero solo viaja el código; lo que no esté en Git y con la versión subida se queda en staging.*
