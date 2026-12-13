# 📊 Análisis de clientes y patrones de consumo – ConnectaTel

## 🎯 Objetivo del proyecto

Analizar el comportamiento de los clientes de **ConnectaTel**, una empresa de telecomunicaciones en Latinoamérica, utilizando información registrada hasta el año 2024.

El propósito es explorar los datos, identificar problemas de calidad, estudiar los patrones de consumo y segmentar a los clientes según sus características y nivel de uso de los servicios.

A partir de los resultados, se busca identificar oportunidades de negocio, proponer estrategias de retención y recomendar mejoras en los planes actuales o la creación de nuevas ofertas comerciales.

## 📁 Datasets utilizados

Para el desarrollo del proyecto se utilizaron tres conjuntos de datos en formato CSV:

| Dataset | Descripción |
|---|---|
| `plans.csv` | Información de los planes actuales (precio, minutos incluidos, GB incluidos, costo por extra) |
| `users_latam.csv` | Información de los clientes (edad, ciudad, fecha de registro, plan, churn) |
| `usage.csv` | Detalle del uso real de los servicios (llamadas y mensajes) |

**Estructura inicial de los datos:**

- `plans`: 2 filas y 8 columnas.
- `users`: 4.000 filas y 8 columnas.
- `usage`: 40.000 filas y 6 columnas.

## ⚙️ Etapas del análisis

El proyecto se desarrolló en siete etapas:

### 1. Carga y exploración de datos
- Importación de librerías.
- Carga de los tres datasets.
- Revisión de dimensiones, columnas y tipos de datos.
- Exploración inicial mediante `.head()` e `.info()`.

### 2. Identificación de problemas de calidad
- Detección y cuantificación de valores nulos.
- Identificación de valores inválidos y sentinels.
- Revisión de fechas fuera del periodo de análisis.
- Evaluación de inconsistencias en los datos.

### 3. Limpieza y preparación de datos
- Reemplazo del sentinel `-999` en la edad utilizando la mediana.
- Identificación de valores desconocidos (`?`) en la columna `city`.
- Revisión de fechas fuera del periodo establecido.
- Evaluación de los valores nulos en las columnas `duration` y `length`, considerando su relación con el tipo de evento.

### 4. Agregación y análisis de uso por cliente
- Agrupación de los registros de llamadas y mensajes por usuario.
- Cálculo de la cantidad total de mensajes, llamadas y minutos utilizados.
- Integración de las métricas de consumo con la información de los clientes.

### 5. Análisis de distribuciones y valores atípicos
- Construcción de histogramas para analizar la distribución de usuarios respecto al uso de su plan y la categoría del mismo.
- Comparación de patrones según el plan contratado.
- Identificación de outliers mediante boxplots.
- Cálculo de límites utilizando el método del rango intercuartílico (IQR).
- Evaluación del tratamiento adecuado para los valores extremos.

### 6. Segmentación de clientes
Se construyeron dos clasificaciones:

**Por nivel de uso:**
- Bajo uso.
- Uso medio.
- Alto uso.
La clasificación considera la cantidad de llamadas y mensajes registrados por usuario.

**Por edad:**
- Joven: menores de 30 años.
- Adulto: entre 30 y 59 años.
- Adulto mayor: 60 años o más.

### 7. Análisis ejecutivo y recomendaciones
- Identificación de los principales hallazgos.
- Interpretación de los segmentos de clientes.
- Evaluación de oportunidades comerciales.
- Análisis de patrones de consumo extremo.
- Propuestas para mejorar los planes y desarrollar estrategias de retención.

## 🛠️ Herramientas y tecnologías

Las principales herramientas utilizadas fueron:

- **Python:** lenguaje de programación para el análisis.
- **Pandas:** manipulación, limpieza y agregación de datos.
- **NumPy:** operaciones numéricas.
- **Matplotlib:** creación de visualizaciones.
- **Seaborn:** elaboración de gráficos estadísticos.
- **Jupyter Notebook
- **GitHub para el almacenamiento y documentación del proyecto.
