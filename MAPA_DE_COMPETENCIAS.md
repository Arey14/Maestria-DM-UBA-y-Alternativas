# Mapa Transversal de Competencias — Maestría en Data Mining (UBA)

[← Volver al índice principal](./README.md)

Síntesis consolidada de conocimientos, algoritmos, enfoques metodológicos y herramientas cubiertos a lo largo de las **13 materias cursadas** (6 obligatorias + 7 electivas/seminario) de la **Maestría en Explotación de Datos y Descubrimiento del Conocimiento (UBA)**.

---

## 1. Mapa por áreas de conocimiento

### 1.1 Fundamentos Estadísticos y Análisis Multivariado
- Análisis Exploratorio y Confirmatorio de Datos (EDA), diagnósticos de normalidad, gráficos clásicos y visualización multivariada (Chernoff, estrellas, rayos sol, curvas de Andrews).
- Reducción de dimensionalidad y métodos factoriales: Análisis en Componentes Principales (PCA) y Análisis Factorial de Correspondencias (AFC).
- Modelado estadístico paramétrico e inferencial: Máxima Verosimilitud (MLE), regresión lineal simple/múltiple, diagnósticos de influencia y multicolinealidad, regresión logística (binaria, multinomial y ordinal), regularización (*Ridge*, *Lasso*), *PLSR* y tratamiento de datos faltantes.
- Selección y validación rigurosa de modelos: Test de Razón de Verosimilitudes (LRT), devianza, AIC, BIC, RMSEA, KS, Hosmer-Lemeshow, AUC-ROC, curvas *lift* y ganancia, validación cruzada, *Bootstrap* y *Jackknife*.
- **Materias clave:** [Análisis Inteligente de Datos](./01_Obligatorias/01_Analisis_Inteligente_de_Datos/README.md) · [Enfoque Estadístico del Aprendizaje](./01_Obligatorias/06_Enfoque_Estadistico_del_Aprendizaje/README.md)

### 1.2 Inferencia Bayesiana y Modelado Probabilístico
- Actualización bayesiana de creencias: distribuciones *a priori*, verosimilitud, *a posteriori*, *prior/posterior odds* y razones de verosimilitud (*Likelihood Ratio*, Factor de Bayes).
- Simulación estocástica y muestreo: métodos de Monte Carlo y algoritmos MCMC (*Metropolis-Hastings*, *Gibbs Sampling*).
- Modelos gráficos y jerárquicos: Redes Bayesianas (condición de Markov, aprendizaje estructural/paramétrico, propagación de evidencia, análisis de pedigríes), *Naive Bayes* y modelos jerárquicos bayesianos.
- Teoría de la información y teoría de la decisión bayesiana aplicada a evaluación de evidencia (contextos forenses y periciales) y análisis de sesgos interpretativos (falacia del fiscal, sesgo de supervivencia).
- **Materias clave:** [Inferencia Bayesiana](./02_Electivas/04_Inferencia_Bayesiana/README.md) · [Enfoque Estadístico del Aprendizaje](./01_Obligatorias/06_Enfoque_Estadistico_del_Aprendizaje/README.md) · [Aprendizaje Automático](./01_Obligatorias/02_Aprendizaje_Automatico/README.md)

### 1.3 Machine Learning Clásico, Ensembles y Minería de Patrones
- Paradigmas supervisados y simbólicos: árboles de decisión, espacio de versiones, inducción de reglas, aprendizaje basado en instancias (*k-NN*), análisis discriminante y aprendizaje por refuerzo.
- Teoría computacional del aprendizaje: aprendizaje PAC, dimensión VC, cotas de error, sobreajuste y principio de parsimonia.
- Combinación de clasificadores y optimización: *bagging*, *boosting*, votación por mayoría ponderada, enfoques multiestratégicos y algoritmos genéticos.
- Descubrimiento de patrones a gran escala: reglas de asociación (*A-Priori*, *PCY*, *query flocks*), *Web Mining*, minería de secuencias/episodios y clustering avanzado (jerárquico, *K-means*, difuso, por densidad, por prototipos y para datos mixtos, con validación de clusters).
- **Materias clave:** [Aprendizaje Automático](./01_Obligatorias/02_Aprendizaje_Automatico/README.md) · [Data Mining](./01_Obligatorias/03_Data_Mining/README.md) · [Análisis Inteligente de Datos](./01_Obligatorias/01_Analisis_Inteligente_de_Datos/README.md) · [DM en Ciencia y Tecnología](./01_Obligatorias/04_DM_en_Ciencia_y_Tecnologia/README.md)

