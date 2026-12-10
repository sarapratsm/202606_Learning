# VAE y GAN

## ¿Qué es?

Son las dos familias de modelos generativos que precedieron a la difusión y que siguen dentro de ella. Un **VAE** (*Variational Autoencoder*) aprende a comprimir imágenes en un espacio pequeño y ordenado, el **espacio latente**, y a reconstruirlas desde ahí. Una **GAN** (*Generative Adversarial Network*) enfrenta dos redes: una que genera imágenes falsas y otra que intenta distinguirlas de las reales, hasta que la primera engaña a la segunda.

## ¿Por qué existe?

Una red de clasificación aprende a responder «esto es una zapatilla». Un modelo generativo tiene que hacer lo contrario: **producir** una zapatilla que no existía. El problema es que no hay una respuesta correcta con la que comparar: cualquier zapatilla verosímil vale.

Cada familia resolvió ese problema de una forma:

- El **VAE** lo convierte en un problema de compresión: si la red aprende a reconstruir zapatillas reales desde un código pequeño, y ese código está bien ordenado, basta con elegir un código nuevo para obtener una zapatilla nueva.
- La **GAN** se inventa la respuesta correcta: en lugar de una fórmula que diga qué es «verosímil», entrena una segunda red que lo juzga.

Conocerlas importa aunque hoy generes con difusión: el VAE es la pieza que comprime y descomprime la imagen en Stable Diffusion (lo explica [Modelos de difusión](Modelos-de-Difusion.md)), y las GAN siguen siendo la opción rápida para tareas concretas como ampliar resolución o retocar caras.

> Si vienes de backend, piensa en el VAE como un formato de compresión con pérdida (un JPEG) que además ha aprendido qué es lo importante de una imagen, y en la GAN como un sistema de pruebas adversarias: un falsificador y un inspector que mejoran juntos.

## ¿Cuándo y para qué se usa?

| Familia | Usos habituales hoy |
|---|---|
| VAE | Comprimir imágenes para que otro modelo trabaje en el latente (Stable Diffusion), detectar anomalías (lo que el VAE no sabe reconstruir es raro), generar variaciones suaves, explorar un espacio de diseños |
| GAN | Superresolución (ESRGAN), restauración de caras (GFPGAN), transferencia de estilo entre dominios (foto ↔ pintura), generación muy rápida en un dominio estrecho (StyleGAN con caras) |

El ejemplo de toda la ficha es **Fashion-MNIST**: 70.000 imágenes de 28×28 píxeles en escala de grises de prendas de una tienda (camisetas, pantalones, zapatillas, bolsos...), en diez categorías. Es pequeño, se entrena en minutos sin GPU, y es justo el tipo de catálogo para el que tiene sentido generar variaciones.

---

## Del autoencoder al VAE

### El autoencoder: comprimir y reconstruir

Un **autoencoder** son dos redes en serie:

```text
imagen 28×28 (784 números) ──► CODIFICADOR ──► código z (p. ej. 16 números) ──► DECODIFICADOR ──► imagen reconstruida
```

Se entrena para que la salida se parezca a la entrada. Como el código es mucho más pequeño que la imagen, la red está obligada a quedarse con lo esencial («zapatilla, caña baja, suela clara») y descartar el resto.

El problema para generar: el espacio de códigos que aprende un autoencoder normal está **desordenado**. Las zapatillas quedan en unas zonas, las camisetas en otras, y entre medias hay huecos que no corresponden a nada. Si eliges un código al azar, lo más probable es que caiga en un hueco y el decodificador produzca una mancha.

### El VAE: un espacio latente ordenado

El VAE cambia una cosa: el codificador ya no devuelve **un punto**, sino una **distribución** (una media `μ` y una desviación `σ` por dimensión). Durante el entrenamiento se toma una muestra al azar de esa distribución y se decodifica. Y se añade a la función de pérdida un término que obliga a que esas distribuciones se parezcan a una normal estándar.

La pérdida tiene dos partes que tiran en direcciones opuestas:

| Término | Qué exige | Qué pasa si domina |
|---|---|---|
| **Reconstrucción** | Que la imagen decodificada se parezca a la original | Espacio desordenado, como un autoencoder normal |
| **Divergencia KL** | Que cada distribución se parezca a una normal centrada en 0 | Reconstrucciones borrosas, todo se parece a todo |

El equilibrio produce un espacio latente **continuo**: códigos cercanos dan imágenes parecidas, y cualquier punto que saques de una normal estándar cae en una zona que el decodificador sabe interpretar. Ese es el espacio latente del que se habla en difusión: comprimido, ordenado y transitable.

