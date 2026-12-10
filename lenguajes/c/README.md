# C y programación de sistemas POSIX — Material de referencia

Material sobre programación de sistemas en C con las llamadas POSIX de Linux/Unix: crear y coordinar procesos, entrada y salida de bajo nivel con descriptores de fichero, concurrencia con hilos (`pthread`) y comunicación por red con *sockets*.

Por ahora la colección contiene solo **material original**: tres chuletas en PDF, en catalán, que resumen cada función con su sintaxis, sus parámetros, lo que devuelve y un ejemplo corto. No siguen el formato de guía del resto del repositorio. Las fichas en español están pendientes (ver [`PENDIENTES.md`](../../_meta/PENDIENTES.md)).

---

## Orden de lectura recomendado

| # | Archivo | Por qué leerlo aquí |
|---|---|---|
| 1 | [Manual de processos](material-original/ManualProcessos.pdf) | La base: `fork`, `wait`/`waitpid`, la familia `exec` y las llamadas de E/S (`open`, `read`, `write`) sobre descriptores de fichero. Todo lo demás se apoya en estos conceptos. |
| 2 | [Manual de threads](material-original/ManualThreads.pdf) | Concurrencia dentro de un mismo proceso con `pthread`: crear, esperar y desligar hilos, y sincronizar el acceso a la memoria compartida. Compara cada función con su equivalente en procesos. |
| 3 | [Manual de sockets](material-original/ManualSockets.pdf) | Comunicación por red (`socket`, `bind`, `listen`, `accept`, `connect`) y los tres modelos de servidor para atender a varios clientes: con procesos, con hilos y con `select()`. Por eso va al final. |

---

> Piezas relacionadas: [Red local e IP](../../redes/redes-y-acceso-remoto/Red-local-e-IP.md) para los conceptos de dirección y puerto que usan los *sockets*, y [WebSockets](../../arquitectura-de-software/tipos-de-apis/WebSockets.md) para la versión de alto nivel de una conexión persistente.
