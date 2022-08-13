# Trabajos esperados:

- Revisión de trabajos similares y buscar sus hipótesis, el problema especifico que abordan, y como abordan dicho problemáticas. 
- Conclusiones generales sobre la lectura.
- Proponer hipótesis y problema especifico en base a lecturas.

# Conclusiones generales

Los estudios que trabajan con la base MIMIC y análisis de supervivencia en general trabajan con subconjunto de pacientes con enfermedades relacionadas al corazón y utilizan métodos de supervivencia de estadística tradicional. Principalmente, según los textos son subconjuntos de datos pequeños y buscan principalmente una relación entre grupos o signos médicos asociados a la mortalidad de los pacientes.

# Lecturas : 

- A novel nomogram to predict mortality in patients with stroke: a survival analysis based on the MIMIC-III clinical database. [link](https://link.springer.com/article/10.1186/s12911-022-01836-3)
- Survival analysis of coronary care unit patients from MIMIC IV database. [link](https://www.medrxiv.org/content/10.1101/2022.04.29.22274467v1)
- Estimated plasma volume status (ePVS) is a predictor for acute myocardial infarction in-hospital mortality: analysis based on MIMIC-III database. [link](https://bmccardiovascdisord.biomedcentral.com/articles/10.1186/s12872-021-02338-2)
- Association of Acidemia With Short-Term Mortality of Acute Myocardial Infarction: A Retrospective Study Base on MIMIC-III Database. [link](https://journals.sagepub.com/doi/full/10.1177/1076029620950837)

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