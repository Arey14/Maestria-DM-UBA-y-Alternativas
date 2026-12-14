# Inteligencia Artificial Agéntica

[← Volver al índice principal](../../README.md) · [Mapa de Competencias](../../MAPA_DE_COMPETENCIAS.md)

## Ficha de la materia

| Campo | Detalle |
| --- | --- |
| **Código oficial** | Electiva MDM |
| **Ciclo** | Electiva / Optativa (Maestría) |
| **Carga horaria** | 48 hs |
| **Modalidad** | Teórico-práctica; evaluación dividida en proyecto grupal de sistema agéntico realista (50%) y evaluación teórica (50%) |
| **Fuente oficial** | [Programa oficial (PDF)](./IAA.pdf) |

## Objetivos y enfoque

Introducir los fundamentos, arquitecturas y prácticas avanzadas para el diseño, implementación y evaluación rigurosa de sistemas de Inteligencia Artificial Agéntica basados en modelos grandes de lenguaje (*LLMs*). El curso aborda cómo transformar LLMs en agentes capaces de percibir información, planificar y razonar sobre objetivos, gestionar memoria y estado, invocar herramientas externas, consultar datos organizacionales y coordinar arquitecturas multi-agente bajo controles de seguridad y gobernanza.

## Programa analítico

*(Estructura de 6 ejes temáticos —dos módulos por eje— más módulos de trabajo práctico y evaluación final)*

1. **Introducción y Arquitecturas de Agentes**
   - Diferencias entre chatbots, modelos grandes de lenguaje (*LLMs*), *workflows* agénticos y agentes autónomos.
   - Conceptos centrales: percepción del entorno, razonamiento, planificación, memoria, ejecución de acciones, uso de herramientas, toma de decisiones y adaptación al contexto.
   - Componentes principales de un sistema agéntico: modelo base, instrucciones, memoria, herramientas, orquestación, evaluación y mecanismos de control.
2. **Memoria, Estado y Contexto**
   - Técnicas para mantener continuidad en interacciones complejas.
   - Memoria de corto y largo plazo, resúmenes conversacionales y almacenamiento vectorial (*vector stores*).
3. **Prompting Avanzado para Agentes**
   - Diseño de instrucciones para agentes especializados: *prompts* orientados a tareas, salidas con formato estructurado (*structured outputs*).
   - Razonamiento paso a paso controlado (*Chain-of-Thought*, *ReAct*, *Reflexion*), uso de roles, restricciones, criterios de salida y manejo de ambigüedad.
4. **Tool Use y Function Calling**
   - Habilitación de agentes para ejecutar acciones reales mediante herramientas externas.
   - Integración con APIs, bases de datos, sistemas internos y motores de búsqueda.
5. **RAG Agéntico (Retrieval-Augmented Generation)**
   - Diseño de sistemas RAG agénticos para conectar LLMs con datos propios organizacionales.
   - Estrategias de recuperación (*retrieval*) y métodos de evaluación.
   - Introducción al **Model Context Protocol (MCP)** como estándar abierto para conectar agentes con herramientas, datos y sistemas externos.
6. **Orquestación, Sistemas Multi-Agente, Evaluación y Gobernanza**
   - Diseño de arquitecturas con múltiples agentes especializados.
   - Evaluación y confiabilidad: métricas, diseño de *datasets* de evaluación, evaluación automática con **LLM-as-judge** y evaluación humana.
   - *Guardrails*, seguridad y gobernanza: mecanismos de control, validación de entradas y salidas, y límites de acción para prevenir comportamientos no deseados.

## Conceptos, técnicas y herramientas clave

- **Patrones y paradigmas agénticos:** *Workflows* vs. agentes autónomos, **ReAct**, **Chain-of-Thought (CoT)**, **Reflexion**, sistemas multi-agente, orquestación.
- **Integración y datos:** *Function calling* / *Tool use*, APIs y bases de datos, **RAG agéntico**, almacenamiento vectorial / *embeddings*, **Model Context Protocol (MCP)**.
- **Estado, calidad y seguridad:** Memoria de corto/largo plazo, resúmenes de contexto, salidas estructuradas, **LLM-as-judge**, *guardrails* de entrada/salida y gobernanza.

## Bibliografía oficial

- Géron, A. (2022). *Hands-on machine learning with Scikit-Learn, Keras, and TensorFlow* (3rd ed.). O'Reilly Media.
- Lewis, P., Perez, E., Piktus, A., Petroni, F., Karpukhin, V., Goyal, N., Küttler, H., Lewis, M., Yih, W., Rocktäschel, T., Riedel, S., & Kiela, D. (2020). *Retrieval-augmented generation for knowledge-intensive NLP tasks*. NeurIPS 33, 9459–9474.
- Park, J. S., O'Brien, J. C., Cai, C. J., Morris, M. R., Liang, P., & Bernstein, M. S. (2023). *Generative agents: Interactive simulacra of human behavior*. ACM UIST '23.
- Russell, S., & Norvig, P. (2020). *Artificial Intelligence: A Modern Approach* (4th ed.). Pearson.
- Shinn, N., Cassano, F., Berman, E., Gopinath, A., Narasimhan, K., & Yao, S. (2023). *Reflexion: Language agents with verbal reinforcement learning*. NeurIPS 36.
- Wei, J., Wang, X., Schuurmans, D., Bosma, M., Ichter, B., Xia, F., Chi, E., Le, Q., & Zhou, D. (2022). *Chain-of-thought prompting elicits reasoning in large language models*. NeurIPS 35, 24824–24837.
- Wooldridge, M. (2009). *An Introduction to Multiagent Systems* (2nd ed.). Wiley.
- Yao, S., Zhao, J., Yu, D., Du, N., Shafran, I., Narasimhan, K., & Cao, Y. (2023). *ReAct: Synergizing reasoning and acting in language models*. ICLR 2023.
