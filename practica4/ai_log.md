# Registro de Uso de IA

En este documento se registra el uso de IA como apoyo para la 
realización ciertas secciones de la práctica 4.

## Herramienta(s) utilizada(s)

- **Nombre: Gemini, Copilot**
- **Versión / Modelo: 3.6 Flash Gemini**
- **Enlace: https://google.com, https://microsoft.com**

---

## Registro de Interacciones

**Prompt utilizado:**

```
formula para calcular parametros en una CNN y en una MLP
```

**Resultado obtenido:**

```
Para calcular los parámetros entrenables (pesos y sesgos) en una CNN y en una MLP, usa estas fórmulas por capa:
• Capa densa / MLP: \(\text{Parámetros} = (n_{\text{entrada}} \times n_{\text{salida}}) + n_{\text{salida}}\)
• Capa convolucional (CNN 2D): \(\text{Parámetros} = (K_h \times K_w \times C_{\text{entrada}} + 1) \times C_{\text{salida}}\)

Fórmula en una MLP (Perceptrón Multicapa)

Cada neurona de una capa densa (Dense o Fully Connected) se conecta con todas las neuronas de la capa anterior y tiene un sesgo (bias).
\(\text{Parámetros}_{\text{MLP}}=(E\times S)+S=S\times (E+1)\)
• \(E\): Número de entradas (o neuronas de la capa anterior).
• \(S\): Número de neuronas de la capa actual.
• \(E \times S\): Pesos de las conexiones entre capas.
• \(+S\): Un sesgo por cada neurona de salida.
Ejemplo: Una capa con \(100\) entradas y \(32\) neuronas tiene \((100 \times 32) + 32 = 3,232\) parámetros.
Este video explica cómo se combinan entradas, pesos y sesgos en una red neuronal:
8:00
Calculate the output of a simple multi-output neural network
hace 2 años
YouTube · Irving Vasquez

Fórmula en una CNN (Red Neuronal Convolucional)

En una capa convolucional, los filtros comparten pesos en toda la imagen o mapa de características, por lo que el tamaño de la imagen no afecta el número de parámetros.
\(\text{Parámetros}_{\text{Conv}}=(K_{h}\times K_{w}\times C_{\text{in}}\times C_{\text{out}})+C_{\text{out}}\)
• \(K_h, K_w\): Alto y ancho del filtro o kernel (por ejemplo, \(3 \times 3\)).
• \(C_{\text{in}}\): Número de canales de entrada (por ejemplo, \(3\) en una imagen RGB o los filtros de la capa previa).
• \(C_{\text{out}}\): Número de filtros o mapas de características de salida.
• \(+C_{\text{out}}\): Un sesgo por cada filtro.
Notas sobre otras capas de una CNN:
• Pooling y Flatten: Tienen \(0\) parámetros.
• Capas densas al final: Se calculan con la fórmula de la MLP.
• Batch Normalization: Suele aportar \(4 \times C_{\text{in}}\) parámetros en total (\(2\) entrenables —gamma y beta— y \(2\) no entrenables —media y varianza acumuladas—).
Ejemplo: Una capa convolucional con \(64\) filtros de \(3 \times 3\) sobre una entrada RGB (\(3\) canales) tiene \((3 \times 3 \times 3 \times 64) + 64 = 1,728 + 64 = 1,792\) parámetros.
```

**Uso que se le dio / Observaciones:**

Simplemente teórico.

---



**Prompt utilizado:**

```
oye en un entorno de conda que voy a utilizar en visual studio code como instalos las siguientes bibliotecas:
torch, torchvision, numpy, matplotlib, IPython.display.
```

**Resultado obtenido:**

```
Para instalar esas bibliotecas en tu entorno de Conda y usarlas en Visual Studio Code, activa el entorno y ejecuta los comandos de instalación desde la terminal.

1. Crea y activa tu entorno de Conda

Abre una terminal (en Windows usa Anaconda Prompt, en Mac/Linux tu terminal normal) y ejecuta:
bash
# Crea un entorno nuevo (opcional, si aún no tienes uno)
conda create -n mi_entorno python=3.11 -y

# Activa el entorno
conda activate mi_entorno
Usa el código con precaución.

2. Instala las bibliotecas

Ten en cuenta dos detalles importantes sobre los nombres de los paquetes:
• IPython.display viene incluido dentro del paquete ipython.
• ipykernel es necesario para que Visual Studio Code reconozca el entorno si vas a usar Jupyter Notebooks (.ipynb).

Opción A: Si solo usarás CPU (la más ligera y rápida)

bash
conda install pytorch torchvision cpuonly -c pytorch -y
conda install numpy matplotlib ipython ipykernel -c conda-forge -y
Usa el código con precaución.

Opción B: Si tienes tarjeta gráfica NVIDIA (GPU con CUDA)

bash
conda install pytorch torchvision pytorch-cuda=12.1 -c pytorch -c nvidia -y
conda install numpy matplotlib ipython ipykernel -c conda-forge -y
Usa el código con precaución.
(Si prefieres instalar con pip dentro del entorno ya activado, puedes usar pip install torch torchvision numpy matplotlib ipython ipykernel).

3. Selecciona el entorno en Visual Studio Code

1. Abre tu proyecto en VS Code.
2. Presiona Ctrl + Shift + P (o Cmd + Shift + P en Mac).
3. Escribe y selecciona Python: Select Interpreter.
4. Elige el intérprete que tiene el nombre de tu entorno (por ejemplo: Python 3.11.x ('mi_entorno')).
	• Si estás en un archivo .ipynb (Notebook), haz clic en Select Kernel en la esquina superior derecha -> Python Environments -> elige mi_entorno.

4. Verifica que todo funcione

Ejecuta este breve código en tu archivo o celda para comprobar que no haya errores:
python
import torch
import torchvision
import numpy as np
import matplotlib.pyplot as plt
from IPython.display import display, clear_output

print("PyTorch:", torch.__version__)
print("GPU disponible:", torch.cuda.is_available())
Usa el código con precaución.

```

