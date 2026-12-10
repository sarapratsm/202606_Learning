# Secretos — Guías

Cómo tratar claves de API, contraseñas y claves de cifrado en las dos fases en que se suelen filtrar: mientras se desarrolla (que no acaben en git) y mientras la aplicación las usa para llamar a otros servicios (que no se escapen en logs, redirecciones o URLs).

---

## Orden de lectura recomendado

| # | Tema | Por qué leerlo aquí |
|---|---|---|
| 1 | [Gestión de secretos en desarrollo](gestion-de-secretos-en-desarrollo/README.md) | Dónde guardar un secreto y qué hacer si ya tocó un commit. |
| 2 | [Secretos en llamadas salientes](secretos-en-llamadas-salientes/README.md) | El complemento en tiempo de ejecución: cómo no filtrarlo al usarlo. |

---

> Pieza relacionada: [Organizaciones de GitHub](../../devops/github/github-organizaciones/README.md) para compartir secretos de CI entre repositorios.
