# Introducción

En la era actual, donde la sostenibilidad y el desarrollo se han convertido en pilares fundamentales para las organizaciones globales, la Agenda 2030 de las Naciones Unidas destaca como una hoja de ruta esencial para el progreso mundial. Esta agenda, con sus 17 Objetivos de Desarrollo Sostenible (ODS), busca abordar desafíos críticos como la pobreza, la salud, la educación y el impacto ambiental. Sin embargo, para alcanzar estos objetivos, es esencial no solo establecer metas, sino también monitorear y evaluar continuamente el progreso hacia ellas. En este contexto, el Fondo de Población de las Naciones Unidas (UNFPA) ha tomado la iniciativa de colaborar en la clasificación y análisis de información textual relacionada con los ODS. Este documento detalla un proyecto llevado a cabo en colaboración con la Universidad de los Andes, que tiene como objetivo desarrollar un modelo de clasificación basado en técnicas de aprendizaje automático para analizar y categorizar textos según los ODS. A través de este esfuerzo, se busca no solo mejorar la eficiencia en la clasificación de datos, sino también proporcionar insights valiosos que puedan guiar las políticas públicas y las intervenciones relacionadas con el desarrollo sostenible.

# Entendimiento del negocio y enfoque analítico

## Objetivos y criterios de éxito desde el punto de vista del negocio

Nuestro objetivo principal es implementar un modelo de clasificación, utilizando técnicas de aprendizaje automático, que permita relacionar automáticamente un texto con los Objetivos de Desarrollo Sostenible (ODS). Por lo tanto, el criterio de éxito será que el modelo de clasificación elegido debe ser capaz de procesar y clasificar grandes cantidades de información textual de manera eficiente y precisa (al menos un F1 score de 97%).

**ODS:** Los Objetivos de Desarrollo Sostenible (ODS) son un llamado universal a la acción para poner fin a la pobreza, proteger el planeta y asegurar que todas las personas gocen de paz y prosperidad.

**ODS involucrados en el proyecto asignado:**
- **ODS 6 (Agua limpia y saneamiento):** Asegurar la disponibilidad y gestión sostenible del agua y el saneamiento para todos.
- **ODS 7 (Energía asequible y no contaminante):** Garantizar el acceso a una energía asequible, segura, sostenible y moderna para todos.
- **ODS 16 (Paz, justicia e instituciones sólidas):** Promover sociedades pacíficas e inclusivas para el desarrollo sostenible, facilitar el acceso a la justicia para todos y crear instituciones eficaces, responsables e inclusivas a todos los niveles.

**Impacto en Colombia:** En Colombia, los ODS 6, 7 y 16 son clave para nuestro bienestar. El ODS 6 busca garantizar agua limpia para todos, lo que mejora nuestra salud y calidad de vida. El ODS 7 tiene el objetivo de ofrecer energía de forma limpia y accesible, cuidando así nuestro entorno. Mientras que el ODS 16 aspira a crear un ambiente de paz y justicia, donde las instituciones trabajen de manera confiable para todos. Estos tres objetivos en definitiva tienen un impacto muy positivo dado que buscan un futuro más prometedor y equitativo para Colombia.


| **Sección**                             | **Contenido**  |
|----------------------------------------|----------------|
| Oportunidad/problema                   | Clasificación automática de textos según los ODS relacionados para mejorar la eficiencia en el análisis y la toma de decisiones. |
| Negocio                                | UNFPA y sus colaboradores en la planeación participativa para el desarrollo territorial. |
| Enfoque analítico                      | Clasificación supervisada de textos usando técnicas de aprendizaje automático. **Técnicas propuestas:** Clasificador Naive Bayes, Regresión Logística, Random Forest y SVM. |
| Organización y rol beneficiado         | UNFPA como entidad principal se beneficiará al tener una herramienta que automatice el proceso de clasificación de textos, ahorrando tiempo y recursos. |
| Contacto con experto externo al proyecto | s.garciap2@uniandes.edu.co - 16 de Octubre |


# Entendimiento y preparación de los datos

## Entendimiento de la calidad de los datos

Para comprender mejor nuestros datos, hemos recurrido a diversas visualizaciones gráficas. Estas representaciones nos permiten evaluar la calidad y características intrínsecas de la información con la que trabajamos. Los jupyter notebook utilizados para esto se encuentran en: 

