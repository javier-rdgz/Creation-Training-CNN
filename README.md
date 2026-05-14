# Clasificador CNN de tumores cerebrales en resonancias magnéticas

Proyecto final de Deep Learning centrado en la clasificación automática de imágenes de resonancia magnética cerebral mediante redes neuronales convolucionales y aprendizaje por transferencia.

El proyecto entrena y compara varios modelos preentrenados para clasificar imágenes en cuatro categorías:

- `glioma`
- `meningioma`
- `no_tumor`
- `pituitary`

Además del entrenamiento, el proyecto incluye una API REST desarrollada con Flask para cargar el modelo entrenado y realizar predicciones a partir de imágenes enviadas por el usuario.

> **Aviso importante:** este proyecto tiene finalidad educativa y experimental. No debe utilizarse como herramienta de diagnóstico médico real ni sustituye la valoración de profesionales sanitarios.

---

## Objetivo del proyecto

El objetivo principal es construir un sistema capaz de clasificar imágenes de resonancia magnética cerebral en un problema multiclase de 4 categorías, comparando distintas arquitecturas CNN preentrenadas y seleccionando la que obtiene mejor rendimiento en el conjunto de prueba.

Durante el desarrollo se utilizan técnicas como:

- Redes neuronales convolucionales.
- Transfer Learning.
- Fine Tuning.
- Data augmentation con capas de Keras.
- Evaluación mediante accuracy, F1-macro y AUC-macro.
- Despliegue básico mediante una API REST con Flask.

---

## Estructura del proyecto

```text
CNN-reconocimiento-imagenes/
│
├── API.ipynb
├── Creacion-entrenamiento-CNN.ipynb
├── Analisis-Proyecto.pdf
├── Imagenes_de_prueba/
│   ├── glioma.jpg
│   ├── meningioma.jpg
│   ├── no_tumor.jpg
│   └── pituitary.jpg
│
├── README.md
├── LICENSE
├── requirements.txt
└── .gitignore
```

### Descripción de los archivos principales

- **`Creacion-entrenamiento-CNN.ipynb`**: notebook principal del proyecto. Contiene la carga de datos, preparación del dataset, construcción de modelos, entrenamiento, fine tuning, evaluación y comparación de resultados.
- **`API.ipynb`**: notebook que levanta una API REST con Flask para cargar el modelo entrenado y realizar predicciones sobre imágenes.
- **`Analisis-Proyecto.pdf`**: informe explicativo del proyecto, con la descripción del problema, metodología, resultados y conclusiones.
- **`Imagenes_de_prueba/`**: imágenes de ejemplo para probar el clasificador desde la API o desde el notebook.

> Nota: el notebook de entrenamiento se ha dejado como `Creacion-entrenamiento-CNN.ipynb`, sin tilde, para evitar problemas de compatibilidad entre sistemas operativos y herramientas de Git/GitHub.

---

## Dataset utilizado

El proyecto está pensado para trabajar con el dataset **Brain Tumor MRI Dataset**, organizado en carpetas por clase.

La estructura esperada del dataset es similar a esta:

```text
dataset/
├── train/
│   ├── glioma/
│   ├── meningioma/
│   ├── no_tumor/
│   └── pituitary/
│
├── val/
│   ├── glioma/
│   ├── meningioma/
│   ├── no_tumor/
│   └── pituitary/
│
└── test/
    ├── glioma/
    ├── meningioma/
    ├── no_tumor/
    └── pituitary/
```

En el notebook se genera o comprueba la división de datos para entrenamiento, validación y prueba. El conjunto usado en el desarrollo original contiene 7.024 imágenes repartidas aproximadamente en:

- Entrenamiento: 5.143 imágenes.
- Validación: 569 imágenes.
- Prueba: 1.312 imágenes.

El dataset completo no se incluye en este repositorio para evitar subir archivos pesados a GitHub.

---

## Modelos entrenados

En el notebook de entrenamiento se comparan tres arquitecturas preentrenadas en ImageNet:

- `MobileNetV2`
- `ResNet50`
- `EfficientNetB0`

Todas se entrenan siguiendo un proceso común:

1. Carga de imágenes a tamaño `256x256`.
2. Aplicación de data augmentation durante el entrenamiento.
3. Entrenamiento inicial con la base convolucional congelada.
4. Fine tuning parcial descongelando las capas superiores.
5. Evaluación en test mediante métricas globales y por clase.

El modelo seleccionado en el desarrollo original fue **ResNet50**, al obtener el mejor equilibrio entre rendimiento y estabilidad.

