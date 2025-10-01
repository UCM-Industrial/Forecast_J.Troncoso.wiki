La herramienta está dividida en módulos modulares e independientes, accesibles a través de la interfaz Streamlit o scripts Python. Cada módulo encapsula una parte del flujo de trabajo: desde el procesamiento de datos hasta la predicción.

## Módulo de Procesamiento de Datos Geoespaciales

Este módulo transforma datos climáticos crudos (formatos NetCDF/GRIB) en datos tabulares agregados por región.

<img width="444" height="342" alt="image" src="https://github.com/user-attachments/assets/f624505d-1252-4f81-9412-3b05d3b2eb6e" />

* Entradas: Archivo meteorológico (e.g., ERA5), máscara shapefile (e.g., regiones de Chile).
* Uso en Streamlit:
	1. Carga el archivo de datos climáticos y la máscara.
	2. Selecciona la variable (e.g., SSRD para solar, U/V para eólica).
	3. Procesa y descarga el CSV resultante.


Salidas: DataFrame con promedios regionales, convertido a zona horaria America/Santiago.

### Video Ejemplo
[![Video Ejemplo](https://img.youtube.com/vi/1AugPDiJHLw/0.jpg)](https://youtu.be/1AugPDiJHLw)

##  Módulo de Descomposición de Series Temporales
Analiza series temporales para identificar tendencias, estacionalidades y residuos usando STL/MSTL.

<img width="602" height="336" alt="image" src="https://github.com/user-attachments/assets/3765103d-4d84-40f2-9e1b-8752df08d34c" />

Entradas: Archivo CSV con series temporales (e.g., generación horaria).

- Uso en Streamlit:
    1. Carga el archivo.
    2. Selecciona columnas y ciclos (diario, anual).
    3. Visualiza la descomposición.
- Salidas: Componentes descompuestos (tendencia, estacionalidad, residuo) en gráficos interactivos con Plotly.

