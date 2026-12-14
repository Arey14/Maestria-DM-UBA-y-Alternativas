# Redes Neuronales

[← Volver al índice principal](../../README.md) · [Mapa de Competencias](../../MAPA_DE_COMPETENCIAS.md)

## Ficha de la materia

| Campo | Detalle |
| --- | --- |
| **Código oficial** | `MDM0200011` |
| **Ciclo** | Electiva / Optativa (Maestría) |
| **Carga horaria** | 64 hs (30 hs de teoría + 34 hs de práctica) |
| **Docentes** | Dr. Waldo Hasperué, Dr. Facundo Quiroga *(según ficha web oficial)* |
| **Modalidad** | Clase invertida con implementaciones prácticas en Python y autoevaluaciones por clase |
| **Fuente oficial** | [Programa oficial (PDF)](./RN.pdf) · [Ficha en datamininguba.com.ar](https://datamininguba.com.ar/datamining/redes-neuronales/) |

## Objetivos y enfoque

Presentar las arquitecturas clásicas y modernas de Redes Neuronales aplicadas al área de la Minería de Datos, con énfasis en la resolución de problemas de clasificación y predicción y casos de estudio sobre análisis de imágenes, sonido y video. La primera mitad del curso cubre los modelos neuronales clásicos desde una perspectiva histórica y matemática; la segunda mitad profundiza en arquitecturas y técnicas modernas de *Deep Learning*, implementando los algoritmos en Python sin tratarlos como una "caja negra".

## Programa analítico

*(Programa principal según [RN.pdf](./RN.pdf))*

1. **Introducción a las Redes Neuronales Artificiales**
   - Fundamentos biológicos e historia de las redes neuronales artificiales.
   - Características y comparación del mecanismo de resolución de problemas respecto de la computación convencional.
2. **Los primeros modelos computacionales**
   - La neurona artificial: estructura básica, aprendizaje y tipos de problemas que puede resolver.
   - **Perceptrón:** descripción del modelo y clasificación lineal.
   - **Adaline:** entrenamiento de un combinador lineal mediante la regla delta; diferencias con el Perceptrón.
   - **Neurona no lineal:** funciones de transferencia sigmoides y relación con los modelos anteriores.
   - Regresión lineal y regresión logística formuladas como una red neuronal; descenso de gradiente.
3. **Perceptrón Multicapa (MLP)**
   - Arquitectura *feedforward*.
   - Regla delta generalizada y algoritmo de entrenamiento *backpropagation*.
   - Incorporación del término de momento (*momentum*).
   - Capacidad de generalización; resolución de problemas de clasificación y predicción.
4. **Redes Neuronales Profundas (Deep Learning)**
   - *Backpropagation* para redes profundas.
   - Grafo de computación y lenguajes tensoriales.
   - Capas especializadas: *Batch Normalization* y *Dropout*.
5. **Redes Convolucionales (CNN)**
   - Procesamiento digital de imágenes, espacios de color y operaciones sobre imágenes.
   - Capas convolucionales y *max-pooling*; visualización de representaciones internas de la red.
   - Arquitecturas convolucionales avanzadas: **VGG**, **ResNet**, *All-Convolutional*, *Global Average Pooling*, convoluciones separables en profundidad, bloques *bottleneck* y bloques residuales.
   - Aplicaciones en audio, video, texto y series temporales.
6. **Temas avanzados de entrenamiento y regularización**
   - Algoritmos de optimización: *Momentum*, **ADAM**, **RMSProp**.
   - Algoritmos de inicialización de pesos: Normal, **Kaiming/He**, **Glorot/Xavier**.
   - Técnicas de regularización en redes neuronales.
7. **Modelos avanzados (Representaciones, Generativos y Secuenciales)**
   - **Autoencoders (Auto-codificadores):** espacio de *embedding*, entrenamiento, evaluación y aplicaciones en compresión y remoción de ruido (*denoising*) en imágenes.
   - **Redes Generativas Adversarias (GANs):** generador, discriminador, funciones de error, algoritmo de entrenamiento, equilibrio y colapso de modos (*mode collapse*).
   - **Redes Recurrentes (RNN):** *Backpropagation Through Time* (BPTT), arquitecturas *uno a uno*, *uno a muchos*, *muchos a uno* y aplicaciones secuenciales.

> **Nota complementaria (ficha web UBA):** El programa histórico publicado en [datamininguba.com.ar](https://datamininguba.com.ar/datamining/redes-neuronales/) también contempla variantes competitivas (*Mapas Auto-Organizativos — SOM*, *GSOM*, redes de contrapropagación), algoritmos evolutivos y neuroevolución (*SANE*, *HSANE*) y máquinas de Boltzmann / *Deep Belief Networks*.

## Conceptos, técnicas y herramientas clave

- **Arquitecturas:** Perceptrón, Adaline, MLP, CNN (VGG, ResNet, convoluciones separables en profundidad), Autoencoders, GANs, RNN.
- **Entrenamiento y optimización:** Descenso de gradiente, *Backpropagation*, BPTT, *Momentum*, ADAM, RMSProp, inicialización Xavier/Glorot y He/Kaiming.
- **Regularización y capas:** *Batch Normalization*, *Dropout*, *Global Average Pooling*, bloques residuales y *bottleneck*.
- **Dominios de aplicación y herramientas:** Visión por computadora (imágenes/video), audio, texto, series temporales; programación en **Python** con grafos de computación y frameworks/lenguajes tensoriales.

## Bibliografía oficial

### Bibliografía básica
- Isasi Viñuela y Galván León. *Redes de Neuronas Artificiales. Un enfoque práctico*. Prentice Hall, 2004.
- Michael Nielsen. *Neural Networks and Deep Learning* ([en línea](http://neuralnetworksanddeeplearning.com/)).
- Ian Goodfellow, Yoshua Bengio y Aaron Courville. *Deep Learning*. MIT Press, 2016.
- François Chollet. *Deep Learning with Python*. Manning, 2017.

### Bibliografía complementaria
- Sarah Guido y Andreas Müller. *Introduction to Machine Learning with Python*. O'Reilly Media, 2016.
- Jason Bell. *Machine Learning: Hands-On for Developers and Technical Professionals*. Wiley, 2015.
- Gérard Dreyfus. *Neural Networks*. Springer-Verlag, 2005.
- Freeman y Skapura. *Redes Neuronales. Algoritmos, aplicaciones y técnicas de programación*. Addison-Wesley / Díaz de Santos, 1993.
