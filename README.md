
# Lending Club — Calidad de datos y reducción de dimensionalidad

## Descripción del proyecto

Análisis de 887.379 préstamos históricos de Lending Club (2007–2015), orientado a la evaluación de calidad de datos, el preprocesamiento de características financieras y crediticias y la reducción de dimensionalidad mediante PCA.

El proyecto se originó durante el Bootcamp de Ciencia de Datos e Inteligencia Artificial de la Universidad del Desarrollo (2024) y fue posteriormente revisado y refactorizado para su presentación en un portafolio profesional.

## Principales resultados

| Indicador | Resultado |
|---|---:|
| Préstamos analizados | 887.379 |
| Variables originales | 74 |
| Variables del conjunto de trabajo | 49 |
| Características de entrada al PCA | 43 |
| Componentes principales seleccionados | 16 |
| Varianza conservada | 90,34 % |
| Reducción dimensional | 62,79 % |
| Observaciones conservadas | 100 % |

## Metodología

1. **Análisis exploratorio:** distribuciones, estadísticas descriptivas y patrones de información faltante.
2. **Calidad y limpieza de datos:** identificación de redundancias, valores extremos e inconsistencias financieras y crediticias.
3. **Preprocesamiento:** codificación ordinal, One-Hot Encoding e ingeniería de características.
4. **Preparación de la matriz:** selección de variables, imputación mediante la mediana y escalamiento diferenciado.
5. **PCA:** selección, interpretación y transformación de componentes principales.
6. **Validación:** comprobación de resultados, dimensiones e integridad de la matriz reducida.

## Hallazgos relevantes

- Identificación de patrones temporales y estructurales de información faltante.
- Detección de redundancias e inconsistencias mediante criterios estadísticos y financieros.
- Conservación de todas las observaciones originales.
- Reducción de 43 características a 16 componentes principales.
- Identificación del efecto del escalamiento diferenciado sobre la representación de las variables.

La representación reducida conserva más del 97 % de la varianza de cada grupo de características estandarizadas, frente al 31,70 % de los indicadores nominales.

## Tecnologías utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Notebook

[Consultar el análisis completo en español](notebooks/Lending_Club_ES.ipynb)

El notebook incluye el código, las visualizaciones, los resultados, las decisiones metodológicas, las limitaciones y el diccionario de las 74 variables originales.

## Datos y reproducibilidad

El conjunto de datos fue proporcionado durante el Bootcamp de Ciencia de Datos e Inteligencia Artificial de la Universidad del Desarrollo.

El archivo CSV original no se distribuye en este repositorio debido a que no se ha confirmado su autorización de redistribución.

Esta limitación afecta la reproducción independiente del análisis. Sin embargo, el notebook conserva las salidas de ejecución y permite consultar los resultados, gráficos y procedimientos utilizados.

Las dependencias necesarias se encuentran en `requirements.txt`.

## Alcance y limitaciones

El proyecto tiene un propósito exploratorio. No incluye el entrenamiento ni la evaluación de modelos predictivos.

La varianza explicada por el PCA no constituye una medida de rendimiento predictivo ni garantiza una conservación uniforme de la información original.


## Ejecución local

El proyecto se desarrolló utilizando Python 3.13.7.

Para ejecutar el notebook localmente, es necesario disponer del dataset original y realizar los siguientes pasos:

1. Clonar o descargar el repositorio.
2. Crear un entorno virtual de Python.
3. Instalar las dependencias:

   ```bash
   pip install -r requirements.txt
   ```

4. Crear la carpeta `data/` en la raíz del proyecto.
5. Colocar el archivo original `dataset_Proyecto_M2.csv` dentro de dicha carpeta.
6. Abrir `notebooks/Lending_Club_ES.ipynb` mediante VS Code o un entorno compatible con Jupyter.
7. Seleccionar el entorno virtual correspondiente y ejecutar las celdas en orden.

La consulta del notebook y sus resultados guardados no requiere descargar el dataset ni instalar las dependencias.

