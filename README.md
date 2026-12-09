# ML-TP | Trabajo Integrador de Aprendizaje de Máquina

Trabajo integrador para la materia **Aprendizaje de Máquina**, de la carrera de **Especialización en Inteligencia Artificial (CEIA)** de la **Universidad de Buenos Aires (UBA)**.

## Dataset

Se utiliza el dataset de **autos usados** disponible en Kaggle:

👉 [Vehicle dataset from CarDekho](https://www.kaggle.com/datasets/nehalbirla/vehicle-dataset-from-cardekho/data)

Los archivos CSV deben ubicarse en la carpeta `data/raw/`.

## Cómo ejecutar el proyecto

### Requisitos

- Python 3.12 o superior
- [uv](https://docs.astral.sh/uv/) para la gestión de entornos y dependencias

### Instalación

Cloná el repositorio e instalá las dependencias del proyecto:

```bash
uv sync
```

### Ejecutar el notebook

Podés abrir `main.ipynb` de cualquiera de estas formas:

- **Desde VS Code / Cursor**: abrí `main.ipynb` y seleccioná el kernel de Python del entorno `.venv` del proyecto.
- **Desde Jupyter Lab**:

```bash
uv run --with jupyter jupyter lab
```
