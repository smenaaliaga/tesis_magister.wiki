Bitácora para desarrollo de tesis del magister en Estadística, 2 semestre 2022.

# Definición del problema e Hipótesis 

- Predicción temprana de la supervivencia de pacientes con sepsis.
- ¿Cuándo tiempo de supervivencia se estima para un paciente después del diagnostico inicial de sepsis?
- ¿Qué pacientes tiene más probabilidades de supervivencia después del diagnostico inicial de sepsis?
- El objetivo es construir un modelo predictivo de la supervivencia del paciente luego de ser diagnosticado inicialmente con sepsis.


# Propuestas para titulo de investigación

- Modelos para la predicción temprana de supervivencia en pacientes con sepsis 

# Principales papers

- Early prediction of survival at different time intervals in sepsis patients: A visualized prediction model with nomogram and observation study. [Shih-Hong Chen et al., 2022](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8830554/).
- Prediction of prognosis in elderly patients with sepsis based on machine learning (random survival forest). [Luming Zhang et al., 2022](https://bmcemergmed.biomedcentral.com/articles/10.1186/s12873-022-00582-z).
- Association between hematocrit and the 30-day mortality of patients with sepsis: A retrospective analysis based on the large-scale clinical database MIMIC-IV. [Mengdi Luo et al., 2022](https://pubmed.ncbi.nlm.nih.gov/35324947/).
- Machine Learning for Survival Analysis: A Survey. [Ping Wang et al., 2019](https://dl.acm.org/doi/abs/10.1145/3214306).

# Sepsis

Según las Definiciones del Tercer Consenso Internacional para Sepsis y Shock Séptico (2016) [[fuente](https://bmcmedinformdecismak.biomedcentral.com/articles/10.1186/s12911-021-01690-9#ref-CR1)]. La sepsis se define como la disfunción orgánica potencialmente mortal causada por una respuesta desregulada del huésped a la infección, de acuerdo con las definiciones de Sepsis-3 , y es una de las principales causas de muerte en las UCI en los EE. UU., y se ha convertido en una de las principales causas de muerte en las Unidades de Cuidados Intensivos (UCI). (Un grupo de trabajo con experiencia en sepsis, en ensayos clínicos y en epidemiología fue convocado por la Sociedad de Medicina de Cuidados Críticos y la Sociedad Europea de Medicina de Cuidados Intensivos. Las siguientes definiciones y criterios clínicos se han generado a través de reuniones, procesos de Delphi).

La sepsis es un síndrome letal de anomalías fisiológicas, patológicas y bioquímicas inducidas por una infección, que es una de las principales preocupaciones mundiales de salud pública [1](https://doi.org/10.1001/jama.2016.0287). 

La sepsis es una respuesta altamente letal del huésped inmunomediada desregulada a la infección. La sepsis representa una carga significativa para la atención médica en términos de resultados de pacientes y costos financieros, ya que representa más del 50% de las muertes hospitalarias [[1](https://link.springer.com/article/10.1007/s10877-022-00804-6#ref-CR1)] y el costo promedio para las organizaciones pagadoras, por hospitalización relacionada con la sepsis es de $ 18,0[2](https://link.springer.com/article/10.1007/s10877-022-00804-6#ref-CR2)3 cuando está presente al ingreso y $ 51,0[2](https://doi.org/10.1097%2FCCM.0000000000003342)2 cuando se desarrolla en el hospital [2].

La sepsis es una disfunción orgánica potencialmente mortal desencadenada por la respuesta desregulada del huésped a la infección [1](https://doi.org/10.1001/jama.2016.0287). Se asocia con una mortalidad y morbilidad alarmantemente altas, y sobrecarga masivamente los sistemas de atención médica en todo el mundo [2](https://pubmed.ncbi.nlm.nih.gov/31954465) [3](https://pubmed.ncbi.nlm.nih.gov/23361625) [4](https://doi.org/10.1001/jama.2014.2637).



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

La investigación de [Luming Zhang et al., 2022](https://bmcemergmed.biomedcentral.com/articles/10.1186/s12873-022-00582-z), se basa en construir un modelo de bosque de supervivencia aleatoria (RSF) para la predicción de mortalidad de pacientes ancianos con sepsis en UCI utilizando la base MIMIC-IV. El criterio de selección son pacientes de más de 65 años diagnosticados con sepsis, y se excluyen aquellos pacientes que fallecieron antes de las 24 horas de ingresar a UCI. Las variables seleccionadas son:

Información General
- Etnia
- Sexo
- Edad
- Peso
- Uso de ventilador
- Uso de vasopresores
- Uso de terapia de reemplazo renal continuo (CRRT)
- Primera unidad de atención (unidad)

La gravedad de la enfermedad se evaluó mediante SOFA, SAPS II y APS III. 

Se utilizó el índice de comorbilidad de Charlson. 

Primeros resultados de laboratorio
- Glóbulos Blancos (WBC)
- Glóbulos rojos (RBC)
- Hemoglobina
- Hematocrito
- Ancho de distribución de glóbulos rojos (RDW)
- Hemoglobina corpuscular media (MCH)
- Concentración media de hemoglobina corpuscular (MCHC)
- Volumen corpuscular medio (MCV)
- Recuento de plaquetas (PLT)
- Tiempo de protrombina (PT)
- Tiempo parcial de tromboplastina (PTT)
- INR PT
- Lactato
- CO2 total
- pH
- PaO2
- Alanina aminotransferasa (ALT)
- Aspartato aminotransferasa (AST)
- Albúmina
- Fosfatasa alcalina (AP)
- Bilirrubina total
- Nitrógeno ureico
- Creatinina
- Glucosa
- Brecha aniónica (AG)
- Exceso de base
- Calcio total
- Cloruro
- Magnesio
- Micarbonato
- Fosfato
- Fotasio
- Sodio
- Gravedad específica
- Producción de orina

Signos Vitales
- Frecuencia cardíaca media
- Presión arterial sistólica media
- Presión arterial diastólica media
- Presión arterial media
- Frecuencia respiratoria media
- Temperatura media
- SpO media

El estudio realizado por [Mengdi Luo et al., 2022](https://pubmed.ncbi.nlm.nih.gov/35324947/) para determinar la relación entre los hematocritos y la mortalidad por sepsis en base a análisis de supervivencia, utiliza los datos de MIMIC-IV de pacientes diagnosticados con sepsis (se identifican mediante códigos ICD-9), mayores de 18 años ingresados en UCI y que tenían el índice exacto de hematocritos dentro de las 24 horas posterior al ingreso a UCI. Las variables seleccionadas son:

Información básica
- Edad
- Genero
- MICU
- MICU/SICU
- SICU
- Ventilación Mecánica

Comorbilidades
- Hiptertensión (%)
- COPD (%)
- Diabetes (%)
- Fallas respiratorias (%)
- CHF (%)

Signos Vitales 
- SBP (mmHg)
- DBP (mmHg)
- Frecuencia Cardíaca (bmp)
- MAP (mmHg)

Parámetros de Laboratorio
- Albúmina (g/dl)
- Células Blancas (109/L)
- Hematocritos (%)
- Plaquetas (109/L)
- Bilirubina (mg/dL)
- Hemoglobinas (g/dL)
- RDW (%)
- Scr (mg/dl)
- Lactato (mmol/L)
- Sodio (mEq/L)
- Potasio (mEq/L)

# Definición de Predicción Temprana de Supervivencia en pacientes con Sepsis

La investigación de [Ying Wu et al., 2021](https://bmcmedinformdecismak.biomedcentral.com/articles/10.1186/s12911-021-01690-9) define, en términos generales, que existente dos enfoques para la predicción de la mortalidad por sepsis, podría clasificarse en: sistemas de puntuación y modelos de predicción basados en aprendizaje automático. Se han desarrollado varios sistemas de puntuación como: APACHE II [[19](https://bmcmedinformdecismak.biomedcentral.com/articles/10.1186/s12911-021-01690-9#ref-CR19)], SAPS II [[20](https://bmcmedinformdecismak.biomedcentral.com/articles/10.1186/s12911-021-01690-9#ref-CR20)], SOFA [[21](https://bmcmedinformdecismak.biomedcentral.com/articles/10.1186/s12911-021-01690-9#ref-CR21)] y MODS [[22](https://bmcmedinformdecismak.biomedcentral.com/articles/10.1186/s12911-021-01690-9#ref-CR22)] son los más utilizados. Para la predicción temprana basado en modelos de Machine Learning, los autores utilizan las mediciones fisiológicas y de laboratorio de las primeras 24 horas posteriores al ingreso del paciente a UCI.

Eevaluación secuencial de la insuficiencia orgánica (SOFA)
Puntuación fisiológica aguda simplificada II (SAPSII)

Según el estudio basado en la predicción temprana de supervivencia de pacientes con sepsis de [Shih-Hong Chen et al., 2022](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8830554/), desarrollan sus modelos predictivos con datos de las primeras 24 y 28 horas tal como se utiliza con las puntuaciones APACHE II y SOFA, y obtienen las tasas de supervivencia para los 28, 60 y 90 días.