**Uso que se le dio / Observaciones:**

Preparación del entorno para la ejecución de la primera parte de la práctica.

---

**Prompt utilizado:**

```
que es la semilla en una CNN y como funciona?
```

**Resultado obtenido:**

```
La semilla aleatoria (random seed) en una CNN es un número inicial (por ejemplo, 42 o 123) que fija el punto de partida de los generadores de números aleatorios para que los resultados del entrenamiento sean reproducibles.

¿Para qué sirve y qué controla exactamente?

Entrenar una red neuronal implica varios procesos al azar. Fijar la semilla garantiza que, cada vez que ejecutes tu código, obtengas exactamente los mismos resultados (misma pérdida, misma precisión y mismos pesos finales).
En una CNN, la semilla controla:
• Inicialización de pesos: Los valores iniciales de los filtros (kernels) y las capas densas se asignan al azar al crear el modelo.
• Mezcla de datos (Shuffle): El orden en que el DataLoader baraja las imágenes en cada época (epoch).
• Aumento de datos (Data Augmentation): Transformaciones aleatorias como rotaciones, recortes o giros horizontales.
• Capas de Dropout: Qué neuronas se apagan aleatoriamente en cada paso del entrenamiento.

¿Cómo funciona por dentro?

Las computadoras no generan números verdaderamente aleatorios, sino pseudoaleatorios: usan una fórmula matemática determinista donde cada número se calcula a partir del anterior.
1. Si no fijas una semilla, el sistema usa una fuente cambiante (como los milisegundos del reloj interno) y cada ejecución genera una secuencia distinta.
2. Si fijas una semilla (por ejemplo, seed = 42), la fórmula siempre arranca desde el mismo valor inicial y produce exactamente la misma secuencia de "números aleatorios".

¿Cómo configurarla en PyTorch?

Como estás trabajando con torch y numpy, debes fijar la semilla en todas las bibliotecas que intervienen para lograr reproducibilidad completa:
python
import random
import numpy as np
import torch

def fijar_semilla(seed=42):
    random.seed(seed)
    np.random.seed(seed)
    torch.manual_seed(seed)
    
    # Si usas GPU (CUDA)
    if torch.cuda.is_available():
        torch.cuda.manual_seed(seed)
        torch.cuda.manual_seed_all(seed)
        # Hace que las operaciones de convolución en GPU sean deterministas
        torch.backends.cudnn.deterministic = True
        torch.backends.cudnn.benchmark = False

fijar_semilla(42)
Usa el código con precaución.
Nota: En GPU, activar deterministic = True y desactivar benchmark asegura la reproducibilidad exacta, pero puede hacer que el entrenamiento sea ligeramente más lento. Por eso se usa principalmente al depurar, comparar modelos o publicar experimentos.

```

**Uso que se le dio / Observaciones:**

Teórico y como ejemplo de código para la realización de la primera parte de la práctica.

---


**Prompt utilizado:**

```
dame un ejemplo de codigo en python con las bibliotecas que te menciones anteiormente, en el que se programe una CNN(red neuronal convolucional), que tenga la siguiente arquitectura base(c1=16, c2=32, k=3, sin BN, sin Dropout).
```

**Resultado obtenido:**

