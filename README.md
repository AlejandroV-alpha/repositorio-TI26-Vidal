# Deteccion de Anomalias en Redes Informaticas

Proyecto academico de Machine Learning desarrollado para la asignatura LI22 - Proyecto ML + Exposicion de la Universidad del Valle (UNIVALLE).

## Informacion del Proyecto

| Campo | Descripcion |
|---|---|
| Universidad | Universidad del Valle |
| Asignatura | LI22 - Proyecto ML + Exposicion |
| Estudiante | Alejandro Vidal |
| Escenario | N. 12 |
| Problema | Deteccion de anomalias en redes informaticas |
| Dataset | TON_IoT Network Dataset |
| Estado | En desarrollo |

## Descripcion

El proyecto tiene como finalidad aplicar tres enfoques de Machine Learning para abordar la deteccion de anomalias en redes informaticas.

Se analizaran registros de trafico de red para identificar conexiones normales y sospechosas, descubrir agrupaciones de comportamiento y simular decisiones de respuesta ante posibles incidentes de seguridad.

El desarrollo integra aprendizaje supervisado, aprendizaje no supervisado y aprendizaje por refuerzo, siguiendo los algoritmos establecidos para el escenario N. 12 de la guia academica LI22.

## Objetivos

### Objetivo general

Aplicar tecnicas de Machine Learning para analizar el trafico de redes informaticas, identificar posibles conexiones anomalas y evaluar estrategias simuladas de respuesta ante incidentes.

### Objetivos especificos

- Analizar las caracteristicas y los patrones del trafico de red mediante tecnicas de analisis exploratorio.
- Preparar los datos mediante procedimientos de limpieza, codificacion y escalado.
- Clasificar conexiones normales y sospechosas mediante regresion logistica.
- Agrupar conexiones segun sus caracteristicas de trafico mediante K-Means.
- Identificar posibles registros anomalos a partir de los perfiles de agrupacion.
- Construir un entorno simulado de respuesta a incidentes utilizando Monte Carlo.
- Evaluar e interpretar los resultados de los tres enfoques.

## Dataset

### TON_IoT Network Dataset

Se utilizara el conjunto de datos TON_IoT Network, publicado en Kaggle por Arnob Bhowmik y desarrollado originalmente en el entorno de investigacion de UNSW Canberra.

**Archivo:** `train_test_network.csv`

| Caracteristica | Valor |
|---|---:|
| Registros | 211.043 |
| Columnas | 44 |
| Formato | CSV |
| Tamano | 29.902.775 bytes |
| Variable objetivo | `label` |
| Variable de categoria | `type` |

El conjunto contiene registros de trafico normal y malicioso, con caracteristicas relacionadas con protocolos, servicios, estados de conexion, puertos, duracion, bytes y paquetes.

### Fuentes

- Kaggle: https://www.kaggle.com/datasets/arnobbhowmik/ton-iot-network-dataset
- UNSW Canberra: https://research.unsw.edu.au/projects/toniot-datasets

La descripcion de la procedencia, integridad y atribucion del archivo se encuentra en `docs/DATASET.md`.

## Enfoques de Machine Learning

### 1. Aprendizaje supervisado - Regresion Logistica

Se utilizara regresion logistica para clasificar las conexiones de red en dos categorias:

- Normal.
- Sospechosa o maliciosa.

Se utilizaran caracteristicas del trafico, como protocolos, puertos, duracion y volumen de datos, junto con los registros historicos etiquetados.

La evaluacion contemplara:

- Matriz de confusion.
- Accuracy.
- Precision.
- Recall.
- F1-score.
- ROC-AUC, cuando corresponda.

### 2. Aprendizaje no supervisado - K-Means

Se aplicara K-Means para agrupar conexiones segun sus caracteristicas de trafico, sin utilizar las etiquetas durante el entrenamiento.

Se analizaran los perfiles de los grupos y las conexiones alejadas de sus centroides para identificar posibles comportamientos anomalos.

