# Plan de Trabajo

### ¿Cuáles son los artículos más relevantes que se centrará este trabajo?

- Prediction of prognosis in elderly patients with sepsis based on machine learning (random survival forest) [[link](https://bmcemergmed.biomedcentral.com/articles/10.1186/s12873-022-00582-z)] [[resumen]()]

- Association between hematocrit and the 30-day mortality of patients with sepsis: A retrospective analysis based on the large-scale clinical database MIMIC-IV [[link](https://pubmed.ncbi.nlm.nih.gov/35324947/)] [[resumen](https://github.com/smenaaliaga/tesis_magister/wiki/Semena-4#association-between-hematocrit-and-the-30-day-mortality-of-patients-with-sepsis-a-retrospective-analysis-based-on-the-large-scale-clinical-database-mimic-iv-link)]

### ¿Cuáles son los datos a usar para este trabajo? ¿En los artículos relevantes, qué datos utiliza?

- Edad
- Genero
- MICU
- MICU/SICU
- SICU
- Ventilación Mecánica

Comorbilidades: Describe la existencia de más de una enfermedad o condición dentro de su cuerpo al mismo tiempo. [[diagnoses_icd](https://mimic.mit.edu/docs/iv/modules/hosp/diagnoses_icd/)]
- Hiptertensión (%)
- COPD (%)
- Diabetes (%)
- Fallas respiratorias (%)
- CHF (%)

Signos Vitales [[labevents](https://mimic.mit.edu/docs/iv/modules/hosp/labevents/)] [[chartevents](https://mimic.mit.edu/docs/iv/modules/icu/chartevents/)]
- SBP (mmHg)
- DBP (mmHg)
- Heart rate (bmp)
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


Parámetro de Laboratorio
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
- CO total calculado2Paco2
- pH, PaO2
- Alanina aminotransferasa (ALT)
- Aspartato aminotransferasa (AST)
- Albúmina, fosfatasa alcalina (AP)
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
- Fotasio, sodio, gravedad específica, producción de orina.

Signos Vitales
- Frecuencia cardíaca media
- Presión arterial sistólica media
- Presión arterial diastólica media
- Presión arterial media
- Frecuencia respiratoria media
- Temperatura media 
- SpO media.



### ¿A qué se refiero con predicción temprana? ¿Cuál es la idea de predicción temprana?


- La mayoría de los estudios evaluaron el pronóstico en función de las puntuaciones SOFA en las primeras 24 horas después del ingreso en la UCI. [[fuente](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2646326/)]

- Otros estudios sugieren que los mejores resultados se SOFA se obtienen durantes las primeras 48 horas en la UCI. [[fuente](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7175770/)] [[fuente 2](https://pubmed.ncbi.nlm.nih.gov/35233357/)]

# Association between hematocrit and the 30-day mortality of patients with sepsis: A retrospective analysis based on the large-scale clinical database MIMIC-IV [link](https://pubmed.ncbi.nlm.nih.gov/35324947/)

Los investigadores esperan encontrar una relación entrar una relación entre los hematocritos (HCT) y la mortalidad del paciente por sepsis. Utilizan los datos de MIMIC-IV, analizando información básica como género, edad, raza, tipos de primera admisión, indicadores de laboratorios, en pacientes con mortalidad a los 30 días. Utilizaron una regresión Cox para analizar la relación entre HCT y la mortalidad a los 30 días en pacientes con sepsis. Analizaron 2057 pacientes y se clasificaron los niveles de HCT en bajo, regular y alto. En conclusión, los niveles bajos de HCT es un factor de riesgo independiente para el aumento de la mortalidad a los 30 días en pacientes con sepsis por lo que puede utilizarse como un predictor significativos. A través de la regresión Cox demostraron que los pacientes con nivel normal HCT, la mortalidad a 30 días aumento en un 58.9%.

## Introducción

La sepsis es un síndrome letal de anomalías fisiológicas, patológicas y bioquímicas inducidas por una infección, que es una de las principales preocupaciones mundiales de salud pública [1](https://doi.org/10.1001/jama.2016.0287). Aunque recientemente ha habido extensas investigaciones que demuestran el mecanismo y el tratamiento de la sepsis, la sepsis sigue siendo la principal causa de muerte en pacientes de cuidados intensivos en todo el mundo [2](https://doi.org/10.1001/jamanetworkopen.2021.15305). Si bien existen diferentes puntaciones para el diagnostico de la sepsis, aún faltan indicadores valiosos para una pronostico más adecuado de la sepsis [3](http://rs.yiigle.com/CN121430202009/1256594.htm). 

## Método

### Fuente de Datos

Toda la data utilizada fue obtenida de la base MIMIC-IV (v1.0), perteneciente a información hospitalaria de pacientes admitidos en la Higher Medical Center in Boston, Massachusetts, USA, desde 2008 al 2019. 

### Población de Estudio y Extracción de Datos

Se utilizó PgAdmin4 para correr SQL y extraer la data de la base de datos MIMIC-IV. Los pacientes son identificados por el **código ICD-9** y son extraídos por la base. De la base se extrajo variables como **edad, genero, tipo de admisión, comorbilidades, parametros de laboratorios, puntuación de gravedad, tiempo de entrada y salida del hospital, tiempo de entrada y salida de UCI y fecha de muerte.**

Los parámetros de laboratorio incluyen hematocritos, albúmina, lactato, bilirrubina, hemoglobina, distribución de glóbulos rojos, plaquetas, creatina sérica, potasio, etc. Todos los datos de laboratorios son extraídos de la data generada los primero 24 horas luego de que el paciente entra a la UCI (es decir, el valor línea base). 

### Población de Pacientes

Pacientes adultos (edad >= 18 años) admitidos a la UCI, quienes tenían su índice de hematocritos y ID antes luego de las 24 horas de admisión a UCI. Criterios de Sepsis: El estudio se centra en pacientes diagnosticados con sepsis en la base de datos y cumple con la definición sepsis-3.

### Análisis Estadístico

Utilizaron Stata 16. Las característica de los pacientes son divididos en tres grupos de HCT: nivel bajo, regular y alto. Se utilizó la mediana para representar variables continuas y categóricas representadas como números. Se utilizaron los test No Paramétricos Wilcoxon y Kruskal-Wallis para comparar las diferencias entre grupos de variables continuas. Para variables categóricas se utilizó el test Exacto de Fisher. Se utilizó la regresión Cox multivariable de riesgos proporcionales para determinar la independencia de los efectos de los tres grupos en la mortalidad a 30 días. Compararon los ratios de supervivencia utilizando el Test Log-Rank y se presentarlos los resultados con las curvas de Kaplan-Meier.

## Resultados 

Se obtuvieron un total de 2057 pacientes con sepsis en MIMIC-IV de aquellos pacientes con los resultados de niveles de hematocritos dentro de los 24 horas de admisión. El resumen de los datos se obtienen de la siguiente imagen.

![imgdata](https://i.ibb.co/BKkQXxZ/imagen-2022-08-25-000348314.png)

### Hematocritos y la predicción de sepsis

Se realizó un análisis de supervivencia para explorar el impacto del nivel de HCT en la mortalidad a los 30 días. Los pacientes con niveles bajos de HCT tienen peores tasas de supervivencia. La bilirrubina, distribución de glóbulos rojos, lactato, la CrS, PAS, el PADPMAP, la puntuación SAPSII, la hipertensión, la insuficiencia cardíaca y la ventilación mecánica son todos estadísticamente significantes (p<0.05). Se evaluó la muerte diaria a través de la regresión Cox para los diferentes grupos de HCT para la mortalidad de 30 días, aumenta el riesgo de mortalidad con niveles bajos de HCT.

### Kaplan-Meier

Se diagramó la curva de supervivencia de Kaplan-Meier de acuerdo a la categorías de HCT para la supervivencia de los pacientes con sepsis a los 30 días.

![kmdata](https://i.ibb.co/R3cNzYL/imagen-2022-08-25-001316084.png)

## Discusión

Recientemente, la sepsis sigue siendo la principal causa de muerte provocada por la infección en las UCI, a pesar de los avances considerables en la exploración de la sepsis, incluidos los antibióticos de amplio espectro, el tratamiento de apoyo e incluso la medicina y la monitorización de precisión [10](https://www.nature.com/articles/s41581-019-0199-3).

Es esencial poder predecir y evaluar tempranamente los factores pronósticos de la sepsis. La infección es una de las razones cruciales para la aparición y el desarrollo de la sepsis [13](https://link.springer.com/article/10.1007/s10753-019-01124-9).




# Early prediction of survival at different time intervals in sepsis patients: A visualized prediction model with nomogram and observation study [link](https://www.tcmjmed.com/preprintarticle.asp?id=315865)

La sepsis es una de las principales causas de muerte en todo el mundo.  Los sistemas de puntuación complicados requieren tiempo para tener datos para predecir la supervivencia a corto plazo.  Este estudio retrospectivo revisó los registros médicos de pacientes adultos ingresados en las unidades de cuidados intensivos quirúrgicos entre enero de 2009 y diciembre de 2011 en el Hospital Universitario Nacional de Taiwán. Para este estudio, se inscribieron 739 pacientes. Se registraron las variables demográficas y clínicas de los pacientes diagnosticados de sepsis. Se utilizó un modelo de riesgo proporcional de Cox para analizar los datos de supervivencia y determinar factores de riesgo significativos para desarrollar un modelo de predicción. Este modelo se utilizó para crear un nomograma para predecir la tasa de supervivencia de los pacientes con sepsis hasta los 3 meses.

## Análisis Estadístico, modelo de predicción y nomograma 

Los datos originales se expresaron como número y porcentaje (n [%]), media ± desviación estándar y mediana (rango intercuartílico) debido a las diferentes formas de datos continuos recopilados. Comparamos las variables demográficas y clínicas de los pacientes con sepsis utilizando la prueba t de Student, la prueba U de Mann-Whitney, la prueba de Chi cuadrado y la prueba exacta de Fisher. Se utilizó un modelo de riesgo proporcional de Cox para determinar los factores de riesgo de mortalidad. En comparación con diferentes modelos, nuestro modelo final mostró una capacidad predictiva superior, como lo indican el índice de concordancia de Harrell más alto (índice C) y el criterio de información de Akaike (AIC) más pequeño. Además, se utilizó el área de supervivencia bajo la curva de características operativas del receptor (ROC) para determinar la capacidad predictiva de nuestro modelo comparándola con las puntuaciones APACHE II y SOFA al inicio de la sepsis, 24h y 48h utilizando los índices. Finalmente, incorporamos nuestro modelo de predicción en un nomograma, y pudimos evaluar fácilmente la supervivencia de los pacientes con sepsis utilizando el nomograma.

## Característica de los pacientes 

El número de pacientes críticos ingresados en UCI quirúrgica fue de 16.439, de los cuales 950 pacientes cumplieron los criterios diagnósticos de sepsis. En 188 pacientes, el inicio de la sepsis no estaba disponible; por lo tanto, en este estudio se incluyeron 739 pacientes, se excluyeron 23 pacientes con SOFA <2 y se analizaron sus datos. El número de pacientes masculinos (68,2%) fue el doble que el de pacientes femeninos (31,8%), y la edad media fue de 64,8 años

## Análisis del modelo de supervivencia

Un análisis univariado reveló que la edad, los antecedentes de demencia, gcS, lactato, creatinina y plaquetas al inicio de la sepsis fueron los principales factores de riesgo, y establecimos el modelo de predicción utilizando estos factores. Empleamos el índice C y el AIC para evaluar cada modelo. Al inicio de la sepsis, nuestro modelo mostró una predicción más favorable que APACHE II y SOFA al inicio de la sepsis (índice C: 0,65 vs. 0,54 y 0,59). Las puntuaciones APACHE II y SOFA mostraron una predicción más favorable a las 48h que al inicio de la sepsis y a las 24h. Al inicio de la sepsis, nuestro modelo mostró una capacidad predictiva de la tasa de supervivencia más temprana y favorable que los indicadores individuales, como las puntuaciones APACHE II y SOFA (48 h), en el ROC, y se caracterizó el poder predictivo y la sensibilidad más favorables.

![nomograma](https://www.tcmjmed.com/articles/0/0/0/images/TzuChiMedJ_0_0_0_0_315865_f3.jpg)

## Discusión

Nuestros resultados indicaron que nuestro modelo mostró una previsibilidad más favorable que las puntuaciones APACHE II y SOFA. Las capacidades de predicción superiores de las puntuaciones APACHE II y SOFA se observaron a las 48 h, pero estuvieron cerca de la previsibilidad de nuestro modelo al inicio de la sepsis. Nuestro modelo predijo la supervivencia 48 h antes que las puntuaciones APACHE II y SOFA. Usando nuestro modelo, desarrollamos un nomograma para ayudar a los intensivistas a predecir la tasa de supervivencia a diferentes intervalos de hasta 3 meses.








# Prediction of prognosis in elderly patients with sepsis based on machine learning (random survival forest) [link](https://bmcemergmed.biomedcentral.com/articles/10.1186/s12873-022-00582-z)

Se utilizó los resultados de las pruebas de laboratorio y las comorbilidades de pacientes ancianos con sepsis de la base MIMIC IV para construir un modelo de bosque de supervivencia aleatoria (RSF) y evaluar el valor predictivo del modelo para estos pacientes a partir de Indice C.

## Introducción

A pesar de la creciente conciencia de la sepsis, los métodos de diagnóstico avanzados, los antibióticos de amplio espectro y los cuidados intensivos, la sepsis sigue siendo un importante problema de salud pública en todo el mundo [[1](https://doi.org/10.1001%2Fjama.2016.0288)]. Se estima que en todo el mundo, alrededor de 30 millones de pacientes se ven afectados por sepsis cada año, de los cuales alrededor de 5 millones de pacientes mueren [[2](https://bmcemergmed.biomedcentral.com/articles/10.1186/s12873-022-00582-z#ref-CR2)], lo que representa aproximadamente el 20% de las muertes mundiales [[3](https://bmcemergmed.biomedcentral.com/articles/10.1186/s12873-022-00582-z#ref-CR3)]. 

El modelo RSF no necesita asumir que la variable para la influencia de la función de riesgo es lineal, además de esto, también puede clasificar la importancia de las variables, para detectar variables con mayor importancia y reducir la dimensión de las variables [[14](https://bmcemergmed.biomedcentral.com/articles/10.1186/s12873-022-00582-z#ref-CR14), [15](https://bmcemergmed.biomedcentral.com/articles/10.1186/s12873-022-00582-z#ref-CR15)].

La evaluación secuencial de la insuficiencia orgánica (SOFA), la puntuación fisiológica aguda simplificada II (SAPSII) y la puntuación de fisiología aguda III (APSIII) [[19](https://bmcemergmed.biomedcentral.com/articles/10.1186/s12873-022-00582-z#ref-CR19), [20](https://bmcemergmed.biomedcentral.com/articles/10.1186/s12873-022-00582-z#ref-CR20)] contienen la evaluación de múltiples indicadores de laboratorio, que a menudo se utilizan para predecir el pronóstico de las enfermedades, pero aún tienen ciertas limitaciones.

Las investigaciones han demostrado que la identificación y evaluación tempranas de la sepsis son clave para mejorar la supervivencia en pacientes mayores con sepsis [[24](https://bmcemergmed.biomedcentral.com/articles/10.1186/s12873-022-00582-z#ref-CR24), [25](https://bmcemergmed.biomedcentral.com/articles/10.1186/s12873-022-00582-z#ref-CR25)].

## Método

Un total de 11.897 pacientes fueron diagnosticados con sepsis en la base de datos, incluidos 6.567 pacientes de 65 años o más. Los criterios de exclusión fueron los siguientes: pacientes que fallecieron a las 24 h de ingresar a la unidad de cuidados intensivos (UCI). Finalmente, se seleccionaron un total de 6.503 pacientes para el estudio.

Los resultados del primer examen de laboratorio después del ingreso en la UCI incluyeron datos sobre lo siguiente: glóbulos blancos (WBC), glóbulos rojos (RBC), hemoglobina, hematocrito, ancho de distribución de glóbulos rojos (RDW), hemoglobina corpuscular media (MCH), concentración media de hemoglobina corpuscular (MCHC), volumen corpuscular medio (MCV), recuento de plaquetas (PLT), tiempo de protrombina (PT), tiempo parcial de tromboplastina (PTT), INR PT, lactato, CO total calculado2Paco2, pH, PaO2, alanina aminotransferasa (ALT), aspartato aminotransferasa (AST), albúmina, fosfatasa alcalina (AP), bilirrubina total, nitrógeno ureico, creatinina, glucosa, brecha aniónica (AG), exceso de base, calcio total, cloruro, magnesio, bicarbonato, fosfato, potasio, sodio, gravedad específica, producción de orina. Los signos vitales incluyeron datos sobre lo siguiente: frecuencia cardíaca media, presión arterial sistólica media, presión arterial diastólica media, presión arterial media, frecuencia respiratoria media, temperatura media y SpO media.

### Análisis Estadístico

En este estudio, no se incluyeron indicadores con un grado faltante superior al 20%, y los datos faltantes restantes se completaron mediante imputación múltiple. Las variables categóricas se describieron por valores de frecuencia y porcentaje, y las diferencias entre cohortes se determinaron mediante la prueba de chi cuadrado o la prueba exacta de Fisher.

En este estudio, el análisis de datos se realizó utilizando el software R 4.0.3 y Python 3.7; los paquetes utilizados incluyen randomForestSRC, survival, survivalROC, matplotlib y scikit-learn.

## Resultados

La mediana de edad de la cohorte de entrenamiento fue de 77,00 (70,00, 83,00), y la mediana de edad de la cohorte de validación fue de 76,00 (70,00, 83,00). Los pacientes masculinos representaron el 49,9% en la cohorte de entrenamiento y el 49,4% en la cohorte de validación. La mediana de peso de los pacientes en la cohorte de entrenamiento fue de 75,00 (63,30, 89,88), y la de la cohorte de validación fue de 73,30 (61,90, 88,60). Entre las comorbilidades, la enfermedad renal representó la mayor proporción, que fue del 30,5% en la cohorte de entrenamiento y del 30,0% en la cohorte de validación.

![table](https://i.ibb.co/9s6BXfD/Captura-de-Pantalla-2022-08-28-a-la-s-19-16-01.png)

### Validación de Modelo

Los índices C de los cuatro modelos (SOFA, SAPSII, APSIII y RSF) en la cohorte de validación fueron los siguientes: 0,551, 0,654, 0,669 y 0,731, respectivamente. La curva de calibración describió la calibración del modelo RSF, es decir, la concordancia entre la probabilidad predicha y la supervivencia observada a 30 días.

![valid](https://media.springernature.com/full/springer-static/image/art%3A10.1186%2Fs12873-022-00582-z/MediaObjects/12873_2022_582_Fig3_HTML.png?as=webp)



# Prediction of sepsis onset in hospital admissions using survival analysis

La sepsis es una respuesta altamente letal del huésped inmunomediada desregulada a la infección. La sepsis representa una carga significativa para la atención médica en términos de resultados de pacientes y costos financieros, ya que representa más del 50% de las muertes hospitalarias [[1](https://link.springer.com/article/10.1007/s10877-022-00804-6#ref-CR1)] y el costo promedio para las organizaciones pagadoras, por hospitalización relacionada con la sepsis es de $ 18,0[2](https://link.springer.com/article/10.1007/s10877-022-00804-6#ref-CR2)3 cuando está presente al ingreso y $ 51,022 cuando se desarrolla en el hospital [[2](https://doi.org/10.1097%2FCCM.0000000000003342)].

La sepsis se definió oficialmente por primera vez en 1991 como la aparición de dos o más criterios de síndrome de respuesta inflamatoria sistémica (SIRS), además de una infección conocida o sospechada.

## Análisis estadístico

El análisis estadístico para este estudio fue como se describió anteriormente, excepto que el modelo de bosque de supervivencia aleatorio se omitió en favor de un modelo de supervivencia de aprendizaje profundo (DeepSurv) [[18](https://link.springer.com/article/10.1007/s10877-022-00804-6#ref-CR18)].








# Early Prediction of Sepsis in the ICU Using Machine Learning: A Systematic Review [link](https://www.frontiersin.org/articles/10.3389/fmed.2021.607952/full)

Los autores realizan una revisión de la literatura que se emplea en la detección de sepsis en pacientes en UCI con uso de Machine Learning desde Embase, Google Scholar, PubMed/Medline, Scopus y Web of Science. De los 974 artículos identificados, 22 y 21 cumplieron los criterios. 

La sepsis es una disfunción orgánica potencialmente mortal desencadenada por la respuesta desregulada del huésped a la infección [1](https://doi.org/10.1001/jama.2016.0287). Se asocia con una mortalidad y morbilidad alarmantemente altas, y sobrecarga masivamente los sistemas de atención médica en todo el mundo [2](https://pubmed.ncbi.nlm.nih.gov/31954465) [3](https://pubmed.ncbi.nlm.nih.gov/23361625) [4](https://doi.org/10.1001/jama.2014.2637). 

Además de los enfoques convencionales, el descubrimiento de biomarcadores basados en datos ha ganado impulso en las últimas décadas y promete superar los obstáculos existentes. El objetivo de este enfoque es extraer y explotar datos de salud con enfoques computacionales cuantitativos, como el aprendizaje automático. Una cantidad cada vez mayor de datos, incluidos datos de laboratorio, vitales, genéticos, moleculares, así como datos clínicos e historial de salud, está disponible en forma digital y en alta resolución para individuos en riesgo y para pacientes que sufren de sepsis [5](https://pubmed.ncbi.nlm.nih.gov/27219127).

Para sepsis-3, si se utiliza la ventana estándar de 72 horas para evaluar un aumento en la puntuación SOFA (puntuación de evaluación secuencial de insuficiencia orgánica), es decir, a partir de 48 h antes del tiempo de sospecha de infección hasta 24 h después, y si el inicio ocurre al final de esta ventana, entonces las mediciones que van 72 h en el pasado han influido en esta etiqueta.




# Machine Learning Models for Early Prediction of Sepsis onLarge Healthcare Datasets

La sepsis es un síndrome altamente letal con manifestaciones clínicas heterogéneas que pueden ser difíciles de identificar y tratar. 

Utilizan los datos de MIMIC-IV.

Comparan sus resultados con los sistemas de puntuación de Evaluación Secuencial de Fallos Orgánicos (SOFA) y Quick SOFA (qSOFA) de uso común en el momento del inicio de la sepsis.

La definición más reciente de sepsis define el síndrome como una “disfunción orgánica potencialmente mortal debido a una respuesta desregulada del huésped a la infección” [[1](https://pubmed.ncbi.nlm.nih.gov/26903335/)].

Se han definido diferentes y complejos sistemas de puntuación para la evaluación al lado de la cama, lo que permite la detección temprana del deterioro del paciente [2,19,20].  Actualmente se utilizan varios puntajes, como: Evaluación de fisiología aguda y salud crónica (APACHE II) [21], puntaje de fisiología aguda simplificado (SAPS II) [22], evaluación de falla orgánica secuencial (SOFA) [23] y SOFA rápido (qSOFA ) [2], que han sido validados para evaluar la gravedad de la enfermedad a partir de la combinación ponderada de medidas clínicas y de laboratorio.


# Evaluation of SOFA-based models for predicting mortality in the ICU: A systematic review

El desarrollo de la puntuación SOFA (Sepsis-related Organ Failure Assessment) fue un intento de describir objetiva y cuantitativamente el grado de disfunción orgánica a lo largo del tiempo y evaluar la morbilidad en pacientes sépticos en la unidad de cuidados intensivos (UCI) [[1](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2646326/#B1)]. Más tarde, cuando se dio cuenta de que podía aplicarse igualmente bien en pacientes no sépticos, se tomó el acrónimo 'SOFA' para referirse a Sequential Organ Failure Assessment [[2](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2646326/#B2)]. El esquema de puntuación SOFA asigna diariamente de 1 a 4 puntos a cada uno de los siguientes seis sistemas de órganos dependiendo del nivel de disfunción: respiratorio, circulatorio, renal, hematología, hepático y sistema nervioso central. Desde su introducción, la puntuación SOFA también se ha utilizado para predecir la mortalidad, aunque no se desarrolló para este propósito.

La mayoría de los estudios evaluaron el pronóstico en función de las puntuaciones SOFA en las primeras 24 horas después del ingreso en la UCI. 

Se informó de una discriminación de buena a excelente entre sobrevivientes y no sobrevivientes, que no difirió notablemente de la de los modelos tradicionales como APACHE II o SAPS II. Este rendimiento relativamente bueno de SOFA es notable, dado que SOFA se basa en menos parámetros fisiológicos y que no incluye información sobre el motivo de admisión o comorbilidad. 

Nos gustaría destacar que los modelos SAPS y APACHE se desarrollaron para predecir la mortalidad hospitalaria, por lo tanto, al comparar los modelos basados en SOFA con esta familia de modelos basados en el ingreso, es más apropiado utilizar la mortalidad hospitalaria en lugar de la mortalidad en la UCI como resultado.


