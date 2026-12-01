# Visión satelital

Proyecto del primer parcial de Visión por Computador. Compara técnicas de conversión a escala de grises, ajuste de contraste, ecualización y binarización sobre 4.131 fotografías satelitales JPEG en RGB.

[![Python 3.12](https://img.shields.io/badge/Python-3.12-14354C?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)](https://opencv.org/)
[![NumPy](https://img.shields.io/badge/NumPy-777BB4?style=for-the-badge&logo=numpy&logoColor=white)](https://numpy.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)](https://matplotlib.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)

[![Abrir el notebook en Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aledash3/vision-satelital/blob/main/ProyectoVisionComputador.ipynb)

## Entregables

| Archivo | Contenido |
| --- | --- |
| [Notebook integrado](ProyectoVisionComputador.ipynb) | Código, resultados guardados, figuras y conclusiones de los cuatro retos y del análisis opcional con CLAHE. |
| [Presentación en PDF](presentacion/VisionSatelital-Presentacion.pdf) | Diapositivas de la exposición, con la metodología, los resultados y las referencias. |
| [Presentación en PowerPoint](presentacion/VisionSatelital-Presentacion.pptx) | Diapositivas editables y notas del expositor. |

## Binarización en una escena de agua

![La imagen en escala de grises y tres máscaras. Otsu con CLAHE distingue dos bandas curvas.](assets/binarizacion-agua.png)

En `SeaLake_967.jpg`, Otsu directo separa la franja más brillante. Con CLAHE antes de Otsu se distingue además una segunda banda curva. [Imagen del dataset de Kaggle](https://www.kaggle.com/datasets/mahmoudreda55/satellite-image-classification)

## Estructura del repositorio

```text
vision-satelital/
├── ProyectoVisionComputador.ipynb
├── README.md
├── .gitignore
├── assets/
│   └── binarizacion-agua.png
├── notebooks/
│   ├── contraste.ipynb
│   ├── ecualizacion_global.ipynb
│   ├── clahe.ipynb
│   └── binarizacion.ipynb
└── presentacion/
    ├── VisionSatelital-Presentacion.pdf
    └── VisionSatelital-Presentacion.pptx
```

- **Raíz.** El notebook integrado es el punto de entrada para reproducir el análisis completo.
- **`assets/`.** Figura comparativa que se muestra en el README.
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

## Reproducir en Google Colab

1. Abre el notebook con el botón de Colab. Si el repositorio es privado, inicia sesión en GitHub con una cuenta que tenga acceso. También puedes descargar el `.ipynb` desde GitHub y abrirlo mediante **Subir** en Colab.
2. Descarga el ZIP original de Kaggle y súbelo a `/content/` desde el panel **Archivos** de Colab.
3. Ejecuta este comando en una celda temporal. Si Colab cambió el nombre del archivo, sustituye el nombre en el comando.

   ```python
   !unzip -oq /content/satellite-image-classification.zip -d /content
   ```

4. Ejecuta las celdas del notebook de arriba abajo. La primera celda valida el inventario RGB. Si extraes el ZIP en otra ubicación, ajusta `RUTA_DATASET` para que apunte a la carpeta `data/`.

El notebook utiliza NumPy, OpenCV, Pillow y Matplotlib. La validación local se realizó con Python 3.12 y OpenCV 4.12. Los tiempos de cómputo varían según el entorno de ejecución.

## Metodología y resultados

| Reto | Métodos | Resultado |
| --- | --- | --- |
| Escala de grises | Conversión ponderada con NumPy y OpenCV. Comparación de error absoluto y tiempo por imagen. | La discrepancia máxima fue de un nivel de gris por píxel. |
| Ajuste de contraste | Ampliación lineal, estiramiento por tramos, transformación cuadrática y raíz cuadrada. | Se compararon los histogramas de 30 imágenes seleccionadas por brillo relativo o baja dispersión. La ampliación hizo visibles franjas en desierto y acentuó el moteado en agua. |
| Ecualización | Tabla de consulta del histograma acumulado, OpenCV y cuatro configuraciones de CLAHE. | Las dos ecualizaciones globales dieron dispersiones similares. CLAHE con límite 2 y cuadrícula 8×8 moderó el aumento de dispersión en las tres clases. |
| Binarización | Umbral manual, Otsu y CLAHE seguido de Otsu. Comparación de las máscaras y sensibilidad del umbral manual. | Otsu directo y Otsu con CLAHE tuvieron una coincidencia media de 80,3 % a 83,4 % según la clase. Los contornos se evaluaron visualmente. |

## Equipo

| Integrante | Aporte |
| --- | --- |
| [David Cruz](https://github.com/aledash3) | [Preparación de datos y conversión a escala de grises](ProyectoVisionComputador.ipynb) |
| [Andres Castro](https://github.com/andyscar0309-sketch) | [Ajuste de contraste](notebooks/contraste.ipynb) |
| [Elvis Garcia](https://github.com/P1RULA1S) | [Ecualización global](notebooks/ecualizacion_global.ipynb) |
| [Jose Guallasamin](https://github.com/Joscart) | [Ecualización local con CLAHE](notebooks/clahe.ipynb) |
| [Andre Michelena](https://github.com/Andrexzx) | [Binarización](notebooks/binarizacion.ipynb) |

[Historial de contribuciones en GitHub](https://github.com/aledash3/vision-satelital/graphs/contributors)