La evaluacion contemplara:

- Seleccion justificada del numero de grupos.
- Metodo del codo.
- Silhouette Score.
- Distribucion y tamanos de los grupos.
- Perfilamiento de los centroides.
- Analisis de distancias y posibles anomalias.

Las etiquetas reales se reservaran para la interpretacion posterior de los resultados.

### 3. Aprendizaje por refuerzo - Monte Carlo

Se construira un entorno interactivo simulado relacionado con la respuesta ante incidentes de red.

El agente debera seleccionar una de las siguientes acciones:

- Permitir una conexion.
- Monitorear una conexion.
- Bloquear una conexion.

Se definiran los estados, las acciones, las recompensas y penalizaciones, las condiciones de terminacion y los episodios de entrenamiento.

Se analizara la evolucion de la recompensa acumulada y el comportamiento aprendido por el agente.

## Tecnologias

| Tecnologia | Utilidad |
|---|---|
| Python 3.14 | Lenguaje de programacion |
| NumPy | Operaciones matematicas |
| Pandas | Manipulacion y analisis de datos |
| Scikit-learn | Modelos y evaluacion |
| Matplotlib | Visualizacion |
| Seaborn | Analisis grafico |
| JupyterLab | Desarrollo de notebooks |
| IPykernel | Ejecucion de notebooks |
| Git | Control de versiones |
| GitHub | Repositorio del proyecto |

## Estructura del Repositorio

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

## Instalacion y Configuracion

### Requisitos

- Python 3.14.
- Git.
- JupyterLab o Visual Studio Code con la extension Jupyter.

### 1. Clonar el repositorio

```bash
git clone https://github.com/AlejandroV-alpha/repositorio-TI26-Vidal.git
cd repositorio-TI26-Vidal
```

### 2. Crear el entorno virtual

```bash
python -m venv .venv
```

### 3. Activar el entorno virtual

En Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 4. Instalar dependencias

```bash
python -m pip install -r requirements.txt
```

### 5. Registrar el kernel de Jupyter

```bash
python -m ipykernel install --user --name ti26-ton-iot --display-name "Python (TI26 - TON_IoT)"
```

### 6. Iniciar JupyterLab

```bash
jupyter lab
```

Seleccionar el kernel `Python (TI26 - TON_IoT)` para ejecutar los notebooks.

## Orden de Ejecucion

Los notebooks se desarrollaran y ejecutaran en el siguiente orden:

| Orden | Notebook | Descripcion |
|---|---|---|
| 01 | `01_EDA.ipynb` | Analisis exploratorio de datos |
| 02 | `02_preprocessing.ipynb` | Limpieza y preparacion de datos |
| 03 | `03_supervised_model.ipynb` | Regresion logistica |
| 04 | `04_unsupervised_model.ipynb` | K-Means |
| 05 | `05_reinforcement_learning.ipynb` | Entorno simulado y Monte Carlo |
| 06 | `06_model_comparison.ipynb` | Comparacion e interpretacion |

## Documentacion Academica

Los entregables finales seran:

- `docs/informe_final.pdf`: informe tecnico y academico del proyecto.
- `docs/presentacion.pdf`: material de exposicion y defensa.

La documentacion incluira los fundamentos teoricos y matematicos, el procedimiento de implementacion, las metricas, las visualizaciones, el analisis de resultados, las limitaciones y las referencias bibliograficas.

## Referencias y Atribucion

- TON_IoT Network Dataset - UNSW Canberra.
- Publicacion del dataset en Kaggle por Arnob Bhowmik.
- Publicaciones cientificas asociadas a TON_IoT.
- Bibliografia academica de los algoritmos de Machine Learning.

Se respetaran las condiciones de uso y atribucion establecidas por las fuentes originales.

---

Proyecto academico desarrollado por Alejandro Vidal.

Universidad del Valle - LI22.
