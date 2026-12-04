# Detección de anomalías en redes informáticas

Proyecto académico de Machine Learning desarrollado para la asignatura **LI22 - Proyecto ML + Exposición** de la Universidad del Valle (UNIVALLE), correspondiente al escenario número 12.

## Información del proyecto

| Campo | Descripción |
|---|---|
| Universidad | Universidad del Valle (UNIVALLE) |
| Asignatura | LI22 - Proyecto ML + Exposición |
| Estudiante | Alejandro Vidal |
| Escenario | N.º 12 |
| Problema | Detección de anomalías en redes informáticas |
| Conjunto de datos | TON_IoT Network Dataset |
| Estado | En desarrollo |

## Descripción

El proyecto busca aplicar tres enfoques de aprendizaje automático para analizar el tráfico de una red informática. Se estudiarán las conexiones para distinguir el tráfico normal del malicioso, identificar grupos de comportamiento y simular decisiones de respuesta ante posibles incidentes de seguridad.

El trabajo integra aprendizaje supervisado, aprendizaje no supervisado y una simulación basada en el método de Monte Carlo, de acuerdo con los algoritmos establecidos para el escenario n.º 12 de la guía académica.

## Objetivos

### Objetivo general

Aplicar técnicas de aprendizaje automático para analizar el tráfico de redes informáticas, identificar posibles conexiones anómalas y evaluar estrategias simuladas de respuesta ante incidentes.

### Objetivos específicos

- Analizar las características y los patrones del tráfico de red mediante un análisis exploratorio.
- Limpiar y preparar los datos mediante selección de variables, codificación y escalado.
- Clasificar conexiones normales y maliciosas mediante regresión logística.
- Agrupar conexiones según sus características de tráfico mediante K-Means.
- Examinar los grupos y las conexiones que presentan comportamientos diferentes.
- Construir un entorno simulado de respuesta a incidentes utilizando el método de Monte Carlo.
- Evaluar e interpretar los resultados y las limitaciones de cada enfoque.

## Conjunto de datos

### TON_IoT Network Dataset

Se utiliza la versión publicada en Kaggle por Arnob Bhowmik. El conjunto forma parte del proyecto de investigación TON_IoT desarrollado por UNSW Canberra.

**Archivo original:** `train_test_network.csv`

| Característica | Valor |
|---|---:|
| Registros originales | 211.043 |
| Columnas originales | 44 |
| Formato | CSV |
| Tamaño | 29.902.775 bytes |
| Variable objetivo | `label` |
| Categoría del tráfico | `type` |

El conjunto contiene registros de tráfico normal y malicioso, con variables relacionadas con protocolos, servicios, estados de conexión, puertos, duración, bytes y paquetes.

### Resultado del preprocesamiento actual

Después de eliminar 20.569 registros duplicados, se conservaron 190.474 registros. La separación estratificada por grupos generó 152.384 registros para entrenamiento y 38.090 para prueba. Se seleccionaron 13 variables predictoras y, tras las transformaciones, se obtuvieron 106 características.

### Fuentes

