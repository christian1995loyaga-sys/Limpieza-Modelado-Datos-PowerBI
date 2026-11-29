# Limpieza y Modelado de Datos en Power BI (Power Query + Power Pivot)

## Descripción del proyecto
Este proyecto consiste en la extracción, limpieza, transformación (ETL) y modelado relacional de un conjunto de datos superior a **5,000 registros** utilizando **Power BI Desktop**. El objetivo principal es preparar datos crudos mediante **Power Query** y estructurar un modelo analítico sólido de al menos **4 tablas** en **Power Pivot** para garantizar la integridad de la información y facilitar el análisis posterior.

## Vista previa del modelo y reporte
![Vista previa del entregable](captura_dashboard.png)

## Especificaciones técnicas del entregable
* **Archivo entregable:** `[Nombre_de_tu_archivo].pbix`
* **Fuente de datos:** `[Ej. Dataset de ventas / Kaggle / Datos públicos - indicar cantidad exacta de filas, ej. 12,500 registros]`
* **Limpieza y transformación (Power Query):**
  * Eliminación de duplicados, valores nulos e inconsistencias de formato.
  * Normalización de tipos de datos (fechas, textos, valores numéricos y moneda).
  * Estandarización y creación de columnas calculadas necesarias para el análisis.
* **Modelado de datos (Power Pivot):**
  * Estructura relacional compuesta por **[X] tablas** (tabla de hechos y tablas de dimensiones).
  * Configuración de relaciones uno a muchos (`1:*`) y cardinalidad adecuada para evitar ambigüedades.
* **Tabla Calendario (Lenguaje M):**
  * Creación dinámica de tabla de fechas mediante script en **Lenguaje M** (`List.Dates`), incluyendo columnas de año, mes, número de mes, trimestre y día de la semana.

## Herramientas utilizadas
* **Power BI Desktop**
* **Power Query (Lenguaje M)**
* **Power Pivot (Modelado relacional)**
