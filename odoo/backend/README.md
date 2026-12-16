# Odoo: backend — Guías

Desarrollo del lado servidor de Odoo: cómo se manejan los registros, cómo se construyen las vistas y sus filtros, dónde se guarda cada valor configurable, cómo avisa el sistema a las personas y cómo se conecta Odoo con otros sistemas.

---

## Orden de lectura recomendado

| # | Tema | Por qué leerlo aquí |
|---|---|---|
| 1 | [Modelos y datos](modelos-y-datos/README.md) | Recordsets, el método `create`, valores por defecto e IDs externos: lo que se usa en cualquier código que toque registros. |
| 2 | [Vistas y filtros](vistas-y-filtros/README.md) | Dominios, vista de búsqueda, search panel y botones que ejecutan un método propio. |
| 3 | [Configuración](configuracion/README.md) | `odoo.conf`, parámetros del sistema, ajustes y configuración por compañía: dónde vive cada valor. |
| 4 | [Notificaciones](notificaciones/README.md) | Avisos flotantes, errores, *chatter*, plantillas de correo y actividades: cómo informar del resultado de lo que hace el código. |
| 5 | [Integración con sistemas externos](integracion-con-sistemas-externos/README.md) | API externa, claves, endpoints REST, llamadas salientes y manejo de errores. |

---

> Antes de empezar: [Fundamentos](../fundamentos/README.md). Para la parte que se ejecuta en el navegador: [Frontend](../frontend/README.md).
