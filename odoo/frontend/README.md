# Frontend de Odoo — Guía de tecnología

Cómo se construye la parte del cliente web de Odoo que se ejecuta en el navegador: dónde viven los ficheros de un módulo y cómo se declaran en el manifest, los componentes Owl, las plantillas QWeb de cliente y los estilos SCSS. Las dos últimas fichas aplican esas piezas a casos concretos: un icono propio en la barra superior y dos componentes que se avisan sin conocerse.

Está pensada para quien ya sabe programar pero no ha tocado el frontend de Odoo.

---

## Orden de lectura recomendado

| # | Archivo | Por qué leerlo aquí |
|---|---|---|
| 1 | [Estructura y assets](Estructura-y-Assets.md) | Dónde van los ficheros, cómo se declaran en el `assets` del manifest y cómo ver los cambios. Sin esto, nada de lo demás se carga. |
| 2 | [Componentes OWL](Componentes-OWL.md) | La pieza central: clase, estado reactivo, props, ciclo de vida y servicios de Odoo. |
| 3 | [Plantillas QWeb de cliente](Plantillas-QWeb-de-Cliente.md) | El lenguaje de plantillas de cada componente y cómo heredar la plantilla de una pieza existente. |
| 4 | [SCSS y clases CSS](SCSS-y-Clases-CSS.md) | Dar estilo sin afectar a otras pantallas y resolver los choques con Bootstrap y con Odoo. |
| 5 | [Systray](Systray.md) | Un caso completo: un icono propio en la barra de navegación, con su registro, su componente Owl y el origen de sus datos. |
| 6 | [El bus de eventos de OWL (env.bus)](Bus-de-Eventos-OWL.md) | Cómo avisa una vista al icono del systray (o a cualquier otro componente) de que algo ha cambiado, con ejemplo guiado. |

---

> Si lo que buscas es cómo avisa Odoo a las personas (avisos flotantes, diálogos, correos), esa es la colección de [notificaciones](../backend/notificaciones/README.md). Para avisar a otro navegador o a otra persona, y no solo a otro componente de la misma pestaña, ver [Tiempo real con el bus](../backend/notificaciones/Tiempo-Real-con-el-Bus.md).