* [(EDA-processed-data)](https://github.com/SnowArtz/BI-Proyecto-I-Etapa-I/blob/master/notebooks/2.0-EDA-processed-data.ipynb)
* [(EDA-raw-data)](https://github.com/SnowArtz/BI-Proyecto-I-Etapa-I/blob/master/notebooks/1.0-EDA-raw-data.ipynb)

La primer gráfica nos permite ver que los datos están balanceados debido a que hay la misma cantidad de textos por cada categoría por lo cual no es necesario realizar ninguna imputación de datos.

![Distribución de textos por categoria](https://github.com/SnowArtz/BI-Proyecto-I-Etapa-I/blob/master/reports/figures/o1.png)

La siguiente gráfica que utilizamos fue con el fin de entender cuales eran las palabras más fuertes presentes en los textos, lo cual nos permitió observar que todas eran conectores que no aportaban y no decían nada del significado de los textos por lo que se decidieron eliminar estas palabras (stop words).


![Palabras más fuertes](https://github.com/SnowArtz/BI-Proyecto-I-Etapa-I/blob/master/reports/figures/o2.png)

Después usamos una gráfica para ver cuales eran las palabras mas largas lo que nos permitió observar que eran links que no aportaban nada al momento de realizar el modelamiento por lo que decidimos eliminarlos.

![Palabras más largas](https://github.com/SnowArtz/BI-Proyecto-I-Etapa-I/blob/master/reports/figures/output.png)


La ultima gráfica importante para el entendimiento de los datos fue la de identificación y conteo de caracteres extraños, la cual nos permitió observar que eran bastante frecuentes por lo que era necesario realizar imputación y normalización de los mismos.

![Caracteres extraños](https://github.com/SnowArtz/BI-Proyecto-I-Etapa-I/blob/master/reports/figures/o3.png)

Al culminar la preparación de los datos, abordamos distintas correcciones para optimizar la calidad de la información. En primer lugar, sustituimos aquellos caracteres que emergieron por errores de codificación. A continuación, depuramos el texto al eliminar todos los caracteres que no fueran letras, lo que incluye tanto números como símbolos. Acto seguido, homogeneizamos el conjunto de datos al transformar todo el texto a minúsculas. Luego, llevamos a cabo un proceso de lematización para reducir las palabras a su forma base. Finalmente, para facilitar el análisis y evitar inconsistencias, reemplazamos los caracteres con tildes por sus contrapartes sin ellas.

## Entendimiento de los datos post-preprocesamiento

Para asegurarnos de que el preprocesamiento se llevó a cabo de manera adecuada, generamos diversas gráficas. Estas visualizaciones nos ofrecen una clara perspectiva sobre la estructura y calidad final de los datos por categoría.

En primer lugar, utilizamos una gráfica para saber como quedó la longitud de los textos por cada categoría y podemos observar que hay una diferencia notoria en la longitud los textos que pertenecen al ods 16.

![Longitud de textos por categoría](https://github.com/SnowArtz/BI-Proyecto-I-Etapa-I/blob/master/reports/figures/longitudesXcatego.png)

Después realizamos una gráfica para observar las palabras mas fuertes por cada categoría y vemos que las palabras de ahora si tienen relación con el tema abordado por cada ods, lo que indica que el preprocesamiento fue adecuado.

![Palabras mas fuertes por categoría](https://github.com/SnowArtz/BI-Proyecto-I-Etapa-I/blob/master/reports/figures/bonitas.png)

Finalmente, realizamos una gráfica para observar los bigramas y trigramas mas frecuentes en los textos después del preprocesamiento de los datos y podemos observar que todos son conjuntos de palabras con sentido y relevantes para determinar el tema tratado en cada texto, lo que termina de confirmar que el preprocesamiento realizado fue correcto.

![Bigramas y Trigramas más frecuentes](https://github.com/SnowArtz/BI-Proyecto-I-Etapa-I/blob/master/reports/figures/o4.png)

## Procesamiento para el modelado

**Representaciones Textuales:**

Nos centramos en dos representaciones textuales primordiales:

- Bag of Words [(BoW)](https://github.com/SnowArtz/BI-Proyecto-I-Etapa-I/blob/master/src/features/BOW.py)): Esta representación convierte el texto en una matriz donde cada fila representa un documento y cada columna indica la frecuencia de una palabra en dicho documento.
  
- TF-IDF ([(Frecuencia de Término - Frecuencia Inversa de Documento)](https://github.com/SnowArtz/BI-Proyecto-I-Etapa-I/blob/master/src/features/TFIDF.py)): Esta representación pondera los términos según su importancia en un documento en relación con una colección de documentos.

La representación de un texto es crucial para transformar información no estructurada en un formato comprensible para algoritmos de machine learning. Los modelos de clasificación, en su mayoría, operan sobre vectores numéricos, por lo que es esencial convertir el texto en vectores que representen adecuadamente su contenido y significado. Esta conversión permite que los modelos puedan discernir y aprender patrones dentro de estos vectores numéricos. Por tanto, una correcta representación textual no solo facilita la comprensión del contenido por parte de los algoritmos, sino que también es determinante para el desempeño y precisión de los modelos de clasificación.

