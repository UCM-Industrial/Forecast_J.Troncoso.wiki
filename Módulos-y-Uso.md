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

Entradas: Archivo CSV con series temporales (e.g., generación horaria).

- Uso en Streamlit:
    1. Carga el archivo.
    2. Selecciona columnas y ciclos (diario, anual).
    3. Visualiza la descomposición.
- Salidas: Componentes descompuestos (tendencia, estacionalidad, residuo) en gráficos interactivos con Plotly.

##  Módulo de Ingeniería de Características
Agrega variables temporales cíclicas (seno/coseno) para capturar patrones cíclicos en los datos u otras transformaciones.

<img width="596" height="345" alt="image" src="https://github.com/user-attachments/assets/03d42e30-81ff-49c1-9888-8caf11901379" />


- **Entradas**: DataFrame con timestamps.
- **Uso en Streamlit**:
    1. Carga datos procesados.
    2. Selecciona variables temporales (hora, día, mes, año).
    3. Genera características cíclicas.
- **Salidas**: DataFrame ampliado con columnas como hour_sin, hour_cos, year.
### Video Ejemplo

[![Video Ejemplo](https://img.youtube.com/vi/k_w6GnmMYo8/0.jpg)](https://youtu.be/k_w6GnmMYo8)

## Módulo de Entrenamiento de Modelos

Entrena modelos de ML con validación cruzada para series temporales.

<img width="420" height="510" alt="image" src="https://github.com/user-attachments/assets/f4037fcc-3bdc-4160-b266-0eb3ebecddbc" />


- **Entradas**: DataFrame preparado, variable objetivo (e.g., generación solar).
- **Uso en Streamlit**:
    1. Carga datos.
    2. Selecciona modelo, predictores y hiperparámetros.
    3. Activa búsqueda de grid search si es necesario.
    4. Evalúa con métricas (R², MAE) y descarga el modelo (.zip[.pkl, .json]).
- **Salidas**: Modelo entrenado, datos del modelo, métricas, gráficos de importancia y SHAP.

## Video ejemplo

[![Video Ejemplo](https://img.youtube.com/vi/hRfeDqoBLQk/0.jpg)](https://youtu.be/hRfeDqoBLQk)