### 1.4 Deep Learning y Redes Neuronales
- Modelos neuronales clásicos: Perceptrón, Adaline (regla delta), neurona sigmoide, formulación neuronal de regresión lineal/logística y Perceptrón Multicapa (*backpropagation*, momento).
- Entrenamiento profundo: grafos de computación, lenguajes tensoriales, inicialización (*Xavier/Glorot*, *He/Kaiming*), optimizadores (*Momentum*, *ADAM*, *RMSProp*), *Batch Normalization* y *Dropout*.
- Visión y secuencias: Redes Convolucionales (VGG, ResNet, bloques residuales y *bottleneck*, convoluciones separables en profundidad, *Global Average Pooling*) y Redes Recurrentes (*BPTT*).
- Aprendizaje de representaciones y modelos generativos: Autoencoders (*embeddings*, compresión y *denoising*) y Redes Generativas Adversarias (GANs).
- **Materias clave:** [Redes Neuronales](./02_Electivas/01_Redes_Neuronales/README.md) · [Aprendizaje Automático](./01_Obligatorias/02_Aprendizaje_Automatico/README.md)

### 1.5 Inteligencia Artificial Agéntica y LLMs
- Diseño de sistemas agénticos basados en LLMs frente a chatbots y *workflows* estáticos: percepción, planificación, memoria, estado y uso de herramientas.
- Estrategias de *prompting* avanzado (*Chain-of-Thought*, *ReAct*, *Reflexion*, salidas estructuradas) y gestión de contexto/memoria (corto y largo plazo, resúmenes y almacenamiento vectorial).
- Integración de datos y acciones: *Tool Use* / *Function Calling*, **RAG agéntico** y estándar abierto **Model Context Protocol (MCP)**.
- Orquestación multi-agente, evaluación (**LLM-as-judge**, *datasets* de evaluación, evaluación humana), *guardrails*, seguridad y gobernanza.
- **Materias clave:** [Inteligencia Artificial Agéntica](./02_Electivas/06_Inteligencia_Artificial_Agentica/README.md)

### 1.6 Análisis y Minería de Series Temporales
- Representación y procesamiento de señales en dominios del tiempo y la frecuencia: convolución, correlación, autocorrelación, espectrograma, *Wavelets* y PCA.
- Preprocesamiento, segmentación, indización rápida (*Lp norms*, representaciones a nivel de bits) y medidas de similitud (*Dynamic Time Warping — DTW*).
- Minería y pronóstico: *clustering* de series univariadas, multivariadas y *data streams*, descubrimiento de patrones/reglas, causalidad, modelos **ARMA** y *forecasting* con redes neuronales / *Deep Learning*.
- Aplicaciones en señales biomédicas (ECG / variabilidad cardíaca, EEG) y en series económico-financieras.
- **Materias clave:** [Data Mining en Series Temporales](./02_Electivas/05_Data_Mining_en_Series_Temporales/README.md) · [DM en Economía y Finanzas](./01_Obligatorias/05_DM_en_Economia_y_Finanzas/README.md)

### 1.7 Datos Espaciales y Sistemas de Información Geográfica (SIG)
- Fundamentos geodésicos y cartográficos: geoide, elipsoide y sistemas de coordenadas/proyecciones.
- Modelado de datos espaciales: formato vectorial (punto, línea, polígono), ráster, bases de datos relacionales espaciales y Modelos Digitales de Elevaciones (DEM).
- Teledetección y modelado predictivo territorial: clasificación basada en píxeles y paradigma orientado a objetos (**OBIA**) aplicados al mapeo de cultivos e inundaciones sobre grandes superficies.
- **Materias clave:** [Sistemas de Información Geográfica (SIG)](./02_Electivas/03_Sistemas_de_Informacion_Geografica/README.md) · [DM en Ciencia y Tecnología](./01_Obligatorias/04_DM_en_Ciencia_y_Tecnologia/README.md)

