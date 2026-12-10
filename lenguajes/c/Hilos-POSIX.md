# Hilos POSIX (`pthread`) y sincronización

## ¿Qué es?

Un **hilo** (*thread*) es una línea de ejecución dentro de un proceso. Todos los hilos de un proceso comparten su memoria, sus variables globales y sus ficheros abiertos, pero cada uno tiene su propia pila y avanza por su cuenta. La biblioteca `pthread` (POSIX Threads) es la interfaz estándar en C para crearlos y coordinarlos con **mutex**, **variables de condición** y **semáforos**.

## ¿Por qué existe?

Crear un proceso con `fork` es relativamente caro y, sobre todo, **aísla**: el hijo no ve la memoria del padre, y compartir datos exige [IPC](Comunicacion-entre-Procesos.md). Cuando varias tareas trabajan sobre los mismos datos (una tabla de clientes conectados, un contador de pedidos), los hilos son más ligeros y comparten memoria de forma natural.

El precio de compartir es que dos hilos pueden modificar el mismo dato a la vez y corromperlo. Por eso `pthread` no es solo «crear hilos»: la mitad de la biblioteca son herramientas para **coordinar el acceso** a lo compartido.

> Si vienes de C#, un `pthread` es un `Thread`, un mutex es un `lock` (o `Monitor`), una variable de condición es `Monitor.Wait`/`Pulse`, y un semáforo es un `SemaphoreSlim`. Los conceptos son idénticos; aquí todo es explícito y nada se libera solo.

## ¿Cuándo y para qué se usa?

- **Servidores con un hilo por cliente**, que comparten una tabla de conexiones (lo desarrolla [Sockets TCP](Sockets-TCP.md)).
- **Trabajo en paralelo** sobre datos en memoria: procesar un lote de pedidos repartiéndolo entre varios núcleos.
- **Productor-consumidor**: un hilo recibe pedidos y otros los procesan a medida que llegan.

---

## Crear y esperar hilos

`pthread_create` arranca un hilo que ejecuta una función con la firma `void *funcion(void *arg)`. El argumento y el valor de retorno son punteros genéricos, así que se puede pasar cualquier cosa (con un *cast*).

```c
#include <pthread.h>
#include <stdio.h>

void *procesar_pedido(void *arg) {
    int id = *(int *)arg;
    printf("Procesando pedido %d\n", id);
    return NULL;
}

int main(void) {
    pthread_t hilos[3];
    int ids[3] = {41, 42, 43};

    for (int i = 0; i < 3; i++) {
        pthread_create(&hilos[i], NULL, procesar_pedido, &ids[i]);
    }
    for (int i = 0; i < 3; i++) {
        pthread_join(hilos[i], NULL);    // espera a que cada hilo termine
    }
    return 0;
}
```

Se compila enlazando la biblioteca: `gcc pedidos.c -o pedidos -pthread`. La salida tiene las tres líneas en un orden **cualquiera**, distinto en cada ejecución: el sistema decide qué hilo corre cuándo.

Fíjate en `&ids[i]`: cada hilo recibe la dirección de **su propio** elemento. El error clásico es pasar `&i`, la dirección de la variable del bucle: cuando el hilo llega a leerla, `i` ya ha cambiado, y varios hilos procesan el mismo pedido.

### Terminar: `join`, `detach` y `pthread_exit`

Un hilo termina al volver de su función o al llamar a `pthread_exit(valor)`. Igual que con los procesos, alguien tiene que liberar sus recursos:

| Opción | Qué significa | Cuándo |
|---|---|---|
| `pthread_join(hilo, &resultado)` | Espera a que termine y recoge lo que devolvió | Cuando el resultado importa o hay que esperar al final |
| `pthread_detach(hilo)` | Nadie lo esperará; el sistema libera sus recursos al terminar | Hilos independientes, como el de cada cliente de un servidor |

Un hilo que no se hace ni `join` ni `detach` deja recursos sin liberar al terminar, el equivalente a un proceso zombi.

Para devolver un resultado, el hilo devuelve un puntero a memoria que **siga existiendo** cuando termine (memoria dinámica, nunca una variable local de la función):

