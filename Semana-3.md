# Plan de Trabajo

- Revisión del estado del arte para encontrar hipótesis y otros hallazgos
- Librerías y aplicaciones

# Hallazgos

- mlr3proba: un paquete R para el aprendizaje automático en el análisis de supervivencia [link](https://academic.oup.com/bioinformatics/article/37/17/2789/6125361?login=false)
- SHAP (SHapley Additive exPlanations): Es un enfoque teórico para explicar los resultados de cualquier modelo de Machine Learning, utilizando los valores clásicos de Shapley de teoría de juegos. [link](https://shap.readthedocs.io/en/latest/index.html)
- Machine Learning in Healthcare Data Analysis: A Survey [link](https://www.iomcworld.org/articles/machine-learning-in-healthcare-data-analysis-a-survey-44184.html) Lectura para complementar la tesis!
- **Autoencoder** : Es un tipo de Red Neuronal Artificial usado en el aprendizaje eficiente. La codificación se valida y refina intentando regenerar la entrada de la codificación. [link](https://en.wikipedia.org/wiki/Autoencoder); [aplicación interés](https://link.springer.com/article/10.1007/s10044-021-00958-0)

# Propuestas de hipótesis

- Comparar modelos de supervivencia tradicionales como Regresión Cox con modelos de supervivencia de Machine Learning
- ¿Cuándo tiempo de supervivencia se estima para un paciente después del diagnostico inicial de sepsis?
- ¿Qué pacientes tiene más probabilidades de supervivencia después del diagnostico inicial de sepsis?
- El objetivo es construir un modelo predictivo de la supervivencia del paciente luego  de ser diagnosticado inicialmente con sepsis.

# Lecturas

## Explainable machine learning can outperform Cox regression predictions and provide insights in breast cancer survival [link](https://www.nature.com/articles/s41598-021-86327-7)

El análisis de riesgos proporcionales de Cox (HPC) es el estándar para el análisis de supervivencia en oncología. Recientemente, se han adaptado varias técnicas de Machine Learning para esta tarea. Aun que han demostrado producir resultados al menos tan buenos como los métodos clásicos, a menudo se ignoran debido a su falta de transparencia y poca o ninguna explicabilidad, que son claves para su adopción en entornos clínicos.

Los investigadores utilizan datos del Registro de Cáncer de los Países Bajos de 36.658 pacientes de mama no metastásico para comparar el rendimiento de la HCP con las técnicas de ML (Random Survival Forests, Survival Support Vector Machines y Extreme Gradient Boosting [XGB]) en la predicción de la supervivencia utilizando el Indice-C.

Los autores demuestran que los modelos clásicos funcionan al menos tan "bien" que los de ML, HPC (Indice C ~ 0.63) y XGB (Indice C ~ 0.73).

El autor utilizó los valores **Shapley Additive Explanation** (SHAP) para explicar las predicciones de los modelos.

También concluyen que la diferencias de rendimiento se puede atribuir a la capacidad de XGB para modelar relaciones no lineales e interacciones complejas.

También concluyen que con SHAP es posible obtener conocimiento de los modelos de Machine Learning, lo que permite aumentar la confianza en su adopción.

## Integrating Statistical and Machine-Learning Approach for Meta-Analysis of Bisphenol A-Exposure Datasets Reveals Effects on Mouse Gene Expression within Pathways of Apoptosis and Cell Survival [link](https://www.mdpi.com/1422-0067/22/19/10785)

Los autores intentas encontrar un modelo predictivo basado en Machine Learning en neuro-oncología para predecir la supervivencia a corto plazo de pacientes con glioblastomas (tumor maligno primario del sistema nervioso central). Se utilizó un modelo de Bosques Aleatorios de Supervivencia (RSF), contando con 203 pacientes inscritos, se obtuvo un AUC de 0.769 y una precisión del 0.8, permitiendo la estratificación de pacientes en grupos de bajo y alto riesgo. El modelo obtuvo un Indice-C de 0.61.

Los autores utilizaron técnicas de reducción de características tal como Machine Learning, Indice de Gini, Filtros Rápidos basados en Correlaciones (FCBF) y Ganancias de Informarción (InfoGain). De ello se seleccionaron las 10 principales características, luego se clasificaron los pacientes en supervivencia corta y larga a través de modelos RL, NB, kNN, RF, SVM y perceptrón.

Una segunda estrategia fue utilizar Bosques Aleatorios de Supervivencia (RSF), metodo que adapta los bosques aleatorios a datos censurados por la derecha y análisis de supervivencia. RSF no se basa en suposiciones restrictivas como Regresión Cox y maneja efectos no lineales en interacciones de alta dimensionalidad. El resultado es la supervivencia (tiempo hasta que ocurre el evento), RSF produce una función de riesgo acumulativo (CHF) de cada árbol y se promedia. La mortalidad predicha es la media estimada por el modelo RSF para cada sujeto, y se utiliza para calcular el riesgo de mortalidad estimado de cada paciente.

Se utilizó las pruebas de rangos para comparar las curvas de supervivencia de Kaplan-Meier entre pacientes de grupos de alto y bajo riesgo.

Finalmente, se ajustó una Regresión Cox utilizando la puntuación de riesgo dicotómica (grupo alto y bajo riesgo) del modelo RSD como variable explicativa la edad del paciente y una combinación de ambas.

Se evaluó el modelo con el índice de concorancia.

Utilizaron el paquete en R randomForestRSC para Random Survival Forest [link](https://www.randomforestsrc.org)

## Machine Learning vs. Survival Analysis Models: a study on right censored heart failure data [link](https://www.tandfonline.com/doi/abs/10.1080/03610918.2022.2060510)

## Coronavirus disease 2019 (COVID-19): survival analysis using deep learning and Cox regression model [link](https://link.springer.com/article/10.1007/s10044-021-00958-0)

Los investigadores desarrollan dos sistemas llamados Cox_COVID_19 u Deep_Cox_COVID_19 basados en la regresión Cox para el análisis de supervivencia para COVID-19 y ayudar a los hospitales a pacientes con mejores posibilidades de supervivencia y predecir síntomas (características) más importantes que afectan la probabilidad de supervivencia.

Cox_COVID_19 se basa en la regresión de Cox y Deep_Cox_COVID_19 en una combinación de red neuronal profunda de autocodificadores y regresión Cox para mejorar la precisión de predicción.

Se demuestra que el uso de autocodificadores sobre los datos para reconstruir las características, antes de aplicar la regresión Cox, mejoras los resultados, al aumentar la concordancia, exactitud y precisión.

Los datos temporales hasta el evento enfrentan varios desafíos en la investigación, como la censura, las correlaciones de síntomas (características), alta dimensionalidad, dependencias temporales y la dificultad para adquirir suficientes datos de eventos en un periodo de tiempo razonables.

### Red Neuronal Profunda para Autocodificar

Autoencoder es una Red Neuronal Artificial No Supervisada, capaz de codificar datos de manera eficiente y luego modelar y reconstruir los datos a partir de la representación codificada, eliminando ruido de los datos que pueden afectar el rendimiento del modelo de predicción.

![Autoencoder](https://media.springernature.com/lw685/springer-static/image/art%3A10.1007%2Fs10044-021-00958-0/MediaObjects/10044_2021_958_Fig2_HTML.png?as=webp)

### Validación

Se utilizó el índice C (índice de Concorancia), cuando más cercanos a uno es mejor el modelo, cuando más cercano a uno, mejor será el modelo.

### Resultados

Para cada característica, se calcula el porcentaje de cada ocurrencia en el conjunto de datos, el valor p y su coeficiente, para evaluar la hipótesis nula de que el coeficiente es igual a cero (sin efecto).

Los investigadores utilizan una tabla donde separan las variables en **demográficas**, **síntomas comunes** del COVID-19 y **otros síntomas**.

Se puede observar de la figura que los pacientes 6 y 8 se pronostica una supervivencia cercana a 1 durante todo el periodo de estudio, sin embargo, el paciente 5 se observa una probabilidad de supervivencia que disminuye rápidamente hasta llegar a menos de 0.1 al día 65 aproximadamente.

![Curva de Supervivencia](https://media.springernature.com/lw685/springer-static/image/art%3A10.1007%2Fs10044-021-00958-0/MediaObjects/10044_2021_958_Fig5_HTML.png?as=webp)

## Deep Learning-Based Survival Analysis for High-Dimensional Survival Data [link](https://www.mdpi.com/2227-7390/9/11/1244)

Los investigadores desarrollaron un modelo redes neuronales para predecir supervivencia basado en Cox (DDNSurvmodel), construida a partir de Keras y TensorFlow. Se evaluó con conjunto de datos de datos grandes de alta dimensionalidad, y se comparó con tres modelos populares de supervivencia de Machine Learning (Bosques Aleatorios de Supervivencia, Cox Lasso y Ridge), para ello se utiliza el Indice-C.

## Comparison of survival prediction models for pancreatic cancer: Cox model versus machine learning models [link](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9299568/)

Los autores desarrollan el pronóstico del adenocarcinoma ductal de páncreas no metastásico con modelos Regresión Cox y modelos ML de Bosques Aleatorios de Supervivencia (RSF) y máquina de vectores de soporte (SVM) y evalúan los rendimientos de cada uno con el índice C y AUC de 1, 2 y 3 años. 

En estudios de cohortes prospectivos, el análisis de supervivencia ha sido útil para investigar los factores de pronósticos asociados con el tiempo de supervivencia y para predecir procesos de enfermedad.

Una ventaja de los métodos ML sobre los modelos clásicos de regresión Cox es su capacidad para modelar asociaciones complicadas entre el tiempo de supervivencia y los factores de riesgo, lo que conduce una mejor predicción.

Los resultados se presentan a continuación. Comparan los resultados obtenidos por la índice-C y el AUC de 1, 2 y 3 años.

![resultados2](https://i.ibb.co/L66FRHF/imagen-2022-08-19-202328709.png)

También toman en consideración 3 pacientes tipos (A, B y C) todas mujeres de 50 años, tienen un tumor pancreatico, y no han recibido quimioterapia. Sin embargo, cada paciente tiene diferencia en el tipo de tumor, dado ello, los autores han graficado la curva de supervivencia de Cox y RSF ára caso, obteniendo. 

![curvas_sup](https://i.ibb.co/S5fCBRs/Captura-de-Pantalla-2022-08-20-a-la-s-11-22-55.png)

### Conclusiones

En comparación al modelo Cox, el rendimiento de los modelos de Supervivencia ML no ha sido significantemente mejor. 

## Deep Cox Mixtures for Survival Regression [link](https://proceedings.mlr.press/v149/nagpal21a)

Los autores han desarrollado un nuevo enfoque sobre el análisis de regresión de supervivencia basado en mix de aprendizaje de modelos de regresión Cox. Proponiendo una aproximación a algoritmos de Maximización de Expectativas.

En este paper se utilizan datos clínicos para estimar el riesgo de un paciente a un evento T de interés, especificamente desarrolla la curva condicional de supervivencia $ P(T>t / X) $.

En este paper, se proponen las "Deep Cox Mixtures" para el análisis de supervivencia, cual generaliza los supuestos de riegos proporcionales a través de modelos mixtos.

El desarrollo esta implementado en **TensorFlow** y en su [github](https://github.com/chiragnagpal/deep_cox_mixtures).

## Deep learning for survival and competing risk modelling [link](https://www.tandfonline.com/doi/abs/10.1080/01605682.2020.1838960)

El articulo presenta una nueva técnica de ML para el análisis de supervivencia utilizando el modelado de riesgo de crédito. 

## Introduction to Survival Analysis in Practice [link](https://www.mdpi.com/2504-4990/1/3/58)

El modelado de datos temporales hasta la ocurrencia de un evento es un tema importante, existiendo un campo completa de estudio denominado análisis de supervivencia.

Estan las formulaciones de cada modelo estadístico tradicional y sus implementaciones en R.

## Early Prediction of Diabetes Complications from Electronic Health Records: A Multi-Task Survival Analysis Approach

La diabetes mellitus tipo 2 (DM2) es una enfermedad crónica que suele dar lugar a múltiples complicaciones. La predicción temprana de individuos en riesgo de complicaciones después de ser diagnosticados con DM2 tiene un valor clínico significativo. Proponen un nuevo método de análisis de supervivencia basado en datos.

La reciente abundancia de registros electrónicos (EHR, por sus siglas en inglés) ha brindado la oportunidad sin precedentes para aplicar análisis predictivo para la gestión de enfermedades.

Los autores desean contestar ¿Cuándo se desarrollará un paciente con complicaciones después del diagnostico inicial de DM2?