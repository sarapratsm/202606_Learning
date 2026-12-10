# C y programación de sistemas POSIX — Guía de tecnología

Cómo un programa en C trabaja directamente con el sistema operativo (Linux, macOS o cualquier Unix): crear y coordinar procesos, leer y escribir con descriptores de fichero, comunicar procesos entre sí, repartir trabajo entre hilos que comparten memoria y hablar por red con *sockets* TCP.

Está pensada para perfiles backend que programan en lenguajes de alto nivel (C#, Java, Python) y quieren entender qué hay debajo de `Process.Start`, de un `lock` o de un `HttpClient`. Se da por sabido C básico (punteros, estructuras, compilar con `gcc`); todo lo demás se define antes de usarse. Los ejemplos comparten un mismo escenario: un pequeño servidor de pedidos.

---

## Orden de lectura recomendado

| # | Archivo | Por qué leerlo aquí |
|---|---|---|
| 1 | [Procesos y entrada/salida](Procesos-y-Entrada-Salida.md) | La base: `fork`, `wait`, `exec`, los procesos zombi y la E/S con descriptores (`open`, `read`, `write`). Todo lo demás se apoya en estos conceptos. |
| 2 | [Comunicación entre procesos](Comunicacion-entre-Procesos.md) | Cómo se pasan datos procesos que no comparten memoria: tuberías, colas de mensajes y señales. |
| 3 | [Hilos POSIX y sincronización](Hilos-POSIX.md) | La alternativa a los procesos: hilos que sí comparten memoria, y los mutex, variables de condición y semáforos para que no se pisen. |
| 4 | [Sockets TCP](Sockets-TCP.md) | Comunicación por red y los tres modelos de servidor para varios clientes (procesos, hilos y `select`). Junta todo lo anterior, por eso va al final. |

---

## Material original

Las fichas parten de tres chuletas en PDF, en catalán, que resumen cada función con su sintaxis, sus parámetros, lo que devuelve y un ejemplo corto. Se conservan como referencia rápida:

- [Manual de processos](material-original/ManualProcessos.pdf) — procesos, E/S, tuberías, colas de mensajes y señales.
- [Manual de threads](material-original/ManualThreads.pdf) — hilos, mutex, variables de condición y semáforos.
- [Manual de sockets](material-original/ManualSockets.pdf) — funciones de *sockets* y los tres modelos de servidor.

---

> Piezas relacionadas: [Red local e IP](../../redes/redes-y-acceso-remoto/Red-local-e-IP.md) para los conceptos de dirección y puerto que usan los *sockets*, [WebSockets](../../arquitectura-de-software/tipos-de-apis/WebSockets.md) para la versión de alto nivel de una conexión persistente, y [CancellationToken](../csharp-dotnet/caracteristicas-del-lenguaje/CancellationToken.md) para ver cómo resuelve .NET la cancelación cooperativa que aquí se hace con señales y variables compartidas.
