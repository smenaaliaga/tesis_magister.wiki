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