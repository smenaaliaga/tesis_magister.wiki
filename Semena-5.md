- ¿Cuál es el problema de predicción que permite resolver los modelos de supervivencia basado en ML?
- Revisar los códigos de implementación.

https://analyticsindiamag.com/quick-guide-to-survival-analysis-using-kaplan-meier-curve-with-python-code/

https://scikit-survival.readthedocs.io/en/stable/user_guide/00-introduction.html

https://allendowney.github.io/SurvivalAnalysisPython/02_kaplan_meier.html

# Definición de predicción temprana

## Artificial intelligence in sepsis early prediction and diagnosis using unstructured data in healthcare [[fuente](https://www.nature.com/articles/s41467-021-20910-4)]

Los investigadores desarrollan un algoritmo IA utilizando datos no estructurados de notas clínicas para predecir la muerte del paciente por sepsis antes de las 12 horas a 48 horas.

asado en directrices médicas internacionales[4](https://www.nature.com/articles/s41467-021-20910-4#ref-CR4), se recomienda que la reanimación temprana con líquidos comience dentro de las primeras 3 h para estabilizar la hipoperfusión tisular inducida por sepsis[4](https://www.nature.com/articles/s41467-021-20910-4#ref-CR4), y se recomienda que la administración de antimicrobianos intravenosos comience lo antes posible, específicamente dentro de 1 h de la sepsis[4,5,6](https://www.nature.com/articles/s41467-021-20910-4#ref-CR5). demás, la mortalidad por sepsis aumenta significativamente con cada hora de retraso en la administración de antimicrobianos.[5,6](https://www.nature.com/articles/s41467-021-20910-4#ref-CR5). Por lo tanto, la predicción temprana de la sepsis antes de su aparición en un paciente brinda a los médicos un tiempo de espera adicional para planificar y ejecutar los planes de tratamiento.

La mayoría de los métodos existentes para el diagnóstico de sepsis y la predicción temprana solo aprovechan los datos estructurados almacenados en el sistema de registros médicos electrónicos (EMR)[7,8,9](https://www.nature.com/articles/s41467-021-20910-4#ref-CR8). Sin embargo, la investigación ha demostrado que alrededor del 80% de los datos clínicos en los sistemas EMR consisten en datos no estructurados, es decir, datos almacenados sin un formato predeterminado o estandarizado.[10](https://www.nature.com/articles/s41467-021-20910-4#ref-CR10).

## Understanding the complexity of sepsis mortality prediction via rule discovery and analysis: a pilot study [[fuente](https://bmcmedinformdecismak.biomedcentral.com/articles/10.1186/s12911-021-01690-9)]

La sepsis, definida como la disfunción orgánica potencialmente mortal causada por una respuesta desregulada del huésped a la infección, se ha convertido en una de las principales causas de muerte en las Unidades de Cuidados Intensivos (UCI). La sepsis se define como la disfunción orgánica potencialmente mortal causada por una respuesta desregulada del huésped a la infección, de acuerdo con las definiciones de Sepsis-3 [[1](https://bmcmedinformdecismak.biomedcentral.com/articles/10.1186/s12911-021-01690-9#ref-CR1)], y es una de las principales causas de muerte en las UCI en los EE. UU.

La predicción temprana de la mortalidad hospitalaria para los pacientes con sepsis no solo es significativa para la toma de decisiones médicas, sino que, lo que es más importante, se relaciona con el bienestar de los pacientes.
La predicción temprana de estos resultados no solo se asocia con la mejora del bienestar de los pacientes, sino que también se relaciona con la evaluación de la calidad de la atención de los centros de salud, el desempeño de los profesionales de la salud y la efectividad de la toma de decisiones clínicas [[12](https://bmcmedinformdecismak.biomedcentral.com/articles/10.1186/s12911-021-01690-9#ref-CR12), [13](https://bmcmedinformdecismak.biomedcentral.com/articles/10.1186/s12911-021-01690-9#ref-CR13)].
En términos generales, la investigación existente sobre la predicción de la mortalidad por sepsis podría clasificarse en dos enfoques principales: sistemas de puntuación basados en regresión y modelos de predicción basados en aprendizaje automático. Se han desarrollado varios sistemas de puntuación para ayudar a evaluar la gravedad de la enfermedad, así como el riesgo de mortalidad de los pacientes en estado crítico, entre los cuales APACHE II [[19](https://bmcmedinformdecismak.biomedcentral.com/articles/10.1186/s12911-021-01690-9#ref-CR19)], SAPS II [[20](https://bmcmedinformdecismak.biomedcentral.com/articles/10.1186/s12911-021-01690-9#ref-CR20)], SOFA [[21](https://bmcmedinformdecismak.biomedcentral.com/articles/10.1186/s12911-021-01690-9#ref-CR21)] y MODS [[22](https://bmcmedinformdecismak.biomedcentral.com/articles/10.1186/s12911-021-01690-9#ref-CR22)] son los más utilizados.
Entre las puntuaciones mencionadas anteriormente, algunos son sistemas generales de pronóstico de riesgo destinados a evaluar el estado de salud general de los pacientes, como APACHE II y SAPS II, mientras que otros como SOFA, MODS y varios modelos de predicción recientemente desarrollados, por ejemplo, The New York Sepsis Severity Score [[23](https://bmcmedinformdecismak.biomedcentral.com/articles/10.1186/s12911-021-01690-9#ref-CR23)], se desarrollan específicamente para pacientes con sepsis o enfermedades relacionadas.
En general, la capacidad de los sistemas de puntuación general para predecir los resultados pronósticos de los pacientes con sepsis no siempre es confiable, consistente y suficientemente precisa en comparación con la de los sistemas específicos, lo que se ha reconocido en muchos estudios [[14](https://bmcmedinformdecismak.biomedcentral.com/articles/10.1186/s12911-021-01690-9#ref-CR14), [15](https://bmcmedinformdecismak.biomedcentral.com/articles/10.1186/s12911-021-01690-9#ref-CR15), [24](https://bmcmedinformdecismak.biomedcentral.com/articles/10.1186/s12911-021-01690-9#ref-CR24)].

### Datos

El conjunto de datos involucra a un subconjunto de pacientes MIMIC-III que son diagnosticados con sepsis, sepsis grave o shock séptico basado en el código ICD-9 [[40](https://bmcmedinformdecismak.biomedcentral.com/articles/10.1186/s12911-021-01690-9#ref-CR40)] sugerido en [[1](https://bmcmedinformdecismak.biomedcentral.com/articles/10.1186/s12911-021-01690-9#ref-CR1)]. Los criterios de inclusión de pacientes de nuestra cohorte son: (i) edad ≥ [1](https://bmcmedinformdecismak.biomedcentral.com/articles/10.1186/s12911-021-01690-9#Tab1)6 ; ii) solo tiene un registro de ingreso hospitalario y un registro de ingreso en la UCI; (iii) con el código ICD-9 de 99591 para la sepsis, 99592 para la sepsis grave o 78552 para el shock séptico. Recopilamos manualmente los datos en observaciones de 2021 (pacientes) con 19 predictores, 14 de los cuales son mediciones fisiológicas o resultados de pruebas de laboratorio que se muestran en la Tabla 1.

![image](https://user-images.githubusercontent.com/23635399/188038748-3f9341c1-161c-47f1-94e9-d9bd48b19bc5.png)

** Se utilizan los valores dentro de las 24 horas posteriores al ingreso en la UCI para ajustar el modelo predictivo **

### Análisis de Supervivencia

Como cada regla en el conjunto de reglas descubiertas por RuleFit diferencia dos grupos de población (el grupo de mayor riesgo y el grupo de menor riesgo), podemos usar el análisis de supervivencia de Kaplan-Meier (KM) y la prueba de rango logarítmico [[47](https://bmcmedinformdecismak.biomedcentral.com/articles/10.1186/s12911-021-01690-9#ref-CR47)] para evaluar el poder discriminativo de cada regla para distinguir el grupo de mayor riesgo del grupo de menor riesgo. En el área médica, el análisis de supervivencia de KM se utiliza a menudo para estimar la función de supervivencia de ciertos pacientes y reflejar su fracción de supervivencia a lo largo del tiempo. La prueba de rango logarítmico se utiliza para comparar las distribuciones de supervivencia de dos muestras y probar si la diferencia de las dos muestras es significativa.


## An intelligent warning model for early prediction of cardiac arrest in sepsis patients [[fuente](https://www.sciencedirect.com/science/article/abs/pii/S0169260718317401?casa_token=4lxqFhyVbjkAAAAA:NOAEzHBQFu2xkAajax0hxckVi5PbKBH012psqVNzoJcuM3jJPxfFdLrAo1LnqPOUh4LvX4ZzLEM)]

Un modelo de alerta inteligente para la predicción temprana de paro cardíaco en pacientes con sepsis.

El paro cardíaco asociado a la sepsis es un problema común con la baja tasa de supervivencia.

El objetivo fue utilizar el aprendizaje automático para proponer un modelo de predicción de paro cardíaco para pacientes adultos con sepsis. Se requiere predecir la detención varias horas antes de la incidencia con alta eficiencia.

Los datos clínicos de 30 h de cada paciente con sepsis se extrajeron de la base de datos Mimic III.



## Early prediction of survival at different time intervals in sepsis patients: A visualized prediction model with nomogram and observation study [[fuente](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8830554/)]

Predicción temprana de la supervivencia a diferentes intervalos de tiempo en pacientes con sepsis: un modelo de predicción visualizado con nomograma y estudio de observación.

e registraron las variables demográficas y clínicas de los pacientes diagnosticados de sepsis. Se utilizó un modelo de riesgo proporcional de Cox para analizar los datos de supervivencia y determinar factores de riesgo significativos para desarrollar un modelo de predicción. Este modelo se utilizó para crear un nomograma para predecir la tasa de supervivencia de los pacientes con sepsis hasta los 3 meses.
Las tasas de supervivencia observadas a 28, 60 y 90 días fueron de 71,43%, 52,53% y 46,88%, respectivamente. Los principales factores de riesgo para la predicción de la supervivencia fueron la edad; antecedentes de demencia; Puntuación de la Escala de Coma de Glasgow; y los niveles de lactato, creatinina y plaquetas.

### Estadísticas

Los datos originales se expresaron como número y porcentaje (n [%]), media ± desviación estándar y mediana (rango intercuartílico) debido a las diferentes formas de datos continuos recopilados. Comparamos las variables demográficas y clínicas de los pacientes con sepsis utilizando la prueba t de Student, la prueba U de Mann-Whitney, la prueba de Chi cuadrado y la prueba exacta de Fisher. Se utilizó un modelo de riesgo proporcional de Cox para determinar los factores de riesgo de mortalidad.

Sobre la base de los factores de riesgo al inicio, se intentó establecer un modelo de predicción parsimoniosa. Con el objetivo de desarrollar una aplicación fácil y rápida del modelo, intentamos limitar el número de factores de riesgo a <7 para establecer el modelo.
Se utilizó el área de supervivencia bajo la curva de características operativas del receptor (ROC) para determinar la capacidad predictiva de nuestro modelo comparándola con las puntuaciones APACHE II y SOFA al inicio de la sepsis, 24ésimo h, y 48ésimo h utilizando los índices.
Se incorporó al modelo de predicción en un nomograma, y pudimos evaluar fácilmente la supervivencia de los pacientes con sepsis utilizando el nomograma.

### Análisis del modelo de supervivencia

Los puntajes APACHE II y SOFA mostraron una predicción más favorable en el 48ésimo h que al inicio de la sepsis y 24ésimo h.
Al inicio de la sepsis, nuestro modelo mostró una capacidad predictiva de la tasa de supervivencia más temprana y más favorable que los indicadores individuales, como las puntuaciones APACHE II y SOFA (48 h), en el ROC, y se caracterizó el poder predictivo y la sensibilidad más favorables.

![image](https://user-images.githubusercontent.com/23635399/188039210-941e4186-7ad9-4cc2-bf43-eb7c471bd5ef.png)

Nuestros resultados indicaron que nuestro modelo mostró una previsibilidad más favorable que las puntuaciones APACHE II y SOFA. Las capacidades de predicción superiores de las puntuaciones APACHE II y SOFA se observaron a las 48 h, pero estuvieron cerca de la previsibilidad de nuestro modelo al inicio de la sepsis. Nuestro modelo predijo la supervivencia 48 h antes que las puntuaciones APACHE II y SOFA. Usando nuestro modelo, desarrollamos un nomograma para ayudar a los intensivistas a predecir la tasa de supervivencia a diferentes intervalos de hasta 3 meses.

![image](https://user-images.githubusercontent.com/23635399/188039232-7b052f9b-4f4d-4f43-91d6-61a30913d434.png)
