# Control de acceso — Guías

Quién puede entrar en una aplicación y qué puede hacer una vez dentro: los conceptos de autenticación y autorización, y cómo proteger la puerta de entrada (el endpoint de login) frente a la fuerza bruta.

---

## Orden de lectura recomendado

| # | Tema | Por qué leerlo aquí |
|---|---|---|
| 1 | [Autenticación y autorización](autenticacion-y-autorizacion/README.md) | Los conceptos base: sesiones, tokens, JWT, OAuth2, OpenID Connect, RBAC y ACL. |
| 2 | [Protección del login](proteccion-del-login/README.md) | Con el login ya montado, cómo limitar intentos y obtener la IP real detrás de un reverse proxy. |

---

> Piezas relacionadas: [Algoritmos de hash modernos](../algoritmos-de-hash/README.md) para guardar contraseñas, y [Secretos](../secretos/README.md) para las claves de firma de los tokens.
