[12pt, a4paper, oneside]{article}

% Paquetes esenciales
 % Para elegir la fuente
[spanish]{babel} % Idioma
 % Para personalizar secciones
 % Para personalizar la tabla de contenido

 % Para texto de ejemplo

% Estableciendo la fuente a Arial


% Configuración de márgenes
[left=3cm, right=3cm, top=3cm, bottom=3cm]{geometry}
 
 [table,xcdraw]{xcolor}
[affil-it]{authblk}
% Definiendo título y autor para el documento



![Distribución de textos por categoria](logo-uniandes.png)
La siguiente gráfica que utilizamos fue con el fin de entender cuales eran las palabras más fuertes presentes en los textos, lo cual nos permitió observar que todas eran conectores que no aportaban y no decían nada del significado de los textos por lo que se decidieron eliminar estas palabras (stop words).
![Palabras más fuertes](o2.png)
Después usamos una gráfica para ver cuales eran las palabras mas largas lo que nos permitió observar que eran links que no aportaban nada al momento de realizar el modelamiento por lo que decidimos eliminarlos.
![Palabras más largas](output.png)
La ultima gráfica importante para el entendimiento de los datos fue la de identificación y conteo de caracteres extraños, la cual nos permitió observar que eran bastante frecuentes por lo que era necesario realizar imputación y normalización de los mismos.
![Caracteres extraños](o3.png)
Al culminar la preparación de los datos, abordamos distintas correcciones para optimizar la calidad de la información. En primer lugar, sustituimos aquellos caracteres que emergieron por errores de codificación. A continuación, depuramos el texto al eliminar todos los caracteres que no fueran letras, lo que incluye tanto números como símbolos. Acto seguido, homogeneizamos el conjunto de datos al transformar todo el texto a minúsculas. Luego, llevamos a cabo un proceso de lematización para reducir las palabras a su forma base. Finalmente, para facilitar el análisis y evitar inconsistencias, reemplazamos los caracteres con tildes por sus contrapartes sin ellas.
## Entendimiento de los datos post-preprocesamiento
Para asegurarnos de que el preprocesamiento se llevó a cabo de manera adecuada, generamos diversas gráficas. Estas visualizaciones nos ofrecen una clara perspectiva sobre la estructura y calidad final de los datos por categoría.\\ 
En primer lugar, utilizamos una gráfica para saber como quedó la longitud de los textos por cada categoría y podemos observar que hay una diferencia notoria en la longitud los textos que pertenecen al ods 16.
![Longitud de textos por categoría](longitudesXcatego.png)
Después realizamos una gráfica para observar las palabras mas fuertes por cada categoría y vemos que las palabras de ahora si tienen relación con el tema abordado por cada ods, lo que indica que el preprocesamiento fue adecuado.
![Palabras mas fuertes por categoría](bonitas.png)
Finalmente, realizamos una gráfica para observar los bigramas y trigramas mas frecuentes en los textos después del preprocesamiento de los datos y podemos observar que todos son conjuntos de palabras con sentido y relevantes para determinar el tema tratado en cada texto, lo que termina de confirmar que el preprocesamiento realizado fue correcto.
![Bigramas y Trigramas más frecuentes](o4.png)
# Modelado y evaluación


En el proceso de modelado y evaluación, empleamos diversas técnicas y algoritmos de aprendizaje automático con el objetivo de obtener los mejores resultados posibles. A continuación, se presenta un desglose detallado de nuestro enfoque:\\

\\
Nos centramos en dos representaciones textuales primordiales:


     Bag of Words (BoW): Esta representación convierte el texto en una matriz donde cada fila representa un documento y cada columna indica la frecuencia de una palabra en dicho documento.\\


     TF-IDF (Frecuencia de Término - Frecuencia Inversa de Documento): Esta representación pondera los términos según su importancia en un documento en relación con una colección de documentos.\\


Para cada una de estas representaciones, llevamos a cabo una búsqueda exhaustiva de hiperparámetros mediante la técnica de grid search y validación cruzada de 5 pliegues para los siguientes modelos::


     Clasificador Naive Bayes: 
         Utilizamos el modelo MultinomialNB de la biblioteca sklearn.
         Se realizó una búsqueda en malla para optimizar hiperparámetros como alpha (parámetro de suavizado), fit\_prior, class\_prior, entre otros.
         Se seleccionó el F1 score, con un promedio ponderado, como métrica de evaluación.
         Tras ajustar el modelo con los datos, se presentaron los resultados de validación cruzada para cada combinación de hiperparámetros, destacando los hiperparámetros óptimos y su F1 score correspondiente.
    
     
