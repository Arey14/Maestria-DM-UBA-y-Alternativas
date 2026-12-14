# Sistemas de Información Geográfica (SIG)

[← Volver al índice principal](../../README.md) · [Mapa de Competencias](../../MAPA_DE_COMPETENCIAS.md)

## Ficha de la materia

| Campo | Detalle |
| --- | --- |
| **Código oficial** | `MDM1100001` |
| **Ciclo** | Electiva / Optativa (Maestría) |
| **Carga horaria** | 3 hs semanales, duración cuatrimestral (1 h teórica + 2 hs prácticas) |
| **Docentes** | Mg. Federico Bayle, Dra. Carolina Ramos *(según ficha web oficial)* |
| **Modalidad** | Teórico-práctica con software libre geoespacial y Python |
| **Fuente oficial** | [Programa oficial (PDF)](./SIG.pdf) · [Ficha en datamininguba.com.ar](https://datamininguba.com.ar/datamining/sistemas-de-informacion-geografica-sig/) |

## Objetivos y enfoque

Introducir al maestrando en los fundamentos y herramientas de los Sistemas de Información Geográfica (SIG) y las técnicas de teledetección mediante software libre, profundizando en el modelado de datos espaciales (vectorial y ráster) para diseñar e implementar modelos predictivos escalables sobre grandes superficies aplicados a problemas técnicos e industriales.

## Programa analítico

1. **Fundamentos de los SIG**
   - Introducción a los SIG: definición y conceptos fundamentales.
   - Elementos de un SIG: software, datos, usuarios e información.
2. **Geodesia y sistemas de referencia**
   - Sistemas de coordenadas terrestres: Geoide, Elipsoide y Proyecciones cartográficas.
3. **Modelos de datos espaciales**
   - Modelos de datos de un SIG: **Ráster**, **Vector** y **bases de datos relacionales** espaciales.
   - Tipos de datos vectoriales: punto, línea y polígono.
   - Tipos de datos ráster: introducción a la **Teledetección**.
   - **Modelo Digital de Elevaciones (DEM)**.
4. **Modelado predictivo en Teledetección**
   - Modelos predictivos basados en píxeles (*pixel-based*).
   - Modelos predictivos basados en el paradigma **OBIA** (*Geographic Object-Based Image Analysis*).
5. **Proyecto integrador aplicado**
   - Análisis, diseño e implementación de un modelo predictivo de **mapeo de cultivos para la provincia de Santa Fe** usando herramientas de teledetección y datos espaciales *(en ediciones previas publicadas en la web oficial, mapeo de áreas inundadas para la provincia de Buenos Aires)*.

## Conceptos, técnicas y herramientas clave

- **Representación geoespacial:** Geoide, elipsoide, proyecciones cartográficas (CRS), geometrías vectoriales (punto, línea, polígono), datos ráster y Modelos Digitales de Elevaciones (DEM).
- **Teledetección y análisis espacial:** Clasificación y modelado predictivo basado en píxeles y análisis orientado a objetos geográficos (**OBIA**).
- **Stack tecnológico oficial:** **QGIS 3.22.13**, **GDAL/OGR 3.6.9**, **Orfeo Toolbox 8.1.0**, **Python 3.10.4**, bases de datos relacionales espaciales y fuentes oficiales (IGN, INTA).

## Bibliografía oficial

- Blaschke, T. (2010). *Object based image analysis for remote sensing*. ISPRS Journal of Photogrammetry and Remote Sensing, 65(1): 2–16.
- Blaschke, T., Hay, G. J., Kelly, M., Lang, S., Hofmann, P., Addink, E., Feitosa, R. Q., van der Meer, F., van der Werff, H., van Coillie, F., & Tiede, D. (2014). *Geographic Object-Based Image Analysis – Towards a new paradigm*. ISPRS Journal of Photogrammetry and Remote Sensing, 87: 180–191.
- Blaschke, T., & Strobl, J. (2001). *What’s wrong with pixels? Some recent developments interfacing remote sensing and GIS*. GeoBIT/GIS, 6(1): 12–17.
- Chuvieco, E. (2002). *Teledetección ambiental*. Ed. Ariel Ciencia.
- Felicísimo, A. M. (1994). *Modelos Digitales de Terreno*.
- QGIS Development Team. *QGIS Geographic Information System*. Open Source Geospatial Foundation Project ([qgis.osgeo.org](http://qgis.osgeo.org/)).
- Recursos institucionales: [Instituto Geográfico Nacional (IGN)](http://www.ign.gob.ar/) · [INTA](https://inta.gob.ar/).
