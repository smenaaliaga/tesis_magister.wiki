# Plan de Trabajo

- Revisión del estado del arte para encontrar hipótesis y otros hallazgos
- Librerías y aplicaciones

# Hallazgos

- mlr3proba: un paquete R para el aprendizaje automático en el análisis de supervivencia [link](https://academic.oup.com/bioinformatics/article/37/17/2789/6125361?login=false)
- SHAP (SHapley Additive exPlanations): Es un enfoque teórico para explicar los resultados de cualquier modelo de Machine Learning, utilizando los valores clásicos de Shapley de teoría de juegos. [link](https://shap.readthedocs.io/en/latest/index.html)
- Machine Learning in Healthcare Data Analysis: A Survey [link](https://www.iomcworld.org/articles/machine-learning-in-healthcare-data-analysis-a-survey-44184.html) Lectura para complementar la tesis!

# Propuestas de hipótesis

- Comparar modelos de supervivencia tradicionales como Regresión Cox con modelos de supervivencia de Machine Learning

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