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

Para comprender mejor nuestros datos, hemos recurrido a diversas visualizaciones gráficas. Estas representaciones nos permiten evaluar la calidad y características intrínsecas de la información con la que trabajamos.

La primer gráfica nos permite ver que los datos están balanceados debido a que hay la misma cantidad de textos por cada categoría por lo cual no es necesario realizar ninguna imputación de datos.

![Distribución de textos por categoria](BI-Proyecto-I-Etapa-I/reports/figures/o1.png)

La siguiente gráfica que utilizamos fue con el fin de entender cuales eran las palabras más fuertes presentes en los textos, lo cual nos permitió observar que todas eran conectores que no aportaban y no decían nada del significado de los textos por lo que se decidieron eliminar estas palabras (stop words).

![Palabras más fuertes](reports/figures/o2.png)
![](https://github.com/SnowArtz/BI-Proyecto-I-Etapa-I/blob/master/reports/figures/o1.png)

Después usamos una gráfica para ver cuales eran las palabras mas largas lo que nos permitió observar que eran links que no aportaban nada al momento de realizar el modelamiento por lo que decidimos eliminarlos.

![Palabras más largas](reports/figures/output.png)

La ultima gráfica importante para el entendimiento de los datos fue la de identificación y conteo de caracteres extraños, la cual nos permitió observar que eran bastante frecuentes por lo que era necesario realizar imputación y normalización de los mismos.

![Caracteres extraños](reports/figures/o3.png)

... [continúa tu contenido]

## Entendimiento de los datos post-preprocesamiento

... [contenido]

![Longitud de textos por categoría](reports/figures/longitudesXcatego.png)

... [contenido]

![Palabras mas fuertes por categoría](reports/figures/bonitas.png)

... [contenido]

![Bigramas y Trigramas más frecuentes](reports/figures/o4.png)

## Procesamiento para el modelado

**Representaciones Textuales:**

Nos centramos en dos representaciones textuales primordiales:

- Bag of Words (BoW): Esta representación...
- TF-IDF (Frecuencia de Término...

... [resto de tu contenido]
