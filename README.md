# 🛰️ Visión satelital

[![Abrir el notebook en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aledash3/vision-satelital/blob/main/ProyectoVisionComputador.ipynb)

## 📌 Descripción general

Proyecto del primer parcial de **Visión por Computador**. El objetivo es evaluar cómo distintas operaciones sobre los niveles de gris modifican el brillo, el contraste y los contornos de imágenes satelitales RGB.

El trabajo cubre cuatro retos: conversión a escala de grises, ajuste de contraste, ecualización y binarización. Incluye una comparación adicional de la ecualización global con **CLAHE**.

## 📄 Entregables

- [Notebook integrado con código, resultados y conclusiones](ProyectoVisionComputador.ipynb)
- [Presentación en PDF](presentacion/VisionSatelital-Presentacion.pdf)
- [Presentación editable en PowerPoint](presentacion/VisionSatelital-Presentacion.pptx)

## 📂 Estructura del repositorio

```text
vision-satelital/
├── .gitignore
├── ProyectoVisionComputador.ipynb
├── README.md
├── notebooks/
│   ├── contraste.ipynb
│   ├── ecualizacion_global.ipynb
│   ├── clahe.ipynb
│   └── binarizacion.ipynb
└── presentacion/
    ├── VisionSatelital-Presentacion.pdf
    └── VisionSatelital-Presentacion.pptx
```

La carpeta [notebooks/](notebooks/) reúne los aportes individuales que se incorporaron al notebook integrado.

## 📊 Dataset utilizado

Se analizaron **4.131 imágenes JPEG en RGB de origen**. La ficha describe una colección de imágenes de sensores y capturas de Google Maps. Se excluyeron los 1.500 JPEG de la clase `cloudy` porque están en CMYK. [Satellite Image Classification en Kaggle](https://www.kaggle.com/datasets/mahmoudreda55/satellite-image-classification)

| Clase | Imágenes | Dimensiones originales |
| --- | ---: | ---: |
| Desierto (`desert`) | 1.131 | 256 × 256 px |
| Vegetación (`green_area`) | 1.500 | 64 × 64 px |
| Agua (`water`) | 1.500 | 64 × 64 px |
| **Total** | **4.131** | |

## 🧪 Metodología y resultados

Los resultados de la tabla se obtuvieron al ejecutar el [notebook integrado](ProyectoVisionComputador.ipynb) con las 4.131 imágenes RGB.

| Parte | Método | Resultado |
| --- | --- | --- |
| Escala de grises | Conversión ponderada con NumPy y comparación con OpenCV. | La diferencia máxima fue de un nivel de gris por píxel. |
| Ajuste de contraste | Ampliación lineal, estiramiento por tramos, transformación cuadrática y raíz cuadrada. Comparación de histogramas en 30 casos. | La ampliación lineal aumentó la dispersión y resaltó franjas en un ejemplo de desierto. |
| Ecualización global | Tabla de consulta calculada con el histograma acumulado y comparación con OpenCV. | Las dos implementaciones produjeron valores de dispersión similares por clase. |
| CLAHE | Cuatro configuraciones del límite de contraste y la cuadrícula. | La configuración de referencia produjo un aumento de dispersión más moderado que la ecualización global. |
| Binarización | Umbral manual basado en el histograma, umbral inverso y Otsu. | La coincidencia media entre las máscaras manual y de Otsu estuvo entre 56,1 % y 62,8 %, según la clase. |

## 🚀 Ejecutar en Google Colab

1. Abre el notebook integrado con el botón **Abrir en Colab**. También puedes descargar el archivo `.ipynb` y abrirlo desde **Subir** en Colab.
2. Descarga el ZIP de Kaggle y súbelo a `/content/` desde el panel **Archivos** de Colab.
3. Ejecuta esta línea en una celda para extraer la carpeta `data/`. Si el nombre del ZIP es distinto, ajusta la ruta.

   ```python
   !unzip -oq /content/satellite-image-classification.zip -d /content
   ```

4. Ejecuta las celdas del notebook en orden. Si inicias otra sesión de Colab, vuelve a cargar y extraer el dataset. La carpeta `data/` está excluida de Git.

## 🔬 Conclusiones

- La ampliación lineal hizo más visibles algunas franjas del terreno y acentuó el moteado en escenas de agua casi uniformes.
- En CLAHE, el límite de contraste y el tamaño de la cuadrícula regularon el realce local.
- El umbral fijo produjo máscaras casi uniformes en algunas escenas. La conservación de los contornos se evaluó visualmente. Para medirla harían falta máscaras de referencia.

## 👥 Equipo

| Integrante | Aporte |
| --- | --- |
| [David Cruz](https://github.com/aledash3) | [Datos y conversión a escala de grises](ProyectoVisionComputador.ipynb) |
| [Andres Castro](https://github.com/andyscar0309-sketch) | [Ajuste de contraste](notebooks/contraste.ipynb) |
| [Elvis Garcia](https://github.com/P1RULA1S) | [Ecualización global](notebooks/ecualizacion_global.ipynb) |
| [Jose Guallasamin](https://github.com/Joscart) | [Ecualización local con CLAHE](notebooks/clahe.ipynb) |
| [Andre Michelena](https://github.com/Andrexzx) | [Binarización](notebooks/binarizacion.ipynb) |

[Historial de contribuciones del equipo en GitHub](https://github.com/aledash3/vision-satelital/graphs/contributors)
