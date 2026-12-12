# Detección de anomalías en redes informáticas

Proyecto académico de Machine Learning para la asignatura **LI22 -
Proyecto ML + Exposición**, de la Universidad del Valle (UNIVALLE).
Corresponde al **escenario N.º 12**.

El proyecto analiza el tráfico de una red informática mediante tres
enfoques: clasificación de conexiones, agrupación de comportamientos y
aprendizaje de decisiones para responder ante posibles incidentes.

## Información del proyecto

| Campo       | Descripción                                  |
|-------------|----------------------------------------------|
| Universidad | Universidad del Valle (UNIVALLE)             |
| Asignatura  | LI22 - Proyecto ML + Exposición              |
| Estudiante  | Alejandro Vidal                              |
| Escenario   | N.º 12                                       |
| Problema    | Detección de anomalías en redes informáticas |
| Dataset     | TON_IoT Network Dataset                      |
| Lenguaje    | Python 3.14.8                                |

## Objetivo

Aplicar tres algoritmos de Machine Learning para analizar el tráfico de
red, identificar conexiones normales y maliciosas, descubrir
comportamientos inusuales y estudiar decisiones de respuesta ante
posibles incidentes.

### Objetivos específicos

- Examinar la estructura y calidad del conjunto de datos.
- Limpiar y preparar las variables necesarias para los modelos.
- Clasificar conexiones normales y maliciosas mediante regresión
  logística.
- Agrupar conexiones según sus características mediante K-Means.
- Identificar conexiones que se alejan del comportamiento de su grupo.
- Simular decisiones de respuesta ante conexiones mediante el método
  Monte Carlo.
- Comparar e interpretar los resultados de los tres enfoques.

## Conjunto de datos

### TON_IoT Network Dataset

Se utiliza el archivo `train_test_network.csv`, publicado en Kaggle por
Arnob Bhowmik. El conjunto forma parte de los datos TON_IoT
desarrollados por UNSW Canberra.

| Característica        |            Valor |
|-----------------------|-----------------:|
| Registros originales  |          211.043 |
| Columnas originales   |               44 |
| Tamaño del archivo    | 29.902.775 bytes |
| Variables de texto    |               27 |
| Variables enteras     |               16 |
| Variables decimales   |                1 |
| Variable objetivo     |          `label` |
| Categoría del tráfico |           `type` |

La variable `label` identifica la clase de cada conexión: `0`
corresponde a tráfico normal y `1` a tráfico malicioso. La variable
`type` conserva la categoría específica del tráfico, por ejemplo,
normal, backdoor, ddos, injection o ransomware.

### Hallazgos del análisis exploratorio

- No se encontraron valores nulos reconocidos por Pandas.
- Se identificaron 4.384.861 celdas con el símbolo `-`, distribuidas en
  22 columnas. Este símbolo representa valores no especificados o no
  aplicables en distintas características.
- Se encontraron 20.569 registros duplicados adicionales, equivalentes
  al 9,75 % del conjunto original.
- La distribución inicial fue de 50.000 conexiones normales (23,69 %) y
  161.043 maliciosas (76,31 %).
- Se observaron diferencias importantes en las distribuciones de las
  variables numéricas y relaciones entre algunas características del
  tráfico.

El archivo original se conserva sin modificaciones en `data/raw/`.

### Fuentes del dataset

