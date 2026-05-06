# sprint7-final-project
Proyecto de Análisis y Segmentación de Clientes: ConnectaTel
Este proyecto consiste en un análisis integral de datos para la empresa de telecomunicaciones ConnectaTel, con el fin de transformar datos brutos en estrategias de negocio accionables mediante el uso de Python y ciencia de datos.

🎯 1. Objetivo del Proyecto
El objetivo principal es optimizar la oferta comercial de ConnectaTel mediante la identificación de patrones de consumo y la creación de una segmentación de clientes basada en comportamiento y demografía.

Meta técnica: Limpiar y unificar bases de datos dispersas.

Meta de negocio: Detectar usuarios con alto potencial de migración de plan (upselling) y mitigar el riesgo de cancelación (churn).

📊 2. Datasets Utilizados
Se trabajó con múltiples fuentes de datos unificadas mediante el identificador único user_id:

users.csv: Información demográfica (nombre, edad, ciudad, fecha de registro y plan actual).

calls.csv: Registro detallado de llamadas (duración y fecha).

messages.csv: Registro de mensajes de texto enviados.

internet.csv: Tráfico de datos consumido (GB).

plans.csv: Especificaciones técnicas y costos de los planes Básico y Premium.

⚙️ 3. Etapas del Análisis Realizadas
El flujo de trabajo siguió el estándar de análisis de datos:

Exploración y Carga (EDA): Identificación de tipos de datos, valores nulos y duplicados.

Limpieza y Preparación: Conversión de formatos de fecha, redondeo de minutos (según política de la empresa) y tratamiento de valores ausentes tras el cruce de tablas.

Agregación de Datos: Consolidación de consumos mensuales por usuario para crear un Perfil 360°.

Segmentación Avanzada:

Por Uso: Clasificación en 'Bajo', 'Medio' y 'Alto' consumo.

Por Edad: Categorización en 'Joven', 'Adulto' y 'Adulto Mayor'.

Visualización Estratégica: Creación de gráficos de distribución y análisis cruzado para validar los segmentos.

Insights Ejecutivos: Generación de recomendaciones basadas en los hallazgos.
4. Guía de Reproducción
Para replicar los resultados de este análisis de forma exacta:

Carga: Importa las librerías pandas, numpy, matplotlib y seaborn.

Pre-procesamiento: Ejecuta las celdas de conversión de fechas antes de cualquier agrupación.

Unión de Tablas: Realiza un merge(how='left') de la tabla de usuarios con las de consumo para no perder a los clientes inactivos.

Cero Nulos: Es crítico usar .fillna(0) en las columnas de consumo tras el merge para que la segmentación de "Bajo Uso" funcione correctamente.

Ejecución: Corre las celdas en orden secuencial para asegurar que las variables y DataFrames (como user_profile) se construyan correctamente.
