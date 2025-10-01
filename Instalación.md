## Prerrequisitos

* Python 3.13 o superior.
* Git para clonar el repositorio.

## Pasos de Instalación

1. Clona el repositorio

```bash
git clone https://github.com/UCM-Industrial/Forecast_J.Troncoso.git
cd Forecast_J.Troncoso
```

2. Usa UV para gestionar el entorno y dependencias (basado en pyproject.toml):
```bash
uv venv
source .venv/bin/activate  # En Linux/Mac, o .venv\Scripts\activate en Windows
uv sync
```

3. Instala dependencias adicionales si es necesario (ya incluidas en pyproject.toml):

* NumPy, Pandas para manipulación de datos.
* Xarray, GeoPandas para procesamiento geoespacial.
* Statsmodels para descomposición temporal.
* XGBoost, Scikit-learn para modelado.
* Streamlit para la interfaz gráfica.
* Plotly para visualizaciones.

_Nota: Asegúrate de no tener conflictos con versiones. Si usas Conda, crea un entorno virtual similar._