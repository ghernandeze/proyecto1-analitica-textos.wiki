# Proyecto 1 – Analítica de textos

## Descripción - Etapa 1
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

El Árbol de decisión quedó en segundo lugar, con un F1-macro de 0.900, mientras que K-Vecinos tuvo un F1-macro mas objetivo de 0.809. También observamos palabras clave asociadas a cada ODS, por ejemplo, “escuela” y “aprendizaje” en educación, “hospital” y “paciente” en salud, y “ingresos” y “familias” en pobreza. Estos resultados muestran que el modelo elegido no solo clasifica bien, sino que además da pistas claras sobre qué términos son más relevantes en cada categoría.



## Descripción – Etapa 2

En la **Etapa 2** del proyecto se buscó ir más allá del entrenamiento del modelo inicial, enfocándonos en la **automatización del proceso de analítica de textos** y la **implementación de una aplicación web interactiva**.  
El objetivo principal fue crear una API funcional que permitiera **clasificar textos en tiempo real** según los Objetivos de Desarrollo Sostenible (ODS 1, 3 y 4), y ofrecer además un mecanismo de **reentrenamiento automático** para mejorar el modelo con nuevos datos ingresados por los usuarios.

El proyecto se implementó en **Python** usando **FastAPI** como framework principal, y el modelo seleccionado fue **KNN (K-Vecinos más Cercanos)** con representación **Bag of Words (BOW)**. La app cuenta con dos roles de usuario:
- **Usuario general**, que puede ingresar textos y ver su clasificación ODS.  
- **Usuario experto**, que puede añadir ejemplos nuevos y reentrenar el modelo.



---

## Roles y distribución de tareas

### **David Hernández – Líder de proyecto e ingeniero de software**
Tareas: Coordinó el cronograma del equipo, las reuniones semanales y el seguimiento de entregas. Implementó la parte del backend en **FastAPI**, configuró los endpoints `/predict` y `/retrain`, y lideró las pruebas locales en el servidor Uvicorn.  
Horas dedicadas: ~4 horas.  
Retos enfrentados: Manejo de errores durante el reentrenamiento (conflictos de puerto y errores de stratify). Se solucionó agregando validaciones y control de excepciones en el código.  
Algoritmo trabajado: KNN con Bag of Words.  
Uso de ChatGPT: Para estructurar el flujo del servidor, mejorar la legibilidad del código y documentar la API.  

---

### ** Santiago Reyes – Ingeniero de datos**
Tareas: Encargado del proceso de aumentación de datos sintéticos con OpenAI, balanceo de clases y reentrenamiento del modelo con los nuevos datos. Implementó la lógica de guardado y carga del modelo (`joblib`), y la persistencia del histórico (`train_history.parquet`).  
Horas dedicadas: ~4 horas.  
Retos enfrentados: Manejar errores de versiones entre `scikit-learn` y `joblib` que causaban modelos no entrenados. Se solucionó reentrenando el pipeline y asegurando compatibilidad de versiones.  
Uso de ChatGPT: Apoyo para la depuración de errores y explicación de advertencias técnicas durante la evaluación del modelo.  

---

### **Guillermo Hernández – Ingeniero de software (frontend y resultados)**
Tareas: Desarrolló la interfaz web (`static/index.html`) conectada a la API, implementó los formularios de predicción y reentrenamiento, y probó la comunicación con los endpoints usando JavaScript. También fue el encargado de grabar el video explicativo y documentar los resultados de las celdas del notebook.  
Horas dedicadas: ~3 horas.  
Retos enfrentados: Validar que las peticiones JSON desde el frontend fueran interpretadas correctamente por FastAPI y resolver los errores de CORS.  
Uso de ChatGPT: Asistencia para depurar el código HTML y verificar la estructura de las peticiones JSON.  

---

