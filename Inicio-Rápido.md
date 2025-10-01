Para lanzar la herramienta rápidamente:

1. Activa el entorno virtual (como en la instalación).
2. Ejecuta la interfaz principal con Streamlit:
```bash
streamlit run src/app.py
```
3. Abre el navegador en http://localhost:8501.
4. Selecciona un módulo desde el menú lateral (por ejemplo, "Procesamiento Geoespacial").
5. Carga datos de ejemplo (incluidos en el repositorio) y sigue las instrucciones en pantalla para procesar y predecir.

Puedes cargar datos meteorológicos de [ERA5](https://cds.climate.copernicus.eu/datasets/reanalysis-era5-single-levels?tab=overview), aplica una máscara de regiones de Chile, entrena un modelo XGBoost y genera una predicción para los próximos 15 días.