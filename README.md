# Visión satelital

Proyecto del primer parcial de Visión por Computador. Estudia la conversión a grises, el ajuste de contraste, la ecualización y la binarización de imágenes satelitales en RGB.

**[Notebook base](ProyectoVisionComputador.ipynb)** · [Google Colab](https://colab.research.google.com/)

El notebook base incluye la carga del dataset, el filtro RGB, la exploración inicial y el reto de escala de grises. Cada integrante parte de ese archivo para desarrollar su asignación en una copia.

## Estructura del repositorio

```text
vision-satelital/
├── .gitignore
├── ProyectoVisionComputador.ipynb
├── README.md
├── notebooks/
│   ├── 01_datos_y_grises.ipynb
│   ├── 02_contraste.ipynb
│   ├── 03_ecualizacion_global.ipynb
│   ├── 04_clahe.ipynb
│   └── 05_binarizacion.ipynb
└── presentacion/
    ├── ProyectoVisionComputador.pptx
    └── ProyectoVisionComputador.pdf
```

El primer commit contiene los tres archivos de la raíz. `notebooks/` se incorpora a medida que se suben las asignaciones. `presentacion/` se agrega al preparar la entrega.

## Ejecutar en Google Colab

1. Abre el notebook base desde la pestaña **GitHub** de Colab o descarga el `.ipynb` y súbelo a Colab.
2. Descarga el ZIP y súbelo desde el panel **Archivos** a `/content/`. [Satellite Image Classification en Kaggle](https://www.kaggle.com/datasets/mahmoudreda55/satellite-image-classification)
3. Ejecuta esta línea en una celda temporal de Colab. Si el ZIP tiene otro nombre, ajusta la ruta.

   ```python
   !unzip -oq /content/satellite-image-classification.zip -d /content
   ```

4. Ejecuta las celdas del notebook en orden. La configuración inicial busca `data/` en el directorio de trabajo. Si cambiaste de directorio, usa `RUTA_DATASET = Path("/content/data")` en la primera celda.

El notebook selecciona los JPEG en RGB de origen. `data/` se prepara dentro de cada sesión de Colab y queda fuera de GitHub.

## Equipo y tareas

| Orden | Integrante | Sección | Entrega en el notebook | Estado |
| ---: | --- | --- | --- | --- |
| 1 | [David Cruz (@aledash3)](https://github.com/aledash3) | Datos y escala de grises | Inicializar el repositorio, filtrar RGB y comparar la conversión a grises. | Base incluida |
| 2 | [Andres Castro (@andyscar0309-sketch)](https://github.com/andyscar0309-sketch) | Ajuste de contraste | Comparar transformaciones de clase con histogramas y justificar la selección de imágenes. | Pendiente |
| 3 | [Elvis Garcia (@P1RULA1S)](https://github.com/P1RULA1S) | Ecualización global | Implementar la tabla de consulta y compararla con OpenCV por clase. | Pendiente |
| 4 | [Jose Guallasamin (@Joscart)](https://github.com/Joscart) | CLAHE | Comparar configuraciones y sus resultados frente a la ecualización global. | Pendiente |
| 5 | [Andre Michelena (@Andrexzx)](https://github.com/Andrexzx) | Binarización e integración | Comparar el umbral manual con Otsu, reunir las conclusiones y ejecutar el notebook final. | Pendiente |

## Flujo de trabajo

1. David sube el notebook base a `main`. Cada integrante crea una rama, abre el archivo en Colab y guarda una copia con el nombre de su asignación.
2. Cada integrante conserva las celdas de preparación de datos, desarrolla su sección y comprueba que su copia corra desde una sesión nueva de Colab. Sube su archivo `.ipynb` a `notebooks/` en una pull request y actualiza el estado de su fila.
3. Las PR se integran en el orden de la tabla. Cuando estén las cinco partes, el equipo reúne las celdas en `ProyectoVisionComputador.ipynb` y lo ejecuta de principio a fin. La presentación usa las tablas y gráficas de esa ejecución.
