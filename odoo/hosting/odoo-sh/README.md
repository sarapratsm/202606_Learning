# Odoo.sh — Guía de tecnología

Guía sobre **Odoo.sh**, la plataforma gestionada de Odoo: cómo llega un cambio desde una rama de Git hasta producción, cómo saber si ha salido bien y cómo acceder a los datos de un proyecto alojado allí. Está pensada para perfiles backend que se incorporan a un proyecto ya en marcha.

Da por sabidos los [fundamentos](../../fundamentos/README.md) y conviene haber leído [Entornos: desarrollo, staging y producción](../../pruebas-seguras/Entornos-dev-staging-produccion.md), donde se explican las etapas de las ramas de Odoo.sh.

---

## Orden de lectura recomendado

### 1. Desplegar y diagnosticar

El ciclo de trabajo diario: subir código, ver si el build funciona, averiguar por qué no y reconstruirlo cuando haga falta.

| # | Archivo | Por qué leerlo aquí |
|---|---|---|
| 1 | [Ramas en Odoo.sh](Ramas-en-Odoo-sh.md) | La base de todo: cada rama es un entorno y fusionar es desplegar. El recorrido completo de un cambio, y lo que la fusión no lleva. |
| 2 | [Builds en Odoo.sh](Builds-en-Odoo-sh.md) | Qué construye cada push, qué significan los colores y qué pasa en producción cuando un build falla. |
| 3 | [Logs en Odoo.sh](Logs-en-Odoo-sh.md) | Qué fichero abrir según el fallo, cómo leer un *traceback* y cómo buscar desde la consola. |
| 4 | [Rebuild en Odoo.sh](Rebuild-en-Odoo-sh.md) | Empezar de cero con el código que ya hay en la rama: qué base te da en cada etapa, qué se pierde y cuándo conviene. |

### 2. Acceder a los datos

Las vías para consultar la base de un proyecto, desde la interfaz web hasta una copia en local o la consola del servidor.

| # | Archivo | Por qué leerlo aquí |
|---|---|---|
| 5 | [Acceso a los datos en Odoo.sh](Acceso-a-los-Datos-en-Odoo-sh.md) | El mapa: las cuatro vías de acceso, en qué rama usarlas y qué te deja hacer tu rol. |
| 6 | [Descargar y restaurar un backup de Odoo.sh](Descargar-y-Restaurar-un-Backup-de-Odoo-sh.md) | La vía más segura: una copia de la base en tu ordenador, con o sin filestore. |
| 7 | [Shell y SSH en Odoo.sh](Shell-y-SSH-en-Odoo-sh.md) | La vía más directa: `psql` y `odoo-bin shell` en el servidor, y SSH con IP autorizada, también para herramientas de IA. |

---

> Para el detalle de cómo funciona por dentro un backup de Odoo, ver [Backups y restauración](../../pruebas-seguras/Backups-y-Restauracion.md). Y para que una IA consulte Odoo con herramientas acotadas en vez de por SSH, ver [Conectar Claude y Odoo con MCP](../../../ia/mcp/Conectar-Claude-y-Odoo.md).
