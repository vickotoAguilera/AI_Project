# Proyecto de Sistema de Recomendación en Python (AI_Project)

Acá está el documento README que creé para explicar de forma sencilla para qué hice este proyecto, cómo fui armando cada parte y qué resultados obtuve al probarlo. Este trabajo corresponde a la actividad formativa de GitHub Copilot en INACAP, donde el objetivo era practicar con herramientas de inteligencia artificial y subir un proyecto funcional a GitHub.

## Para qué hice este proyecto

Hice este repositorio para construir un sistema de recomendación básico en Python usando aprendizaje automático. La idea es que, a partir de un conjunto de datos de productos con tres características numéricas, el programa pueda entrenar un modelo, medir qué tan bien predice y luego recomendar un producto cuando le entrego valores nuevos.

Además, me sirvió para practicar el flujo normal de trabajo con Git y GitHub desde Visual Studio Code: crear un repositorio, clonarlo en mi computador, escribir el código, probarlo y subir los cambios ordenados.

## Qué archivos dejé en el repositorio

Dentro de la carpeta del proyecto dejé cinco archivos principales:

- `recommendation_system.py`: es el script principal en Python donde cargo los datos, entreno el modelo y hago la recomendación.
- `products.csv`: es el archivo de datos que armé con ejemplos de productos para que el código pueda correr de verdad y no falle al buscar el archivo.
- `requirements.txt`: acá anoté las librerías que necesita el proyecto (`numpy`, `pandas` y `scikit-learn`) para que cualquier persona pueda instalarlas fácil.
- `.gitignore`: lo agregué para evitar subir archivos temporales de Python o configuraciones locales que no aportan al repositorio.
- `README.md`: este mismo archivo donde voy contando paso a paso lo que hice.

## Cómo lo fui haciendo paso a paso

### 1. Creación del repositorio en GitHub
Como ya tenía mi cuenta de GitHub lista, entré a mi perfil y creé un repositorio nuevo llamado `AI_Project` en el enlace `https://github.com/vickotoAguilera/AI_Project.git`. Lo dejé accesible para poder compartir el link después con el docente.

### 2. Clonación en mi computador
Luego abrí la terminal y cloné el repositorio vacío en mi equipo para empezar a trabajar en local:

```bash
git clone https://github.com/vickotoAguilera/AI_Project.git
cd AI_Project
```

### 3. Preparación de los datos y librerías
El ejemplo de la guía pedía leer un archivo llamado `products.csv`, así que primero armé ese archivo con 45 filas de ejemplo divididas en tres categorías (`Producto_A`, `Producto_B` y `Producto_C`) y tres columnas numéricas (`feature1`, `feature2` y `feature3`). También creé `requirements.txt` e instalé las librerías con:

```bash
pip install -r requirements.txt
```

### 4. Escritura del código en Python
Después creé el archivo `recommendation_system.py`. En este script seguí la estructura del sistema de recomendación paso a paso:

1. Importé `numpy`, `pandas` y las funciones necesarias de `scikit-learn`.
2. Cargué los datos desde `products.csv` con `pandas`.
3. Separé las características (`feature1`, `feature2`, `feature3`) y la etiqueta (`label`).
4. Dividí los datos en un 80% para entrenar el modelo y un 20% para probarlo usando `train_test_split`.
5. Creé y entrené un modelo `KNeighborsClassifier` con 5 vecinos (`n_neighbors=5`).
6. Evalué el rendimiento comparando las predicciones con los datos reales mediante `accuracy_score`.
7. Definí la función `recommend(product_features)` para probar una recomendación con un producto de ejemplo `[1.0, 2.0, 3.0]`.

### 5. Pruebas en terminal
Cuando tuve todo listo, ejecuté el programa desde la terminal con:

```bash
python recommendation_system.py
```

El script corrió sin errores y me devolvió esta salida:

```text
Accuracy: 100.00%
Recommended Product: ['Producto_A']
```

Con esto comprobé que el modelo aprendió bien los patrones del archivo de ejemplo y que la función de recomendación responde como esperaba.

### 6. Subida de cambios a GitHub
Por último, agregué todos los archivos al seguimiento de Git, hice el commit correspondiente y subí todo a la rama `main` de mi repositorio en GitHub:

```bash
git add .
git commit -m "Add recommendation system example"
git push -u origin main
```

## Capturas de pantalla del proceso

Acá dejo las capturas que saqué para mostrar cómo quedó el repositorio en GitHub, el código en Visual Studio Code y la ejecución funcionando en la terminal:

### Repositorio creado en GitHub
![Repositorio AI_Project en GitHub](screenshots/01_repositorio_github.png)

### Código del sistema de recomendación en Visual Studio Code
![Código de recommendation_system.py](screenshots/02_codigo_recommendation_system.png)

### Ejecución en terminal y estado de Git
![Ejecución en terminal y estado de Git](screenshots/03_ejecucion_terminal.png)

## Material que consulté

Para guiarme durante la actividad revisé la documentación oficial de GitHub Copilot:

- https://docs.github.com/en/copilot
- https://docs.github.com/en/copilot/getting-started-with-github-copilot