### 1.8 Minería de Datos Aplicada y Estándares de Industria
- **Estándares y metodologías:** ciclo **CRISP-DM** y lenguaje de intercambio de modelos **PMML**.
- **Ciencia y Tecnología:** astronomía y observatorios virtuales (*cross-matching* multibanda), bioinformática (secuencias ADN/proteínas, *microarrays* de expresión génica), ontologías y similitud semántica, y análisis de redes complejas / grafos (centralidad, diámetro, motivos, grafos bipartitos).
- **Economía, Finanzas y Negocio:** modelización de riesgo crediticio, de mercado y transaccional; CRM analítico (retención/*churn*, adquisición, *cross-selling*, *scoring*); análisis de canasta de mercado y sistemas neuro-difusos.
- **Actualización científica:** análisis crítico de literatura de frontera (*papers*) junto a investigadores especialistas.
- **Materias clave:** [DM en Ciencia y Tecnología](./01_Obligatorias/04_DM_en_Ciencia_y_Tecnologia/README.md) · [DM en Economía y Finanzas](./01_Obligatorias/05_DM_en_Economia_y_Finanzas/README.md) · [Data Mining](./01_Obligatorias/03_Data_Mining/README.md) · [Seminario de Ciencia de Datos](./02_Electivas/07_Seminario_de_Ciencia_de_Datos/README.md)

### 1.9 Epistemología, Ética, Sesgos y Pensamiento Crítico
- Evaluación epistémica de afirmaciones basadas en datos: distinción entre conocimiento científico, *bullshit* y creencias infundadas; tamaño del efecto y plausibilidad.
- Auditoría numérica y estadística: **test GRIM**, **Ley de Newcomb-Benford**, detección de paradoja de Simpson, falacias condicionales, causalidad vs. correlación y crítica de visualizaciones engañosas (*chartjunk*, escalas distorsionadas).
- Gobernanza científica y algorítmica: reproducibilidad, sesgos de publicación, opacidad algorítmica y detección de desinformación.
- **Materias clave:** [Pensamiento Crítico sobre el Procesamiento Masivo de Datos](./02_Electivas/02_Pensamiento_Critico_Procesamiento_Masivo_Datos/README.md) · [Inferencia Bayesiana](./02_Electivas/04_Inferencia_Bayesiana/README.md)

---

## 2. Matriz de algoritmos, técnicas y métodos → materias

| Técnica / Algoritmo / Método | Materias donde se aborda |
| --- | --- |
| **PCA / Análisis Factorial de Correspondencias** | [Análisis Inteligente de Datos](./01_Obligatorias/01_Analisis_Inteligente_de_Datos/README.md), [Series Temporales](./02_Electivas/05_Data_Mining_en_Series_Temporales/README.md) |
| **Regresión Lineal, Logística (binaria/multinomial/ordinal), Ridge, Lasso, PLSR** | [Enfoque Estadístico del Aprendizaje](./01_Obligatorias/06_Enfoque_Estadistico_del_Aprendizaje/README.md), [Redes Neuronales](./02_Electivas/01_Redes_Neuronales/README.md) |
| **Árboles de Decisión y Análisis Discriminante** | [Análisis Inteligente de Datos](./01_Obligatorias/01_Analisis_Inteligente_de_Datos/README.md), [Aprendizaje Automático](./01_Obligatorias/02_Aprendizaje_Automatico/README.md) |
| **Bagging, Boosting y Combinación de Clasificadores** | [Aprendizaje Automático](./01_Obligatorias/02_Aprendizaje_Automatico/README.md) |
| **Clustering (Jerárquico, K-means, Densidad, Difuso, Datos Mixtos)** | [Análisis Inteligente de Datos](./01_Obligatorias/01_Analisis_Inteligente_de_Datos/README.md), [Data Mining](./01_Obligatorias/03_Data_Mining/README.md), [DM en Ciencia y Tecnología](./01_Obligatorias/04_DM_en_Ciencia_y_Tecnologia/README.md), [Series Temporales](./02_Electivas/05_Data_Mining_en_Series_Temporales/README.md) |
| **Reglas de Asociación (A-Priori, PCY, Query Flocks)** | [Data Mining](./01_Obligatorias/03_Data_Mining/README.md), [DM en Economía y Finanzas](./01_Obligatorias/05_DM_en_Economia_y_Finanzas/README.md) |
| **Validación Cruzada, Bootstrap, Jackknife, ROC/AUC, AIC/BIC** | [Enfoque Estadístico del Aprendizaje](./01_Obligatorias/06_Enfoque_Estadistico_del_Aprendizaje/README.md), [Aprendizaje Automático](./01_Obligatorias/02_Aprendizaje_Automatico/README.md) |
| **Inferencia Bayesiana, Likelihood Ratio y Modelos Jerárquicos** | [Inferencia Bayesiana](./02_Electivas/04_Inferencia_Bayesiana/README.md), [Enfoque Estadístico del Aprendizaje](./01_Obligatorias/06_Enfoque_Estadistico_del_Aprendizaje/README.md), [Aprendizaje Automático](./01_Obligatorias/02_Aprendizaje_Automatico/README.md) |
| **Redes Bayesianas y Naive Bayes** | [Enfoque Estadístico del Aprendizaje](./01_Obligatorias/06_Enfoque_Estadistico_del_Aprendizaje/README.md), [Inferencia Bayesiana](./02_Electivas/04_Inferencia_Bayesiana/README.md) |
| **Monte Carlo y MCMC (Metropolis-Hastings, Gibbs Sampling)** | [Inferencia Bayesiana](./02_Electivas/04_Inferencia_Bayesiana/README.md), [Enfoque Estadístico del Aprendizaje](./01_Obligatorias/06_Enfoque_Estadistico_del_Aprendizaje/README.md) |
| **MLP, Backpropagation, ADAM, RMSProp, BatchNorm, Dropout** | [Redes Neuronales](./02_Electivas/01_Redes_Neuronales/README.md), [Aprendizaje Automático](./01_Obligatorias/02_Aprendizaje_Automatico/README.md) |
| **CNN (VGG, ResNet), Autoencoders, GANs y RNN (BPTT)** | [Redes Neuronales](./02_Electivas/01_Redes_Neuronales/README.md) |
| **LLMs, CoT, ReAct, Reflexion, Function Calling, RAG, MCP, LLM-as-judge** | [Inteligencia Artificial Agéntica](./02_Electivas/06_Inteligencia_Artificial_Agentica/README.md) |
| **ARMA, DTW, Wavelets, Espectrogramas y Forecasting con Deep Learning** | [Series Temporales](./02_Electivas/05_Data_Mining_en_Series_Temporales/README.md), [DM en Economía y Finanzas](./01_Obligatorias/05_DM_en_Economia_y_Finanzas/README.md) |
| **Análisis de Redes Complejas, Grafos y Ontologías** | [DM en Ciencia y Tecnología](./01_Obligatorias/04_DM_en_Ciencia_y_Tecnologia/README.md) |
| **Teledetección por Píxeles, OBIA y DEM** | [Sistemas de Información Geográfica](./02_Electivas/03_Sistemas_de_Informacion_Geografica/README.md), [DM en Ciencia y Tecnología](./01_Obligatorias/04_DM_en_Ciencia_y_Tecnologia/README.md) |
| **CRISP-DM y PMML** | [DM en Ciencia y Tecnología](./01_Obligatorias/04_DM_en_Ciencia_y_Tecnologia/README.md) |
| **Test GRIM, Ley de Benford, Paradoja de Simpson y Auditoría de Sesgos** | [Pensamiento Crítico sobre el Procesamiento Masivo de Datos](./02_Electivas/02_Pensamiento_Critico_Procesamiento_Masivo_Datos/README.md) |

---

## 3. Herramientas, lenguajes y ecosistemas mencionados en los programas

- **Python:** Implementación de algoritmos neuronales y grafos tensoriales ([Redes Neuronales](./02_Electivas/01_Redes_Neuronales/README.md)), automatización geoespacial con Python 3.10.4 ([SIG](./02_Electivas/03_Sistemas_de_Informacion_Geografica/README.md)), ecosistemas Scikit-Learn / Keras / TensorFlow en bibliografía ([Redes Neuronales](./02_Electivas/01_Redes_Neuronales/README.md), [IA Agéntica](./02_Electivas/06_Inteligencia_Artificial_Agentica/README.md)).
- **R:** Talleres computacionales de estadística bayesiana y paquete *Familias* ([Inferencia Bayesiana](./02_Electivas/04_Inferencia_Bayesiana/README.md)), análisis estadístico y de series temporales ([Series Temporales](./02_Electivas/05_Data_Mining_en_Series_Temporales/README.md)).
- **Ecosistema Geoespacial (Open Source):** **QGIS**, **GDAL/OGR**, **Orfeo Toolbox** y bases de datos relacionales espaciales ([SIG](./02_Electivas/03_Sistemas_de_Informacion_Geografica/README.md)).
- **Ecosistema de IA Agéntica y LLMs:** Bases vectoriales (*vector stores*), *Function Calling* / APIs, arquitecturas RAG y estándar **Model Context Protocol (MCP)** ([IA Agéntica](./02_Electivas/06_Inteligencia_Artificial_Agentica/README.md)).
- **Estándares de Data Mining:** **CRISP-DM** y **PMML** ([DM en Ciencia y Tecnología](./01_Obligatorias/04_DM_en_Ciencia_y_Tecnologia/README.md)).

---

## 4. Resumen de perfil técnico *(base para CV / LinkedIn)*

> **Perfil:** Especialista y maestrando en Explotación de Datos y Descubrimiento del Conocimiento (UBA), con sólida formación en estadística inferencial y bayesiana, *Machine Learning*, *Deep Learning*, Inteligencia Artificial Agéntica basada en LLMs, minería de series temporales y análisis geoespacial, complementada con criterio epistemológico para auditoría de datos y gobernanza algorítmica.

- **Estadística y Modelado Probabilístico:** Estimación por Máxima Verosimilitud, modelos lineales y generalizados regularizados (*Ridge*, *Lasso*, *PLSR*), inferencia bayesiana, métodos MCMC (*Metropolis-Hastings*, *Gibbs Sampling*), modelos jerárquicos y redes bayesianas.
- **Machine Learning y Data Mining:** Aprendizaje supervisado y no supervisado, ensembles (*bagging*, *boosting*), minería de reglas de asociación (*A-Priori*, *PCY*), análisis de grafos/redes, teoría del aprendizaje (PAC/VC) y metodología CRISP-DM.
- **Deep Learning:** Diseño y entrenamiento de arquitecturas MLP, CNN (VGG, ResNet), RNN, Autoencoders y GANs en Python sobre grafos tensoriales, con dominio de optimización y regularización moderna.
- **IA Agéntica y LLMs:** Diseño de sistemas multi-agente, *prompting* estructurado (*CoT*, *ReAct*, *Reflexion*), memoria vectorial, *tool use*, RAG agéntico, Model Context Protocol (MCP), evaluación (*LLM-as-judge*) y *guardrails*.
- **Series Temporales y Señales:** Análisis tiempo-frecuencia (espectrogramas, *Wavelets*), *Dynamic Time Warping* (DTW), clustering temporal y *forecasting* con modelos ARMA y redes neuronales aplicado a señales biomédicas y finanzas.
- **Ciencia de Datos Geoespacial (SIG):** Procesamiento vectorial/ráster, Modelos Digitales de Elevaciones (DEM) y modelos predictivos de teledetección (píxeles y OBIA) con QGIS, GDAL/OGR, Orfeo Toolbox y Python.
- **Dominios Aplicados y Rigor Científico:** Modelización de riesgo financiero y CRM analítico, aplicaciones en bioinformática/astronomía y auditoría crítica de sesgos, causalidad, reproducibilidad y confiabilidad algorítmica.