### Un VAE en PyTorch

El codificador devuelve media y logaritmo de la varianza; el decodificador hace el camino inverso:

```python
import torch
from torch import nn
import torch.nn.functional as F

class VAE(nn.Module):
    def __init__(self, dim_latente=16):
        super().__init__()
        self.codificador = nn.Sequential(nn.Flatten(), nn.Linear(784, 256), nn.ReLU())
        self.media = nn.Linear(256, dim_latente)
        self.log_var = nn.Linear(256, dim_latente)
        self.decodificador = nn.Sequential(
            nn.Linear(dim_latente, 256), nn.ReLU(),
            nn.Linear(256, 784), nn.Sigmoid(),
        )

    def forward(self, x):
        h = self.codificador(x)
        mu, log_var = self.media(h), self.log_var(h)
        z = mu + torch.exp(0.5 * log_var) * torch.randn_like(mu)   # truco de reparametrización
        return self.decodificador(z).view(-1, 1, 28, 28), mu, log_var
```

La línea marcada es el **truco de reparametrización**: en vez de «muestrear de la distribución», que no se puede derivar, se escribe la muestra como `μ + σ · ruido`. Así el error puede propagarse hacia atrás hasta `μ` y `σ`, y la red aprende.

La pérdida suma los dos términos de la tabla:

```python
def perdida_vae(reconstruida, original, mu, log_var):
    reconstruccion = F.binary_cross_entropy(reconstruida, original, reduction="sum")
    kl = -0.5 * torch.sum(1 + log_var - mu.pow(2) - log_var.exp())
    return reconstruccion + kl
```

Tras unas pocas épocas sobre Fashion-MNIST, **generar** es descartar el codificador y decodificar puntos al azar:

```python
with torch.no_grad():
    z = torch.randn(8, 16)                    # 8 códigos de una normal estándar
    prendas_nuevas = modelo.decodificador(z).view(-1, 1, 28, 28)
```

El resultado son ocho prendas que no existen en el conjunto de datos: reconocibles como camisetas, zapatillas o bolsos, y algo borrosas. Esa borrosidad es la firma del VAE, y viene del término KL y de la pérdida de reconstrucción por píxel, que premia el «promedio» de las posibilidades.

### Recorrer el espacio latente

La propiedad más útil de un espacio latente ordenado es que se puede **interpolar**: tomar el código de una zapatilla y el de una bota y recorrer la línea entre ambos.

```python
z_zapatilla, z_bota = codificar(zapatilla), codificar(bota)
pasos = [z_zapatilla + t * (z_bota - z_zapatilla) for t in torch.linspace(0, 1, 6)]
transicion = [modelo.decodificador(z) for z in pasos]
```

Qué devuelve: seis imágenes en las que la zapatilla va ganando caña hasta convertirse en bota, sin saltos. Con un autoencoder normal, los pasos intermedios serían ruido.

## Las GAN: un generador contra un discriminador

### La idea

Una GAN no tiene codificador. Tiene dos redes que se entrenan a la vez:

- El **generador** recibe un vector de ruido y produce una imagen.
- El **discriminador** recibe una imagen (real del catálogo o falsa del generador) y devuelve la probabilidad de que sea real.

```text
ruido z ──► GENERADOR ──► imagen falsa ──┐
                                          ├──► DISCRIMINADOR ──► ¿real o falsa?
            imagen real del catálogo ─────┘
```

Se entrenan por turnos con objetivos opuestos: el discriminador mejora en distinguir, y el generador mejora en engañarlo. Si todo va bien, al final el generador produce imágenes que el discriminador no sabe separar de las reales.

### El bucle de entrenamiento

Lo esencial cabe en dos pasos por lote:

```python
criterio = nn.BCELoss()

for reales, _ in cargador:
    n = reales.size(0)
    falsas = generador(torch.randn(n, 64))

    # 1. Discriminador: reales → 1, falsas → 0
    opt_d.zero_grad()
    perdida_d = criterio(discriminador(reales), torch.ones(n, 1)) + \
                criterio(discriminador(falsas.detach()), torch.zeros(n, 1))
    perdida_d.backward()
    opt_d.step()

    # 2. Generador: quiere que el discriminador diga 1 ante sus falsas
    opt_g.zero_grad()
    perdida_g = criterio(discriminador(falsas), torch.ones(n, 1))
    perdida_g.backward()
    opt_g.step()
```

Qué hace cada paso: el primero entrena al inspector con ejemplos de las dos clases (el `.detach()` evita que ese paso modifique al generador); el segundo entrena al falsificador usando al inspector como función de pérdida.

