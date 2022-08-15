# Trabajos esperados:

- Revisión de trabajos similares y buscar sus hipótesis, el problema especifico que abordan, y como abordan dicho problemáticas. 
- Conclusiones generales sobre la lectura.
- Proponer hipótesis y problema especifico en base a lecturas.

# Conclusiones generales

Los papers leídos en general son entre el 2020 y 2022.

Rankig enfermedades:

- Sepsis 1 2 3 4 5 6
Infecciones sanguíneas y tejido.
- Fallas cardíacas 1 2 3 4 5
- Enfermedad renal 1 2
- Cancer 1 2
- Cerebrovasculares 1

Las fallas cardiacas son, según los investigadores de los paper leídos, una de las principales causas de muertes a nivel mundial.

Por otro lado, la sepsis es una enfermedad mucho más compleja y su asociación clínica no es obvia, es por ello que al parecer se utiliza más métodos de Machine Learning para el pronostico de su aparición o muerte causada por sepsis.

En general los estudios relacionados con análisis de supervivencia con métodos estadísticos tradicionales se centran en buscar asociaciones entre variables clínicas y la muerte de pacientes por alguna morbilidad. Principalmente con uso de regresión Cox para para el análisis de factores significativos y comparación entre grupos.

Los análisis de supervivencia usando la base de Machine Learning se utilizan principalmente para ser comparados su rendimiento contra otros modelos, utilizando datos clínicos para aquello. En general

Los estudios que trabajan con la base MIMIC y análisis de supervivencia en general trabajan con subconjunto de pacientes con enfermedades relacionadas al corazón y utilizan métodos de supervivencia de estadística tradicional. Principalmente, según los textos son subconjuntos de datos pequeños y buscan principalmente una relación entre grupos o signos médicos asociados a la mortalidad de los pacientes.

## Propuesta de hipótesis

- Predicción temprana de la supervivencia de pacientes con fallas cardíacas o sepsis.
- Realizar una comparativa de los métodos de estadística y machine learning en técnicas de análisis de supervivencia.

# Hallazgos interesantes

