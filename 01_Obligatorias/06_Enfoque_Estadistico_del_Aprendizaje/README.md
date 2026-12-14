# Enfoque Estadístico del Aprendizaje y Descubrimiento

[← Volver al índice principal](../../README.md) · [Mapa de Competencias](../../MAPA_DE_COMPETENCIAS.md)

## Ficha de la materia

| Campo | Detalle |
| --- | --- |
| **Código oficial** | `CEDM020004` |
| **Ciclo** | Obligatoria (Ciclo de Especialización / Troncal) |
| **Carga horaria** | 80 hs cuatrimestrales |
| **Docentes** | Ver sitio oficial de la cátedra |
| **Fuente oficial** | [Programa en datamininguba.com.ar](https://datamininguba.com.ar/datamining/enfoque-estadistico-del-aprendizaje/) |

## Objetivos y enfoque

Fundamentación estadística rigurosa de los métodos de aprendizaje supervisado, selección de modelos, inferencia paramétrica y modelos gráficos probabilísticos, combinando la perspectiva frecuentista (Máxima Verosimilitud) con la inferencia bayesiana y técnicas de regularización y remuestreo.

## Programa analítico

1. **Enfoques de la inferencia estadística**
   - Estimación por Máxima Verosimilitud (MV / MLE).
   - Introducción a la inferencia bayesiana.
2. **Regresión lineal y diagnósticos**
   - Regresión lineal simple y múltiple; estimación por mínimos cuadrados.
   - Análisis de supuestos del modelo, inferencia y diagnósticos de influencia.
   - Multicolinealidad, transformaciones, variables *dummy* e interacciones.
   - Métodos de selección de variables.
3. **Regresión logística y respuestas categóricas**
   - *Odds* y riesgo relativo; *logits*.
   - Regresión logística binaria y estimación por Máxima Verosimilitud.
   - Inferencia en el modelo, pruebas de bondad de ajuste de Hosmer y Lemeshow, medidas diagnósticas y selección de variables.
   - Clasificación con regresión logística; regresión logística multinomial y ordinal.
4. **Comparación, evaluación y selección de modelos**
   - Test de Razón de Verosimilitudes (LRT) y devianza.
   - Indicadores de ajuste y comparación: AIC, BIC, RMSEA, estadístico KS, medidas de parsimonia, AUC y Factor de Bayes.
   - Métodos gráficos de evaluación: curvas ROC, gráficos *lift*, gráficos de ganancia y gráficos de riesgo.
5. **Redes bayesianas**
   - Condición de Markov y distribuciones asociadas a una red bayesiana.
   - Aprendizaje estructural y aprendizaje paramétrico (Máxima Verosimilitud vs. enfoque bayesiano).
   - Propagación de evidencia e inferencia.
   - Redes bayesianas para clasificación y *Naive Bayes*.
6. **Tópicos de intensificación**
   - Nociones de muestreo y remuestreo: validación cruzada, *Bootstrap* y *Jackknife*.
   - *Gibbs Sampling* y aplicaciones.
   - Regresión regularizada: *Ridge* y *Lasso*.
   - Regresión por mínimos cuadrados parciales (*PLSR*).
   - Tratamiento de datos faltantes (*missing data*).

## Conceptos, técnicas y herramientas clave

- **Inferencia y estimación:** Máxima Verosimilitud, inferencia bayesiana, Factor de Bayes, *Gibbs Sampling*.
- **Modelos lineales, generalizados y regularizados:** Regresión lineal múltiple, logística (binaria, multinomial y ordinal), *Ridge*, *Lasso*, *PLSR*, manejo de multicolinealidad y datos faltantes.
- **Modelos gráficos probabilísticos:** Redes bayesianas (condición de Markov, aprendizaje paramétrico/estructural, propagación de evidencia), *Naive Bayes*.
- **Evaluación y remuestreo:** AIC, BIC, LRT, devianza, Hosmer-Lemeshow, KS, AUC-ROC, curvas *lift* y ganancia; validación cruzada, *Bootstrap*, *Jackknife*.
