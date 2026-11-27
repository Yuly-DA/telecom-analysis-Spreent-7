# telecom-analysis-Spreent-7
**Objetivo del proyecto:**
- Analizar el comportamiento de uso (llamadas, minutos y mensajes) de los clientes de ConnectaTel, una empresa de telecomunicaciones, para:
- Limpiar y validar la calidad de los datos.
- Identificar patrones de uso y valores extremos (outliers).
- Segmentar a los clientes por nivel de uso y por edad.
- Generar recomendaciones accionables para mejorar la oferta de planes (Básico y Premium) o crear planes nuevos.

**Datasets utilizados:**
- users: Información de los clientes	(user_id, age, city, reg_date, plan)
- usage:	Registro de cada llamada o mensaje realizado durante 2024	(user_id, type (call / text), date, duration, length)

  **Etapas del análisis:**
- Carga y exploración inicial: revisión de la estructura, tipos de datos y valores nulos de ambos datasets.
- Calidad de datos:
Detección de valores sentinel (-999 en age, "?" en city).
Conversión de columnas de fecha y detección de fechas imposibles (años posteriores a 2024).
Diagnóstico de nulos en duration y length como MAR (dependen de type).
- Limpieza básica:
age: reemplazo de -999 por la mediana.
city: reemplazo de "?" por pd.NA.
reg_date: fechas futuras marcadas como nulas.
- Métricas por usuario: agregación de usage por user_id (cant_mensajes, cant_llamadas, cant_minutos_llamada) y unión con users en el dataframe user_profile.
- Visualización de distribuciones y outliers: histogramas por plan, boxplots y cálculo del límite superior con el método IQR.
- Segmentación de clientes:
Por uso: Bajo uso, Uso medio, Alto uso.
Por edad: Joven (<30), Adulto (30–59), Adulto Mayor (60+).
- Insight ejecutivo: conclusiones y recomendaciones de negocio para los stakeholders.

**Cómo ejecutar el notebook:**
Jupyter en local
bash
- Clonar o descargar el repositorio
git clone <URL-del-repositorio>
cd <carpeta-del-proyecto>

- Instalar las dependencias
pip install pandas matplotlib seaborn jupyter

- Abrir el notebook
jupyter notebook

**Guía de reproducción:**
- Asegúrate de tener los dos datasets (users y usage) en la misma carpeta del notebook o en la ruta indicada en la celda de carga.
- Ejecuta el notebook de arriba hacia abajo, en orden. Cada paso depende de las variables creadas en el anterior (por ejemplo, user_profile se construye en el Paso 4 y se usa en los Pasos 5 y 6).
- Si reinicias el entorno, vuelve a ejecutar todas las celdas desde el inicio.

Los resultados esperados incluyen:
- 40 registros con año 2026 en reg_date marcados como nulos.
- Outliers solo en valores altos de mensajes, llamadas y minutos.
- Mayoría de usuarios en el segmento Uso medio.
