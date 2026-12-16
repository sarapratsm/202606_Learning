# Modelos y datos en Odoo — Guía de tecnología

Guía sobre **cómo se manejan los registros de Odoo desde el código**: la estructura que devuelve cualquier consulta, qué valor toma un campo al crear un registro cómo crearlo y cómo apuntar a uno concreto sin depender de su ID numérico. Está pensada para perfiles backend que empiezan a desarrollar en Odoo y ya conocen los [fundamentos](../../fundamentos/README.md).

---

## Orden de lectura recomendado

| # | Archivo | Por qué leerlo aquí |
|---|---|---|
| 1 | [Recordsets](Recordsets.md) | La estructura de datos que devuelve cualquier consulta del ORM, y la trampa de compararla contra un id plano. |
| 2 | [El método create](Metodo-create.md) | Cómo se crean registros desde Python: comandos de relaciones, qué hace Odoo al crear y cómo sobrescribir `create`. |
| 3 | [Valores por defecto](Valores-por-Defecto.md) | Qué se precarga en un campo al crear un registro y desde dónde definirlo. |
| 4 | [Referencias por ID externo (XML ID)](Referencias-por-ID-Externo.md) | Cómo apuntar a un registro concreto sin clavar su ID numérico y cómo adoptar un registro creado a mano sin duplicarlo. |

---

> Para buscar registros por condiciones, sigue con [Dominios](../vistas-y-filtros/Dominios.md). Si lo que necesitas guardar es un valor configurable, y no el valor inicial de un campo, ve a [Configuración](../configuracion/README.md).