- [TON_IoT Network Dataset en
  Kaggle](https://www.kaggle.com/datasets/arnobbhowmik/ton-iot-network-dataset)
- [Proyecto TON_IoT - UNSW
  Canberra](https://research.unsw.edu.au/projects/toniot-datasets)

La procedencia, integridad y condiciones de uso del archivo se describen
en [`docs/DATASET.md`](docs/DATASET.md).

## Preprocesamiento

Se eliminaron los 20.569 registros duplicados y se conservaron **190.474
registros**.

Se seleccionaron 13 variables predictoras:

**Variables categóricas (5):**

- `proto`
- `service`
- `conn_state`
- `src_port_range`
- `dst_port`

**Variables numéricas (8):**

- `duration`
- `src_bytes`
- `dst_bytes`
- `missed_bytes`
- `src_pkts`
- `src_ip_bytes`
- `dst_pkts`
- `dst_ip_bytes`

La variable `service` reemplazó el símbolo `-` por la categoría
`no_identificado`. Los puertos se trataron como categorías porque
identifican servicios de red y no representan cantidades. Los puertos de
origen se agruparon en rangos del sistema, de usuario y dinámicos o
privados.

Los datos se separaron en **80 % para entrenamiento y 20 % para
prueba**, mediante una separación estratificada por grupos. Esto
permitió mantener la proporción de clases y evitar que combinaciones
idénticas de características quedaran repartidas entre ambos conjuntos.

| Conjunto      | Registros |
|---------------|----------:|
| Entrenamiento |   152.384 |
| Prueba        |    38.090 |
| Total         |   190.474 |

La proporción de clases se mantuvo en ambos conjuntos: 77,93 % de
conexiones maliciosas y 22,07 % normales.

Para preparar las variables se aplicaron estas transformaciones:

- **One-Hot Encoding:** convierte las categorías en columnas con valores
  0 y 1.
- **Agrupación de categorías poco frecuentes:** evita crear demasiadas
  columnas para valores que aparecen muy pocas veces.
- **Transformación logarítmica (`log1p`):** reduce las diferencias entre
  valores numéricos pequeños y grandes.
- **Escalado robusto (`RobustScaler`):** ajusta las variables utilizando
  la mediana y el rango intercuartílico, reduciendo la influencia de
  valores extremos.

Después de las transformaciones se obtuvieron **106 características**.
Los datos se guardaron como matrices dispersas, un formato que evita
almacenar innecesariamente los valores iguales a cero.

## Modelos implementados y resultados

### 1. Aprendizaje supervisado: regresión logística

Se entrenaron dos versiones de regresión logística para clasificar las
conexiones como normales o maliciosas:

- **Modelo convencional:** utiliza los pesos habituales durante el
  entrenamiento.
- **Modelo balanceado:** utiliza `class_weight="balanced"` para dar
  mayor importancia a la clase minoritaria.

Ambos modelos se entrenaron con un máximo de 1.000 iteraciones y
`random_state=42`.

#### Comparación de métricas

| Métrica      | Convencional | Balanceado |
|--------------|-------------:|-----------:|
| Exactitud    |      97,61 % |    98,11 % |
| Precisión    |      98,20 % |    99,77 % |
| Sensibilidad |      98,74 % |    97,80 % |
| F1-score     |      98,47 % |    98,78 % |
| ROC-AUC      |      99,45 % |    99,44 % |

La exactitud indica la proporción total de predicciones correctas. La
precisión muestra qué proporción de las conexiones señaladas como
maliciosas realmente lo eran. La sensibilidad indica qué proporción de
las conexiones maliciosas logró detectar el modelo. F1-score combina
precisión y sensibilidad, mientras que ROC-AUC mide la capacidad de
distinguir entre las dos clases.

#### Matrices de confusión

**Modelo convencional**

| Clasificación real | Predicho normal | Predicho malicioso |
|--------------------|----------------:|-------------------:|
| Normal             |           7.869 |                537 |
| Malicioso          |             373 |             29.311 |

**Modelo balanceado**

| Clasificación real | Predicho normal | Predicho malicioso |
|--------------------|----------------:|-------------------:|
| Normal             |           8.339 |                 67 |
| Malicioso          |             652 |             29.032 |

El modelo convencional detectó más conexiones maliciosas y dejó pasar
menos amenazas. El modelo balanceado redujo las falsas alarmas de 537 a
67, pero dejó pasar más conexiones maliciosas. La elección depende de si
se prioriza detectar más amenazas o reducir las alertas incorrectas.

### 2. Aprendizaje no supervisado: K-Means

K-Means agrupó las conexiones según la similitud de sus características,
sin utilizar las etiquetas de clasificación durante el entrenamiento.

Se compararon distintas cantidades de grupos y se seleccionaron **2
grupos**. El coeficiente de silueta (*Silhouette Score*), que mide qué
tan bien separados están los grupos, fue de **0,809** en la evaluación
del conjunto de entrenamiento.

#### Distribución de los grupos

| Grupo     | Entrenamiento |     Prueba |
|-----------|--------------:|-----------:|
| Grupo 0   |       142.329 |     35.620 |
| Grupo 1   |        10.055 |      2.470 |
| **Total** |   **152.384** | **38.090** |

Para identificar posibles anomalías se calculó la distancia de cada
conexión al centro de su grupo. Se consideraron posibles anomalías los
registros cuya distancia superó el percentil 95 de las distancias de
entrenamiento de su grupo.

#### Posibles anomalías en los datos de prueba

| Indicador               | Resultado |
|-------------------------|----------:|
| Conexiones analizadas   |    38.090 |
| Posibles anomalías      |     1.897 |
| Porcentaje identificado |    4,98 % |

| Grupo   | Posibles anomalías |
|---------|-------------------:|
| Grupo 0 |              1.772 |
| Grupo 1 |                125 |

Al comparar las 1.897 posibles anomalías con sus etiquetas originales,
se encontró que 1.586 eran maliciosas y 311 normales.

Una conexión alejada de su grupo no es necesariamente maliciosa. Por
eso, estos registros se interpretan como comportamientos inusuales que
merecen un análisis adicional, no como ataques confirmados.

### 3. Aprendizaje por refuerzo: Monte Carlo

Se construyó un entorno simulado en el que un agente observa el estado
de una conexión, elige una acción y recibe una recompensa o penalización
según la clasificación real de esa conexión.

Los cuatro estados se formaron combinando el grupo asignado por K-Means
con la distancia de la conexión al centro de ese grupo:

- Grupo 0 - Habitual.
- Grupo 0 - Alejado.
- Grupo 1 - Habitual.
- Grupo 1 - Alejado.

Las acciones disponibles fueron permitir, monitorear y bloquear.

#### Recompensas definidas

| Clasificación real | Permitir | Monitorear | Bloquear |
|--------------------|---------:|-----------:|---------:|
| Normal             |       +5 |         +1 |      -10 |
| Malicioso          |      -10 |         +2 |       +5 |

Estos valores representan las prioridades de seguridad establecidas para
la simulación, no costos económicos reales.

#### Parámetros y entrenamiento

| Parámetro                   |     Valor |
|-----------------------------|----------:|
| Estados                     |         4 |
| Acciones                    |         3 |
| Episodios                   |    10.000 |
| Conexiones por episodio     |       100 |
| Conexiones procesadas       | 1.000.000 |
| Factor de descuento         |       0,9 |
| Probabilidad de exploración |      40 % |

El factor de descuento determina cuánto peso se da a las recompensas
futuras. La exploración es la probabilidad de probar una acción
aleatoria en lugar de elegir la mejor conocida.

Durante el entrenamiento se obtuvo una recompensa promedio de 69,62
puntos por episodio y de 73,20 puntos en los últimos 100 episodios.

#### Estrategia aprendida

| Estado             | Acción aprendida |
|--------------------|------------------|
| Grupo 0 - Habitual | Monitorear       |
| Grupo 0 - Alejado  | Bloquear         |
| Grupo 1 - Habitual | Bloquear         |
| Grupo 1 - Alejado  | Monitorear       |

Las cuatro decisiones coincidieron con las acciones de mayor recompensa
inmediata esperada, calculadas a partir de la distribución de clases del
conjunto de entrenamiento. Esta comprobación permite revisar la
coherencia de la estrategia, pero no representa una métrica de
clasificación.

#### Evaluación con datos de prueba

| Indicador                        |   Resultado |
|----------------------------------|------------:|
| Conexiones evaluadas             |      38.090 |
| Recompensa total                 |      71.963 |
| Recompensa promedio por conexión | 1,89 puntos |

| Acción     | Cantidad | Porcentaje |
|------------|---------:|-----------:|
| Permitir   |        0 |        0 % |
| Monitorear |   33.973 |    89,19 % |
| Bloquear   |    4.117 |    10,81 % |

De las conexiones bloqueadas, 3.534 eran maliciosas y 583 normales. El
agente no utilizó la acción permitir porque, con las recompensas
definidas y los estados observados, monitorear o bloquear ofrecieron
mejores resultados.

La simulación no ejecuta acciones sobre una red real. Las decisiones
dependen de los estados y recompensas definidos para el ejercicio
académico.

## Comparación general

Los tres enfoques resuelven tareas diferentes y sus indicadores no deben
interpretarse como si midieran lo mismo.

| Enfoque             | Resultado principal                                       | Función dentro del proyecto                                  |
|---------------------|-----------------------------------------------------------|--------------------------------------------------------------|
| Regresión logística | F1-score de 98,47 % (convencional) y 98,78 % (balanceado) | Clasificar conexiones normales y maliciosas                  |
| K-Means             | 2 grupos y Silhouette Score de 0,809                      | Agrupar conexiones e identificar posibles anomalías          |
| Monte Carlo         | Recompensa promedio de 1,89 por conexión de prueba        | Aprender decisiones de respuesta ante los estados observados |

La regresión logística aporta una clasificación basada en ejemplos
etiquetados. K-Means descubre agrupaciones sin utilizar esas etiquetas
durante el entrenamiento. Monte Carlo aprende una estrategia de
respuesta dentro de un entorno simulado.

En conjunto, los enfoques permiten analizar el tráfico desde la
clasificación, la identificación de comportamientos inusuales y la toma
de decisiones.

## Limitaciones

- Los resultados dependen de las características, la calidad y la
  distribución del dataset TON_IoT utilizado.
- La presencia de valores representados por `-` requiere interpretar su
  significado según cada variable; no todos representan necesariamente
  un dato faltante.
- K-Means identifica conexiones alejadas de los grupos, pero no confirma
  por sí solo que sean maliciosas.
- La regresión logística presenta un equilibrio diferente entre
  detección de amenazas y falsas alarmas según la configuración
  utilizada.
- Monte Carlo depende de los estados, las acciones y los valores de
  recompensa definidos para la simulación.
- El agente de Monte Carlo no está conectado a una red real y no bloquea
  ni monitorea tráfico real.

## Estructura del repositorio

``` text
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
|-- models/
|   |-- logistic_regression_baseline.joblib
|   |-- logistic_regression_balanced.joblib
|   |-- kmeans_model.joblib
|   |-- kmeans_thresholds.joblib
|   |-- monte_carlo_agent.joblib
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

Los archivos `informe_final.pdf` y `presentacion.pdf` corresponden a los
entregables documentales que se incorporarán a `docs/` al finalizar su
elaboración.

## Tecnologías y herramientas

| Tecnología         | Uso                                  |
|--------------------|--------------------------------------|
| Python 3.14.8      | Lenguaje de programación             |
| NumPy 2.5.5        | Operaciones numéricas                |
| Pandas 3.1.2       | Manipulación y análisis de datos     |
| Scikit-learn 1.9.1 | Preprocesamiento, modelos y métricas |
| Matplotlib 3.11.2  | Gráficos                             |
| Seaborn 0.13.2     | Visualizaciones estadísticas         |
| SciPy 1.18.1       | Manejo de matrices dispersas         |
| Joblib 1.6.0       | Guardado y carga de modelos          |
| JupyterLab 4.6.6   | Entorno de trabajo con notebooks     |
| IPykernel 7.4.0    | Kernel de Python para Jupyter        |
| Git y GitHub       | Control de versiones y alojamiento   |

Las versiones de las dependencias se encuentran en `requirements.txt`.

## Preparación del entorno

Los siguientes comandos corresponden a Windows PowerShell.

### 1. Clonar el repositorio

``` powershell
git clone https://github.com/AlejandroV-alpha/repositorio-TI26-Vidal.git
cd repositorio-TI26-Vidal
git switch dev
```

### 2. Crear y activar el entorno virtual

``` powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 3. Instalar las dependencias

``` powershell
python -m pip install -r requirements.txt
```

### 4. Registrar el kernel de Jupyter

``` powershell
python -m ipykernel install --user --name ti26-ton-iot --display-name "Python (TI26 - TON_IoT)"
```

### 5. Iniciar JupyterLab

``` powershell
jupyter lab
```

Al abrir los notebooks, seleccionar el kernel `Python (TI26 - TON_IoT)`.

## Orden de ejecución de los notebooks

Los notebooks deben ejecutarse en el siguiente orden porque cada etapa
utiliza los datos o resultados de la anterior.

| Orden | Notebook                          | Contenido                                      |
|------:|-----------------------------------|------------------------------------------------|
|    01 | `01_EDA.ipynb`                    | Análisis exploratorio del conjunto de datos    |
|    02 | `02_preprocessing.ipynb`          | Limpieza, selección y preparación de variables |
|    03 | `03_supervised_model.ipynb`       | Regresión logística                            |
|    04 | `04_unsupervised_model.ipynb`     | K-Means                                        |
|    05 | `05_reinforcement_learning.ipynb` | Entorno simulado y Monte Carlo                 |
|    06 | `06_model_comparison.ipynb`       | Comparación e interpretación de resultados     |

El dataset original debe estar disponible en
`data/raw/train_test_network.csv`. Los archivos preparados y los modelos
guardados se generan durante la ejecución de los notebooks
correspondientes.

## Estado de los entregables

- [x] Análisis exploratorio de datos.
- [x] Preprocesamiento.
- [x] Modelo supervisado: regresión logística.
- [x] Modelo no supervisado: K-Means.
- [x] Aprendizaje por refuerzo: Monte Carlo.
- [x] Comparación de los tres enfoques.
- [ ] Informe final.
- [ ] Presentación.

## Referencias y atribución

- Arnob Bhowmik. [TON_IoT Network Dataset -
  Kaggle](https://www.kaggle.com/datasets/arnobbhowmik/ton-iot-network-dataset).
- UNSW Canberra. [TON_IoT
  Datasets](https://research.unsw.edu.au/projects/toniot-datasets).

El uso del conjunto de datos debe respetar las condiciones indicadas por
sus autores. La documentación de procedencia y el identificador SHA-256
del archivo se encuentran en `docs/DATASET.md`.

------------------------------------------------------------------------

Proyecto académico desarrollado por Alejandro Vidal.  
Universidad del Valle - LI22 - Proyecto ML + Exposición.
