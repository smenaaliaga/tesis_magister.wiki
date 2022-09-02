Bitácora para desarrollo de tesis del magister en Estadística, 2 semestre 2022.

# Definición del problema e Hipótesis :

- Predicción temprana de la supervivencia de pacientes con sepsis.
- ¿Cuándo tiempo de supervivencia se estima para un paciente después del diagnostico inicial de sepsis?
- ¿Qué pacientes tiene más probabilidades de supervivencia después del diagnostico inicial de sepsis?
- El objetivo es construir un modelo predictivo de la supervivencia del paciente luego de ser diagnosticado inicialmente con sepsis.


# Titulo de investigación :

- Análisis de supervivencia para la detección temprana de pacientes que sobrepasan la estancia media 

# Principales papers

# Datos

En el articulo sobre la comprensión de la complejidad de la predicción de la mortalidad por sepsis de [Ying Wu et al., 2021](https://bmcmedinformdecismak.biomedcentral.com/articles/10.1186/s12911-021-01690-9), incorporan el subconjunto de datos de MIMIC-III al modelo si cumplen los criterios: (i) edad ≥ 16 ; ii) solo tiene un registro de ingreso hospitalario y un registro de ingreso en la UCI; (iii) los código ICD-9 de 99591 (sepsis), 99592 (sepsis grave) o 78552 (shock séptico).

# Definición de Predicción Temprana

Según el estudio basado en la predicción temprana de supervivencia de pacientes con sepsis de [Shih-Hong Chen et al., 2022](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8830554/), desarrollan sus modelos predictivos con datos de las primeras 24 y 28 horas tal como se utiliza con las puntuaciones APACHE II y SOFA, y obtienen las tasas de supervivencia para los 28, 60 y 90 días.

La investigación de [Ying Wu et al., 2021](https://bmcmedinformdecismak.biomedcentral.com/articles/10.1186/s12911-021-01690-9) utiliza los datos de laboratorios y signos vitales de los pacientes con sepsis dentro de las primeras 24 horas luego de su admisión a UCI.