- _Cohorte_ : Es un tipo de investigación observacional y analítica para comparar la frecuencia de aparición de un evento entre dos grupos, de los cuales uno esta expuesto a un factor que en otro no. Los individuos se seleccionan en función de la presencia o ausencia de la exposición del evento [(Wikipedia)](https://es.wikipedia.org/wiki/Estudio_de_cohorte). En epidemiología, el termino **cohorte** se utiliza para referirse a un conjunto de personas que comparten una exposición común y se estudian a través del tiempo.

- _Nomograma_ : Es un elemento visual y fácil de interpretar para evaluar la variables significativas dentro de un modelo. En la investigación medica se define como la convergencia de la investigación básica y clínica con el objetivo de transferir conocimientos sobre los beneficios y riesgo de las terapias y ayudar a la comunicación de los resultados estadísticos a una audiencia no especializada [(link paper)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6857916/). 

- APACHE III : (Acute Physiology, Age, Chronic Health Evaluation) Es una métrica clínica utilizada para predecir el riesgo de mortalidad hospitalaria en UCI, la métrica es propuesta por expertos de la salud a un paciente dentro de los primeros 25 horas de ingreso a UCI. [(link)](https://www.sciencedirect.com/science/article/abs/pii/S0012369216528049)

- Desarrollo de métricas interpretable en análisis de supervivencia basado en Machine Learning, con data censurada. [(link paper)](https://doi.org/10.1016/j.jbi.2021.103959)

- SODEN: Implementación (python) de un modelo de análisis de supervivencia usando Redes Neuronales y algoritmos de optimización escalable. [(link paper)](https://www.jmlr.org/papers/volume23/20-900/20-900.pdf) [(link github)](https://github.com/jiaqima/SODEN)

# Lecturas : 

## Relacionadas con MIMIC

### Métodos de Estadística Tradicional

- A novel nomogram to predict mortality in patients with stroke: a survival analysis based on the MIMIC-III clinical database. [link](https://link.springer.com/article/10.1186/s12911-022-01836-3)
- Survival analysis of coronary care unit patients from MIMIC IV database. [link](https://www.medrxiv.org/content/10.1101/2022.04.29.22274467v1)
- Estimated plasma volume status (ePVS) is a predictor for acute myocardial infarction in-hospital mortality: analysis based on MIMIC-III database. [link](https://bmccardiovascdisord.biomedcentral.com/articles/10.1186/s12872-021-02338-2)
- Association of Acidemia With Short-Term Mortality of Acute Myocardial Infarction: A Retrospective Study Base on MIMIC-III Database. [link](https://journals.sagepub.com/doi/full/10.1177/1076029620950837)
- Association between hematocrit and the 30-day mortality of patients with sepsis: A retrospective analysis based on the large-scale clinical database MIMIC-IV. [link](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0265758)
- Developing and verifying a multivariate model to predict the survival probability after coronary artery bypass grafting in patients with coronary atherosclerosis based on the MIMIC-III database. [link](https://doi.org/10.1016/j.hrtlng.2021.11.009)
- Survival Prediction in Patients with Hypertensive Chronic Kidney Disease in Intensive Care Unit: A Retrospective Analysis Based on the MIMIC-III Database [link](https://www.hindawi.com/journals/jir/2022/3377030/)
- Mechanical ventilation associated with worse survival in septic patients: a retrospective analysis of MIMIC-III [link](https://pdfs.semanticscholar.org/45f0/2fdceae7e4155081d0755a9b8b78270226b8.pdf)
- Serum albumin and the short-term mortality in individuals with chronic systolic heart failure in intensive care unit: an analysis of MIMIC. [link](https://assets.researchsquare.com/files/rs-1529514/v1/c24a4322-9e35-4815-acc0-70752be8b3bf.pdf?c=1649708420)
- A Novel Nomogram for Predicting Morbidity Risk in Patients with Secondary Malignant Neoplasm of Bone and Bone Marrow: An Analysis Based on the Large MIMIC-III Clinical Database. [link](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8957308/)

### Métodos de Machine Learning

- Prediction of prognosis in elderly patients with sepsis based on machine learning (random survival forest). [link](https://bmcemergmed.biomedcentral.com/articles/10.1186/s12873-022-00582-z)
- Predicting disease-specific survival of colorectal cancer patients using serum and tissue data : a comparison of statistical and machine learning techniques for survival analysis, imputation, and feature selection. [link](https://lutpub.lut.fi/handle/10024/163995)
- Clinical Applications of Machine Learning in the Survival Prediction and Classification of Sepsis：Coagulation and Heparin Usage Matter. [link](https://www.researchsquare.com/article/rs-1418301/v1)
- Development and validation of a deep learning model to predict the survival of patients in ICU. [link](https://academic.oup.com/jamia/advance-article-abstract/doi/10.1093/jamia/ocac098/6617753?login=false)
- Developing an Interpretable Machine Learning Model to Predict In-Hospital Mortality in Sepsis Patients: A Retrospective Study of MIMIC-IV. [link](https://www.researchsquare.com/article/rs-1282305/v1)
- Application of interpretable machine learning for early prediction of prognosis in acute kidney injury. [link](https://doi.org/10.1016/j.csbj.2022.06.003)

## Sin relación con MIMIC

### Métodos de Machine Learning

- Prediction of sepsis onset in hospital admissions using survival analysis. [link](https://link.springer.com/article/10.1007/s10877-022-00804-6)

# A novel nomogram to predict mortality in patients with stroke: a survival analysis based on the MIMIC-III clinical database.

Utilizan la base de datos MIMIC-III para analizar la enfermedad ictus, enfermedad caracterizada por una isquemia cerebral súbita, en otras palabras es una enfermedad cerebrovascular que afecta a los vasos sanguíneos que suministra sangre al cerebro, también se conoce como accidente cerebrovascular, embolia o trombosis. Esta enfermedad es la segunda causa de muerte en todo el mundo. 

El objetivo fue desarrollar y validar un modelo predictivo mediante la regresión Cox multivariable para predecir la mortalidad de pacientes de la UCI con accidentes cerebrovasculares. Los investigadores evaluaron el modelo mediante el Indice C, además de áreas bajo la curvas especificas para evaluar la efectividad del modelo.

En conclusión, según los autores, lograron predecir con precisión los accidentes cerebrovasculares, pudiendo contribuir en la toma de decisiones clínicas y al tratamiento para los pacientes.

# Survival analysis of coronary care unit patients from MIMIC IV database

De la base de datos MIMIC-IV, los investigadores obtuvieron datos de pacientes hospitalizados en unidades coronarias, incluyendo pacientes con diferentes morbilidades (síntomas de una enfermedad) y causas de hospitalización que pueden o no ser principalmente cardíacas. El objetivo fue estimar el tiempo de supervivencia y evaluar la asociación y el impacto diferentes factores en el tiempo de estancia de un paciente. 

Se realizó un análisis descriptivo con análisis Kaplan-Meier con pruebas Log-Rank para comparar grupos. Y se modeló una regresión Cox multivariable para las estimaciones, obteniendo medias de supervivencia e intervalos de confianza. 

# Estimated plasma volume status (ePVS) is a predictor for acute myocardial infarction in-hospital mortality: analysis based on MIMIC-III database

Los autores trabajan con el estado del volumen plasmático estimado (ePVS) para pronosticar una posible insuficiencia cardíaca. Por lo tanto, su objetivo fue determinar la asociación entre ePVS y la mortalidad hospitalaria en pacientes con infarto agudo de miocardio (IAM).

Los datos de pacientes con IAM se extraen de MIMIC-III, y se utilizó un modelo aditivo generalizo y un modelo de regresión logística para demostrar la asociación y la mortalidad hospitalaria. Se realizó un análisis Kaplan-Meier para agrupar la mortalidad entre diferentes grupos.

Se obtuvo que considerando los datos de signos vitales, datos de laboratorios y tratamientos, en altos niveles de ePVS se asocia con mayor mortalidad. ePVS tiene una discriminación aceptable para predecir mortalidad. Se obtuvo un AUC del 0.667 

# Association of Acidemia With Short-Term Mortality of Acute Myocardial Infarction: A Retrospective Study Base on MIMIC-III Database

Los autores también mencionan al Infarto Agudo de Microcardio (IAM) como una de las principales causas de muertes. El objetivo fue detectar una asociación de la acidemia con la mortalidad a corto plazo de los pacientes con IAM. Se seleccionar 972 pacientes con IAM desde la base MIMIC-III. Y se utilizó el análisis de supervivencia Kaplan-Meier para comparar la mortalidad entre grupos, y el modelo de riesgos proporcionales Cox para detectar factores relacionados con la mortalidad. Concluyeron que la acidemia grave se asocia a una mayor mortalidad a los 30 días y una mortalidad a los 90 del resto de pacientes con IAM.

# Association between hematocrit and the 30-day mortality of patients with sepsis: A retrospective analysis based on the large-scale clinical database MIMIC-IV

Los investigadores esperan encontrar una relación entrar una relación entre los hematocritos (HCT) y la mortalidad del paciente por sepsis. Utilizan los datos de MIMIC-IV, analizando información básica como género, edad, raza, tipos de primera admisión, indicadores de laboratorios, en pacientes con mortalidad a los 30 días. Utilizaron una regresión Cox para analizar la relación entre HCT y la mortalidad a los 30 días en pacientes con sepsis. Analizaron 2057 pacientes y se clasificaron los niveles de HCT en bajo, regular y alto. En conclusión, los niveles bajos de HCT es un factor de riesgo independiente para el aumento de la mortalidad a los 30 días en pacientes con sepsis por lo que puede utilizarse como un predictor significativos.

# Developing and verifying a multivariate model to predict the survival probability after coronary artery bypass grafting in patients with coronary atherosclerosis based on the MIMIC-III database

La aterosclerosis coronaria es una de las principales enfermedades cardiovasculares que afecta a la población mundial. El injerto de derivación de la arteria coronaria se utiliza para mejorar la probabilidad de supervivencia de los pacientes con aterosclerosis coronaria, sin embargo, luego de la intervención la probabilidad sigue estando poco clara.

Los investigadores utilizan la base MIMIC-III con uso de la regresión multivariante Cox para encontrar factores significativos en la supervivencia del paciente luego de la intervención, siendo la edad, estado civil, el índice de masa corporal, la creatina, el recuento de plaquetas, el ancho de distribución de glóbulos rojos, frecuencia cardíaca, tiempo de estancia en UCI y el índice de comorbilidad como factores significativos. El índice C fue utilizado para medir el desempeño del modelo.

# Survival Prediction in Patients with Hypertensive Chronic Kidney Disease in Intensive Care Unit: A Retrospective Analysis Based on the MIMIC-III Database

El objetivo de los investigadores fue predecir, sobre la base de las primeras mediciones (predicción temprana) de laboratorio, medicamentos e información demográfica, el riesgo de muerte con enfermedad renal crónica hipertensiva dentro de los 1 y 3 años posteriores al ingreso a UCI. Se utilizaron los datos MIMIC-III y se utilizó el análisis regresión univariada Cox y el análisis de regresión de Cox para identificar los factores predictivos de pronóstico de los pacientes con enfermedad renal crónica hipertensiva. Se conto con 1762 pacientes con dicha enfermedad y se identificaron algunos signos vitales como factores significativos del modelo. Se obtuvo un AUC de validación al primer año de predicción de 0.775 y al tercero de 0.769.

# Mechanical ventilation associated with worse survival in septic patients: a retrospective analysis of MIMIC-III

Los investigadores estudian la relación del uso de ventilación mecánica en la mortalidad hospitalaria en pacientes sépticos según los criterios de sepsis-3. A partir de la base MIMIC-III, se obtuvieron datos de pacientes con sepsis y que recibieron y no ventilación intensiva (n=5783). Concluyendo que los pacientes con sepsis que recibieron ventilación intensiva tuvieron un mayor ratio de mortalidad hospitalaria, además de una mayor prolongación de la estancia hospitalaria para pacientes sépticos. Para obtener las variables significativas en el aumento de la muerte y estancia hospitalaria se utilizó un análisis univariante con uso de Regresión Logística y análisis de Regresión Cox.

# Serum albumin and the short-term mortality in individuals with chronic systolic heart failure in intensive care unit: an analysis of MIMIC

Los investigadores buscan asociar los niveles reducidos de albúmina, comunes en la insuficiencia cardíaca crónica, en el riesgo de mortalidad de un paciente por insuficiencia cardíaca. El estudio se basa en MIMIC-III con 7.121 pacientes con insuficiencia cardíaca, y se evalua su mortaldiad a corto plazo y el papel de la albúmina en pacientes con insuficiencia.

Se utilizó un modelo aditivo generalizado para determinar la correlación no lineal entre la albúmina y la mortalidad en los días 14, 28 y 90 días en pacientes con insuficiencia cardíaca. Entre los métodos estadísticos utilizados, se usó Chi-Cuadrado, ANOVA y Kruskal-Wallis para determinar la diferencia significativa entre los grupos de muertes hospitalarias (14, 28 y 90 días). También se utilizó Modelos Aditivos Generalizados (GAM) para determinar la relación no lineal entre la albúmina y la mortalidad por todas las causas. Se utilizó la regresión Cox para determinar la relación entre el nivel de albúmina y la mortalidad por insuficiencia cardíaca entre los días 14, 28 y 90.

# Prediction of sepsis onset in hospital admissions using survival analysis

Los autores utilizan en análisis de supervivencia para predecir el inicio de la sepsis en pacientes de UCI, obtuvieron un AUC > 0,85 y se obtuvo un tiempo medio de > 20 hrs antes de inicio de la enfermedad. 

Si bien no se pudo acceder al paper en cuestión, según los datos de la página, se puede inducir que se utilizaron métodos de Deep Learning con modelos de Redes Neuronales Recurrentes y LSTM.

# A Novel Nomogram for Predicting Morbidity Risk in Patients with Secondary Malignant Neoplasm of Bone and Bone Marrow: An Analysis Based on the Large MIMIC-III Clinical Database

El hueso y la médula ósea son los terceros sitios más frecuentes de desarrollar metástasis y se asocia a bajos niveles de supervivencia. El estudio tiene como objetivo desarrollar un nomograma para predecir el riesgo de morbilidad de los pacientes con metástasis ósea y de médula ósea. Los datos se obtuvieron de MIMIC-III, se utilizó el método de regresión de Cox univariado y multivariado.

# Prediction of prognosis in elderly patients with sepsis based on machine learning (random survival forest).

Los pacientes ancianos con sepsis tienen muchas morbilidades, y su relación clínica no es obvia. Los investigadores pretenden utilizar las pruebas de laboratorio y las morbilidades de los pacientes ancianos con sepsis de la base MIMIC-IV para construir un modelo de Bosques Aleatorios de Supervivencia y el evaluar el valor predictivo del modelo.

Se construyó un modelo de pronóstico, con 6.503 registros, para predecir el riesgo de mortalidad a los 30 días a través ML, y se demostró ser superior a los sistemas tradicionales. También se clasificaron los factores de riesgo que afectan a los pacientes.

# Predicting disease-specific survival of colorectal cancer patients using serum and tissue data : a comparison of statistical and machine learning techniques for survival analysis, imputation, and feature selection

Al nivel mundial, el cáncer colorrectal es el tercer cáncer más común.  El estudio se trata de una tesis de magister (Ingeniería Industrial), la estudiante realiza un comparación de los modelos de supervivencia de estadística tradicional con Machine Learning para la predicción de supervivencia de pacientes con cáncer colorrectal utilizando datos de suero y tejido.

La autora trata los datos perdidos a través de tres métodos de imputación: eliminación por lista, imputación de la mediana e imputación kNN.

Se identificaron las variables significativas a través de tres técnicas de selección de variables.

El tamaño de muestra se aumentó artificialmente utilizando MICE.

El análisis de supervivencia se lleva a cabo utilizando los modelos de regresión Cox y Bosques Aleatorios de Supervivencia.

Se obtuvo que los modelos de Bosques Aleatorios fueron ligeramente superior a los modelos Cox, comparándolo a través de Índice-C.

# Clinical Applications of Machine Learning in the Survival Prediction and Classification of Sepsis：Coagulation and Heparin Usage Matter

La sepsis es un síndrome potencialmente mortal. Los métodos actuales de evaluación utilizados en la práctica clínica se caracterizan por una ineficacia inadecuada en la predicción de la mortalidad por sepsis. Por lo que se necesita urgente una rápida identificación de los pacientes con alto riesgo de mortalidad.

Se utilizan métodos de Deep Learning para determinar la gravedad de la sepsis, utilizando los datos de MIMIC-III y IV. Se utilizaron Redes Neuronales Convolucionales (CNN) y Ajuste Multivariante Cuadrática de Doble Coeficiente (DCQMFF) para predecir la tasa de supervivencia a los 28 días en base a 35 variables de sangre en pacientes con sepsis. Para los modelos CNN y DCQMFF se obtuvieron una precisión del 0.92 y 0.82, respectivamente.

# Development and validation of a deep learning model to predict the survival of patients in ICU

Los pacientes en la UCI tienen una alta tasa de mortalidad. Los modelos de Deep Learning poseen un buen rendimiento, pero han sido poco validados en análisis de supervivencia comparados con modelos tradicionales. Los investigadores esperan probar los métodos de Regresión Cox, Bosques Aleatorios de Supervivencia y Deep Learning. Se utilizó la base de datos MIMIC-III y otras bases.

Se recolectaron 40 variables y se incluyeron 83.943 pacientes de 3 bases de datos. El modelo de Deep Learning logró predecir con precisión el Índice C respecto a los otros modelos. A los 3 y 10 días indicaron un buen rendimiento. 

# Developing an Interpretable Machine Learning Model to Predict In-Hospital Mortality in Sepsis Patients: A Retrospective Study of MIMIC-IV

La estratificación del riesgo es importante para la toma de decisiones sobre el manejo de la sepsis, y en la actualidad las medidas de puntuación tradicionales satisfacen de manera integral este problema. Por lo tanto, los investigadores proponen un modelo de Machine Learning **interpretable** para predecir la mortalidad hospitalaria con pacientes con sepsis.

Se obtienen datos de MIMIC-III, las características clínicas del paciente se obtienen dentro de las primeras 24 horas en UCI, y los datos faltantes se imputan. Se utilizó un modelo Aumentado de Gradiente Extremo (XGBoost) y se comparó con una Regresión Logística.

Se obtuvo una mejor predicción que la RL y la puntuación SAPS-III, para predecir si un paciente tendría una muerte hospitalaria. Además se obtuvo una buena interpretabilidad.

Este estudio no utilidad Análisis de Supervivencia, es un predictor binario si muere o no el paciente dentro de su estancia hospitalaria. 

# Application of interpretable machine learning for early prediction of prognosis in acute kidney injury

El estudio tuvo como objetivo desarrollar un algoritmo de Machine Learning para la predicción temprana de la mortalidad de pacientes UCI con lesión renal aguda. Se utilizó los datos MIMIC-IV y se utilizaron 7 métodos de Machine Learning para su evaluación. Se compararon a partir del AUC.

El estudio considero solo muerte hospitalaria y no su tiempo de supervivencia.