Regresión Logística: 
     Empleamos el modelo LogisticRegression de la biblioteca sklearn.
     Se llevó a cabo una búsqueda en malla para encontrar los hiperparámetros ideales como C, class\_weight, multi\_class, penalty, y solver.
     Se realizó una validación cruzada de 5 pliegues para cada representación y conjunto de hiperparámetros, presentando el F1 score promedio y los resultados de cada pliegue.

     Random Forest: 
         Se utilizó el modelo RandomForestClassifier de sklearn.
         Se efectuó una búsqueda en malla para optimizar hiperparámetros tales como el número de árboles, profundidad máxima, mínimas muestras para dividir, entre otros.
         El rendimiento se evaluó utilizando el F1 score.
    
     Máquina de Soporte Vectorial (SVM): 
         Empleamos el modelo SVC de sklearn.
         Se realizó una búsqueda en malla para determinar los mejores hiperparámetros como C, kernel, degree y gamma.
         La eficacia del modelo se evaluó mediante el F1 score.
    












A lo largo del proceso de modelado y evaluación, garantizamos que nuestras decisiones fueran impulsadas por los datos y orientadas a lograr el máximo rendimiento posible para nuestros modelos. Se eligió el F1 score, una media armónica de precisión y sensibilidad, como nuestra métrica de evaluación principal debido a su eficacia en la medición de la precisión de los modelos de clasificación, especialmente en situaciones donde pueden existir desequilibrios de clases.

### Experimentaciones que no se incluyeron en el notebook final

Además de las técnicas y modelos previamente mencionados, se exploraron otras representaciones y modelos en las etapas iniciales del proyecto. Aunque estos enfoques no se incluyeron en el notebook final debido a diversas razones, como la eficiencia, la precisión o la complejidad, es esencial mencionarlos para proporcionar una visión completa de todo el proceso de experimentación: \\




     GPT-2 word embeddings: Se experimentó con la representación generada por el modelo GPT-2, conocido por su capacidad para generar texto coherente y contextual. Aunque es poderoso, su implementación puede ser más compleja y no siempre garantiza mejoras significativas para todas las tareas.

 Hashing: La técnica de hashing se probó como una alternativa para convertir el texto en una representación numérica. Aunque es eficiente en términos de memoria, puede no ser tan preciso como otras representaciones debido a posibles colisiones de hashing.

 PCA (Análisis de Componentes Principales): Se utilizó PCA para reducir la dimensionalidad de las representaciones textuales y conservar la mayor cantidad de información posible en un espacio de características reducido. Aunque puede ser útil para visualizar datos y reducir el tiempo de cálculo, en algunos casos, la reducción de dimensionalidad puede llevar a una pérdida de información crítica.






     Red Neuronal preentrenada VERT: Se experimentó con una red neuronal preentrenada específicamente para la clasificación de textos, denominada VERT. Aunque estos modelos preentrenados pueden ser muy potentes, su implementación y ajuste requieren una gran cantidad de recursos y tiempo. Además, es crucial tener un conjunto de datos adecuado para afinarlos correctamente.\\


Es importante destacar que la elección de las representaciones y modelos finales se basó en una combinación de precisión, eficiencia y simplicidad. Aunque algunas de las técnicas y modelos mencionados anteriormente son avanzados y sofisticados, la decisión de no incluirlos en el notebook final se tomó después de una evaluación cuidadosa, priorizando aquellos que ofrecían el mejor equilibrio entre rendimiento y practicidad para el proyecto en cuestión.\\


A continuación, mostraremos los resultados de los cuatro modelos seleccionados y su desempeño utilizando las dos representaciones de texto (TF-IDF y BoW) que demostraron ser más efectivas, basándonos en los f1-scores registrados.


