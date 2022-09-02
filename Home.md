Bitácora para desarrollo de tesis del magister en Estadística, 2 semestre 2022.

# Definición del problema e Hipótesis :

- Predicción temprana de la supervivencia de pacientes con sepsis.
- ¿Cuándo tiempo de supervivencia se estima para un paciente después del diagnostico inicial de sepsis?
- ¿Qué pacientes tiene más probabilidades de supervivencia después del diagnostico inicial de sepsis?
- El objetivo es construir un modelo predictivo de la supervivencia del paciente luego de ser diagnosticado inicialmente con sepsis.


# Titulo de investigación :

- Análisis de supervivencia para la detección temprana de pacientes que sobrepasan la estancia media 

# Principales papers

- Early prediction of survival at different time intervals in sepsis patients: A visualized prediction model with nomogram and observation study. [Shih-Hong Chen et al., 2022](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8830554/).
- Prediction of prognosis in elderly patients with sepsis based on machine learning (random survival forest). [Luming Zhang et al., 2022](https://bmcemergmed.biomedcentral.com/articles/10.1186/s12873-022-00582-z).


# Datos

En el articulo sobre la comprensión de la complejidad de la predicción de la mortalidad por sepsis de [Ying Wu et al., 2021](https://bmcmedinformdecismak.biomedcentral.com/articles/10.1186/s12911-021-01690-9), incorporan el subconjunto de datos de MIMIC-III al modelo si cumplen los criterios: (i) edad ≥ 16 ; ii) solo tiene un registro de ingreso hospitalario y un registro de ingreso en la UCI; (iii) los código ICD-9 de 99591 (sepsis), 99592 (sepsis grave) o 78552 (shock séptico). Las mediciones utilizados por los autores son:

Demografía
- Edad
- Genero
- Etnia 

Mediciones
- Escala de Coma de Glasgow
- Temperatura
- Media de la presión Arterial
- pH Arterial
- Frecuencia Cardiaca
- Frecuencia Respiratoria 
- Sodio
- Potasio
- Creatina 
- Hematocritos
- Cantidad de Células Blancas 
- Albúmina
- Bilirrubina
- Plaquetas 



# Definición de Predicción Temprana de Supervivencia en pacientes con Sepsis

La investigación de [Ying Wu et al., 2021](https://bmcmedinformdecismak.biomedcentral.com/articles/10.1186/s12911-021-01690-9) define, en términos generales, que existente dos enfoques para la predicción de la mortalidad por sepsis, podría clasificarse en: sistemas de puntuación y modelos de predicción basados en aprendizaje automático. Se han desarrollado varios sistemas de puntuación como: APACHE II [[19](https://bmcmedinformdecismak.biomedcentral.com/articles/10.1186/s12911-021-01690-9#ref-CR19)], SAPS II [[20](https://bmcmedinformdecismak.biomedcentral.com/articles/10.1186/s12911-021-01690-9#ref-CR20)], SOFA [[21](https://bmcmedinformdecismak.biomedcentral.com/articles/10.1186/s12911-021-01690-9#ref-CR21)] y MODS [[22](https://bmcmedinformdecismak.biomedcentral.com/articles/10.1186/s12911-021-01690-9#ref-CR22)] son los más utilizados. Para la predicción temprana basado en modelos de Machine Learning, los autores utilizan las mediciones fisiológicas y de laboratorio de las primeras 24 horas posteriores al ingreso del paciente a UCI.

Según el estudio basado en la predicción temprana de supervivencia de pacientes con sepsis de [Shih-Hong Chen et al., 2022](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8830554/), desarrollan sus modelos predictivos con datos de las primeras 24 y 28 horas tal como se utiliza con las puntuaciones APACHE II y SOFA, y obtienen las tasas de supervivencia para los 28, 60 y 90 días.