El repositorio contiene el código completo para construir, entrenar y comparar los tres modelos dentro del notebook `Creacion-entrenamiento-CNN.ipynb`. Lo que no se incluye como archivo independiente es el artefacto ya exportado del modelo entrenado (`best_model.keras`), porque suele ser pesado y normalmente se genera al ejecutar el notebook.

---

## Resultados principales

En las pruebas realizadas durante el desarrollo, ResNet50 obtuvo los mejores resultados globales, superando el objetivo inicial de rendimiento marcado para el proyecto.

Métricas destacadas del modelo final:

| Modelo | F1-macro | AUC-macro | Accuracy | Inferencia media |
| ------ | -------- | --------- | -------- | ---------------- |
| ResNet50 | ~0.9896 | ~0.9997 | ~0.9901 | ~9.94 ms/imagen |
| EfficientNetB0 | ~0.9496 | ~0.9980 | ~0.9535 | ~8.45 ms/imagen |
| MobileNetV2 | ~0.9483 | ~0.9961 | ~0.9512 | ~7.76 ms/imagen |

Estos valores pueden variar en función del entorno de ejecución, la versión de las librerías, la GPU disponible y la organización final del dataset.

---

## Instalación

Se recomienda utilizar un entorno virtual antes de instalar las dependencias.

### Crear entorno virtual

En Windows:

```bash
python -m venv .venv
.venv\Scripts\activate
```

En Linux/macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### Instalar dependencias

```bash
pip install -r requirements.txt
```

---

## Uso del notebook de entrenamiento

1. Abrir `Creacion-entrenamiento-CNN.ipynb` en Jupyter Notebook, JupyterLab, VSCode o Google Colab.
2. Ajustar la variable `data_root` para que apunte a la carpeta donde se encuentra el dataset.
3. Ejecutar las celdas en orden.
4. Al finalizar el entrenamiento, el notebook guardará el mejor modelo y el archivo de clases en una carpeta similar a:

```text
models/
├── best_model.keras
└── class_names.txt
```

Estos archivos son necesarios para ejecutar la API.

---

## Uso de la API REST

El notebook `API.ipynb` carga el modelo entrenado y expone una API local mediante Flask.

Antes de ejecutarlo, asegúrate de tener disponible esta estructura:

```text
models/
├── best_model.keras
└── class_names.txt
```

También es necesario revisar la variable `project_dir` dentro del notebook `API.ipynb` y adaptarla a la ruta real del proyecto en tu equipo.

### Endpoints disponibles

#### `GET /health`

Comprueba que la API está activa y que el modelo se ha cargado correctamente.

Respuesta esperada:

```json
{
  "status": "ok",
  "classes": ["glioma", "meningioma", "no_tumor", "pituitary"],
  "input_size": [256, 256]
}
```

#### `POST /predict`

Recibe una imagen en formato `multipart/form-data` usando el campo `file`.

Ejemplo de respuesta:

```json
{
  "pred_class": "meningioma",
  "probs": {
    "glioma": 0.01,
    "meningioma": 0.97,
    "no_tumor": 0.01,
    "pituitary": 0.01
  },
  "is_tumor": 0.99
}
```

#### `GET /`

Muestra una interfaz web sencilla para subir una imagen y visualizar la predicción del modelo.

---

## Nota sobre nombres de clases

El nombre de la clase sin tumor se ha unificado como `no_tumor` en el README y en los notebooks.

La salida esperada de clases debe ser:

```python
['glioma', 'meningioma', 'no_tumor', 'pituitary']
```

Si el dataset original usa otro nombre para la clase sin tumor, conviene renombrar esa carpeta a `no_tumor` antes de entrenar. De esta forma, el archivo `class_names.txt` generado por el notebook coincidirá con lo que espera la API al calcular el indicador `is_tumor`.

---

## Archivos no incluidos en el repositorio

Por tamaño y buenas prácticas, no se recomienda subir directamente a GitHub:

- El dataset completo.
- Modelos entrenados pesados (`.keras`, `.h5`, `.pb`).
- Carpetas de logs o checkpoints.
- Entornos virtuales.
- Cachés de Python o Jupyter.

---

## Tecnologías utilizadas

- Python 3.11
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Pillow
- Flask
- Jupyter Notebook / Google Colab

---

## Autor

Proyecto desarrollado por **Javier Rodriguez Ruiz** como proyecto final de Deep Learning.

---

## Licencia

Este proyecto se distribuye bajo la licencia MIT. Consulta el archivo `LICENSE` para más información.
