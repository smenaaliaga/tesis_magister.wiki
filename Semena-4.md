# Plan de Trabajo

- ¿Cuáles son los artículos más relevantes que se centrará este trabajo?
- ¿Cuáles son los datos a usar para este trabajo? ¿En los artículos relevantes, qué datos utiliza?
- ¿A qué se refiero con predicción temprana? ¿Cuál es la idea de predicción temprana?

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