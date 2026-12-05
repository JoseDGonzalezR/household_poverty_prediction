# Análisis de ingresos laborales con datos de la GEIH 2018

Proyecto colaborativo desarrollado en el curso **Big Data y Machine Learning para Economía Aplicada**, de la Universidad de los Andes (**2023**).

El ejercicio utiliza información de la Gran Encuesta Integrada de Hogares (**GEIH**) de **2018** para estudiar características socioeconómicas y laborales de la población de Bogotá mediante herramientas de extracción, preparación y análisis de datos.

## Estructura del repositorio

```text bdml_problem_set_1/ ├── scripts/       Código de extracción, limpieza y análisis ├── stores/        Bases de datos utilizadas en el ejercicio ├── report/        Informe y documentación del proyecto └── outputs/       Tablas y resultados generados ```

## Mi contribución

Mi participación individual, respaldada por los scripts y el historial de commits, incluyó:

- Desarrollo de un script de web scraping en R (`rvest`) para extraer tablas de diez páginas **HTML** con información de la **GEIH** **2018** y consolidarlas en una base de datos.
- Limpieza y preparación de datos: filtrado de observaciones, tratamiento de valores extremos mediante el percentil 99 y selección de variables.
- Análisis exploratorio de la variable de ingreso laboral por hora.
- Elaboración de una tabla de valores faltantes y estadísticas descriptivas de la base analítica.

**Tecnologías:** R, `rvest`, `tidyverse`, `dplyr`, `stargazer` y `xtable`.

El proyecto fue desarrollado conjuntamente con Catalina Durán (@catalinad18), Héctor
Segura (@HectorSegura), y Santiago Herrera (@s-herrerag).

## Repositorio original

Este repositorio es un fork del proyecto colaborativo original:

[**BDML** Problem Set 1 – repositorio original](https://github.com/s-herrerag/bdml_problem_set_1)

El trabajo fue desarrollado en equipo en el marco del curso. Las contribuciones descritas en esta sección corresponden a mi participación individual; el informe y los resultados generales reflejan el trabajo conjunto de sus integrantes.