- [Conjunto de datos en Kaggle](https://www.kaggle.com/datasets/arnobbhowmik/ton-iot-network-dataset)
- [Proyecto TON_IoT de UNSW Canberra](https://research.unsw.edu.au/projects/toniot-datasets)

La procedencia, la integridad del archivo y las indicaciones de atribución se documentan en [`docs/DATASET.md`](docs/DATASET.md).

El archivo original se conserva sin modificaciones en `data/raw/`. Los datos derivados se guardan por separado en `data/processed/`.

## Enfoques de aprendizaje automático

### 1. Aprendizaje supervisado: regresión logística

Se utilizará para clasificar las conexiones en dos clases:

- `0`: tráfico normal.
- `1`: tráfico malicioso.

La evaluación considerará la matriz de confusión, exactitud (*accuracy*), precisión (*precision*), sensibilidad (*recall*), F1-score y ROC-AUC, cuando corresponda.

### 2. Aprendizaje no supervisado: K-Means

Se aplicará para agrupar conexiones según sus características de tráfico, sin utilizar las etiquetas durante el entrenamiento. Se estudiarán los grupos, sus centroides y las distancias de las conexiones para identificar posibles comportamientos anómalos.

La evaluación considerará el método del codo, el coeficiente de silueta (*Silhouette Score*), el tamaño de los grupos y su interpretación frente a las etiquetas reales.

### 3. Aprendizaje por refuerzo: Monte Carlo

Se construirá un entorno simulado de respuesta ante incidentes de red. El agente podrá elegir entre tres acciones:

- Permitir una conexión.
- Monitorear una conexión.
- Bloquear una conexión.

Se definirán los estados, las acciones, las recompensas, las penalizaciones y las condiciones de terminación. Se analizará la evolución de las recompensas y el comportamiento del agente.

## Tecnologías y herramientas

| Tecnología | Utilidad |
|---|---|
| Python 3.14 | Lenguaje de programación |
| NumPy | Operaciones numéricas |
| Pandas | Manipulación y análisis de datos |
| Scikit-learn | Preparación, modelos y evaluación |
| Matplotlib | Gráficos y visualizaciones |
| Seaborn | Visualizaciones estadísticas |
| SciPy | Manejo de matrices dispersas |
| Joblib | Guardado y carga del preprocesador |
| JupyterLab | Desarrollo de notebooks |
| IPykernel | Ejecución de notebooks |
| Git y GitHub | Control de versiones y alojamiento del repositorio |

Las versiones de las dependencias se encuentran fijadas en [`requirements.txt`](requirements.txt).

## Estructura del repositorio

```text
repositorio-TI26-Vidal/
|
|-- README.md
|-- requirements.txt
|-- data/
|   |-- raw/
|   |   |-- train_test_network.csv
|   |
|   |-- processed/
|       |-- X_train.npz
|       |-- X_test.npz
|       |-- y_train.csv
|       |-- y_test.csv
|       |-- type_train.csv
|       |-- type_test.csv
|       |-- feature_names.csv
|       |-- preprocessor.joblib
|
|-- notebooks/
|   |-- 01_EDA.ipynb
|   |-- 02_preprocessing.ipynb
|   |-- 03_supervised_model.ipynb
|   |-- 04_unsupervised_model.ipynb
|   |-- 05_reinforcement_learning.ipynb
|   |-- 06_model_comparison.ipynb
|
|-- docs/
|   |-- DATASET.md
|   |-- informe_final.pdf
|   |-- presentacion.pdf
|
|-- .gitignore
```

## Preparación del entorno

### Requisitos

- Python 3.14.
- Git.

### 1. Clonar el repositorio

```powershell
git clone https://github.com/AlejandroV-alpha/repositorio-TI26-Vidal.git
cd repositorio-TI26-Vidal
git switch dev
```

### 2. Crear y activar el entorno virtual

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 3. Instalar las dependencias

```powershell
python -m pip install -r requirements.txt
```

### 4. Registrar el kernel de Jupyter

```powershell
python -m ipykernel install --user --name ti26-ton-iot --display-name "Python (TI26 - TON_IoT)"
```

### 5. Iniciar JupyterLab

```powershell
jupyter lab
```

Al abrir los notebooks, seleccionar el kernel `Python (TI26 - TON_IoT)`.

## Orden de ejecución de los notebooks

| Orden | Notebook | Contenido |
|---:|---|---|
| 01 | `01_EDA.ipynb` | Análisis exploratorio de los datos |
| 02 | `02_preprocessing.ipynb` | Limpieza y preparación de los datos |
| 03 | `03_supervised_model.ipynb` | Regresión logística |
| 04 | `04_unsupervised_model.ipynb` | K-Means |
| 05 | `05_reinforcement_learning.ipynb` | Entorno simulado y Monte Carlo |
| 06 | `06_model_comparison.ipynb` | Comparación e interpretación de resultados |

Los notebooks se desarrollarán en el orden indicado. Los resultados y conclusiones se incorporarán a medida que se complete cada etapa.

## Estado del proyecto

El análisis exploratorio y el preprocesamiento inicial se encuentran desarrollados. Los modelos de aprendizaje automático, su evaluación comparativa, el informe final y la presentación están pendientes de implementación.

## Documentación y atribución

Se conservará la procedencia del conjunto de datos y se respetarán las condiciones de uso y atribución indicadas por sus fuentes. Las referencias académicas correspondientes se incorporarán al informe final.

---

Proyecto académico desarrollado por Alejandro Vidal.
Universidad del Valle - LI22.
