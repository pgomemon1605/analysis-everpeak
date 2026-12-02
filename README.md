# 📊 EverPeak Retail | Análisis exploratorio y calidad de datos con Python

**Proyecto académico de Data Analytics · Python · Pandas · NumPy · Matplotlib · Seaborn**

## 📌 Descripción del proyecto

EverPeak es un caso académico de análisis de datos de retail. El trabajo explora información de transacciones y clientes para evaluar la calidad de los registros, describir patrones de compra, identificar valores atípicos y ensayar criterios de segmentación.

El objetivo es convertir la exploración técnica de datos en información útil para formular preguntas y recomendaciones de negocio, **sin confundir valores atípicos con errores confirmados**.

## 🎯 Objetivos del análisis

- Inspeccionar la estructura y calidad de los datos de ventas y clientes.
- Detectar valores faltantes, códigos centinela y tipos de datos que requieren conversión.
- Analizar distribuciones de edad, precios, cantidades y valor de los pedidos.
- Comparar media, mediana, cuartiles y dispersión; detectar outliers mediante IQR y puntuaciones Z.
- Evaluar el efecto de limitar valores extremos mediante winsorización.
- Practicar segmentación de compras por volumen y medio de pago.
- Traducir los resultados en criterios de revisión y recomendaciones potenciales para retail.

## 🛠️ Herramientas y habilidades demostradas

| Herramienta | Aplicación en el proyecto |
|---|---|
| **Python / Pandas** | Lectura de CSV, filtros, valores nulos, fechas, estadísticas descriptivas y transformación de columnas |
| **NumPy** | Operaciones vectorizadas, `np.where()` y `np.clip()` |
| **Matplotlib / Seaborn** | Histogramas y boxplots para explorar distribuciones y posibles outliers |
| **Jupyter Notebook** | Desarrollo paso a paso y documentación del análisis |

**Técnicas practicadas:** `read_csv()`, `info()`, `describe()`, `isna()`, `value_counts()`, `to_datetime()`, `groupby()`, `quantile()`, `replace()`, `fillna()`, `apply()`, `np.where()` y `np.clip()`.

## 🗂️ Datos utilizados

Durante los ejercicios se trabajó con archivos disponibles en el entorno formativo de TripleTen:

- `/datasets/everpeak_retail.csv`: datos de retail utilizados para la exploración y revisión de calidad.
- `/datasets/everpeak_clean.csv`: versión limpia utilizada en ejercicios de análisis y visualización.

Entre las variables exploradas se encuentran:

| Dimensión | Variables |
|---|---|
| Cliente | `customer_id`, `customer_age`, `city`, `state` |
| Compra | `order_date`, `product_category`, `payment_method` |
| Transacción | `price`, `quantity`, `order_value` |

**Disponibilidad de datos:** los CSV pertenecen al entorno educativo y no se incluyen aquí. La reproducción fuera de TripleTen requiere acceso autorizado a los archivos y adaptar las rutas de lectura.

## 🔍 Metodología

### 1. Exploración inicial

Revisión de tipos de datos, estructura de columnas, categorías y estadísticas descriptivas; identificación de registros faltantes.

### 2. Diagnóstico de calidad

Análisis de valores nulos y centinelas, con atención a variables de edad y precio. Conversión de fechas y revisión de rangos válidos.

### 3. Preparación y tratamiento de valores faltantes

Práctica de reemplazo de valores inválidos y estrategias de imputación con media o mediana, considerando su efecto sobre la distribución.

### 4. Análisis descriptivo y visual

Uso de tablas de frecuencias, estadísticas por categoría, histogramas y diagramas de caja para estudiar compras, cantidades y precios.

### 5. Identificación y tratamiento de outliers

Cálculo de cuartiles e IQR, detección con puntuaciones Z y evaluación del efecto de la winsorización en `order_value`.

### 6. Segmentación exploratoria

Construcción de reglas de clasificación basadas en la cantidad comprada y el medio de pago. Estas reglas son parte del ejercicio técnico y no equivalen a segmentos comerciales validados.

## 📈 Resultados observados

Los siguientes valores corresponden a **salidas verificadas durante los ejercicios**, no a estimaciones del mercado ni a resultados de una campaña real.