[H]
{|c|c|ccc|}

 &
   &
  {c|}{} \\  
{*}{} &
  {*}{} &
  {c|}{[c]{@{}c@{}}Validation Set\\ (K-Fold C=5)}} &
  {c|}{[c]{@{}c@{}}Test \\ Set}} &
  [c]{@{}c@{}}Difference\\ Validation\\ Test} \\ 
 &
   &
  {c|}{98,45\%} &
  {c|}{98,33\%} &
  -0,12\% \\  
{*}{[c]{@{}c@{}}Logistic\\  Regression}} &
   &
  {c|}{[HTML]{92D050}} &
  {c|}{97,99\%} &
  -0,75\% \\ 
 &
   &
  {c|}{[HTML]{92D050}} &
  {c|}{97,84\%} &
  -0,86\% \\  
{*}{[c]{@{}c@{}}Random Forest\\ Tree}} &
   &
  {c|}{98,41\%} &
  {c|}{[HTML]{92D050}} &
  0,76\% \\ 
 &
   &
  {c|}{98,41\%} &
  {c|}{[HTML]{92D050}} &
  0,09\% \\  
{*}{[c]{@{}c@{}}C-Support Vector\\ Classification}} &
   &
  {c|}{[HTML]{92D050}} &
  {c|}{[HTML]{92D050}} &
  -0,41\% \\ 
 &
   &
  {c|}{98,45\%} &
  {c|}{97,84\%} &
  -0,61\% \\  
{*}{[c]{@{}c@{}}Multinomial\\ Naive Bayes}} &
   &
  {c|}{98,08\%} &
  {c|}{97,67\%} &
  -0,41\% \\ 







En la tabla, se muestran los f1-scores alcanzados en las distintas combinaciones de modelos y representaciones, evaluados bajo dos escenarios distintos. Primero, se llevó a cabo la evaluación en el conjunto de datos de entrenamiento, y posteriormente en el conjunto de datos de prueba. Esto nos permitió analizar cómo reaccionan los diferentes algoritmos frente a datos desconocidos. A partir de esta evaluación, pudimos identificar que el modelo de C-Support Vector Classification, al emplear la representación TF-IDF, destacó consistentemente en ambos escenarios. Por lo tanto, hemos decidido seleccionar este modelo para la clasificación de los datos no etiquetados.
# Resultados
Los resultados de nuestro proyecto han evidenciado el potencial del modelo de C-Support Vector Classification con la representación TF-IDF para clasificar de manera eficiente textos según los Objetivos de Desarrollo Sostenible (ODS) relevantes. Esta eficiencia se refleja en el f1-score, que combina precisión y exhaustividad, y es esencial para garantizar una clasificación precisa de los textos.\\

Para UNFPA, esta herramienta es una oportunidad significativa para mejorar la eficiencia en la interpretación y análisis de la información textual recolectada a través de diferentes fuentes en procesos de planeación participativa. Recomendamos que UNFPA integre este modelo en sus flujos de trabajo y considere ampliar su uso en otras áreas que se beneficien de la clasificación automática de textos. Además, sería provechoso desarrollar una aplicación intuitiva que facilite aún más la interacción con los resultados del modelo y proporcione a los usuarios un acceso más sencillo a la información.\\