Las imágenes de una GAN bien entrenada son **nítidas**, mucho más que las de un VAE, porque el discriminador castiga precisamente la borrosidad: una imagen borrosa es fácil de detectar como falsa.

### Por qué son difíciles de entrenar

El equilibrio entre dos redes que compiten es frágil. Los tres problemas clásicos:

- **Colapso de modos** (*mode collapse*): el generador descubre que unas pocas imágenes (por ejemplo, siempre la misma camiseta) engañan bien al discriminador y deja de producir variedad. Generas mil prendas y son tres.
- **Discriminador demasiado bueno**: si aprende mucho más rápido, rechaza todo con seguridad total y el generador deja de recibir información útil para mejorar.
- **Sin una medida de progreso clara**: las pérdidas de las dos redes oscilan sin indicar si las imágenes mejoran. Hay que mirar muestras o usar métricas externas como FID.

Es exactamente lo que menciona [Modelos de difusión](Modelos-de-Difusion.md) como motivo para abandonar las GAN en la generación general: la difusión se entrena con una pérdida simple y estable, sin adversario.

## Comparación

| | VAE | GAN | Difusión |
|---|---|---|---|
| Calidad de imagen | Borrosa | Nítida | Nítida |
| Variedad | Alta | Riesgo de colapso de modos | Alta |
| Estabilidad del entrenamiento | Estable | Frágil | Estable |
| Velocidad al generar | Una pasada | Una pasada | Decenas de pasos |
| Espacio latente explorable | Sí, por diseño | Sí, pero sin codificador para llevar una imagen real a él | No directamente |
| Papel actual | Compresor dentro de Stable Diffusion | Superresolución, caras, tareas rápidas | Generación general |

---

## Buenas prácticas avanzadas

- **Vigila el término KL durante el entrenamiento del VAE.** Si cae a casi cero, el decodificador ha aprendido a ignorar el código (*posterior collapse*) y todas las muestras salen iguales. La solución habitual es empezar con el peso del término KL en 0 y subirlo poco a poco durante las primeras épocas (*KL annealing*).
- **No juzgues una GAN por sus pérdidas.** Que la pérdida del generador baje no significa que las imágenes mejoren: puede significar que el discriminador se ha estancado. Guarda una rejilla de muestras con el **mismo ruido fijo** en cada época y compárala; es la única forma fiable de ver el progreso y de detectar el colapso de modos pronto.
- **Usa el VAE de un modelo ya entrenado en lugar de entrenar el tuyo, salvo que tu dominio sea muy distinto.** Los VAE de Stable Diffusion están entrenados con cientos de millones de imágenes; uno propio solo compensa con imágenes muy alejadas de lo habitual (radiografías, planos técnicos), y entonces hay que comprobar con cuidado qué detalles pierde al reconstruir.
- **Para detectar anomalías, mide el error de reconstrucción por zona, no global.** Un VAE entrenado con productos correctos reconstruye mal los defectuosos, pero un defecto pequeño se diluye en el error medio de toda la imagen. Comparar el mapa de error por píxel localiza el defecto y lo hace detectable.

## Documentación oficial

- [*Auto-Encoding Variational Bayes*](https://arxiv.org/abs/1312.6114) (Kingma y Welling, 2013) — el artículo que introduce el VAE y el truco de reparametrización.
- [*Generative Adversarial Networks*](https://arxiv.org/abs/1406.2661) (Goodfellow et al., 2014) — el artículo original de las GAN, corto y legible.
- [Tutorial DCGAN de PyTorch](https://pytorch.org/tutorials/beginner/dcgan_faces_tutorial.html) — una GAN convolucional completa y comentada, con los trucos de arquitectura que hacen que entrene de forma estable.

## Recursos didácticos

- [GAN Lab](https://poloclub.github.io/ganlab/) — visualización interactiva en el navegador de una GAN entrenándose en dos dimensiones: se ve al discriminador dibujar su frontera y al generador perseguirla, y se puede provocar el colapso de modos.
- [Fashion-MNIST](https://github.com/zalandoresearch/fashion-mnist) — el conjunto de datos de esta ficha, disponible directamente en `torchvision.datasets.FashionMNIST`.

---

*En resumen: el VAE aprende un espacio latente ordenado donde cualquier punto es una imagen plausible, a cambio de cierta borrosidad; la GAN produce imágenes nítidas enfrentando a un falsificador con un inspector, a cambio de un entrenamiento frágil — y la difusión moderna se quedó con el VAE como compresor y dejó atrás la pelea.*
