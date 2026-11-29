---

📊 ConnectaTel: Análisis de Comportamiento del Cliente

📝 Descripción del Proyecto

Este proyecto consiste en un análisis profundo de los datos de ConnectaTel, una empresa de telecomunicaciones con operaciones en Latinoamérica. El objetivo principal es entender cómo los clientes utilizan realmente los servicios de llamadas y mensajes, identificar patrones de consumo, detectar comportamientos atípicos (outliers) y crear segmentaciones estratégicas para optimizar la oferta comercial.

El análisis abarca desde la limpieza de datos crudos hasta la generación de insights ejecutivos para la toma de decisiones basada en datos.

📂 Datasets Utilizados

Se integraron y analizaron tres fuentes de datos principales:
1. plans.csv: Catálogo de planes (Básico y Premium) con sus beneficios y costos.
2. users_latam.csv: Información demográfica de los clientes (edad, ciudad, fecha de registro, etc.).
3. usage.csv: Detalle del uso real (llamadas y mensajes) generado por los usuarios hasta el año 2024.

🛠️ Tecnologías Utilizadas

- Python 3.x
- Pandas: Manipulación y limpieza de datos.
- NumPy: Operaciones lógicas y matemáticas.
- Matplotlib & Seaborn: Visualización de datos y análisis estadístico gráfico.
- Jupyter Notebook: Entorno de desarrollo y documentación.

🚀 Etapas del Análisis

1. Exploración Inicial: Carga de datos y validación de estructuras (shape, info, describe).
2. Calidad de Datos: Identificación de valores nulos y valores "sentinel" (ej. -999 en edad, ? en ciudad).
3. Limpieza y Estandarización:
   - Conversión de tipos de datos a datetime.
   - Imputación de valores erróneos por la mediana.
   - Tratamiento de fechas fuera de rango.
4. Perfilado Estadístico: Creación de una tabla agregada de uso por usuario (user_profile).
5. Análisis Visual: Histogramas y Boxplots para entender la distribución y detectar outliers.
6. Segmentación: Creación de grupos por Nivel de Uso (Bajo, Medio, Alto) y por Rango de Edad (Joven, Adulto, Adulto Mayor).
7. Insights Ejecutivos: Redacción de conclusiones estratégicas para el negocio.

📈 Hallazgos Clave

- Outliers: Se detectaron usuarios con consumos extremos en llamadas y mensajes, los cuales representan oportunidades de upselling hacia planes ilimitados.
- Segmentación: El grupo de Adultos (30-60 años) representa la base de usuarios más estable y rentable.
- Calidad: Se identificó que los nulos en duración y longitud de mensajes son estructurales (MAR) y no errores de captura.

📋 Instrucciones de Reproducción

1. Clona este repositorio:
git clone https://github.com/tu-usuario/connectatel-analysis.git
2. Asegúrate de tener instaladas las librerías necesarias:
pip install pandas numpy seaborn matplotlib
3. Abre el archivo S7_Project_ConnectaTel.ipynb en Jupyter Notebook o VS Code.
4. Ejecuta las celdas en orden secuencial.

---

👤 Autor

Enrique Bello - Analista de Datos
