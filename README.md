# 🛰️ Visión satelital

[![Python 3.12](https://img.shields.io/badge/Python-3.12-14354C?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)](https://opencv.org/)
[![NumPy](https://img.shields.io/badge/NumPy-777BB4?style=for-the-badge&logo=numpy&logoColor=white)](https://numpy.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)](https://matplotlib.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)

[![Abrir el notebook en Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aledash3/vision-satelital/blob/main/ProyectoVisionComputador.ipynb)

---

## Descripción general

Proyecto del primer parcial de Visión por Computador. Compara técnicas de conversión a escala de grises, ajuste de contraste, ecualización y binarización sobre 4.131 fotografías satelitales JPEG en RGB.

## Entregables

- **[Notebook integrado](ProyectoVisionComputador.ipynb)**. Código, resultados guardados, figuras y conclusiones de los cuatro retos y del análisis opcional con CLAHE.
- **[Presentación en PDF](presentacion/VisionSatelital-Presentacion.pdf)**. Diapositivas de la exposición, con la metodología, los resultados y las referencias.
- **[Presentación en PowerPoint](presentacion/VisionSatelital-Presentacion.pptx)**. Diapositivas editables y notas del expositor.

## Contenido

1. [Objetivos](#objetivos)
2. [Estructura del repositorio](#estructura-del-repositorio)
3. [Dataset](#dataset)
4. [Flujo de análisis](#flujo-de-análisis)
5. [Retos y resultados](#retos-y-resultados)
6. [Ejecutar el notebook](#ejecutar-el-notebook)
7. [Conclusiones y límites](#conclusiones-y-límites)
8. [Equipo](#equipo)
9. [Aportes](#aportes)

---

## Objetivos

- Medir la diferencia y el tiempo de cálculo entre la conversión ponderada a grises en NumPy y la de OpenCV.
- Evaluar en qué escenas el ajuste de contraste y la ecualización realzan estructuras o amplifican el moteado.
- Comparar el umbral manual y los flujos automáticos con Otsu sobre las tres clases RGB.

## Estructura del repositorio

```text
vision-satelital/
├── ProyectoVisionComputador.ipynb
├── README.md
├── pyproject.toml
├── uv.lock
├── .gitignore
├── assets/
│   ├── binarizacion-agua.png
│   ├── contraste-desierto-agua.png
│   └── ecualizacion-agua.png
├── notebooks/
│   ├── contraste.ipynb
│   ├── ecualizacion_global.ipynb
│   ├── clahe.ipynb
│   └── binarizacion.ipynb
└── presentacion/
    ├── VisionSatelital-Presentacion.pdf
    └── VisionSatelital-Presentacion.pptx
```

- **Raíz.** El notebook integrado reproduce el análisis completo. `pyproject.toml` declara Python y las dependencias. `uv.lock` fija sus versiones para la ejecución local.
- **`assets/`.** Figuras de contraste, ecualización y binarización que se muestran en el README.
- **`notebooks/`.** Aportes individuales que se usaron en la integración. Cada archivo documenta el trabajo de su autor.
- **`presentacion/`.** Versiones PDF y editable de las diapositivas.
- **`data/`.** Carpeta local que se crea al extraer el ZIP. El dataset y el ZIP están excluidos de Git.

## Dataset

Se utilizó la colección *Satellite Image Classification*. Su ficha describe imágenes de sensores y capturas de Google Maps. El análisis conserva los JPEG en RGB de origen y excluye las 1.500 imágenes CMYK de la clase `cloudy`. [Ficha del dataset en Kaggle](https://www.kaggle.com/datasets/mahmoudreda55/satellite-image-classification)

| Clase | Archivos RGB | Dimensiones originales |
| --- | ---: | ---: |
| Desierto (`desert`) | 1.131 | 256 × 256 px |
| Vegetación (`green_area`) | 1.500 | 64 × 64 px |
| Agua (`water`) | 1.500 | 64 × 64 px |
| **Total** | **4.131** | |

## Flujo de análisis

La conversión ponderada a grises sirve de entrada común para los experimentos de contraste, ecualización y binarización.

```mermaid
flowchart LR
    A["Imágenes JPEG"] --> B["Filtro RGB"]
    B --> C["Escala de grises"]
    C --> D["Ajuste de contraste"]
    C --> E["Ecualización global y local"]
    C --> F["Binarización"]
```

## Retos y resultados

### 1. Conversión a escala de grises

Se comparó la conversión ponderada en NumPy con la de OpenCV, usando las mismas imágenes RGB. La diferencia máxima fue de un nivel de gris por píxel. OpenCV tardó menos en las tres clases de la ejecución publicada. Los tiempos midieron solo la conversión y varían según el equipo.

### 2. Ajuste de contraste

Se compararon la ampliación lineal, el estiramiento por tramos, la transformación cuadrática y la raíz cuadrada. El notebook incluye los histogramas de diez imágenes de menor brillo relativo, diez de mayor brillo relativo y diez de baja dispersión.

![Dos escenas con su ampliación lineal e histogramas. La del desierto revela franjas y la de agua presenta más moteado.](assets/contraste-desierto-agua.png)

En `desert(43).jpg`, la desviación estándar subió de 3,12 a 19,33 y las franjas del terreno se hicieron más visibles. En `SeaLake_31.jpg`, la ampliación acentuó el moteado de una zona casi uniforme.

### 3. Ecualización global y local

Se comparó una tabla de consulta construida con el histograma acumulado con la ecualización global de OpenCV. Las dos implementaciones dieron valores de dispersión similares por clase. También se probaron cuatro configuraciones de CLAHE.

![Escena de agua original, ecualización global y CLAHE. La ecualización global produce la mayor dispersión.](assets/ecualizacion-agua.png)

En `SeaLake_1172.jpg`, la desviación estándar pasó de 1,42 a 74,35 con ecualización global y a 6,81 con CLAHE de límite 2 y cuadrícula 8×8.

### 4. Binarización

Se compararon tres alternativas con Otsu directo como referencia. Las alternativas fueron el umbral manual, Otsu después de CLAHE y Otsu después de ecualización global. Entre los dos métodos con Otsu, la coincidencia media fue de 80,3 % a 83,4 % según la clase. Esa cifra mide el porcentaje de píxeles iguales entre máscaras. La conservación de los contornos se evaluó visualmente.

![La imagen en escala de grises y cuatro máscaras. Otsu con CLAHE distingue dos bandas curvas.](assets/binarizacion-agua.png)

En `SeaLake_967.jpg`, Otsu directo separa la franja más brillante. Con CLAHE antes de Otsu se distingue además una segunda banda curva. La ecualización global seguida de Otsu amplía el área blanca de 12,1 % a 48,1 % y marca intensidades más allá de esa franja.

---

## Ejecutar el notebook

### Google Colab

1. Abre el notebook con el botón de Colab. Si el repositorio es privado, inicia sesión en GitHub con una cuenta que tenga acceso. También puedes descargar el `.ipynb` desde GitHub y abrirlo mediante **Subir** en Colab.
2. Descarga el ZIP original de Kaggle y súbelo a `/content/` desde el panel **Archivos** de Colab.
3. Ejecuta este comando en una celda temporal. Si Colab cambió el nombre del archivo, sustituye el nombre en el comando.

   ```python
   !unzip -oq /content/satellite-image-classification.zip -d /content
   ```

4. Ejecuta las celdas del notebook de arriba abajo. La primera celda valida el inventario RGB. Si extraes el ZIP en otra ubicación, ajusta `RUTA_DATASET` para que apunte a la carpeta `data/`.

### Entorno local con uv

1. Instala `uv`. [Guía de instalación de uv](https://docs.astral.sh/uv/getting-started/installation/)
2. Clona el repositorio y entra en su carpeta.

   ```shell
   git clone https://github.com/aledash3/vision-satelital.git
   cd vision-satelital
   ```

3. Descarga el ZIP original desde Kaggle y extráelo en la raíz del repositorio. Al terminar, `data/` debe quedar junto a `ProyectoVisionComputador.ipynb`.
4. Desde la raíz del repositorio, crea el entorno con Python 3.12 y las versiones de `uv.lock`.

   ```shell
   uv sync --locked
   ```

5. Elige cómo ejecutar el notebook.

**JupyterLab.** Abre el archivo y ejecuta todas las celdas desde el menú **Run**.

```shell
uv run --locked jupyter lab ProyectoVisionComputador.ipynb
```

**Terminal.** Ejecuta todas las celdas con el kernel de Python. El comando guarda tablas y figuras en `ProyectoVisionComputador-ejecutado.ipynb`, un archivo excluido de Git.

```shell
uv run --locked jupyter nbconvert --to notebook --execute ProyectoVisionComputador.ipynb --output ProyectoVisionComputador-ejecutado.ipynb
```

## Conclusiones y límites

- La ampliación lineal hizo más visibles las franjas del desierto y acentuó el moteado en una escena de agua casi uniforme.
- CLAHE con límite 2 y cuadrícula 8×8 produjo un aumento medio de dispersión menor que la ecualización global en las tres clases.
- La comparación de máscaras mostró cómo cambia la binarización con cada método. Para determinar cuál conserva mejor los contornos reales se necesitan máscaras de referencia.

## Equipo

- **David Alejandro Cruz Palacios** — [@aledash3](https://github.com/aledash3)
- **Andrés Sebastián Castro Montenegro** — [@andyscar0309-sketch](https://github.com/andyscar0309-sketch)
- **Elvis Paúl García Acevedo** — [@P1RULA1S](https://github.com/P1RULA1S)
- **José Esteban Guallasamín Cevallos** — [@Joscart](https://github.com/Joscart)
- **Naim Andre Michelena Andrade** — [@Andrexzx](https://github.com/Andrexzx)

Trabajo del primer parcial de **Visión por Computador** en la **Universidad Politécnica Salesiana (UPS)**, Ecuador.

## Aportes

| Integrante | Aporte |
| --- | --- |
| David Cruz | [Preparación de datos y conversión a escala de grises](ProyectoVisionComputador.ipynb) |
| Andrés Castro | [Ajuste de contraste](notebooks/contraste.ipynb) |
| Elvis García | [Ecualización global](notebooks/ecualizacion_global.ipynb) |
| José Guallasamín | [Ecualización local con CLAHE](notebooks/clahe.ipynb) |
| Andre Michelena | [Binarización](notebooks/binarizacion.ipynb) |

[Historial de contribuciones en GitHub](https://github.com/aledash3/vision-satelital/graphs/contributors)