La verdadera ventaja para UNFPA radica en la capacidad del modelo para destilar grandes volúmenes de texto en categorías ODS claras, permitiendo a la organización concentrarse en estrategias y acciones específicas relacionadas con estos objetivos. Este enfoque basado en datos puede ser una piedra angular en los esfuerzos de UNFPA para promover un desarrollo sostenible más efectivo a nivel territorial.\\
# Mapa de actores relacionado con un producto de datos creado con el modelo analítico construido

 Ministerio de Medio Ambiente y Desarrollo Sostenible\\

 Esta entidad gubernamental se encarga de la formulación, adopción, dirección y coordinación de las políticas, planes generales, programas y proyectos del sector administrativo del Medio Ambiente y Desarrollo Sostenible. La clasificación automática de textos relacionados con los ODS 6 (Agua limpia y saneamiento), 7 (Energía asequible y no contaminante) y 16 (Paz, justicia e instituciones sólidas) puede ayudarles a monitorear y evaluar las políticas públicas y su impacto social en relación con estos objetivos.  \\




      Directores de Política Ambiental

     Tipo de actor: Decisor
     Beneficio: Toma de decisiones informadas basadas en la clasificación y análisis de textos relacionados con los ODS.
     Riesgo: Tomar decisiones basadas en clasificaciones incorrectas o sesgadas.


      Equipo de Investigación y Análisis

     Tipo de actor: Usuario-cliente
     Beneficio: Acceso a herramientas automatizadas que facilitan el análisis y clasificación de grandes volúmenes de texto.
     Riesgo: Dependencia excesiva en la herramienta sin validación manual.


      Organizaciones No Gubernamentales (ONGs) asociadas

     Tipo de actor: Proveedores/Beneficiados
     Beneficio: Colaboración en proyectos basados en datos y acceso a insights derivados del modelo.
     Riesgo: Interpretación errónea de los datos clasificados que podría afectar sus iniciativas.


      Ciudadanía en general

     Tipo de actor: Beneficiarios finales
     Beneficio: Políticas y proyectos mejor informados que aborden directamente las preocupaciones y necesidades relacionadas con los ODS 6, 7 y 16.
     Riesgo: Desinformación o malentendidos si el modelo clasifica incorrectamente los textos.


      Entidades Financieras y Donantes

     Tipo de actor: Financiadores
     Beneficio: Inversión en proyectos basados en datos con potencial de alto impacto en los ODS.
     Riesgo: Inversión en proyectos que no aborden adecuadamente los ODS debido a clasificaciones erróneas.









% Referencias (esto es solo un ejemplo simple, podrías usar Bibtex o Biblatex para una mejor gestión)


# Roles y Tareas


     
    
          Coordinación general del proyecto, establecimiento de cronogramas, organización de reuniones y supervisión de las entregas. Además, fue el encargado de mediar en las decisiones y resolver conflictos.
          30 horas.
          Regresión logística y redes neuronales para análisis en textos.
          Mantener al equipo alineado y motivado, así como garantizar que los plazos se cumplieran.
          Implementación de herramientas de gestión de proyectos como Trello y sesiones de brainstorming para mantener la creatividad y el compromiso del equipo.
    
    
     
    
          Definición de objetivos estratégicos, identificación de stakeholders clave y asegurar que el proyecto cumpla con las expectativas del negocio. También fue el enlace con expertos externos (s.garciap2).
          30 horas.
          Naive Bayes Model y SVM para clasificación de textos según su relevancia para los ODS.
          Asegurar que el modelo se alinee con las necesidades reales del negocio y que los resultados sean comunicables y comprensibles para los stakeholders.
          Organización de talleres con stakeholders y sesiones de feedback con el equipo técnico.
    
    
     
    
          Curación y preparación de los datos, implementación de algoritmos y validación de los modelos. Supervisó la calidad del análisis y la interpretación de los resultados.
          30 horas.
          Random Forest para clasificación de textos e identificación de características clave en los textos relacionados con los ODS.
          Lidiar con datos no estructurados y garantizar la integridad y calidad de los mismos.
          Uso de herramientas avanzadas de procesamiento de lenguaje natural y colaboración estrecha con el líder de negocio para entender las necesidades de datos.
    


## Reuniones Realizadas


      Establecimos la visión del proyecto, definimos roles y trazamos un plan inicial.
      Discutimos las primeras exploraciones de los datos y definimos la dirección estratégica del proyecto.
      Monitoreamos el progreso, discutimos desafíos y ajustamos el enfoque según sea necesario.
      Evaluamos el trabajo realizado, consolidamos la documentación y definimos los pasos a seguir.


## Distribución de Puntos

Dada la contribución y el compromiso de cada integrante, la distribución de los 100 puntos es:

     David Santiago Ortiz Almanza: 33.3 puntos.
     David Santiago Vargas Prada: 33.3 puntos.
     Juan Esteban Cuellar Argotty: 33.3 puntos.


## Puntos a Mejorar

Para futuras entregas, consideramos esencial fortalecer la comunicación interdisciplinaria, establecer revisiones técnicas más frecuentes y explorar nuevas fuentes de datos para enriquecer el modelo.




{9}


  ¿Qué son los objetivos de desarrollo sostenible -ODS? - rendición de cuentas - función pública. (s.f.).

  Sklearn.decomposition.PCA. (s. f.). scikit-learn. 

  Nkitgupta. (2021). Text-Representations. Kaggle.