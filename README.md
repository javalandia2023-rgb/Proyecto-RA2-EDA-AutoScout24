# Proyecto RA2 - Análisis Exploratorio de Datos (AutoScout24)

**Alumno:** Manuel Gomariz Quero

## ¿De qué trata este proyecto?
En este trabajo realizo un Análisis Exploratorio de Datos (EDA) en Python sobre una muestra de **20.000 anuncios de coches de segunda mano** de AutoScout24. El objetivo es limpiar, transformar y preparar los datos paso a paso para poder predecir el precio de venta (`price`).

## Archivos incluidos
* **`.ipynb`**: Cuaderno de Google Colab ejecutado con todo el código, gráficos y explicaciones.
* **`.py`**: Archivo con el código fuente en Python.
* **`autoscout24_dataset_ligero_20000`**: Dataset utilizado para el análisis.

## Pasos realizados
1. Carga de datos y revisión inicial de la tabla.
2. Limpieza de columnas innecesarias y primeros gráficos.
3. Relleno de datos vacíos (*missing*) usando la mediana y la moda.
4. Conversión de columnas de texto a números (*One-Hot Encoding*).
5. Estudio de la forma de los datos (asimetría y curtosis).
6. Detección de valores anómalos (*outliers*) con diagramas de caja.
7. Análisis de correlación y relaciones entre variables.
8. Creación de nuevas variables útiles (`age`, `km_per_year` y `power_to_weight`).
9. Transformación con logaritmos y escalado de los datos (`StandardScaler`).
10. Ranking de variables más importantes usando *Random Forest*.
11. Balanceo de clases en entrenamiento mediante la técnica *SMOTE*.

