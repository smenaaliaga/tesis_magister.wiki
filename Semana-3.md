# Plan de Trabajo

- Revisión del estado del arte para encontrar hipótesis y otros hallazgos
- Librerías y aplicaciones

# Hallazgos

- mlr3proba: un paquete R para el aprendizaje automático en el análisis de supervivencia [link](https://academic.oup.com/bioinformatics/article/37/17/2789/6125361?login=false)
- SHAP (SHapley Additive exPlanations): Es un enfoque teórico para explicar los resultados de cualquier modelo de Machine Learning, utilizando los valores clásicos de Shapley de teoría de juegos. [link](https://shap.readthedocs.io/en/latest/index.html)

# Propuestas de hipótesis

- Comparar modelos de supervivencia tradicionales como Regresión Cox con modelos de supervivencia de Machine Learning

# Lecturas

## Explainable machine learning can outperform Cox regression predictions and provide insights in breast cancer survival [link](https://www.nature.com/articles/s41598-021-86327-7)

El análisis de riesgos proporcionales de Cox (HPC) es el estándar para el análisis de supervivencia en oncología. Recientemente, se han adaptado varias técnicas de Machine Learning para esta tarea. Aun que han demostrado producir resultados al menos tan buenos como los métodos clásicos, a menudo se ignoran debido a su falta de transparencia y poca o ninguna explicabilidad, que son claves para su adopción en entornos clínicos.

Los investigadores utilizan datos del Registro de Cáncer de los Países Bajos de 36.658 pacientes de mama no metastásico para comparar el rendimiento de la HCP con las técnicas de ML (Random Survival Forests, Survival Support Vector Machines y Extreme Gradient Boosting [XGB]) en la predicción de la supervivencia utilizando el Indice-C.

Los autores demuestran que los modelos clásicos funcionan al menos tan "bien" que los de ML, HPC (Indice C ~ 0.63) y XGB (Indice C ~ 0.73)..

El autor utilizó los valores Shapley Additive Explanation (SHAP) para explicar las predicciones de los modelos.

También concluyen que la diferencias de rendimiento se puede atribuir a la capacidad de XGB para modelar relaciones no lineales e interacciones complejas.

También concluyen que con SHAP es posible obtener conocimiento de los modelos de Machine Learning, lo que permite aumentar la confianza en su adopción.