# 📊 Análisis de Negocio y Ventas de Supermercado (Business Analytics)

Este proyecto corresponde al **Reto 3 del curso Odisea Data (Business Intelligence y Big Data)**. El objetivo es realizar un análisis integral de datos empresariales utilizando técnicas de Business Analytics para identificar patrones de comportamiento, optimizar operaciones y formular recomendaciones estratégicas basadas en datos.

![Dashboard Principal](assets/Dashboard.png)

---

## 🎯 Objetivos y Metodología

Siguiendo el flujo de trabajo de análisis de negocio, el proyecto se ha estructurado en las siguientes fases:

1. **Selección y Exploración de Datos:** Importación del dataset `supermarket_sales.csv` (fuente: Kaggle) y análisis descriptivo inicial (media, mediana, moda, desviación estándar).
2. **Limpieza y Preparación (ETL):** 
   * Corrección de formatos regionales (importación en formato EE. UU.).
   * Tratamiento de valores nulos, detección de *outliers* y eliminación de registros duplicados.
   * **Feature Engineering:** Creación de 3 nuevas variables de negocio clave para enriquecer el análisis.
3. **Análisis Exploratorio (EDA) y Business Analytics:** Identificación de tendencias, correlaciones y segmentación mediante visualizaciones interactivas en Power BI.
4. **Desarrollo de Recomendaciones:** Propuestas prácticas orientadas a la toma de decisiones ejecutivas respaldadas por métricas.

---

## 📁 Estructura del Repositorio

El proyecto está organizado en los siguientes directorios para facilitar la navegación y evaluación de los entregables:

```text
├── assets/                                                           # Capturas del proceso ETL y dashboard final
│   ├── antes de limpieza.png
│   ├── Crear 3 nuevas variables de negocio (Feature Engineering).png
│   ├── Dashboard.png
│   ├── dataset supermercado limpio.png
│   ├── importacion formato correctto eeuu.png
│   └── suprimir duplicados.png
├── data/                                                             # Conjuntos de datos original y procesado
│   ├── supermarket_sales.csv                                         # Dataset original (Kaggle)
│   └── dataset_supermercado_limpio.xlsx                              # Entregable: Dataset limpio y transformado
├── docs/                                                             # Documentación y entregables ejecutivos
│   ├── Documentacion_Reto3_EvaPlanaObispo.pdf                        # Entregable: Informe detallado de análisis
│   └── Presentacion_Reto3_EvaPlanaObispo.pptx                        # Entregable: Presentación de hallazgos
└── powerbi/                                                          # Archivo editable de visualización
    └── Reto3_EvaPlanaObispo.pbix                                     # Modelo de datos y panel interactivo
```

---

## 🛠️ Proceso Técnico (ETL en Power BI / Excel)

Durante la fase de preparación de datos se documentaron los hitos principales de transformación:

| Estado Inicial | Proceso de Transformación (Feature Engineering) | Resultado Final |
| :---: | :---: | :---: |
| ![Antes](assets/antes%20de%20limpieza.png) | ![Feature Engineering](assets/Crear%203%20nuevas%20variables%20de%20negocio%20(Feature%20Engineering).png) | ![Limpio](assets/dataset%20supermercado%20limpio.png) |

---

## 📌 Entregables del Proyecto

* 📄 **Informe de Análisis:** [Ver Documentación en PDF](docs/Documentacion_Reto3_EvaPlanaObispo.pdf)
* 📊 **Presentación de Hallazgos:** [Descargar Presentación PPTX](docs/Presentacion_Reto3_EvaPlanaObispo.pptx)
* 🧹 **Dataset Preparado:** [Descargar Excel Limpio](data/dataset_supermercado_limpio.xlsx)
* 📈 **Modelo Interactivo:** [Archivo Power BI (.pbix)](powerbi/Reto3_EvaPlanaObispo.pbix)

---

## 💡 Aviso sobre Herramientas

Este proyecto se ha desarrollado utilizando **Power BI Desktop** y **Microsoft Excel**. Para abrir y explorar el archivo `.pbix` de forma local no se requiere licencia de pago, aunque la publicación en servicios en la nube puede estar sujeta a periodos de prueba o suscripciones de Microsoft Power BI Service.

---
**Autora:** Eva Plana Obispo
