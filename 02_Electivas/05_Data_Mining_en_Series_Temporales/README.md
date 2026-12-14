# Data Mining en Series Temporales

[← Volver al índice principal](../../README.md) · [Mapa de Competencias](../../MAPA_DE_COMPETENCIAS.md)

## Ficha de la materia

| Campo | Detalle |
| --- | --- |
| **Código oficial** | Electiva MDM |
| **Ciclo** | Optativa / Electiva (2do Cuatrimestre — Maestría) |
| **Carga horaria** | 64 hs totales |
| **Docente responsable** | Dr. Marcelo Risk |
| **Modalidad** | Teórico-práctica (exposición teórica + aplicación directa por clase); evaluación mediante TP1, TP2, TP final y presentación |
| **Fuente oficial** | [Programa oficial (PDF)](./DMST.pdf) · [Ficha en datamininguba.com.ar](https://datamininguba.com.ar/datamining/data-mining-de-series-de-tiempo/) |

## Objetivos y enfoque

Introducir al maestrando en los principales métodos de análisis y minería de series temporales desde sus fundamentos teóricos hasta su implementación práctica, cubriendo representaciones en los dominios del tiempo y la frecuencia, preprocesamiento, indización, medidas de similitud, técnicas de minería y pronóstico (*forecasting*) y aplicaciones biomédicas y económico-financieras.

## Programa analítico

1. **Unidad 1 — Introducción, herramientas y preprocesamiento de series temporales**
   - Definición y representación de series temporales; medición y adquisición de datos.
   - Representación en los dominios del tiempo y la frecuencia.
   - Convolución, correlación y autocorrelación de series temporales.
   - Métodos de preprocesamiento: representación, indización, segmentación, visualización y medidas de similaridad (*Lp norms*, *Dynamic Time Warping — DTW*).
   - **Espectrograma**, transformada **Wavelet** y **Principal Component Analysis (PCA)**.
   - *Práctica:* TP1 de visualización y preprocesamiento de series temporales.
2. **Unidad 2 — Minería de series temporales**
   - Descubrimiento de patrones y *clustering* de series (mezclas ARMA, basado en interacción, jerárquico sobre *data streams*, basado en características estructurales).
   - Clasificación, reglas de descubrimiento y sumarización.
   - Análisis de causalidad.
   - **Forecasting** con modelos **ARMA**.
   - **Forecasting** con **redes neuronales** y **Deep Learning**.
   - *Práctica:* TP2 de evaluación y prueba de métodos de minería de series temporales.
3. **Unidad 3 — Aplicaciones**
   - **Aplicaciones biomédicas:** análisis de variabilidad de la frecuencia cardíaca mediante electrocardiograma (**ECG**) y análisis de señales de electroencefalograma (**EEG**).
   - **Aplicaciones en negocios y economía:** análisis de precios de bienes y servicios, bonos y acciones bursátiles.
   - *Práctica:* TP final de aplicación con desarrollo de uno o dos métodos vistos en la asignatura.

## Conceptos, técnicas y herramientas clave

- **Análisis tiempo-frecuencia y señal:** Convolución, autocorrelación, análisis espectral y espectrograma, *Wavelets*, PCA, filtrado.
- **Preprocesamiento y similitud:** Segmentación, indización rápida, representaciones simbólicas/de bits, medidas de distancia y *Dynamic Time Warping* (DTW).
- **Minería y pronóstico:** *Clustering* de series univariadas/multivariadas y *streams*, detección de patrones y reglas, causalidad, **modelos ARMA**, **redes neuronales y Deep Learning** para *forecasting*.
- **Dominios y herramientas:** Señales biomédicas (ECG/HRV, EEG) y series financieras; uso del lenguaje **R** y bibliografía especializada en estadística y visualización cuantitativa.

## Bibliografía oficial

### Unidad 1
- Tak-chung Fu (2011). *A review on time series data mining*. Engineering Applications of Artificial Intelligence, 24: 164–181.
- Yi, B., & Faloutsos, C. (2000). *Fast time sequence indexing for arbitrary Lp norms*. Proc. 26th VLDB, pp. 385–394.
- Bagnall, A., Ratanamahatana, C. A., Keogh, E., Lonardi, S., & Janacek, G. A. (2006). *Bit level representation for time series data mining with shape based similarity*. Data Mining and Knowledge Discovery, 13(1): 11–40.
- Chung, F. L., Fu, T. C., Ng, V., & Luk, R. (2004). *An evolutionary approach to pattern-based time series segmentation*. IEEE Transactions on Evolutionary Computation, 471–489.
- Ratanamahatana, C. A., & Keogh, E. (2005). *Three myths about dynamic time warping data mining*. Proc. 5th SIAM ICDM.

### Unidad 2
- Xiong, Y., & Yeung, D. Y. (2004). *Time series clustering with ARMA mixtures*. Pattern Recognition, 37(8): 1675–1689.
- Plant, C., Wohlschlager, A. M., & Zherdin, A. (2009). *Interaction-based clustering of multivariate time series*. Proc. IEEE ICDM, pp. 914–919.
- Rodrigues, P. P., Gama, J., & Pedroso, J. P. (2008). *Hierarchical clustering of time series data streams*. IEEE Transactions on Knowledge and Data Engineering, 20(5): 615–627.
- Wang, X., Wirth, A., & Wang, L. (2007). *Structure-based statistical features and multivariate time series clustering*. Proc. IEEE ICDM, pp. 351–360.

### Unidad 3
- Risk, M. R., Bril, V., Broadbridge, C., & Cohen, A. (2001). *Heart Rate Variability in Diabetic Neuropathy: Review of Methods*. Diabetes Technology and Therapeutics, 3: 63–76.
- Bonihay, I., Risk, M., & Freeman, R. (2013). *High-Pass Filter Characteristics of the Baroreflex – A Comparison of Frequency Domain and Pharmacological Methods*. PLoS One, 8(11): e79513.
- Quintero-Rincón, A., Pereyra, M., Giano, C. D., Batatia, H., & Risk, M. (2015). *A simple algorithm for epilepsy seizure onset detection and spread estimation from EEG signals*. XX Congreso Argentino de Bioingeniería.

### Bibliografía general
- Mitsa, T. (2010). *Temporal Data Mining*. Data Mining and Knowledge Discovery Series, Chapman & Hall/CRC Press.
- Liao, S.-H., Chu, P.-H., & Hsiao, P.-Y. (2012). *Data mining techniques and applications – A decade review from 2000 to 2011*. Expert Systems with Applications, 39: 11303–11311.
- Venables, W. N., Smith, D. M., & R Core Team (2014). *An Introduction to R* (v3.1.1).
- Adler, J. (2012). *R in a Nutshell* (2nd ed.). O'Reilly.
- Risk, M. (2003). *Cartas sobre Estadística de la Revista Argentina de Bioingeniería*.
- Smith, G. (1998). *Introduction to Statistical Reasoning*. McGraw-Hill.
- Tufte, E. R. (2001). *The Visual Display of Quantitative Information* (2nd ed.). Graphic Press.
- Dawson, B., & Trapp, R. G. (2001). *Basic and Clinical Biostatistics* (3rd ed.). Lange Medical Books / McGraw-Hill.
