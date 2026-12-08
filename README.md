# EverPeak Retail Analysis - Sprint 6

Este repositorio contiene el análisis del caso EverPeak-SilverBasket realizado durante el Sprint 6 del programa Data Analyst de TripleTen.

El dataset `everpeak_retail.csv` contiene órdenes de clientes con valores faltantes, sentinels (como -999 y "?"), outliers y otros problemas de calidad que simulan datos reales de retail.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Jbhdz/Analysis-everpeak/blob/main/notebooks/everpeak_analysis.ipynb)

## Objetivo del análisis

- Identificar problemas de calidad de datos
- Construir un pipeline de limpieza reproducible con funciones
- Analizar distribuciones, sesgos y outliers (IQR, z-score y winsorización)
- Segmentar clientes por edad y gasto
- Generar insights para el equipo de Estrategia e Integración de EverPeak

## Estructura del repositorio

```
Analysis-everpeak/
├── notebooks/
│   └── everpeak_analysis.ipynb
└── README.md
```

## Contenido del notebook

`notebooks/everpeak_analysis.ipynb` es el notebook principal. Incluye:

1. Carga e inspección inicial del dataset
2. Diagnóstico de calidad (nulos, cardinalidad, sentinels, fechas inválidas)
3. Pipeline de limpieza (`clean_data`)
4. Estadísticas descriptivas y distribuciones (histogramas y boxplots)
5. Detección y tratamiento de outliers
6. Segmentación de clientes y conclusiones

## Cómo abrir el notebook en Google Colab

Haz clic en el botón **Open in Colab** de arriba, o:

1. Abre `notebooks/everpeak_analysis.ipynb` en GitHub
2. Haz clic en **Open in Colab** al inicio del notebook

## Cómo reproducir el análisis

1. Abre el notebook en Colab
2. Sube el archivo `everpeak_retail.csv` al panel de archivos de Colab y ajusta la ruta de carga si es necesario (en el entorno del curso la ruta es `/datasets/everpeak_retail.csv`)
3. Ejecuta las celdas en orden con **Entorno de ejecución → Ejecutar todas**