## Distribución de puntos (100 en total)
| Integrante | Rol principal | Puntos (%) | Justificación |
|-------------|----------------|-------------|----------------|
| **David Hernández** | Líder de proyecto y backend | 34 | Coordinó la ejecución general, desarrolló el backend y supervisó las pruebas. |
| **Santiago reyes** | Ingeniero de datos | 33 | Realizó el reentrenamiento, aumentación de datos y evaluación de desempeño. |
| **Guillermo Hernández** | Frontend y resultados | 33 | Desarrolló la interfaz web y documentacion del notebook. |

**Total:** 100 puntos

---

## Reuniones del equipo
- **Reunión de lanzamiento:** definición de roles, planificación de entregas y estructura del notebook.  
- **Reuniones de seguimiento:** dos encuentros virtuales para revisar avances, resolver errores del pipeline y coordinar la integración del backend.  
- **Reunión final:** validación de la API funcional, revisión del video y consolidación de la entrega final.

---

## Objetivo general
Automatizar el flujo de analítica de textos permitiendo clasificar opiniones ciudadanas en tiempo real según los ODS 1, 3 y 4, mediante una aplicación web con reentrenamiento integrado y almacenamiento de resultados.

---

## Entregables

### - Notebook de la solución completa (Etapa 2)
[Proyecto_1_BI.ipynb](https://github.com/user-attachments/files/22894559/Proyecto_1_BI.ipynb)


### - Archivo de datos nuevos
[Datos_de_prueba_etiquetados.xlsx](https://github.com/user-attachments/files/22893794/Datos_de_prueba_etiquetados.xlsx)

### - Video explicativo de la app y resultados
[**Video Etapa 2**](https://youtu.be/AXduexjxYjA)


### - Aplicación web (FastAPI + HTML)
[app.py](https://github.com/user-attachments/files/22894567/app.py)

[index.html](https://github.com/user-attachments/files/22893798/index.html)

---

## Uso de ChatGPT en el proyecto
En la parte técnica, ChatGPT fue clave para arreglar varios errores que aparecieron durante la implementación del modelo y la API. Por ejemplo, nos ayudó a solucionar el NotFittedError que salía porque el modelo no estaba entrenado, los conflictos entre versiones de scikit-learn y joblib, y los problemas con el parámetro stratify en el reentrenamiento. También nos explicó cómo manejar errores del servidor FastAPI y cómo evitar los bloqueos de CORS cuando conectábamos el backend con la interfaz web.

Además, nos ayudó a organizar mejor el código y a documentarlo. Gracias a sus sugerencias, el archivo app.py quedó más ordenado y con comentarios claros. También nos enseñó a usar librerías como nest_asyncio y pyarrow para poder ejecutar la app dentro del notebook sin errores. Con su ayuda estructuramos las carpetas del proyecto (static/, model_store/, logs/) y el flujo completo entre el backend y el frontend.

Por último, ChatGPT también nos ayudó a escribir de forma más clara las conclusiones y la parte teórica. Nos dio ideas para explicar las métricas del modelo, mejorar la redacción de los resultados y conectar el análisis técnico con la aplicación práctica del proyecto.


---

## Conclusiones
En esta segunda etapa logramos construir una solución completa de analítica de textos, pasando del modelo teórico a una aplicación funcional.  
El modelo KNN con BOW mejoró significativamente su desempeño tras el reentrenamiento con datos nuevos y aumentados, alcanzando un F1-macro de **0.85** frente al **0.55** inicial. Además, la API desarrollada facilita su uso por parte de usuarios no técnicos, mostrando que es posible integrar técnicas de machine learning con herramientas web para aplicaciones prácticas de análisis social.  

Esos resultados que señalamos relacionados a la F1-macro, eran los que nos daban inicialmente en el notebook pero debido al problema de las llaves nos tocó cambiarla. Cuando volvimos a correr el modelo, se hace la creación de datos sintéticos con gran probabilidad de que esos datos se generen de manera errónea por OpenAI. Debido a esto, al momento de usarlos para ampliar el modelo y reentrenar, bajó la calidad del mismo generando los resultados de 0.26
