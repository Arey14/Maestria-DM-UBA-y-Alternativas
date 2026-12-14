# Inferencia Bayesiana en Ciencia de Datos

[← Volver al índice principal](../../README.md) · [Mapa de Competencias](../../MAPA_DE_COMPETENCIAS.md)

## Ficha de la materia

| Campo | Detalle |
| --- | --- |
| **Código oficial** | Electiva MDM |
| **Ciclo** | Electiva / Optativa (Maestría) |
| **Carga horaria** | 48 hs totales (16 semanas; encuentros semanales teórico-prácticos) |
| **Modalidad** | Clases expositivas, talleres computacionales en **R**, análisis de casos reales y exposición grupal |
| **Requisitos previos** | Probabilidad y estadística básica; programación (preferentemente R) |
| **Fuente oficial** | [Programa oficial (PDF)](./IB.pdf) |

## Objetivos y enfoque

Recorrido riguroso por los fundamentos matemáticos y las aplicaciones prácticas de la inferencia bayesiana para el análisis de incertidumbre y la toma de decisiones basada en evidencia. Utiliza el ámbito forense y jurídico (genética forense, evaluación de pruebas periciales, identificación de personas) como hilo conductor metodológico para formalizar la actualización de creencias, comparar hipótesis mediante razones de verosimilitud, simular modelos mediante MCMC y construir redes bayesianas y modelos jerárquicos en **R**.

## Programa analítico

1. **Módulo 1 — Fundamentos de la Inferencia Bayesiana (Semanas 1–4)**
   - *Semana 1:* Introducción histórica, conceptos básicos y teorema de Bayes.
   - *Semana 2:* Distribuciones *a priori*, verosimilitud y distribuciones *a posteriori*.
   - *Semana 3:* Comparación de hipótesis: razón de verosimilitud (*Likelihood Ratio*), *prior odds* y *posterior odds*.
   - *Semana 4:* Marco conceptual para la evaluación probabilística de pruebas forenses.
2. **Módulo 2 — Modelado y Simulación Bayesiana (Semanas 5–8)**
   - *Semana 5:* Formulación de modelos probabilísticos y sus componentes (casos de herencia genética, paternidades e identificación de personas).
   - *Semana 6:* Calibración y robustez de la razón de verosimilitud.
   - *Semana 7:* Enfoque bayesiano para la validación de modelos.
   - *Semana 8:* Métodos de **Monte Carlo** y algoritmos **MCMC** (*Metropolis-Hastings* y *Gibbs Sampling*) para estimación de probabilidades.
3. **Módulo 3 — Modelos Avanzados y Teoría de la Decisión Bayesiana (Semanas 9–12)**
   - *Semana 9:* **Redes Bayesianas**; caso de análisis de pedigríes.
   - *Semana 10:* **Modelos jerárquicos bayesianos** para integración de distintas líneas de evidencia.
   - *Semana 11:* **Teoría de la información** aplicada a la evaluación de evidencia.
   - *Semana 12:* Optimización y priorización en la toma de decisiones basadas en evidencia.
4. **Módulo 4 — Integración y Análisis Crítico (Semanas 13–16)**
   - *Semana 13:* Desafíos éticos e interpretativos (sesgo de supervivencia, falacia del fiscal, entre otros).
   - *Semana 14:* Revisión crítica de casos emblemáticos internacionales y argentinos.
   - *Semana 15:* Integración metodológica y repaso.
   - *Semana 16:* Evaluación final integradora.

## Conceptos, técnicas y herramientas clave

- **Inferencia y actualización bayesiana:** Teorema de Bayes, *priors*, verosimilitudes, *posteriors*, *prior/posterior odds*, razón de verosimilitud (*Likelihood Ratio*), calibración y robustez.
- **Simulación y muestreo:** Métodos de Monte Carlo, MCMC (**Metropolis-Hastings**, **Gibbs Sampling**).
- **Modelos estructurales y decisión:** Redes bayesianas (análisis de pedigríes), modelos jerárquicos bayesianos, teoría de la información (entropía / divergencias) y teoría de la decisión bayesiana.
- **Pensamiento crítico aplicado:** Jerarquía de proposiciones, falacia del fiscal, sesgo de supervivencia y ética en IA/estadística forense.
- **Herramientas:** Lenguaje **R** (talleres computacionales y paquetes de genética/estadística bayesiana como *Familias*).

## Bibliografía oficial

### Inferencia Bayesiana y Estadística
- Berger, J. O. (2003). *Could Fisher, Jeffreys and Neyman have agreed on testing?* Journal of the American Statistical Association, 98(461), 241–253.
- Box, G. E. P., & Tiao, G. C. (2011). *Bayesian Inference in Statistical Analysis*. John Wiley & Sons.
- De Laplace, M. (1995). *A Philosophical Essay on Probabilities*. Courier Corporation.
- Kullback, S. (1997). *Information Theory and Statistics*. Dover Publications.
- Lindley, D. V. (2000). *The philosophy of statistics*. Journal of the Royal Statistical Society: Series D, 49(3), 293–337.
- MacKay, D. J. (2003). *Information Theory, Inference and Learning Algorithms*. Cambridge University Press.

### Aplicaciones Forenses y Jurídicas
- Balding, D. J., & Steele, C. D. (2015). *Weight-of-Evidence for Forensic DNA Profiles* (2ª ed.). Wiley.
- Biedermann, A., Bozza, S., & Taroni, F. (2008). *Decision theoretic properties of forensic identification: Underlying logic and argumentative implications*. Forensic Science International, 177(2-3), 120–132.
- Cook, R., Evett, I. W., Jackson, G., Jones, P. J., & Lambert, J. A. (1998). *A hierarchy of propositions: deciding which level to address in casework*. Science & Justice, 38(4), 231–239.
- Doretti, M., & Snow, C. C. (2003). *Forensic anthropology and human rights: The Argentine experience*. En *Hard Evidence: Case Studies in Forensic Anthropology*, 290–310.
- Egeland, T., Kling, D., & Mostad, P. (2015). *Relationship Inference with Familias and R: Statistical Methods in Forensic Genetics*. Academic Press.
- Egeland, T., Mostad, P. F., & Olaisen, B. (1997). *A computerised method for calculating the probability of pedigrees from genetic data*. Science & Justice, 37(4), 269–274.
- Evett, I. W., Jackson, G., & Lambert, J. A. (2000). *More on the hierarchy of propositions: exploring the distinction between explanations and propositions*. Science & Justice, 40(1), 3–10.
- Foreman, L. A., Champod, C., Evett, I. W., Lambert, J. A., & Pope, S. (2003). *Interpreting DNA evidence: a review*. International Statistical Review, 71(3), 473–495.
- Marsico, F., & Amigo, M. (2025). *Ethical and security challenges in AI for forensic genetics: From bias to adversarial attacks*. Forensic Science International: Genetics, 76, 103225.
- Marsico, F., Sibilla, G., Escobar, M. S., & Chernomoretz, A. (2024). *The missing person problem through the lens of information theory*. Forensic Science International: Genetics, 70, 103025.
- Taroni, F., Bozza, S., Biedermann, A., Garbolino, P., & Aitken, C. (2010). *Data Analysis in Forensic Science: A Bayesian Decision Perspective*. Wiley.
- Thompson, W. C. (2013). *Forensic DNA evidence: The myth of infallibility*. En *Genetic Explanations: Sense and Nonsense*, 227–255.
