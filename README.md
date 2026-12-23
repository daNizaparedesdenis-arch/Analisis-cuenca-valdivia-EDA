# Análisis Ambiental y Económico de la Cuenca de Valdivia (2008–2020) 💧📉

## 📖 Descripción del Proyecto
Este proyecto de análisis de series de tiempo evalúa la interacción histórica de 12 años entre la disponibilidad hídrica natural y el comportamiento económico del agua potable en el sur de Chile. Específicamente, cruza registros históricos de **precipitaciones**, **caudales fluviales** de la Cuenca de Valdivia y la **tarifa de agua potable** (Aguas Décima) para responder una pregunta clave de gestión territorial y económica:

> *¿Cómo responde el valor tarifario del agua potable frente a las variaciones y tendencias de largo plazo en la disponibilidad hídrica de la cuenca?*

---

## 💡 Principales Hallazgos (2008–2020)
* **Desacoplamiento entre disponibilidad hídrica y tarifa:** Entre 2008 y 2015, el caudal promedio anual cayó un **-28,1%**, mientras que la tarifa del agua potable aumentó un **+26,5%** en el mismo período.
* **Comportamiento estructural opuesto:** Mientras el caudal presenta una alta variabilidad interanual (con caídas bruscas en 2009 y repuntes en 2013 detectados mediante medias móviles de 3 años), la tarifa muestra una tendencia alcista constante y lineal.
* **Conclusión regulatoria y de gestión:** No existe una correlación directa de corto plazo entre la escasez hídrica puntual y el precio al consumidor, lo que refleja la rigidez de los ciclos de fijación tarifaria sanitaria (indexación económica) frente a la volatilidad climática de la cuenca.

---

## 🛠️ Stack Tecnológico
* **Lenguaje:** Python 3
* **Manipulación y Análisis de Datos:** `Pandas`
* **Visualización de Datos:** `Matplotlib`
* **Entorno:** Jupyter Notebook

---

## 🚀 Etapas Desarrolladas

### Fase 1: Preparación, Limpieza y Consolidación de Datos (`Data Preparation`)
Estructuración y cruce de bases de datos gubernamentales y públicas heterogéneas en un único modelo analítico temporal:
* **Ingeniería de Fechas (`Datetime`):** Estandarización y unificación de columnas temporales fragmentadas (año, mes, día) al formato estándar `datetime64` en múltiples fuentes.
* **Reestructuración de Datos (`Reshaping`):** Implementación de `pd.melt()` para transformar matrices tarifarias desde formato ancho (*wide*) a formato largo (*long*), filtrando los registros de la concesionaria Aguas Décima.
* **Limpieza de Archivos Complejos:** Automatización de lectura para planillas Excel con encabezados múltiples, extrayendo dinámicamente años incrustados en filas de datos y normalizando nombres de columnas.
* **Integración Relacional (`Merge`):** Consolidación de las tres fuentes (clima, hidrología y economía) mediante `pd.merge()` (*Inner Join* por fecha), generando un DataFrame limpio y continuo (`df_final_valdivia`).

### Fase 2: Visualización y Análisis de Tendencias
Modelamiento exploratorio para aislar macro-tendencias y medir variaciones relativas:
* **Gráficos de Doble Eje Y:** Visualización simultánea de caudal promedio (`m³/s`) y tarifa (`$/m³`) en escalas independientes para evitar distorsiones visuales.
* **Suavizado de Estacionalidad:** Aplicación de medias móviles de 3 años (`.rolling(window=3)`) para filtrar el ruido climático anual y observar la trayectoria estructural de la cuenca.
* **Cálculo Dinámico de Elasticidad:** Programación de variación porcentual acumulada respecto al año base 2008 (`0%`), detectando automáticamente el límite superior de la serie mediante `.max()`.

---

## 🔜 Próximos Pasos (Fase 3)
* **Integración Geoespacial (`GeoPandas`):** Incorporar capas vectoriales de la red hidrográfica y estaciones fluviométricas de la Cuenca de Valdivia para contextualizar espacialmente los puntos de monitoreo.
* **Análisis Estadístico de Correlación:** Evaluar rezagos temporales (*time lags*) entre precipitaciones, caudales y revisiones tarifarias.
