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
## Tecnologías Utilizadas

- Python 3.9+
- pandas
- seaborn
- matplotlib
- numpy

## Análisis ejecutivo
⚠️ Problemas detectados en los datos

USERS

En age se encontraron valores sentinel de -999 qye representaban datos inválidos. fueron reemplazados por la media para no sesgar el análisis.
En city el 11.72% de los registros contenia valor '?' y fueron reemplazados por nulos (pd.NA)
churn_date contenía 3534 registros nulos, que representaban el 88.35%, se decidió ignorar la columna al no ser relevante para el análisis actual.
Para reg_date se marcaron como nulas las fechas del 2025 para arriba, y se deja como válido los datos hasta el 2024.
USAGE

22076 nulos confirmados como MNAR en duration, que corresponden a registros de 'texto' (Los mensajes no tienen duración).
En length se confirman como MNAR 17896 nulos que corresponden a registros de llamadas (Las llamadas no tienen longitud en caracteres).
🔍 Segmentos por Edad

JOVEN(<30 AÑOS): Segmento menor, con distribución uniforme entre planes.
ADULTO (30 - 60 AÑOS): Concentra la mayor parte de usuarios 'Básico', es el núcleo del negocio.
ADULTO MAYOR (> 60 AÑOS): Tiene una mayor proporción de usuarios 'Premium', especialmente notable entre los 70 y 80 años.
📊 Segmentos por Nivel de Uso

Bajo uso (llamadas < 5 y mensajes < 5): segmento más numeroso, predominantemente usuarios 'Básico' con llamadas cortas (0-20 min).
Uso medio (llamadas < 10 y mensajes < 10): segmento intermedio, mezcla equilibrada de ambos planes.
Alto uso (llamadas ≥ 10 o mensajes ≥ 10): segmento minoritario pero valioso, con mayor proporción de usuarios 'Premium'.
➡️ Esto sugiere que ...

Esto sugiere que ConnectaTel tiene una base de clientes mayoritariamente conservadora en su consumo, con un núcleo de heavy users que representa una oportunidad de monetización.
💡 Recomendaciones

Crear un plan intermedio entre 'Básico' y 'Premium' dirigido al segmento Adulto de uso medio, que actualmente no tiene un plan que se ajuste bien a su consumo real.
Diseñar promociones para Adultos Mayores orientadas al plan 'Premium', ya que este grupo muestra mayor propensión a adoptarlo.
Investigar a los heavy users (Alto uso) para ofrecerles beneficios exclusivos que refuercen su retención, ya que son los clientes de mayor valor para ConnectaTel.
Revisar la estrategia para usuarios de Bajo uso del plan Básico, ya que podrían estar en riesgo de churn al no aprovechar los beneficios de su plan.