### Calidad de la edad del cliente

En una revisión de `customer_age`, los valores faltantes pasaron de **5 a 12** después de identificar y convertir **7 códigos inválidos o centinelas** en nulos.

El cambio demuestra por qué contar solo los `NaN` originales puede subestimar los problemas de calidad de datos.

### Valor de los pedidos (`order_value`)

En un ejercicio con **5.000 registros** se observaron estos resultados:

| Indicador | Valor original | Después de winsorizar en P99 |
|---|---:|---:|
| Registros | 5.000 | 5.000 |
| Media | 10.075,52 | 9.694,76 |
| Mediana | 10.341,00 | 10.341,00 |
| Desviación estándar | 12.406,60 | 8.677,33 |
| Máximo | 303.824,00 | 56.150,67 |

Los cuartiles originales fueron **Q1 = 3.094** y **Q3 = 13.160,50**. Por tanto, el **IQR = 10.066,50** y el **límite superior IQR = 28.260,25**.

**Interpretación:** limitar los valores al percentil 99 redujo el máximo, la media y la dispersión, sin cambiar la mediana ni la cantidad de registros. **La winsorización no eliminó necesariamente todos los outliers definidos por IQR**, ya que el nuevo máximo continuó por encima de 28.260,25.

Los valores monetarios se presentan en las unidades del dataset; no se asigna una moneda que no haya sido validada.

## 💡 Insights e implicaciones para el negocio

| Hallazgo respaldado | Implicación | Recomendación para EverPeak |
|---|---|---|
| Algunos valores inválidos no aparecían inicialmente como nulos | Las métricas pueden estar sesgadas si no se revisan sentinelas | Estandarizar reglas de validación de edad, precio y datos de captura antes de reportar KPIs |
| `order_value` presenta valores extremos elevados | La media puede ser sensible a pocos pedidos de alto valor | Acompañar el ticket promedio con mediana, cuartiles y análisis de dispersión |
| La winsorización reduce la influencia de extremos, pero no necesariamente todos los outliers IQR | Distintos tratamientos producen distintas lecturas de desempeño | Documentar criterios de tratamiento y comparar resultados originales y ajustados antes de tomar decisiones |
| Se practicaron segmentaciones por cantidad y medio de pago | Existen distintas maneras de describir patrones de compra | Validar los segmentos con frecuencias y métricas por grupo antes de proponer campañas comerciales |

Estas recomendaciones son **propuestas derivadas del análisis exploratorio**. No se presentan como intervenciones implementadas ni como impactos comerciales medidos.

## ⚠️ Alcance y limitaciones

- Se trata de un **caso académico** y ejercicios de análisis exploratorio; no equivale a una auditoría completa de una operación real de retail.
- Los resultados numéricos destacados corresponden a salidas concretas de los ejercicios, no a un informe de resultados de todas las categorías o segmentos.
- La identificación estadística de un outlier no confirma un error, fraude ni una operación extraordinaria.
- La imputación y la winsorización deben justificarse según la variable y el objetivo; no son tratamientos automáticos para todos los datos.
- Para mejorar la reproducibilidad pública, falta incorporar al repositorio el Notebook correspondiente y documentar la procedencia o disponibilidad de los datos.

## 📓 Notebook y reproducción

**Notebook:** pendiente de incorporar al repositorio público.

Para ejecutar los ejercicios en un entorno compatible con Jupyter o Colab, se requieren las bibliotecas `pandas`, `numpy`, `matplotlib` y `seaborn`, además de acceso autorizado a los datasets. Las rutas `/datasets/...` deben ajustarse al entorno donde se ejecute el Notebook.

## ✅ Conclusión

Este proyecto pone en práctica competencias esenciales de un analista de datos: **evaluar calidad, limpiar con criterio, explorar distribuciones, reconocer el efecto de valores extremos y comunicar recomendaciones fundamentadas**.

El aprendizaje central es que un resultado estadístico debe interpretarse dentro de su contexto y documentar cómo cambian las conclusiones cuando se transforma la información.

---

*Proyecto académico desarrollado durante la formación en Data Analytics con TripleTen. Repositorio elaborado como evidencia de aprendizaje y portafolio técnico.*
