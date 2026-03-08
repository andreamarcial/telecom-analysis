# telecom-analysis
Sprint 7 final project

# Análisis de Clientes ConnectaTel

## Objetivo del Proyecto

Evaluar el comportamiento de los clientes de **ConnectaTel**, una empresa de telecomunicaciones en Latinoamérica, con datos registrados hasta el año 2024. El análisis busca construir un perfil estadístico de los clientes, detectar comportamientos atípicos y crear segmentos de clientes para identificar patrones de consumo, diseñar estrategias de retención y sugerir mejoras en los planes ofrecidos.
---
## Datasets Utilizados

| Archivo | Descripción |
|---|---|
| `plans.csv` | Información de los planes actuales (precio, minutos incluidos, GB, costo por extra) |
| `users_latam.csv` | Información de los clientes (edad, ciudad, fecha de registro, plan, churn) |
| `usage.csv` | Detalle del uso real de los servicios (llamadas y mensajes) |

Los archivos deben ubicarse en la carpeta `/datasets/` para ejecutar el notebook correctamente.
---
## Etapas del Análisis

1. **Carga y exploración** — Carga de los 3 datasets, revisión de estructura, tipos de datos y valores nulos.
2. **Identificación de problemas de calidad** — Detección de valores nulos, sentinels (-999, "?") y fechas fuera de rango.
3. **Limpieza de datos** — Reemplazo de sentinels por la mediana o `pd.NA`, corrección de fechas imposibles y verificación de nulos MNAR en `duration` y `length`.
4. **Summary statistics por usuario** — Agrupación de `usage` por `user_id` para obtener métricas de uso (mensajes, llamadas, minutos) y combinación con `users`.
5. **Visualización de distribuciones y outliers** — Histogramas por plan e identificación de outliers con boxplots y método IQR.
6. **Segmentación de clientes** — Clasificación por nivel de uso (Bajo, Medio, Alto) y por grupo de edad (Joven, Adulto, Adulto Mayor).
7. **Insight ejecutivo** — Conclusiones accionables para el negocio basadas en los hallazgos del análisis.
---
## Cómo Ejecutar el Notebook

### Opción A — Google Colab (recomendado)

1. Abre [Google Colab](https://colab.research.google.com/)
2. Ve a **File → Upload notebook** y sube el archivo `.ipynb`
3. Sube los datasets al entorno de Colab:
   ```
   from google.colab import files
   uploaded = files.upload()
   ```
4. Ejecuta todas las celdas con **Runtime → Run all**

### Opción B — Jupyter Notebook local

1. Clona o descarga este repositorio
2. Instala las dependencias:
   ```
   pip install pandas seaborn matplotlib numpy
   ```
3. Coloca los archivos CSV en una carpeta `/datasets/`
4. Abre el notebook con:
   ```
   jupyter notebook S7_Version-Estudiante-Project-ConnectaTel.ipynb
   ```
---
## Guía de Reproducción

1. Asegúrate de tener los 3 archivos CSV disponibles en `/datasets/`
2. Ejecuta las celdas **en orden secuencial** — cada paso depende del anterior
3. Las librerías necesarias son: `pandas`, `seaborn`, `matplotlib`, `numpy`
4. El notebook está diseñado para ejecutarse de principio a fin sin modificaciones
5. Si alguna celda falla, verifica que la celda anterior se haya ejecutado correctamente
---
## Tecnologías Utilizadas

- Python 3.9+
- pandas
- seaborn
- matplotlib
- numpy
