# Proyecto 1 – Analítica de textos

## Descripción
Este proyecto hace parte del curso **ISIS-3301 – Inteligencia de Negocios**. El objetivo es construir un modelo de analítica de textos que permita clasificar opiniones ciudadanas en relación con los Objetivos de Desarrollo Sostenible (ODS) **1: Fin de la pobreza, 3: Salud y bienestar y 4: Educación de calidad**.

El modelo debe entrenarse, evaluarse y posteriormente integrarse en una aplicación para su uso en tiempo real por parte de entidades como el **UNFPA**.

## Integrantes
- **David Hernández**  
- **Guillermo Hernández**  
- **Santiago Reyes**

## Roles

**David Hernández – Líder de proyecto**

Tareas: Definió las fechas de reuniones, organizó los pre-entregables y distribuyó tareas de manera equitativa. Se encargó de consolidar la entrega final y subirla en la plataforma.

Horas dedicadas: ~3 horas.

Algoritmo trabajado: Implementación de K-Vecinos más Cercanos (KNN) con BOW, ajuste de hiperparámetros y validación de resultados.
Retos enfrentados: Ajustar KNN para lograr un balance entre precisión y recall; se resolvió con experimentación en la métrica de distancia y el número de vecinos.
Uso de ChatGPT: Apoyo para depuración de errores en scikit-learn y redacción de las interpretaciones finales.


**Guillermo Hernández – Líder de analítica** 

Tareas: Implementó y comparó los tres algoritmos (Naïve Bayes, KNN y Árbol de Decisión) con el esquema BOW. Encargado de los experimentos de métricas, matrices de confusión y la tabla comparativa.

Horas dedicadas: ~3 horas.

Algoritmo trabajado: Naïve Bayes (Multinomial) con BOW y extracción de palabras clave más relevantes.
Retos enfrentados: Resolver errores con stopwords y parámetros del vectorizador; se solucionó ajustando el uso de CountVectorizer y eliminando stopwords en español con NLTK.
Uso de ChatGPT: Apoyo en la interpretación de resultados, explicación de métricas y redacción de la comparación final de modelos.


**Santiago Reyes – Líder de negocio y datos**

Tareas: Limpieza y normalización de los textos, definición de la estrategia de stopwords, preparación de los conjuntos de entrenamiento y prueba. Redacción de las estrategias de aplicación de resultados a los ODS.

Horas dedicadas: ~3 horas.

Algoritmo trabajado: Árbol de Decisión, evaluando su rendimiento frente al desbalance de datos.
Retos enfrentados: Manejar el bajo recall en la clase ODS 1; se resolvió afinando parámetros como profundidad y min_samples_split.
Uso de ChatGPT: Apoyo en la redacción de las conclusiones estratégicas y la sección de negocio.

## Objetivo general
Vincular de forma automática las opiniones de la ciudadanía con los ODS 1, 3 y 4, con el fin de que los resultados puedan usarse para la toma de decisiones en políticas públicas.


## Entregables:

### - Modelo Canva
<img width="1077" height="636" alt="image" src="https://github.com/user-attachments/assets/735f5186-5904-4036-890e-a758fa766f17" />

### - Notebook de la solución creada
[Proyecto_1_BI.ipynb](https://github.com/user-attachments/files/22266078/Proyecto_1_BI.ipynb)

### - Archivo de Excel con la predicción
[Datos_de_prueba_etiquetados.xlsx](https://github.com/user-attachments/files/22266019/Datos_de_prueba_etiquetados.xlsx)

### - Video de de explicación del proyecto y resultados

https://youtu.be/rhdT-sxMZhE

## Resultados

En los resultados del proyecto probamos tres modelos distintos: Naïve Bayes, K-Vecinos más cercanos y Árbol de decisión. Los tres se entrenaron con los mismos datos y usando la representación Bag of Words. Al compararlos, vimos que Naïve Bayes fue el que tuvo el mejor desempeño, alcanzando un F1-macro de 0.965 y mostrando un rendimiento consistente en todas las clases.

El Árbol de decisión quedó en segundo lugar, con un F1-macro de 0.900, mientras que K-Vecinos fue el más débil, con un F1-macro de 0.809, ya que tuvo problemas para clasificar bien la clase ODS 1. También observamos palabras clave asociadas a cada ODS, por ejemplo, “escuela” y “aprendizaje” en educación, “hospital” y “paciente” en salud, y “ingresos” y “familias” en pobreza. Estos resultados muestran que el modelo elegido no solo clasifica bien, sino que además da pistas claras sobre qué términos son más relevantes en cada categoría.


