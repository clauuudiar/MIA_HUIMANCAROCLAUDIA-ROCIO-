# Modelo basado en PLN para optimizar la atención de servicios judiciales en La Libertad, 2026

## Información general
- Programa: Maestría en Inteligencia Artificial
- Universidad: Universidad César Vallejo (UCV)
- Investigadora: Claudia Rocío Huiman Caro
- Año: 2026

## Descripción del proyecto
Este repositorio contiene los notebooks de Python y archivos CSV utilizados en el desarrollo y evaluación experimental de un modelo basado en procesamiento de lenguaje natural (PLN), orientado a optimizar la precisión y el tiempo de respuesta en la atención de servicios judiciales.

## Objetivo general
Desarrollar y evaluar un modelo basado en PLN para optimizar la precisión y el tiempo de respuesta en la atención de servicios judiciales en La Libertad, 2026.

## Metodología
La investigación utiliza un diseño preexperimental, mediante mediciones antes y después de la aplicación del modelo. Se consideran la precisión de las respuestas y los tiempos de atención, comparando los resultados del proceso inicial y del proceso asistido por el modelo.

## Organización del repositorio

### Carpeta notebooks
- OE1_Paso_01_Preparacion.ipynb: preparación inicial de datos.
- OE2_Entrenamiento_y_Evaluacion.ipynb: entrenamiento y evaluación del modelo.
- OE3_Medicion_Tiempo_Pretest.ipynb: medición de tiempos del pretest.
- OE4_Tiempo_Postest_FastAPI.ipynb: medición de tiempos del postest mediante FastAPI.
- OE5_Comparacion_Precision_Tiempos.ipynb: comparación de precisión y tiempos.

### Carpeta data
- dataset_judicial_2000.csv: conjunto de datos judiciales.
- registro_pretest_OE1_1000.csv: registros del pretest.
- OE3_registro_tiempos_pretest_1000.csv: registros de tiempos del pretest.
- OE4_registro_tiempos_postest_1000.csv: registros de tiempos del postest.

## Tecnologías
- Python
- Jupyter Notebook
- Procesamiento de lenguaje natural (PLN)
- FastAPI

## Ejecución
Los archivos .ipynb pueden abrirse mediante Jupyter Notebook o Google Colab. Para reproducir los experimentos es necesario contar con las dependencias del código, configurar las rutas de los archivos CSV y, cuando corresponda, iniciar el servicio FastAPI.

## Estado del proyecto
Repositorio académico de investigación. La reproducibilidad y los resultados experimentales requieren verificación a partir de los notebooks y los conjuntos de datos.

## Uso académico
Material desarrollado con fines de investigación y evaluación académica. No incorporar información judicial confidencial ni datos personales sin la autorización y protección correspondientes.

Reutilización del modelo entrenado (OE2)

El archivo resultados/OE2_RESULTADOS_COLAB.zip contiene los siguientes componentes del modelo:

* clasificador_intenciones.joblib
* banco_respuestas.json
* configuracion_modelo.json

Estos archivos permiten reutilizar el clasificador de intenciones del objetivo específico 2 en el cuaderno del objetivo específico 4.

Ejecución del OE4 en Google Colab

1. Abrir notebooks/OE4_Tiempo_Postest_FastAPI.ipynb en Google Colab.
2. Descargar del repositorio los archivos data/dataset_judicial_2000.csv y resultados/OE2_RESULTADOS_COLAB.zip.
3. Subir ambos archivos a la carpeta /content/ de Google Colab.
4. Ejecutar las celdas de preparación de dependencias y carga de datos.
5. Ejecutar la sección 3 para cargar el modelo previamente entrenado. Verificar que aparezca el mensaje Modelo disponible: Reutilizado de OE2_RESULTADOS_COLAB.zip.
6. Ejecutar la sección 4 para preparar el repositorio SQLite y definir la API REST.
7. Ejecutar la sección 5 una sola vez para iniciar FastAPI y comprobar la solicitud HTTP. Si el puerto 8765 ya está ocupado, comprobar si el servidor está activo antes de reiniciarlo.

Verificación realizada: el servicio respondió con estado HTTP 200 tanto en la comprobación de salud como en una solicitud de consulta judicial.

La sección 6 ejecuta las mediciones experimentales de 1000 consultas. No es necesario repetirla para comprobar únicamente el funcionamiento básico del servicio.

Nota: la carga y la prueba funcional fueron verificadas en Google Colab. La reproducción integral de los resultados experimentales todavía requiere validación independiente.
