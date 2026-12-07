# telecom-analysis
Analisis de datos de una empresa de telecomunicaciones
# Proyecto 6: Análisis del comportamiento de clientes de ConnectaTel

## 1. Descripción del proyecto

Este proyecto consiste en realizar un análisis exploratorio de datos de **ConnectaTel**, una empresa de telecomunicaciones que opera en México y Colombia. Se estudian los registros de clientes, sus planes contratados y sus patrones de consumo de llamadas y mensajes.

El análisis permite identificar características de los usuarios, detectar problemas de calidad en los datos, reconocer comportamientos atípicos y segmentar a los clientes según su edad y nivel de uso de los servicios.

## 2. Objetivo del análisis

El objetivo principal es comprender cómo utilizan los clientes los servicios móviles de ConnectaTel para identificar patrones de consumo y generar información que permita mejorar las estrategias comerciales de la empresa.

Los objetivos específicos son:

- Analizar las características demográficas de los clientes.
- Examinar el comportamiento de consumo de llamadas y mensajes.
- Identificar y tratar valores nulos, inconsistencias y datos atípicos.
- Comparar los patrones de consumo entre los planes Básico y Premium.
- Segmentar a los usuarios por edad y nivel de uso.
- Formular recomendaciones para mejorar la toma de decisiones comerciales.

## 3. Descripción de los datasets utilizados

Para realizar el análisis se utilizaron tres conjuntos de datos:

| Dataset | Descripción |
|---|---|
| `users_latam.csv` | Contiene información de los clientes, como identificador, edad, ciudad, fecha de registro y fecha de cancelación del servicio. |
| `plans.csv` | Contiene información de los planes disponibles, incluyendo sus características, precios y beneficios. |
| `usage.csv` | Contiene los registros de uso de los servicios móviles, como llamadas y mensajes, asociados a cada usuario. |

Los archivos se relacionan mediante el identificador único del usuario (`user_id`).

## 4. Etapas del análisis realizado

El proyecto se desarrolló mediante las siguientes etapas:

1. **Carga y exploración de datos:** importación de los datasets, revisión de dimensiones, tipos de datos y primeras observaciones.
2. **Limpieza y preparación:** identificación y tratamiento de valores nulos, datos inconsistentes, edades inválidas y fechas incorrectas.
3. **Análisis de calidad de datos:** revisión de valores faltantes y evaluación de posibles datos ausentes de manera estructural.
4. **Integración y agregación:** combinación de la información de clientes con sus registros de consumo para obtener métricas individuales de llamadas y mensajes.
5. **Análisis exploratorio:** cálculo de estadísticas descriptivas y elaboración de histogramas y diagramas de caja para estudiar las distribuciones.
6. **Detección de valores atípicos:** aplicación del método del rango intercuartílico (IQR) para identificar observaciones extremas.
7. **Segmentación de clientes:** clasificación de usuarios según su nivel de consumo y grupo de edad.
8. **Visualización e interpretación:** representación gráfica de los segmentos y análisis de los patrones encontrados.
9. **Conclusiones y recomendaciones:** elaboración de propuestas basadas en los resultados obtenidos.

## 5. Herramientas y librerías utilizadas

El análisis se realizó utilizando Python en Jupyter Notebook.

Principales herramientas y librerías:

- **Python:** lenguaje de programación utilizado para el análisis.
- **Pandas:** carga, limpieza, transformación, integración y análisis de datos.
- **NumPy:** operaciones numéricas y tratamiento de valores.
- **Matplotlib:** creación y personalización de gráficos.
- **Seaborn:** visualización estadística mediante histogramas, diagramas de caja y gráficos de distribución.
- **Jupyter Notebook:** entorno interactivo para desarrollar y documentar el análisis.
- **GitHub:** almacenamiento y publicación del proyecto.

## 6. Principales hallazgos y recomendaciones

El análisis permite estudiar las diferencias entre los clientes de los planes Básico y Premium, así como identificar patrones de consumo según la edad y el nivel de actividad.

Entre los aspectos relevantes examinados se encuentran:

- La distribución de clientes entre los planes disponibles.
- La presencia de valores faltantes e inconsistencias en los registros.
- Los patrones de consumo de llamadas y mensajes.
- La existencia de valores extremos en las variables de consumo.
- La distribución de los usuarios en segmentos de edad y nivel de uso.
- Los clientes que no presentan registros de actividad.

### Recomendaciones

- Diseñar estrategias comerciales diferenciadas según el nivel de consumo de los clientes.
- Evaluar si los beneficios de cada plan corresponden con las necesidades reales de sus usuarios.
- Identificar a los clientes con bajo consumo para desarrollar estrategias de fidelización.
- Analizar a los usuarios con alto consumo para determinar si los beneficios de su plan son suficientes.
- Mejorar los procesos de registro y validación de información para reducir inconsistencias y valores faltantes.
- Utilizar la segmentación por edad y consumo para desarrollar campañas comerciales más específicas.

## 7. Instrucciones para ejecutar y reproducir el notebook

Para reproducir el análisis se deben seguir los siguientes pasos:

1. Descargar o clonar este repositorio de GitHub.
2. Contar con Python y Jupyter Notebook instalados.
3. Instalar las librerías necesarias mediante el siguiente comando:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

4. Colocar los tres archivos CSV (`plans.csv`, `users_latam.csv` y `usage.csv`) en la carpeta correspondiente a los datos del proyecto.
5. Abrir Jupyter Notebook desde la carpeta del proyecto.
6. Abrir el archivo `.ipynb` correspondiente al análisis de ConnectaTel.
7. Ejecutar las celdas en orden, desde el inicio hasta el final, para reproducir la limpieza, transformación, análisis y visualizaciones.

**Nota:** Las rutas de lectura de los archivos CSV deben coincidir con la ubicación en la que se encuentren guardados los datasets.

---

**Proyecto:** Análisis de una empresa de telecomunicaciones — ConnectaTel  
**Periodo de análisis:** Datos proporcionados para el proyecto académico.  
**Entorno de desarrollo:** Python y Jupyter Notebook.

https://cnt-00a20a5c-5acd-4bf8-b90f-607bff65f92f.containerhub.tripleten-services.com/doc/tree/S7%20Version-Estudiante-Project-ConnectaTel.ipynb