```c
void *contar_pendientes(void *arg) {
    int *total = malloc(sizeof *total);
    *total = consultar_pendientes();
    return total;                     // o pthread_exit(total)
}

void *resultado;
pthread_join(hilo, &resultado);
printf("Pendientes: %d\n", *(int *)resultado);
free(resultado);
```

## El problema: condiciones de carrera

Este programa parece correcto y no lo es:

```c
int pedidos_procesados = 0;          // compartida por todos los hilos

void *trabajar(void *arg) {
    for (int i = 0; i < 100000; i++) {
        pedidos_procesados++;
    }
    return NULL;
}
```

Con cuatro hilos, el resultado esperado es 400000. El real es un número menor y distinto en cada ejecución. `pedidos_procesados++` no es una operación indivisible: son tres pasos (leer, sumar, escribir), y si dos hilos leen el mismo valor a la vez, los dos escriben el mismo resultado y se pierde un incremento. Esto es una **condición de carrera**, y el trozo de código que no debe ejecutar más de un hilo a la vez se llama **sección crítica**.

## Mutex: exclusión mutua

Un mutex es un candado: solo un hilo puede tenerlo cerrado. Quien intenta cerrarlo mientras otro lo tiene se queda dormido (sin consumir CPU) hasta que se abre.

```c
pthread_mutex_t mutex_contador = PTHREAD_MUTEX_INITIALIZER;
int pedidos_procesados = 0;

void *trabajar(void *arg) {
    for (int i = 0; i < 100000; i++) {
        pthread_mutex_lock(&mutex_contador);
        pedidos_procesados++;                    // sección crítica
        pthread_mutex_unlock(&mutex_contador);
    }
    return NULL;
}
```

Ahora el resultado es siempre 400000. Las piezas:

- **Inicialización**: `PTHREAD_MUTEX_INITIALIZER` para mutex globales o estáticos; `pthread_mutex_init(&m, NULL)` para los creados en tiempo de ejecución, que después se liberan con `pthread_mutex_destroy(&m)`.
- **`pthread_mutex_trylock`**: intenta cerrar sin esperar. Devuelve `0` si lo consigue y un error (`EBUSY`) si está ocupado, para hacer otra cosa en lugar de bloquearse.
- **Toda salida de la sección crítica abre el candado**, incluidos los `return` y los caminos de error. Un `unlock` olvidado bloquea para siempre al siguiente hilo.

## Variables de condición: esperar a que algo pase

Un mutex protege un dato, pero no sirve para **esperar** a que ese dato cambie. Un hilo consumidor que mira en bucle si hay pedidos nuevos gasta CPU sin hacer nada (*espera activa*). Una variable de condición le permite dormir hasta que otro hilo le avise.

El patrón productor-consumidor con una cola de pedidos:

```c
pthread_mutex_t mutex_cola = PTHREAD_MUTEX_INITIALIZER;
pthread_cond_t  hay_pedidos = PTHREAD_COND_INITIALIZER;
int pendientes = 0;

void *consumidor(void *arg) {
    while (1) {
        pthread_mutex_lock(&mutex_cola);
        while (pendientes == 0) {                     // SIEMPRE while, no if
            pthread_cond_wait(&hay_pedidos, &mutex_cola);
        }
        pendientes--;
        pthread_mutex_unlock(&mutex_cola);
        procesar_un_pedido();                          // fuera del candado
    }
}

void anadir_pedido(void) {                             // lo llama el productor
    pthread_mutex_lock(&mutex_cola);
    pendientes++;
    pthread_cond_signal(&hay_pedidos);                 // despierta a un consumidor
    pthread_mutex_unlock(&mutex_cola);
}
```

Qué hace `pthread_cond_wait`: **abre el mutex y duerme** en una sola operación atómica, y al despertar vuelve a cerrar el mutex antes de continuar. Por eso se llama siempre con el mutex cerrado.

Por qué `while` y no `if`: un hilo puede despertar sin que la condición se cumpla (los llamados *spurious wakeups*), o puede que otro consumidor se le adelante y se lleve el pedido. El `while` vuelve a comprobar la condición después de cada despertar.

`pthread_cond_signal` despierta a **un** hilo que espera; `pthread_cond_broadcast` despierta a **todos** (útil al apagar, para que todos los consumidores vean que deben terminar).

## Semáforos: contar recursos

