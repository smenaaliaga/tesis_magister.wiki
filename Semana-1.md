# Plan de trabajo

 - Definición del Problema
 - Lectura de documentación de la base MIMIC IV [link](https://doi.org/10.13026/7vcr-e114)
 - Búsqueda de literatura para modelos de supervivencia
 - Lecturas :
	 - Machine Learning for Survival Analysis. Wang P, Li Y, Reddy C. [link](https://doi.org/10.48550/arXiv.1708.04649)
	 -  Comparison of machine learning methods for survival analysis of high-dimensional clinical data for dementia prediction. Spooner A. Chen E, Sowmya A et al. [link](https://www.nature.com/articles/s41598-020-77220-w)

## Lectura : Machine Learning for Survival Analysis

DOI: https://doi.org/10.48550/arXiv.1708.04649

Análisis de supervivencia es un subcampo de la estadística, el objetivo es analizar y modelar datos donde la salida es el tiempo hasta que ocurre un evento de interés.

Existen eventos "censurados" del cual no sabemos el tiempo de ocurrencia del evento. Métodos estadístico y Machine Learning se han adaptado para trabajar con data censurada.

Para aumentar la capacidada predictiva en los modelos de supervivencia, los investigadores de Machine Learning han desarrollado un conjunto de algoritmos sofisticados y efectivos que complementan o compiten con los métodos estadísticos tradicionales.

En este paper se discute la taxonomía sobre los métodos de análisis de supervivencia tanto en la estadística tradicional como en Machine Learning.

Existen tres tipos de censuras: (1) "censura a la derecha", donde el evento no logra ocurrir hasta el tiempo de medición del dato; (2) "censura a la izquierda", donde el sujeto existe antes de la medición del dato; (3) "intervalo censurado", donde el evento sabemos que ocurre en un intervalo.

El tiempo del evento de interés (T) se sabe que ocurre solo dentro del periodo de estudio, en otros casos solo tenemos la censura (C), por lo tanto, durante el tiempo se supervivencia, observamos la ocurrencia del evento o su censura.

Durante este articulo se asume que la "censura a la derecha" ocurre de manera aleatoria. 

Tanto de los métodos de Machine Learning como estadística tradicional se espera que posean capacidad predictiva con sus probabilidades asociadas.

Machine Learning posee la capacidad de trabajar con datos de alta dimensionalidad mientras que la estadística con baja dimensionalidad.

### Métodos Estadísticos Tradicionales

#### Modelos No Parametricos

En 1958 Kaplan y Meier desarrollan la curva Kaplan-Meier también conocida como el estimador Producto Límite, además es el más utilizado en la estimación de la función de supervivencia. Es un método conveniente cuando los sujetos están agrupados en intervalos de tiempo o se cuenta con un gran número de sujetos en estudio. Cabe destacar que, si el tiempo hasta que ocurre un evento de interés sigue una distribución dada, este método es menos eficiente.

#### Modelos Semi Parametricos

Es un modelo híbrido entre los enfoques Parametricos y No Parametricos. Los modelos Semi Parametricos son más consistentes bajo un rango más amplio de condiciones que los modelos parametricos, pero más bajo que los no parametricos. El Modelo Cox (David 1972) es el más utilizado, y tal como los métodos no parametricos, no requiere conocimiento de la distribución del tiempo hasta la ocurrencia del evento de interés, pero, se supone las variables influyen de manera exponencial al resultado. Los modelos Cox poseen variantes y extensiones como: Cox Regularizado, CoxBoost y Cox con Dependencia Temporal.

#### Modelos Parametricos

Los modelos de regresión paramétricos asumen que los tiempos de supervivencia o el logaritmo de los tiempos de supervivencia de cada sujeto sigue una distribución teórica. Estos modelos son más consistentes con la distribución teórica de supervivencia. Las distribuciones comúnmente utilizadas en los modelos de regresión censurados paramétricos son: normal, exponencial, Weibull, logística, log-logística y log-normal. Si sigue alguna de estas distribuciones se conoce como un modelo de regresión lineal. Con ello, se puede estimar los parametros utilizando el Métodos de Máxima Verosimilitud.

### Métodos Machine Learning

Los avances de Machine Learning poseen la ventaja de modelar relaciones no lineales y poseer muy buneas capacidades generales de predicción. En análisis de supervivencia, el mayor desafío es tratar apropiadamente la censura.

#### Arboles de Supervivencia

Los arboles de supervivencia son arboles de clasificación y regresión capaces de trabajar con datos censurados. El enfoque particular se basa en como dividir los nodos de decisión, siendo la principal diferencia entre un árbol de clasificación y supervivencia, en la elección del criterio de división del nodo. El criterio de división se agrupa en dos categorías: (1) minimizar la homogeneidad dentro de los nodos, o (2) maximizar la heterogeneidad entre nodos. El primer enfoque minimiza la función de pérdida utilizando el criterio de homogeneidad dentro del nodo. El segundo enfoque utiliza la prueba estadística log-rank para medidas de heterogeneidad entre nodos

#### Métodos Bayesianos

El teorema de Bayes es uno de los principios fundamentales de la teoría de probabilidad y estadística matemática. Proporciona un nexo entre la probabilidad a priori y a posteriori. Contamos con dos modelos, Naïve Bayes y redes Bayesianas, ambos proporcionan la probabilidad de un evento de interés como salida y se usan comúnmente para predicción clínica. Estos métodos poseen una excelente interpretabilidad y razonamiento de incertidumbre.

#### Redes Neuronales Artificiales

Las Redes Neuronales han sido ampliamente utilizado en el análisis de supervivencia. En la literatura se proponen tres métodos principales: (1) predecir el tiempo de supervivencia de un sujeto a partir de las entradas proporcionadas, (2) Extensión de los modelos Cox con Redes Neuronales y (3) tomar el estado de supervivencia de un sujeto y representar la probabilidad de supervivencia como resultado. Estos enfoques poseen una excelente capacidad para manejar la censura en los datos. 

#### Support Vector Machine

Se utiliza el método de Regresión Vectorial (SVR) con una función de coste con regularización. Sin embargo, este enfoque posee la desventaja que ignora los datos censurados en el modelo. Además, posee un coste computacional elevado para grandes conjuntos de datos. También se propone la Maquina de Vector de Relevancia (RVM) realizando estimaciones con uso de Bayes agregando la probabilidad.

### Enfoques de Machine Learning Avanzado

Entre estos métodos se consideran los Métodos de Ensamble, Aprendizaje Activo, Transferencia de Aprendizaje, Aprendizaje Multitarea.

#### Métodos de Ensamble

Este enfoque genera un comité de clasificadores y de predicción, tomando una ponderación entre los resultados de predicción entre todos los clasificadores. Entre los métodos: Arboles de Supervivencia de Ensamble, Bosques Aleatorios de Supervivencia Boosting.

#### Aprendizaje Activo

Se basa en datos que contienen observaciones censuradas, este métodos incorpora opiniones expertas.

### Métricas de Evaluación de Desempeño

#### C-Index

Una forma común de evaluar un modelo es considerar el riesgo relativo de que ocurra un evento para diferentes instancias en lugar de los tiempos de supervivencia absolutos para cada instancia, esta evaluación se obtiene calculando la probabilidad o indice de concordancia. Se pueden observar dos ocurrencias, occure el evento o el dato es censurado.

#### Brier Score

Nombrado por Glenn W. Brier (1950), desarrollado para predecir la inexactitud de los pronósticos meteorológicos. Su resultado se encuentre en un rango entre 0 y 1. Luego se amplió su uso para problemas con información censurada para evaluar modelos de predicción.

#### Error Absoluto Medio

Se define como un promedio de las diferencias entre los valores de tiempo pronosticado y los reales.

### Predicción Temprana

El enfoque de una Predicción Temprana es tener la capacidad de pronosticar ocurrencia de eventos nuevos basado en información temprana, en este caso un sujeto es monitorizado en un tiempo limitado para luego estimar su tiempo de supervivencia. Para este enfoque se han desarrollado los modelos Naive Bayes y Redes Bayesianas, estimando la probabilidad a posteriori de que ocurra un evento usando distribuciones Weibull, Log-Logística, Log-Normal. Este enfoque posee dos etepas: (1) estimar la función de probabilidad condicional en función de los datos hasta el punto inicial de estudio y (2) extrapolar la probabilidad anterior al evento futuro.

### Preprocesamiento de datos

#### Enfoque de datos censurados

La incompletitud de los datos generan dificultad para modelar los métodos de Machine Learning. Un dato censurado puede asemejarse a una muestra no etiquetada en clasificacion o a una respuesta desconocida en regresión. Sin embargo, una data censurada contiene información parcial de la respuesta verdadera. Existen dos métodos ingenuos de manejar la data censurada: (1) Borrar los sujetos que poseen data censurada, que funciona muy bien cuando se posee un conjunto de datos lo suficientemente grande y las censuras se distribuyen de manera aleatoria, sin embargo, es un método suboptimo, dado que ignora la información parcial del dato censurado. (2) Tratar a la censura como libre de evento, este método funciona bien para un conjunto con pocos datos censurado, pero sigue siendo suboptimo.

Se proponen dos enfoques más sofisticados:

(1) Agrupar los sujetos en tres categorias (i) se etiqueta como "evento" a los sujetos que si presentan el evento, (ii) se etiqueta como "sin evento" aquellos que sobrepasan un tiempo definidos y (iii) si el sujeto posee una censura antes del tiempo establecido se divide en dos y uno se etiqueta como con "evento" y el otro con "libre de evento". Todas estas instancias serán ponderadas por una probabilidad marginal de ocurrencia del evento estimada por el método KM.

(2) Para cada sujeto con censura se estima la probabilidad con KM.

#### Calibración

Se propone el uso de de un inverso regularizado para imputar datos censurados basado en la covarianza, esto captura las correlaciones entre instancias censuradas.

### Eventos complejos

Esto ocurre cuando se realiza un análisis de supervivencia cuando se tiene más de dos eventos de interés durante todo el periodo de análisis.


## MIMIC IV Documentación

DOI: [https://doi.org/10.13026/7vcr-e114](https://doi.org/10.13026/7vcr-e114)

MIMIC IV es una extensión de la exitosa base de datos Medical Information Mart for Intensive Care (MIMIC)-III, que proporciona datos de cuidados críticos para pacientes ingresados a la unidad de cuidados intensivos en el Centro Médico Beth Israel Deaconess (BIDMC).  Es una base desidentificada (anonimizada) según leyes de políticas de seguridad HIPPA (Health Insurance Portability and Accountability Act).

El proyecto MIMIC nace de la necesidad de disponibilizar datos confiables, a partir de sistemas de registro electrónicos, para la investigación sobre epidemiología y modelos predictivos. Los datos de MIMIC-IV se obtienen de dos sistemas de bases de datos dentro del hospital, el sistema EHR usado dentro de todo el hospital y un sistema de información clínica específico de la UCI. Su creación considero los pasos de adquisición, preparación y desidentifiación, antes de ser puesto a disposición de los investigadores.

MIMIC-IV se publicó por primera vez, es un versión 0.3, el 13 de agosto de 2020, se ha actualizado en 3 ocasiones, siendo la última versión 2.0 liberada el 12 de junio de 2022, ampliando los elementos disponibles.

### Descripción de los datos

MIMIC-IV se agrupa en dos módulos: (1) *hosp* y (2) *icu*, con el objetivo de resaltar su procedencia.

#### (1) *Hosp*

El módulo *hosp* contiene datos derivados del sistema EHR para todo el hospital. En el se registran principalmente datos en la estancia hospitalaria de cada paciente, la demografía de cada paciente, las hospitalizaciones y las transferencias intrahospitalarias. También incluye datos externos al hospital como pruebas de laboratorios, cultivos de microbiología, administración de medicamentos, entre otros. 

Dentro de este módulos estan presente tablas con datos de registros electrónicos dentro del hospital y también tablas descriptivas con el sufijo inicial "d_" seguido del nombre de la tabla cual detalla. A continuación se introduce al contenido de las tablas.

##### admissions

Proporciona información sobre el ingreso de un paciente en el hospital. Dado que cada estancia es única para un paciente, se le asigna un identificador único *hadm_id*, la tabla *admissions* se puede considerar una tabla descriptiva para cada paciente. La información incluye los tiempos de admisión y alta médica, información demográfica, entre otros.

*Consideración importante*, a veces se registran cuentas de donantes de órganos, sus registros de estancias suelen ser cortas, a veces negativas, y su *deathime* es con frecuencia el mismo que el tiempo de muerte del paciente.

##### patients

Tabla que contiene el datos demográficos como el genero y edad, y la fecha de muerte del paciente.

##### transfers

Ubicación física dentro del hospital de los pacientes durante su estadía.

##### diagnoses_icd y d_icd_diagnoses

Registro de todos los diagnósticos por cual es facturado un paciente dentro de su estadía por cual se facturó, utilizando las ontologías ICD-9 e ICD-10.  Se le asigna un número de prioridad *seq_num* al cada diagnostico, siendo la 1° la más importante.

##### emar y emar_detail

Tabla con el registro de la administración de medicamentos (*emar*) de cada pacientes e información complementaria con información de cada medicamento (*emar_detail*).

##### hpcsevents y d_hcpcs

Eventos ocurridos durante la estancia del hospital de un paciente con su código y detallados en una breve descripción de texto.

##### labevents

Resultado de todas las mediciones de laboratorio realizadas a un paciente. Estos incluyen mediciones de hematología, gases en sangre, paneles de química y pruebas menos comunes como ensayos genéticos.

##### microbiologyevents

Resultado de pruebas de microbiología, procedimientos necesarios para verificar el crecimiento infeccioso y para evaluar qué tratamientos con antibióticos son más efectivos.

##### pharmacy

Formulario, dosificación y otra información para los medicamentos recetados.

##### prescriptions

Tabla de medicamentos recetados al paciente, con su concentración dosis y vía de administración.

##### procedures_icd y d_icd_procedures

Procedimientos de rutina durante la estancia del paciente y su tabla descriptiva.

##### services

Tabla que descrive el servicio por el cual un paciente fue admitido al hospital.

#### (2) *ICU*

El modulo ICU contiene información recopilada por los sistemas utilizado en la Unidad de Cuidados Intensivos del hospital. Datos incluyen administración intravenosa, configuración de ventiladores y otros elementos gráficos.

##### chartevents

La tabla contiene todos los datos gráficos disponibles para un paciente, siendo este su historial clinico electronica. Los gráficos muestran sus signos vitales y cualquier información relevante: configuración de ventiladores, valores de laboratorio, estado mental, etc. Esta tabla puede contener información duplicada con *labevents* del modulo *Hosp*. 

##### Inputevents

Información documentada sobre infusiones y administraciones intermitentes.

##### outputevents

Información sobre los resultados del paciente, incluida la orina, el drenaje, etc.

#### procedureevents

Procedimientos documentados durante la estancia en la UCI (por ejemplo, ventilación), aunque no necesariamente realizados dentro de la UCI (por ejemplo, imágenes de rayos X).

##  A comparison of machine learning methods for survival analysis of high-dimensional clinical data for dementia prediction

Web : https://www.nature.com/articles/s41598-020-77220-w

Se propone un análisis de datos clínicos complejos, referente al estudio de la demencia, de alta dimensionalidad, censurado, heterogéneo y con data perdida, presentado un desafío de estudio.  Se propone un modelo de Machine Learning que pueda predecir el tiempo en que un paciente desarrolle demencia. El trabajo también compara el rendimiento y estabilidad de 10 algoritmos, combinado con 8 selección de características.

Los modelos de Machine Learning son capaces de predecir el tiempo hasta que un paciente desarrolla demencia pueden brindar resultados más precisos que los métodos estadísticos tradicionales con datos clínicos heterogéneos de alta dimensionalidad.

El análisis de supervivencia es parte de un enfoque estadístico que tiene como objetivo predecir el tiempo de ocurrencia de un evento. Una parte importante del análisis son los datos censurados, que es evento de interés no ocurre durante el periodo de estudio. El modelo Cox de riesgos proporcionales posee técnicas para el análisis de datos censurados, sin embargo, este modelo es diseñado para pequeños conjuntos de datos.

Los datos se definen como de alta dimensión cuando el número de características o variables excede el número de observaciones, por lo tanto, se vuelve inviable estimar los coeficientes y por ello, no es posible encontrar una solución única (1). Por lo tanto, una regla general en el análisis de supervivencia es que el número de eventos por variables sea menor a 10. Para cualquier conjunto de datos que no cumpla esta condición se considera de alta dimensión. Los riesgos de alta dimensionalidad incluyen el sobre ajuste del modelo y la alta varianza de estos.

Para comparar los modelos se utiliza un mapa de calor que muestra el valor medio de C-Index de cada modelo (usando Cross-Validation), comparando diferentes algoritmos y métodos de selección de variables. Los algoritmos se dividen en 3 principales grupos: Modelos Cox con penalización (Ridge, ElasticNet, Lasso), modelos de supervivencia boosted (CoxBoost, GLMBoost, XGBoost-Tree, XGBoost-Linear) y bosques aleatorios de supervivencia (RF-Survival y RF-MaxStat). También se incluye el modelo de riesgos proporcionales Cox como comparativa, pero no es un modelo de Machine Learning.

Los métodos de selección de variables son: Univariante, RF Var Imp, RF Min Depth, RF Max Stat, mRMR, SFS, SFFS.

<img width="702" alt="Captura de Pantalla 2022-08-09 a la(s) 00 12 03" src="https://user-images.githubusercontent.com/23635399/183562638-09c2e484-cb2b-4c83-bca7-49a7cf61f796.png">

En general se observa que no hay un modelo que sea particularmente mejor que el resto, con excepción de los modelos entrenados con el métodos de selección de variables mRMR o los algoritmos XGBoost-Tree con peor rendimiento.

Un algoritmo se considera inestable si un pequeño cambio en el conjunto de entrenamiento provoca un gran cambio en el rendimiento del algoritmo (2). Una medida de estabilidad es la desviación estándar de los resultados de la validación cruzada.

(1) James, G., Witten, D., Hastie, T. & Tibrishani, R. An Introduction to Statistical Learning. (2000)
(2) Kalousis, A., Prados, J. & Hilario, M. Stability of feature selection algorithms: A study on high-dimensional spaces.