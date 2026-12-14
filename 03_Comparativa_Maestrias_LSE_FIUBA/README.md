# Comparativa: Tu Maestría en Data Mining (UBA) vs. Maestrías del LSE–FIUBA

[← Volver al índice principal de DM–UBA](../README.md) · [Mapa de Competencias DM–UBA](../MAPA_DE_COMPETENCIAS.md) · [Oferta oficial LSE–FIUBA](https://lse-posgrados.fi.uba.ar/posgrados/maestrias)

Análisis comparativo objetivo entre las **13 materias cursadas** en la **Maestría en Explotación de Datos y Descubrimiento del Conocimiento (DM–UBA)** y las **5 maestrías** dictadas a distancia por el **Laboratorio de Sistemas Embebidos (LSE–FIUBA)**: **MIA**, **MIAE**, **MCB**, **MIoT** y **MME**.

El análisis prioriza identificar con precisión **qué porcentaje de cada carrera es aprendizaje verdaderamente nuevo ("cero repetición")**, dónde existen **solapamientos altos o parciales**, qué materias podrían evaluarse como **candidatas a equivalencia** y cuál es la **curva de entrada técnica** y logística de cada opción.

---

## 1. Arquitectura modular del LSE–FIUBA (clave para entender el solapamiento)

A diferencia de DM–UBA, casi todas las maestrías del LSE–FIUBA se construyen combinando **dos Carreras de Especialización de 1 año** (5 bimestres cada una), o una especialización más un 2do año específico:

| Especialización Base (Año 1) | Foco técnico | Maestrías que la incluyen | Solapamiento frente a tu base DM–UBA |
| --- | --- | --- | --- |
| **CEIA** *(Inteligencia Artificial)* — 11 oblig. | Estadística, ML, Deep Learning, Visión por Computadora I–II, NLP I, MLOps I | `MIA`, `MIAE`, `MCB` | **Alto / Parcial en 9 de 11 materias** *(solo Gestión de Proyectos y MLOps I son 100 % nuevas)* |
| **CEIoT** *(Internet de las Cosas)* — 10 oblig. | Redes IP, protocolos IoT/LPWAN, Web, Mobile, SQL/NoSQL, Ciberseguridad IoT, Big Data y ML | `MCB`, `MIoT` | **Bajo** *(7 de 10 materias son nuevas; solo Big Data y ML solapan fuerte)* |
| **CESE** *(Sistemas Embebidos)* — 12 oblig. | C/C++ y Assembly embebido, microarquitectura, FPGA/VHDL, Linux POSIX, RTOS I–II, MISRA C | `MIAE`, `MIoT` | **Nulo (0 %)** *(12 de 12 materias son completamente nuevas)* |
| **CEM** *(Microelectrónica)* — 13 oblig. | Física y dispositivos semiconductores, diseño analógico, digital, señal mixta, layout IC | `MME` | **Nulo (0 %)** *(13 de 13 materias son completamente nuevas)* |

> **Observación importante sobre los documentos oficiales de FIUBA:** Los planes aprobados en 2021–2022 (`MIAE.pdf`, `MCB.pdf`, `MIoT`) mencionan que la superposición con DM–UBA es "muy pequeña" asumiendo que DM–UBA no cubre Visión por Computadora ni NLP. Sin embargo, al haber cursado vos **Redes Neuronales** (CNNs/ResNet/VGG/RNN/GAN/Autoencoders), **Inteligencia Artificial Agéntica** (LLMs/RAG/MCP/Multi-agente) y **Series Temporales**, **tu solapamiento real con `CEIA` y el 2do año de `MIA` es significativamente mayor** que el que tendría un egresado que solo hizo el ciclo troncal.

---

## 2. Tabla comparativa maestra (las 5 maestrías)

| Maestría | Ficha | Bloques / Estructura | Carga / Duración | Modalidad | Contenido nuevo | Solap. parcial | Solap. alto | Curva de entrada técnica |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Microelectrónica (MME)** | [05_MME.md](./05_MME.md) | `CEM` (13) + `MME` (7) + 3 opt. | 2 años (9 h/sem año 1, 6 h/sem año 2) | 100 % a distancia | **90,0 %** *(18/20)* | **10,0 %** *(2/20)* | **0,0 %** *(0/20)* | **Muy alta** *(física de semiconductores y electrónica)* |
| **Internet de las Cosas (MIoT)** | [04_MIoT.md](./04_MIoT.md) | `CESE` (12) + `CEIoT` (10) + 3 opt. | 820 hs / 2 años (10 bim.) | 100 % a distancia | **86,4 %** *(19/22)* | **4,5 %** *(1/22)* | **9,1 %** *(2/22)* | **Alta** *(C embebido, RTOS, VHDL/FPGA + redes)* |
| **IA Embebida (MIAE)** | [02_MIAE.md](./02_MIAE.md) | `CESE` (12) + `CEIA` (11) + 2 opt. | 820 hs / 2 años (10 bim.) | 100 % a distancia | **60,9 %** *(14/23)* | **17,4 %** *(4/23)* | **21,7 %** *(5/23)* | **Alta** *(mitad `CESE` requiere base en C/hardware)* |
| **Computación de Borde (MCB)** | [03_MCB.md](./03_MCB.md) | `CEIoT` (10) + `CEIA` (11) + 4 opt. | 820 hs / 2 años (10 bim.) | 100 % a distancia | **42,9 %** *(9/21)* | **23,8 %** *(5/21)* | **33,3 %** *(7/21)* | **Moderada** *(software, redes, BD, cloud e IA)* |
| **Inteligencia Artificial (MIA)** | [01_MIA.md](./01_MIA.md) | `CEIA` (11) + `MIA` (10) + 4 opt. | 2 años (~9 h/sem) | 100 % a distancia | **28,6 %** *(6/21)* | **38,1 %** *(8/21)* | **33,3 %** *(7/21)* | **Baja** *(misma línea Python/ML/DL que DM–UBA)* |

---

## 3. Ranking por "Cero Repetición" (aprendizaje neto nuevo)

1. **MME — 90,0 % nuevo (0 % solapamiento alto):** Casi nula repetición, pero **cambia por completo de disciplina** (diseño físico y circuital de microchips/ASICs).
2. **MIoT — 86,4 % nuevo (9,1 % solapamiento alto):** La opción más limpia para **sumar un stack tecnológico entero complementario** (hardware embebido + RTOS + redes + cloud + apps IoT) repitiendo apenas 2 materias introductorias de Big Data/ML dentro de `CEIoT`.
3. **MIAE — 60,9 % nuevo (21,7 % solapamiento alto):** Punto medio híbrido: repetís gran parte de la base de `CEIA`, pero adquirís **todo el mundo embebido de `CESE`** para llevar modelos de IA a dispositivos de borde/TinyML.
4. **MCB — 42,9 % nuevo (33,3 % solapamiento alto):** Evita la electrónica de bajo nivel de `CESE`, pero combina `CEIoT` + `CEIA`, donde ambas especializaciones tienen materias de ML/Datos que se pisan con DM–UBA (aunque ofrece **4 optativas** para compensar).
5. **MIA — 28,6 % nuevo (33,3 % solapamiento alto):** Aunque su **Año 2** tiene materias muy valiosas que no viste (Visión III/ViT/SAM, Deep RL I–II, MLOps II / Aprendizaje Federado, Series II / cálculo estocástico), **el reglamento exige aprobar y defender antes la `CEIA` completa** ([FAQ MIA](./fuentes_pdf/FAQ_MIA.pdf)), obligándote a atravesar un primer año con altísima redundancia.

---

## 4. Potencial de equivalencias y normativa práctica del LSE–FIUBA

### Qué dicen las resoluciones y reglamentos oficiales
- **Reconocimiento de materias externas:** Los planes `MIAE.pdf`, `MCB.pdf` y `MIoT_RESCS_2021_629.pdf` facultan explícitamente a la Comisión de Maestría a *"expedirse respecto a las solicitudes que realicen los estudiantes sobre el reconocimiento de carga horaria de formación específica equivalente por cursos realizados fuera del ámbito de este posgrado"* (y establecen además hasta **48 hs reconocibles como asignaturas optativas** por cursos de posgrado externos con seguimiento y examen final).
- **Límite clave en MIA:** Según [FAQ_MIA.pdf](./fuentes_pdf/FAQ_MIA.pdf), **no es posible ingresar directamente al 2do año de `MIA` sin haber egresado (y defendido el Trabajo Final) de `CEIA`**.
- **Doble Trabajo Final en todas las maestrías:** Tanto las maestrías articuladas (`MIAE`, `MCB`, `MIoT`) como las secuenciales (`MIA`, `MME`) requieren aprobar **dos** trabajos integradores/finales: uno al cierre del Año 1 (`Taller Integrador` de 60 hs o `Taller de Trabajo Final` de Especialización) y el `Trabajo Final de Maestría` en el Año 2 (`Taller de Trabajo Final` de 160 hs). En `MIA`, el segundo trabajo puede ser continuación del primero, pero ambos requieren su propia memoria y defensa oral ante jurado.
- **Regularidad y asistencia ([Reglamento](./fuentes_pdf/Reglamento_Cursada_LSE.pdf)):** 75 % de asistencia sincrónica obligatoria controlada vía API de Google Meet y cuestionarios en vivo; máximo 2 años corridos por cada etapa; tolerancia de hasta 2 aplazos (al 3ro se pierde la regularidad).
- **Aranceles publicados (referencia cohorte 2027, residentes / graduados en Argentina):**
  - Especializaciones base (`CEIA`, `CESE`, `CEIoT`, `CEM`): matrícula **AR\$ 1.831.400** + 10 cuotas desde **AR\$ 732.560** (actualizables por inflación; `CESE` y `CEIoT` publican 10 % de descuento en matrícula abonando en diciembre).
  - Año 2 de `MIAE`, `MCB` y `MIoT`: se abonan los aranceles de la segunda especialización (`CEIA`/`CESE`/`CEIoT`).
  - Año 2 de `MIA`: matrícula **AR\$ 1.831.400** + 10 cuotas desde **AR\$ 732.560** (actualizables).
  - Año 2 de `MME`: matrícula **AR\$ 1.398.400** + 10 cuotas desde **AR\$ 559.360** (actualizables).

### Materias de DM–UBA más fuertes como candidatas a equivalencia
*(Siempre sujetas a evaluación de programas y aprobación formal por la Comisión de la carrera destino)*:
- **En `CEIA` (aplica a `MIA`, `MIAE`, `MCB`):**
  - *Probabilidad y estadística para IA* ← [Enfoque Estadístico](../01_Obligatorias/06_Enfoque_Estadistico_del_Aprendizaje/README.md) + [Inferencia Bayesiana](../02_Electivas/04_Inferencia_Bayesiana/README.md)
  - *Análisis de datos* ← [Análisis Inteligente de Datos](../01_Obligatorias/01_Analisis_Inteligente_de_Datos/README.md) + [Enfoque Estadístico](../01_Obligatorias/06_Enfoque_Estadistico_del_Aprendizaje/README.md)
  - *Inteligencia artificial* y *Aprendizaje de máquina I* ← [Aprendizaje Automático](../01_Obligatorias/02_Aprendizaje_Automatico/README.md) + [Enfoque Estadístico](../01_Obligatorias/06_Enfoque_Estadistico_del_Aprendizaje/README.md)
  - *Aprendizaje profundo* ← [Redes Neuronales](../02_Electivas/01_Redes_Neuronales/README.md)
- **En `CEIoT` (aplica a `MCB`, `MIoT`):**
  - *Gestión de grandes volúmenes de datos (Big Data)* y *Aprendizaje automático (ML)* ← [Data Mining](../01_Obligatorias/03_Data_Mining/README.md) + [Aprendizaje Automático](../01_Obligatorias/02_Aprendizaje_Automatico/README.md) + [Redes Neuronales](../02_Electivas/01_Redes_Neuronales/README.md)

---

## 5. Top optativas del LSE–FIUBA que mejor complementan DM–UBA

Si cursás alguna de las maestrías (o evaluás tomar cursos sueltos/optativos), las asignaturas del catálogo oficial (`informacion-detallada-de-los-cursos-optativos`) con mayor aporte diferencial frente a DM–UBA son:

1. **Operaciones de aprendizaje automático III (LLMOps):** *serving*, *fine-tuning* de SLMs, optimización de inferencia y observabilidad en producción.
2. **Inteligencia Artificial Embebida:** compresión de modelos (*pruning*, cuantización, destilación, NAS) y TinyML.
3. **Visión por Computadora 3D:** geometría multivista, *point clouds*, *NeRFs* y *Foundation Models 3D*.
4. **Tecnologías Cloud / Servicios Cloud:** contenedores, orquestación, IaC, DevOps y redes en la nube.
5. **Bases de datos para IA:** SQL/NoSQL, Data Lake / Lakehouse y bases vectoriales en producción.
6. **Principios y Aplicaciones para dispositivos LoRa/LoRaWAN** / **Fundamentos de Robótica con ROS2** / **Procesamiento de Señales (CMSIS-DSP)** *(según orientación hardware/IoT)*.
7. **Redes Neuronales Informadas por Física (PINNs)** / **IA aplicada a FinTech** *(según interés de dominio)*.

---

## 6. Guía de decisión condicional

| Si tu objetivo principal es... | Opción recomendada | Por qué |
| --- | --- | --- |
| **Profundizar en IA aplicada de última generación (Visión 2D/3D/ViT, Deep RL, MLOps/LLMOps)** sin tocar hardware | **MIA** *(solo si lográs amplio reconocimiento de `CEIA`, o si priorizás el título/red de contactos y asumís ~71 % de solapamiento parcial/alto)* | El Año 2 de `MIA` tiene exactamente la frontera moderna de IA/MLOps/RL/Visión que falta en DM–UBA, pero la barrera de entrada obligatoria de `CEIA` repite mucho terreno conocido. |
| **Dar el salto hacia Edge AI / TinyML** combinando IA con programación en C, RTOS, Linux embebido y FPGA | **MIAE** | Mantiene el foco en IA pero te entrega un 61 % de contenido totalmente nuevo a través de `CESE`, posicionándote en un nicho técnico escaso (*Embedded ML*). |
| **Integrar datos/IA con infraestructura IoT, redes, cloud y apps** sin bajar a electrónica/VHDL/RTOS | **MCB** | Curva de entrada accesible desde software/datos; combina conectividad IoT, ciberseguridad, web/mobile y 4 optativas (Cloud/LLMOps/TinyML), aunque repite bases en `CEIA` y `CEIoT`. |
| **Maximizar "cero repetición" en ingeniería de software, redes y sistemas físicos conectados (IoT end-to-end)** | **MIoT** | **86,4 % de contenido nuevo** y solo 2 materias solapadas con DM–UBA; te transforma en perfil full-stack de hardware/embebidos + conectividad + plataforma IoT. |
| **Cambiar completamente de rubro hacia el diseño de microchips/ASICs** | **MME** | **90,0 % de contenido nuevo (0 % solapamiento alto)**, pero exige base previa de ingeniería electrónica/física y apunta a diseño de silicio, no a ciencia de datos. |

---

## 7. Fuentes oficiales descargadas

- [MIAE.pdf — Plan de Estudios EXP-UBA 5341365/2021](./fuentes_pdf/MIAE.pdf)
- [MCB.pdf — Plan de Estudios EXP-UBA 5341348/2021](./fuentes_pdf/MCB.pdf)
- [MIoT_RESCS_2021_629.pdf — Resolución CS 629/21](./fuentes_pdf/MIoT_RESCS_2021_629.pdf)
- [Reglamento_Cursada_LSE.pdf — Reglamento de Cursada y Asistencia (junio 2025)](./fuentes_pdf/Reglamento_Cursada_LSE.pdf)
- [FAQ_MIA.pdf — Preguntas frecuentes oficiales de la MIA](./fuentes_pdf/FAQ_MIA.pdf)