Un semáforo es un contador que nunca baja de cero. `sem_wait` lo decrementa (y se bloquea si está a cero); `sem_post` lo incrementa (y despierta a un hilo que espere). Encaja cuando hay **N unidades** de un recurso: por ejemplo, limitar a 5 las conexiones simultáneas a la base de datos.

```c
#include <semaphore.h>

sem_t conexiones_libres;

int main(void) {
    sem_init(&conexiones_libres, 0, 5);   // 0 = compartido entre hilos; valor inicial 5
    /* ... crear hilos ... */
    sem_destroy(&conexiones_libres);
}

void *atender(void *arg) {
    sem_wait(&conexiones_libres);         // ocupa una de las 5 (o espera)
    consultar_base_de_datos();
    sem_post(&conexiones_libres);         // la devuelve
    return NULL;
}
```

Con valor inicial 1, un semáforo se comporta como un mutex; la diferencia es que un mutex debe abrirlo el mismo hilo que lo cerró, y un semáforo puede incrementarlo cualquiera. El segundo argumento de `sem_init` a `1` permite compartirlo entre procesos (en memoria compartida).

| Herramienta | Para qué |
|---|---|
| Mutex | Que solo un hilo toque un dato a la vez |
| Variable de condición | Dormir hasta que un dato protegido cumpla algo |
| Semáforo | Limitar a N el uso simultáneo de un recurso, o señalizar entre hilos |

---

## Errores frecuentes

- **Pasar `&i` del bucle a `pthread_create`.** Varios hilos acaban leyendo el mismo valor. Pasa un elemento de un *array* o memoria propia de cada hilo.
- **Olvidar `-pthread` al compilar.** Errores de enlace del tipo `undefined reference to pthread_create`.
- **Interbloqueo (*deadlock*).** El hilo A tiene el mutex 1 y espera el 2; el hilo B tiene el 2 y espera el 1. Ninguno avanza nunca. Se evita cerrando siempre los mutex en el mismo orden.
- **`if` en lugar de `while` alrededor de `pthread_cond_wait`.** Funciona casi siempre y falla de forma intermitente con varios consumidores.

## Buenas prácticas avanzadas

- **Haz las secciones críticas lo más cortas posible.** Dentro del candado, solo lo imprescindible para leer o modificar el dato compartido; el trabajo lento (E/S, cálculos, `printf`) va fuera. Un mutex que cubre una consulta a base de datos convierte un servidor multihilo en uno de un solo hilo con más pasos.
- **Define un orden global de bloqueo y documéntalo.** Con más de un mutex, el interbloqueo no es una posibilidad remota: es cuestión de carga. Establecer «siempre `mutex_tabla` antes que `mutex_log`» y respetarlo en todo el código elimina la causa por construcción.
- **Prueba con ThreadSanitizer.** Compilar con `-fsanitize=thread` (en GCC y Clang) detecta condiciones de carrera al ejecutar, incluidas las que no se manifiestan en tu máquina. Las carreras son, por naturaleza, errores que las pruebas normales no reproducen.
- **No compartas lo que puedas copiar.** Cada dato compartido es una sección crítica más. Si cada hilo puede trabajar con su propia copia (sus contadores locales, sumados al final con un solo `join`), no hace falta ningún candado y el programa escala mejor.

## Documentación oficial

- [man7.org: `pthreads(7)`](https://man7.org/linux/man-pages/man7/pthreads.7.html) — visión general de la biblioteca en Linux, con enlaces a cada función (`pthread_create(3)`, `pthread_mutex_lock(3p)`, `pthread_cond_wait(3p)`, `sem_overview(7)`).

## Recursos didácticos

- [Material original de referencia](material-original/ManualThreads.pdf) — la chuleta en catalán con cada función de hilos, mutex, variables de condición y semáforos.
- [The Deadlock Empire](https://deadlockempire.github.io/) — un juego en el navegador donde haces de planificador malicioso para romper programas concurrentes. La forma más divertida de entender por qué un `if` en lugar de un `while` es un error.

---

*En resumen: los hilos comparten la memoria del proceso, y eso los hace ligeros y peligrosos a la vez — protege cada dato compartido con un mutex, espera condiciones con `pthread_cond_wait` dentro de un `while`, y usa semáforos para contar recursos.*