```
Aquí tienes un ejemplo completo y listo para ejecutar en un Jupyter Notebook de VS Code usando torch, torchvision, numpy, matplotlib e IPython.display.
El código implementa una CNN con la arquitectura solicitada (c1=16, c2=32, k=3, sin Batch Normalization y sin Dropout) entrenada con el dataset MNIST (imágenes de 28 × 28 en 1 canal) e incluye un cálculo automático para verificar el total de parámetros.

Código completo en Python (PyTorch)

python
import random
import numpy as np
import torch
import torch.nn as nn
import torch.optim as optim
from torchvision import datasets, transforms
from torch.utils.data import DataLoader
import matplotlib.pyplot as plt
from IPython.display import display, clear_output

# 1. Fijar semilla para reproducibilidad
def fijar_semilla(seed=42):
    random.seed(seed)
    np.random.seed(seed)
    torch.manual_seed(seed)
    if torch.cuda.is_available():
        torch.cuda.manual_seed_all(seed)
        torch.backends.cudnn.deterministic = True
        torch.backends.cudnn.benchmark = False

fijar_semilla(42)
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")

# 2. Definir la arquitectura de la CNN (c1=16, c2=32, k=3, sin BN, sin Dropout)
class CNNBase(nn.Module):
    def __init__(self, in_channels=1, num_classes=10):
        super(CNNBase, self).__init__()
        
        # Bloque convolucional 1: entrada -> 16 canales, kernel 3x3
        # padding=1 mantiene el tamaño espacial (28x28) antes del pooling
        self.conv1 = nn.Conv2d(in_channels=in_channels, out_channels=16, kernel_size=3, padding=1)
        self.relu1 = nn.ReLU()
        self.pool1 = nn.MaxPool2d(kernel_size=2, stride=2)  # Reduce de 28x28 a 14x14
        
        # Bloque convolucional 2: 16 -> 32 canales, kernel 3x3
        self.conv2 = nn.Conv2d(in_channels=16, out_channels=32, kernel_size=3, padding=1)
        self.relu2 = nn.ReLU()
        self.pool2 = nn.MaxPool2d(kernel_size=2, stride=2)  # Reduce de 14x14 a 7x7
        
        # Clasificador (MLP): 32 canales * 7 * 7 = 1568 entradas
        self.flatten = nn.Flatten()
        self.fc1 = nn.Linear(32 * 7 * 7, 128)
        self.relu3 = nn.ReLU()
        self.fc2 = nn.Linear(128, num_classes)

    def forward(self, x):
        x = self.pool1(self.relu1(self.conv1(x)))
        x = self.pool2(self.relu2(self.conv2(x)))
        x = self.flatten(x)
        x = self.relu3(self.fc1(x))
        x = self.fc2(x)
        return x

# Instanciar modelo y verificar parámetros
modelo = CNNBase(in_channels=1, num_classes=10).to(device)

print("Desglose de parámetros entrenables:")
total_params = 0
for nombre, param in modelo.named_parameters():
    if param.requires_grad:
        num = param.numel()
        total_params += num
        print(f" - {nombre:15s}: {num:,}")
print(f"Total de parámetros: {total_params:,}\n")

# 3. Cargar datos (MNIST con torchvision)
transformacion = transforms.Compose([
    transforms.ToTensor(),
    transforms.Normalize((0.1307,), (0.3081,))
])

train_dataset = datasets.MNIST(root='./data', train=True, download=True, transform=transformacion)
train_loader = DataLoader(train_dataset, batch_size=64, shuffle=True)

# 4. Configurar pérdida y optimizador
criterio = nn.CrossEntropyLoss()
optimizador = optim.Adam(modelo.parameters(), lr=0.001)

# 5. Entrenamiento con gráfica en tiempo real (matplotlib + IPython.display)
epocas = 5
historial_loss = []

for epoca in range(epocas):
    modelo.train()
    perdida_epoca = 0.0
    
    for imagenes, etiquetas in train_loader:
        imagenes, etiquetas = imagenes.to(device), etiquetas.to(device)
        
        optimizador.zero_grad()
        salidas = modelo(imagenes)
        perdida = criterio(salidas, etiquetas)
        perdida.backward()
        optimizador.step()
        
        perdida_epoca += perdida.item()
        
    promedio_loss = perdida_epoca / len(train_loader)
    historial_loss.append(promedio_loss)
    
    # Actualizar gráfica dinámicamente en el notebook
    clear_output(wait=True)
    fig, ax = plt.subplots(figsize=(6, 4))
    ax.plot(range(1, len(historial_loss) + 1), historial_loss, marker='o', color='royalblue')
    ax.set_title(f"Entrenamiento CNN (Época {epoca + 1}/{epocas})")
    ax.set_xlabel("Época")
    ax.set_ylabel("Pérdida (Cross-Entropy)")
    ax.grid(True, linestyle='--', alpha=0.6)
    display(fig)
    plt.close(fig)

print(f"Entrenamiento finalizado. Pérdida final: {historial_loss[-1]:.4f}")
Usa el código con precaución.

Resumen de parámetros de esta arquitectura

Si aplicas las fórmulas que vimos al inicio sobre este código (con imágenes MNIST de 1 × 28 × 28):
• conv1: \((3 \times 3 \times 1 \times 16) + 16 = \mathbf{160}\)
• conv2: \((3 \times 3 \times 16 \times 32) + 32 = \mathbf{4,640}\)
• fc1: \((1568 \times 128) + 128 = \mathbf{200,832}\)
• fc2: \((128 \times 10) + 10 = \mathbf{1,290}\)
• Total: 206,922 parámetros



```

**Uso que se le dio / Observaciones:**

Se utilizo este prompt para tener una base de idea para la realización del codigo propio, todo lo que se utilizo en el codigo final y que no se encuentra en este codigo de ejemplo se elijio después de leer la documentación pertinente.

---


## Resumen General del Uso de IA

- **El uso de IA se limitó a información teórica y ciertos códigos muy específicos la mayor parte de las veces la documentación despejo las dudas**