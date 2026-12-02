# Análisis de Movilidad Urbana y Productividad Económica en LATAM

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/acalixtroq/Portafolio-Alberto-Calixtro/blob/main/Analisis_Movilidad_Economia.ipynb)

## 🎯 Contexto y Objetivo del Proyecto
El crecimiento económico urbano suele venir acompañado de mayor demanda de transporte, pero ¿es la congestión vehicular un síntoma inevitable del desarrollo económico o un reflejo de ineficiencia en infraestructura?

Este estudio cruza **más de 1 millón de registros de tráfico en tiempo real** (*TomTom Traffic Index*) con indicadores socioeconómicos de ciudades (*OECD Cities*) para el año **2024**, con el objetivo de evaluar la relación entre el tiempo perdido en congestión (`jams_delay`) y el PIB per cápita (`city_gdp_capita`), e identificar ciudades prioritarias para inversión en transporte en Latinoamérica.

---

## 📂 Fuentes de Datos
* **`tomtom_traffic.csv` (1,004,464 registros):** Métricas de congestión vehicular en 387 ciudades de 55 países (retrasos acumulados en minutos, longitud de atascos en km, índices de tráfico en vivo e históricos).
* **`oecd_city_economy.csv` (30 registros):** Indicadores macroeconómicos y demográficos por ciudad (PIB per cápita, tasa de desempleo, calidad del aire PM2.5 y población).

---

## 🛠️ Metodología y Decisiones Técnicas
1. **Estandarización y Limpieza de Datos (`pandas`, `numpy`):**
   * **Normalización de esquemas:** Renombrado de columnas a formato `snake_case` para evitar errores en cruces relacionales.
   * **Conversión de formatos numéricos europeos:** Limpieza de separadores de miles (`.`) y decimales (`,`) en variables económicas (`15.782,00` → `15782.0`) y cálculo de población en valores absolutos.
   * **Filtrado temporal:** Extracción del componente anual (`datetime`) y acotamiento al corte operativo **2024**.
2. **Agregación a Nivel Ciudad:** Consolidación de más de un millón de mediciones horarias en promedios anuales por ciudad y país (`groupby`).
3. **Integración Relacional (`LEFT JOIN`):** Cruce de la tabla maestra de movilidad (387 ciudades) con los indicadores económicos de la OCDE mediante llaves compuestas (`city`, `year`).
4. **Análisis Visual y Detección de Anomalías (`matplotlib`, `seaborn`):** Evaluación de distribuciones mediante histogramas, *boxplots* con media superpuesta y gráficos de barras de doble eje para contrastar congestión frente a productividad.
5. **Exportación Reproducible:** Generación del dataset depurado [`ladb_mobility_economy_2024_clean.csv`](./ladb_mobility_economy_2024_clean.csv).

---

## 📊 Hallazgos Clave (Insights)
* **Impacto de la Calidad de Datos en el Cruce (96% de pérdida):** Al ejecutar el `LEFT JOIN`, se evidenció que mientras el índice de tráfico tiene cobertura global (387 ciudades), la base económica se concentra en Latinoamérica (15 ciudades coincidentes). Asimismo, diferencias tipográficas en los nombres (ej. `"Bogotá"` vs. `"Bogota"`) impidieron cruzar registros adicionales.
* **Jerarquía de Congestión en LATAM:**
  * **Ciudad de México** lidera la congestión regional y global con un promedio de **2,833 minutos** de retraso acumulado, superando a metrópolis como Tokio (2,153 min) y Nueva York (2,133 min).
  * **São Paulo** ocupa el segundo lugar regional con **1,729 minutos**.
  * **Bogotá (1,141 min)** y **Lima (1,052 min)** comparten un tercer escalón con niveles críticos y muy similares entre sí.
* **Detección de Anomalía en Datos Económicos:** Se identificó un valor atípico para **Santiago de Chile** (PIB per cápita registrado de ~$2,277 USD), inconsistente con el estándar regional y atribuible a un error de origen en la fuente.

---

## 💡 Recomendaciones Estratégicas
1. **Priorización de Inversión en Infraestructura (Bogotá):** Dentro de las ciudades con datos completos, **Bogotá** representa el caso más crítico de ineficiencia sistémica: soporta niveles de congestión (~1,141 min) comparables a grandes capitales globales, pero con un PIB per cápita (~$11,000 USD) significativamente menor al de sus pares regionales.
2. **Gobernanza y Normalización de Datos:** Implementar diccionarios de estandarización de nombres de ciudades (eliminando tildes y caracteres especiales) y códigos ISO antes de integrar fuentes internacionales para evitar sesgos por pérdida de muestra.

---

## 🚀 Cómo Revisar el Proyecto
* **Vista interactiva en la nube:** Haz clic en el botón **Open in Colab** en la parte superior.
* **Notebook completo:** Revisa el código, visualizaciones y análisis paso a paso en [`Analisis_Movilidad_Economia.ipynb`](./Analisis_Movilidad_Economia.ipynb).
