# CVAE (VAE condicional)

## ¿Qué es?

Un CVAE (*Conditional Variational Autoencoder*) es un [VAE](VAE-y-GAN.md) al que se le da, además de la imagen, una **condición**: una etiqueta o dato que dice qué tipo de imagen es. Al generar, la condición se elige: en lugar de «dame una prenda cualquiera», se pide «dame una zapatilla».

## ¿Por qué existe?

Un VAE normal genera muestras al azar de todo lo que ha aprendido. Con el catálogo de Fashion-MNIST, decodificar un punto aleatorio del espacio latente produce una camiseta, un bolso o una sandalia, y no hay forma directa de pedir cuál. Para obtener una zapatilla habría que generar muchas y quedarse con las que lo son, o buscar a mano en qué zona del espacio latente viven las zapatillas.

El CVAE resuelve esto dando la etiqueta tanto al codificador como al decodificador. El modelo aprende a separar **lo que dice la etiqueta** (qué prenda es) de **lo que no dice** (el estilo concreto: ancho, grosor, contraste), y ese segundo aspecto es lo que queda en el espacio latente.

> Es la misma idea que el *prompt* de un modelo de difusión o el mapa de [ControlNet](ControlNet.md): una entrada extra que no describe la imagen entera, pero dirige la generación hacia lo que se pide. El CVAE es su versión más simple.

## ¿Cuándo y para qué se usa?

- **Generar ejemplos de una clase concreta**: más imágenes de una categoría con pocos ejemplos para entrenar otro modelo (aumento de datos).
- **Separar contenido y estilo**: mantener el «estilo» de una imagen (su código latente) y cambiar la clase, o al revés.
- **Como pieza didáctica**: es la forma más pequeña de entender qué significa condicionar un modelo generativo, el concepto que luego reaparece en todos los modelos modernos.

---

## Qué cambia respecto al VAE

Solo dos líneas de la arquitectura: la condición se **concatena** a la entrada del codificador y al código latente que recibe el decodificador.

```text
imagen + etiqueta ──► CODIFICADOR ──► μ, σ ──► z
                                                │
                                   z + etiqueta ──► DECODIFICADOR ──► imagen
```

La etiqueta se representa en *one-hot*: un vector de 10 posiciones (una por categoría) con un 1 en la que corresponde. «Zapatilla» es la categoría 7 en Fashion-MNIST, así que su vector es `[0,0,0,0,0,0,0,1,0,0]`.

La pérdida no cambia: reconstrucción + divergencia KL, igual que en el VAE.

## Implementación

Partiendo del VAE de [VAE y GAN](VAE-y-GAN.md), las capas de entrada crecen en 10 (el tamaño de la etiqueta) y el `forward` recibe la etiqueta:

```python
import torch
from torch import nn
import torch.nn.functional as F

N_CLASES = 10

class CVAE(nn.Module):
    def __init__(self, dim_latente=16):
        super().__init__()
        self.codificador = nn.Sequential(nn.Linear(784 + N_CLASES, 256), nn.ReLU())
        self.media = nn.Linear(256, dim_latente)
        self.log_var = nn.Linear(256, dim_latente)
        self.decodificador = nn.Sequential(
            nn.Linear(dim_latente + N_CLASES, 256), nn.ReLU(),
            nn.Linear(256, 784), nn.Sigmoid(),
        )

    def forward(self, x, etiquetas):
        c = F.one_hot(etiquetas, N_CLASES).float()
        h = self.codificador(torch.cat([x.view(-1, 784), c], dim=1))
        mu, log_var = self.media(h), self.log_var(h)
        z = mu + torch.exp(0.5 * log_var) * torch.randn_like(mu)
        salida = self.decodificador(torch.cat([z, c], dim=1))
        return salida.view(-1, 1, 28, 28), mu, log_var
```

El bucle de entrenamiento es el del VAE, pasando las etiquetas que ya trae el conjunto de datos:

```python
from torchvision import datasets, transforms
from torch.utils.data import DataLoader

datos = datasets.FashionMNIST("datos", train=True, download=True, transform=transforms.ToTensor())
cargador = DataLoader(datos, batch_size=128, shuffle=True)
modelo = CVAE()
optimizador = torch.optim.Adam(modelo.parameters(), lr=1e-3)

for epoca in range(10):
    for imagenes, etiquetas in cargador:
        reconstruidas, mu, log_var = modelo(imagenes, etiquetas)
        perdida = F.binary_cross_entropy(reconstruidas, imagenes, reduction="sum") \
                  - 0.5 * torch.sum(1 + log_var - mu.pow(2) - log_var.exp())
        optimizador.zero_grad()
        perdida.backward()
        optimizador.step()
```

