# Data Mining

Proyectos académicos colaborativos de Minería de Datos desarrollados en Ingeniería en Informática, Duoc UC (2026). Aplicación de CRISP-DM, análisis exploratorio, preparación de datos y evaluación de modelos supervisados y no supervisados con Python.

## Proyectos

| Proyecto | Enfoque | Dataset original |
| --- | --- | --- |
| [StarCraft II](starcraft/) | Análisis exploratorio del rendimiento competitivo | 3.395 registros, 20 variables |
| [Weather Australia](weather-australia/) | Clasificación, regresión y clustering meteorológico | 142.193 registros, 24 variables |

## StarCraft II — Análisis de rendimiento competitivo

Estudio de las relaciones entre el nivel competitivo (`LeagueIndex`) y las características del comportamiento de los jugadores, centrado en las fases Business Understanding y Data Understanding de CRISP-DM.

- Normalización de formatos numéricos inconsistentes en el CSV.
- Análisis de valores faltantes, duplicados y distribuciones.
- Estadística descriptiva, detección de valores atípicos mediante IQR y matrices de correlación.
- Exploración de indicadores como acciones por minuto (APM), latencia, uso de atajos y ciclos de percepción-acción (PACs).
- Identificación de desbalance entre ligas y asociaciones estadísticas como base para un modelado posterior.

| Archivo | Contenido |
| --- | --- |
| [StarCraft.ipynb](starcraft/StarCraft.ipynb) | Análisis exploratorio y visualizaciones |
| [starcraft_duoc.csv](starcraft/starcraft_duoc.csv) | Dataset utilizado en la evaluación |
| [Informe técnico](starcraft/StarCraft_Informe.pdf) | Metodología, hallazgos y propuestas |
| [Presentación](starcraft/StarCraft_Presentacion.pdf) | Síntesis del análisis |

El alcance es exploratorio: no se entrenaron modelos predictivos para este caso. Los resultados dependen de la interpretación de los formatos numéricos del CSV; los documentos originales contienen diferencias en algunos estadísticos descriptivos que requieren validación adicional.

## Weather Australia — Minería de datos meteorológicos

Análisis de observaciones meteorológicas diarias de Australia para estudiar la ocurrencia de lluvia al día siguiente (`RainTomorrow`), estimar la precipitación (`RISK_MM`) e identificar patrones climáticos mediante segmentación.

### Preparación y modelado

- Análisis de nulos, desbalance de clases y relaciones entre variables meteorológicas.
- Identificación de `RISK_MM` como fuente de fuga de información en clasificación.
- Pipelines de imputación por mediana y moda, escalamiento con StandardScaler y One-Hot Encoding en la tercera evaluación.
- Clasificación: regresión logística, árbol de decisión, Random Forest y KNN.
- Regresión: regresión lineal, árbol de regresión, Random Forest y KNN.
- Segmentación: K-Means, clustering jerárquico, DBSCAN y Gaussian Mixture.
- Comparación de métricas y visualizaciones de resultados en Google Colab.

### Resultados reportados en la evaluación final

| Tarea | Modelo seleccionado | Métricas |
| --- | --- | --- |
| Clasificación | Regresión logística | F1-score: 0,6020 |
| Regresión | Random Forest Regressor | R²: 0,3212; RMSE: 7,3544 mm |
| Segmentación | K-Means (k=3) | Silhouette: 0,1312; Davies-Bouldin: 2,2352 |

La selección del clasificador prioriza F1-score frente a accuracy debido al desbalance de clases. El R² y la silueta reflejan limitaciones predictivas y una separación débil de los grupos, respectivamente. Las métricas proceden de las evaluaciones originales, no de una nueva ejecución independiente.

| Archivo | Contenido |
| --- | --- |
| [Eva2.ipynb](weather-australia/Eva2.ipynb) | EDA y clasificación inicial con Random Forest |
| [Eva3.ipynb](weather-australia/Eva3.ipynb) | Comparación de modelos supervisados y no supervisados |
| [weatherAUS.csv](weather-australia/weatherAUS.csv) | Dataset meteorológico |
| [Informe EA2](weather-australia/documentation/Weather_EA2.docx) | Diagnóstico y preparación de datos |
| [Presentación EA2](weather-australia/documentation/Weather_EA2_Presentacion.pdf) | Resultados de clasificación inicial |
| [Informe final](weather-australia/documentation/Weather_ET.pdf) | Evaluación, selección de modelos y propuestas |
| [Presentación final](weather-australia/documentation/Weather_ET_Presentacion.pptx) | Síntesis del examen transversal |

## Tecnologías

Python · Jupyter Notebook · Google Colab · Pandas · NumPy · Matplotlib · Seaborn · scikit-learn · CRISP-DM

## Reproducción y alcance

1. Abrir el notebook correspondiente en Google Colab.
2. Ejecutar las celdas de importación y cargar el CSV asociado cuando se solicite.
3. Ejecutar las celdas en orden para revisar el análisis y las visualizaciones.

Se conservan los notebooks, datos e informes académicos originales. No se incluye un entorno de dependencias versionadas. En `Eva2.ipynb` existe una celda auxiliar que intenta eliminar `RISK_MM` por segunda vez; puede omitirse si la columna ya fue eliminada. El preprocesamiento inicial de esa evaluación se realiza antes de la partición, mientras que `Eva3.ipynb` utiliza pipelines ajustados durante el entrenamiento.

La evaluación meteorológica utiliza particiones aleatorias; para una validación orientada a pronósticos reales se recomienda una partición temporal y pruebas por estación. El panel de comparación de modelos se encuentra en el notebook; el dashboard ejecutivo y la automatización descritos en los informes son propuestas, no servicios desplegados en producción.