## Generar por clase

Para generar, igual que en el VAE, se descarta el codificador y se decodifica un punto aleatorio; la diferencia es que ahora se elige la etiqueta:

```python
ZAPATILLA = 7

with torch.no_grad():
    z = torch.randn(8, 16)
    etiqueta = F.one_hot(torch.full((8,), ZAPATILLA), N_CLASES).float()
    zapatillas = modelo.decodificador(torch.cat([z, etiqueta], dim=1)).view(-1, 1, 28, 28)
```

Qué devuelve: ocho zapatillas distintas. Todas son zapatillas porque lo fija la etiqueta; son distintas entre sí porque cada `z` aleatorio aporta un estilo diferente.

## Separar contenido y estilo

Como la etiqueta ya dice «qué prenda es», el código latente `z` se queda con lo demás: grosor del trazo, tamaño, contraste, inclinación. Eso permite un experimento muy ilustrativo: **fijar `z` y cambiar solo la etiqueta**.

```python
with torch.no_grad():
    z = torch.randn(1, 16).repeat(N_CLASES, 1)              # el mismo estilo diez veces
    todas = F.one_hot(torch.arange(N_CLASES), N_CLASES).float()
    catalogo = modelo.decodificador(torch.cat([z, todas], dim=1)).view(-1, 1, 28, 28)
```

Qué devuelve: las diez categorías del catálogo (camiseta, pantalón, jersey, vestido, abrigo, sandalia, camisa, zapatilla, bolso y botín) dibujadas con el **mismo estilo**: si `z` corresponde a prendas oscuras y anchas, las diez salen oscuras y anchas. Es la demostración directa de que el modelo ha separado el contenido (la etiqueta) del estilo (el latente).

Y al revés: codificar una zapatilla real con su etiqueta, quedarse con su `z` y decodificarlo con la etiqueta «botín» produce un botín con el aspecto de esa zapatilla concreta.

---

## Errores frecuentes

- **Las muestras no respetan la etiqueta.** El decodificador ha aprendido a ignorarla porque el latente ya contiene la información de la clase. Suele pasar con espacios latentes grandes; reducir la dimensión de `z` o subir el peso del término KL obliga al modelo a apoyarse en la etiqueta.
- **Formas distintas al concatenar.** `torch.cat` exige el mismo número de filas: la etiqueta *one-hot* tiene que tener tantas filas como el lote de imágenes o de códigos (`repeat` o `torch.full` con el tamaño del lote).
- **Etiquetas como número en lugar de *one-hot*.** Pasar la categoría como un único valor (7) en vez de un vector hace que el modelo interprete que la categoría 7 está «más cerca» de la 6 que de la 1, lo que no tiene sentido para clases.

## Buenas prácticas avanzadas

- **Comprueba la separación con la rejilla «mismo `z`, todas las etiquetas».** Es la prueba más rápida de que el condicionamiento funciona: si las diez columnas de una fila no comparten estilo, o si varias filas con `z` distintos dan la misma imagen por clase, el modelo no ha separado contenido y estilo. Hazla en cada época, como la rejilla de muestras fijas de una GAN.
- **Usa el CVAE para equilibrar clases antes que para sustituir datos reales.** Generar ejemplos de una categoría con pocos datos ayuda a entrenar un clasificador, pero los ejemplos generados heredan los sesgos y la borrosidad del modelo. Mézclalos en minoría con datos reales y mide en un conjunto de validación solo con datos reales.
- **Cuando la condición no es una clase, cambia la forma de inyectarla, no la idea.** Si la condición es un texto o una imagen (un boceto), el *one-hot* ya no sirve: se codifica con otra red y se inyecta en varias capas del decodificador. Es el camino que lleva de este modelo a la difusión condicionada por texto y a ControlNet, y la idea de fondo es la misma.

## Documentación oficial

- [*Learning Structured Output Representation using Deep Conditional Generative Models*](https://papers.nips.cc/paper/2015/hash/8d55a249e6baa5c06772297520da2051-Abstract.html) (Sohn, Lee y Yan, 2015) — el artículo que formaliza el CVAE.
- [Documentación de `torchvision.datasets.FashionMNIST`](https://pytorch.org/vision/stable/generated/torchvision.datasets.FashionMNIST.html) — cómo cargar el conjunto de datos de la ficha y qué número corresponde a cada categoría.

---

*En resumen: un CVAE es un VAE que recibe también la etiqueta, y con eso se puede pedir qué generar — el modelo aprende a dejar en la etiqueta el «qué» y en el espacio latente el «cómo», la misma separación que hacen después los prompts y ControlNet a gran escala.*
