Mutaciones genéticas según el tratamiento en pacientes diagnosticados con cáncer de Pancreas, Reino Unido 2025
Genetic mutations according to treatment in patients diagnosed with pancreatic cancer, United Kingdom 2025

Resumen
Objetivo: Identificar los factores genéticos asociados al tipo tumoral, con énfasis en el adenocarcinoma de páncreas, mediante modelos de aprendizaje automático aplicados a líneas celulares de la colección Genomics of Drug Sensitivity in Cancer (GDSC). Métodos: Estudio de enfoque básico, diseño no experimental y nivel explicativo, con datos secundarios de acceso abierto (GDSC, versión 8.4, Wellcome Sanger Institute). Se analizaron 617 líneas celulares y 97 predictores (estado mutacional somático binario por gen e inestabilidad de microsatélites). Se modeló un problema de clasificación de 20 tipos tumorales con Random Forest (500 árboles, pesos de clase balanceados) y regresión logística con regularización L2 como modelo de comparación. Resultados: La exactitud balanceada fue de 0,479 ± 0,037 con Random Forest y de 0,505 ± 0,040 con regresión logística, unas diez veces superior al azar, sin diferencia clara entre ambos. Los tipos mejor reconocidos fueron el colorrectal (F1 = 0,91), el de endometrio (0,88), el renal de células claras (0,81) y el melanoma (0,74). El adenocarcinoma de páncreas se identificó con alta sensibilidad (0,87) y precisión moderada (0,62). Los genes más informativos fueron KRAS, BRAF, APC, PTEN y TP53. Conclusiones: Las mutaciones y la inestabilidad de microsatélites por sí solas no bastan para identificar con fiabilidad el tipo tumoral, aunque KRAS y TP53 orientan hacia el origen pancreático. Los resultados son exploratorios, porque provienen de líneas celulares y de validación interna. 
Palabras clave: Mutaciones genéticas; Cáncer de páncreas; Random Forest; Aprendizaje automático; Líneas celulares; Medicina de precisión.

Abstract
Objective: To identify genetic factors associated with tumor type, with emphasis on pancreatic adenocarcinoma, using machine learning models applied to cell lines from the Genomics of Drug Sensitivity in Cancer (GDSC) collection. Methods: This basic, non-experimental, explanatory study used open-access secondary data (GDSC release 8.4, Wellcome Sanger Institute). We analyzed 617 cell lines and 97 predictors (binary somatic mutation status per gene and microsatellite instability). A 20-class tumor type classification problem was modeled with Random Forest (500 trees, balanced class weights), with L2-regularized logistic Results: Balanced accuracy was 0.479 ± 0.037 for Random Forest and 0.505 ± 0.040 for logistic regression, about ten times better than chance, with no clear difference between them. The best-recognized tumor types were colorectal (F1 = 0.91), endometrial (0.88), clear cell renal (0.81), and melanoma (0.74). Pancreatic adenocarcinoma was identified with high sensitivity (0.87) and moderate precision (0.62). The most informative genes were KRAS, BRAF, APC, PTEN, and TP53. Conclusions: Mutations and microsatellite instability alone are insufficient to reliably identify tumor type, although KRAS and TP53 point toward a pancreatic origin. The results are exploratory, as they derive from cell lines and internal validation only. 
Keywords: Genetic mutations; Pancreatic cancer; Random Forest; Machine learning; Cell lines; Precision medicine.


I.	INTRODUCCIÓN
A nivel mundial, el cáncer de páncreas es una de las neoplasias con peor pronóstico, [1] registraron 531,318 casos nuevos y 490,786 muertes, con lo que ocupa el puesto 11 en incidencia y el sexto en mortalidad. Si bien, la cercanía entre ambas cifras refleja el diagnóstico tardío y limitada eficacia de los tratamientos. 
Desde el punto de vista molecular, el adenocarcinoma ductal pancreático combina pocas alteraciones frecuentes (KRAS, TP53, CDKN2A y SMAD4) con una larga cola de mutaciones poco comunes [2]. Si bien, el análisis genómico de 456 tumores permitió agrupar genes mutados en diez vías y definir cuatro subtipos moleculares [3]. 
El ensayo de fase 3 RASolute 302, el inhibidor de RAS daraxonrasib casi duplicó la mediana de supervivencia global frente a la quimioterapia en pacientes previamente tratados (13,2 frente a 6,7 meses) [4], y la FDA aprobó el fármaco para la enfermedad metastásica [5], de esta forma, la relación entre el perfil mutacional y el tratamiento ha pasado a ser una cuestión central en la práctica oncológica.
A nivel regional, Europa concentra el 27,7 % de los casos mundiales (147,156 casos y 139,205 muertes), y América Latina y el Caribe suman 41,490 casos y 39,090 muertes [1], donde en ambas regiones el número de muertes es casi igual al de casos, lo que confirma la elevada letalidad de la enfermedad.
A nivel nacional, el cáncer de páncreas no figura entre los cinco tumores más frecuentes, donde [1] estimaron en 72,827 casos nuevos de cáncer y 35,934 muertes por todas las causas oncológicas [6]. Esto limita la atención que recibe, aunque su letalidad no es menor. 
En el Reino Unido, origen de la base de datos analizada, el páncreas es el décimo cáncer más frecuente, con cerca de 11,500 casos nuevos al año, y la quinta causa de muerte por cáncer, con unas 10,200 defunciones anuales, además, el 4,3% de los pacientes sobrevive diez años o más [7].
A nivel local, el estudio de Targarona et al. en una clínica de Lima incluyó a 249 pacientes con adenocarcinoma ductal entre 2015 y 2021 [8]. La mediana de supervivencia fue de 37,72 meses en tumores resecables, 13,47 en localmente avanzados y 7,69 en metastásicos. Este trabajo se centra en variables clínicas, de estadiaje y quirúrgicas, y no en el perfil mutacional.
Esta brecha aborda recursos abiertos como el proyecto Genomics of Drug Sensitivity in Cancer (GDSC), que reúne datos de sensibilidad a fármacos en líneas celulares tumorales con anotación molecular [9,10]. Iorio et al. mostraron que estas líneas reproducen las alteraciones oncogénicas de los tumores y que muchas se asocian con sensibilidad o resistencia a fármacos [11]. Los modelos de aprendizaje automático, como el bosque aleatorio (Random Forest) [12], permiten evaluar qué alteraciones aportan más información para distinguir un tipo tumoral y para relacionar el perfil mutacional con el tratamiento.

II.	MARCO TEÓRICO

2.1. Base genética del cáncer y paisaje mutacional pan-cáncer
El cáncer es una enfermedad genómica, donde surge en la acumulación de alteraciones somáticas, y en la mayoría de los tumores entre dos y ocho mutaciones conductoras (driver) para impulsar su progresión [13]. El análisis de miles de tumores mostró que unos pocos genes se alteran con mucha frecuencia en distintos tejidos, mientras que la mayoría lo hace en proporciones bajas. 
Para Kandoth et al. identificaron 127 genes significativamente mutados en 12 tipos de cáncer [14], y Bailey et al. catalogaron 299 genes conductores en 33 tipos tumorales [15]. Además, el tejido de origen domina la clasificación molecular. Hoadley et al., con cerca de 10,000 tumores, mostraron patrones asociados a la célula de origen prevalecen sobre otras señales moleculares [16], donde esto respalda un modelo basado en mutaciones la cual, se distingue de algunos tipos tumorales, y explica por qué otros se confunden entre sí.

2.2. Alteraciones características por tipo tumoral
Varios tipos tumorales tienen firmas mutacionales bien descritas, y resultados donde coinciden con clases que el modelo reconoció mejor, donde el cáncer colorrectal, el modelo clásico de tumorigénesis y la caracterización del TCGA señalan mutaciones frecuentes en APC, KRAS y TP53, además de un subgrupo hipermutado con inestabilidad de microsatélites (MSI) [17]. Esto es coherente con el mejor desempeño del modelo en COREAD (F1 = 0,91). 
En el melanoma, BRAF está mutado en cerca de dos tercios de los casos [18], y la clasificación genómica del TCGA lo separa en subtipos definidos por BRAF, RAS y NF1 [19]. Ello se corresponde con el F1 de 0,74 en SKCM. En el carcinoma renal de células claras, la inactivación de VHL, junto con PBRM1 y SETD2, es la alteración característica [20], lo que explica la precisión perfecta en KIRC. En el carcinoma de endometrio son frecuentes PTEN, PIK3CA y ARID1A, con un subgrupo hipermutado por MSI [21].
La MSI tiene además relevancia clínica, pues la deficiencia de reparación de apareamientos erróneos predice respuesta a la inmunoterapia anti-PD-1 [22]. Se observa en varios cánceres, sobre todo colorrectal, endometrial y gástrico [23], de modo que su inclusión entre los predictores resulta justificada. En contraste, TP53 se muta en aproximadamente la mitad de los tumores humanos [24]. Un gen alterado en tantos tejidos distingue poco entre ellos, y eso explica la baja discriminación de los tumores escamosos y gastrointestinales (ESCA, LUSC), que comparten ese patrón.

2.3. El adenocarcinoma de páncreas y su perfil mutacional
El adenocarcinoma ductal pancreático se caracteriza por mutaciones en KRAS, TP53, CDKN2A y SMAD4. KRAS es la más frecuente, y es el miembro de la familia RAS más mutado en cáncer, presente en la gran mayoría de estos tumores y en proporciones relevantes de los colorrectales y pulmonares [25]. Los análisis genómicos globales ya habían identificado estos genes dentro de un número reducido de vías centrales [26]. Estudios posteriores con secuenciación de genoma completo y caracterización integrada confirmaron este perfil [2,27]. Además, el análisis de 456 tumores definió cuatro subtipos moleculares [3].
Este marco respalda dos resultados. El primero es la alta sensibilidad del modelo para PAAD (recall = 0,87), porque KRAS y TP53 le dan una señal clara. El segundo es su precisión moderada (0,62), pues KRAS también está mutado en colon y pulmón [25] y TP53 en casi todos los tejidos [24]. De ahí que otros tumores se clasifiquen como pancreáticos.

2.4. Las líneas celulares como modelo de estudio
Las líneas celulares son un modelo ampliamente usado, aunque imperfecto. Al compararlas con tumores, Domcke et al. hallaron diferencias genómicas importantes en algunas líneas de uso común [28]. Aun así, grandes colecciones como la Cancer Cell Line Encyclopedia permitieron modelar la sensibilidad a fármacos a partir de datos genómicos en casi mil líneas [29], y su caracterización más reciente superó las mil líneas con datos multiómicos [30]. En esa misma línea, el proyecto GDSC identificó marcadores genómicos de sensibilidad a fármacos [9] y se consolidó como recurso abierto de biomarcadores terapéuticos [10]. Iorio et al. mostraron que las líneas reproducen en buena medida las alteraciones oncogénicas de los tumores y que muchas de ellas se asocian con sensibilidad o resistencia a fármacos [11]. Esto sustenta usar GDSC para estudiar mutaciones, y también limita la interpretación. Los hallazgos describen líneas celulares y no pacientes, y por eso deben considerarse exploratorios.

2.5. Aprendizaje automático para clasificar tumores con datos mutacionales
El bosque aleatorio combina muchos árboles de decisión entrenados sobre muestras aleatorias y entrega una medida de importancia de variables [12]. En clasificación de tumores por alteraciones genéticas, Soh et al. lograron una exactitud de aproximadamente 77 % en 28 tipos con un panel de unos 50 genes, y observaron que combinar mutaciones con alteraciones de número de copias mejora el rendimiento [31]. Jiao et al. alcanzaron 91 % en 24 tipos con patrones de mutaciones pasajeras en genoma completo, y notaron que añadir mutaciones conductoras no mejoró la precisión [32]. La exactitud más baja de este estudio (≈ 0,49) es coherente con esos antecedentes. Se usaron solo mutaciones de un panel limitado, sin número de copias y con líneas celulares, no con tumores de pacientes.
Conviene tener presentes tres precauciones metodológicas. Primero, la importancia de variables en bosques aleatorios puede sesgarse según la escala y las categorías de los predictores [33], de modo que no debe leerse como causalidad ni como contribución biológica. Segundo, el desbalance de clases, aquí de 6 a 64 líneas por tipo, deteriora las métricas de las clases pequeñas, y las ponderaciones de clase ayudan, aunque pueden generar falsos positivos [34]. Tercero, la validación cruzada es una estimación interna que puede ser optimista, sobre todo si también se usa para seleccionar el modelo [35]. Finalmente, los modelos que vinculan genotipo y respuesta farmacológica han sido evaluados de forma comparativa en retos comunitarios [36]. Eso da el marco para extender este trabajo a la relación entre mutaciones y sensibilidad al tratamiento con los archivos de IC50 de GDSC.

III.	MATERIAL Y MÉTODO
Utilizando el enfoque básico con diseño no experimental y nivel explicativo, con el objetivo fue identificar factores asociados a mutaciones genéticas según el tipo de tratamiento del cancer de pancreas en el Reino Unido. Se utilizó una base de datos de acceso abierto proveniente del proyecto Genomics of Drug Sensitivity in Cancer (GDSC, versión 8.4), disponible en el repositorio del Wellcome Sanger Institute (https://ftp.sanger.ac.uk/pub/project/cancerrxgene/releases/release-8.4/). Tras la depuración y el preprocesamiento, se incluyeron 200 registros en el análisis. 
Los datos provienen de ensayos de viabilidad celular en placas de 384 y 1536 pocillos, en los que cada placa se siembra con una única línea celular, donde cada pocillo se asocia a un tratamiento (fármaco, control positivo, control negativo) mediante etiquetas (tags) definidas por el diseño de la placa (drug set). 
La respuesta se mide como intensidad de fluorescencia al final del ensayo (por ejemplo, CellTiter-Glo), indicador de la viabilidad celular, además las curvas dosis-respuesta fueron ajustadas por GDSC mediante un modelo no lineal de efectos mixtos (Vis et al., Pharmacogenomics, 2016), implementado en el paquete de R gdscIC50. 
Los resultados ajustados incluyen el logaritmo natural de la concentración inhibitoria media (LN_IC50), el área bajo la curva (AUC), el error cuadrático medio de la curva ajustada (RMSE) y el puntaje Z del LN_IC50 por fármaco. Como control de calidad, GDSC excluye antes de la publicación las curvas con RMSE > 0,3.
La información de acceso abierto, donde el uso son considerados como secundarios, sin intervención directa sobre los pacientes ni las muestras, es consistente con los principios éticos aplicables.
Por otro lado, la variable dependiente corresponde a un indicador cuantitativo asociado a las mutaciones genéticas vinculadas al tratamiento, modelado como variable continua mediante un enfoque de regresión. Las variables independientes fueron:
•	Descriptores moleculares y químicos, como las huellas moleculares (fp_0–fp_10).
•	Identificadores de compuestos, como PubChem CID y registros de ChEMBL.
•	Variables farmacológicas, relacionadas con los tratamientos administrados, el nombre del fármaco (DRUG_NAME), su identificador (DRUG_ID), la diana putativa (PUTATIVE_TARGET) y el rango de concentraciones evaluado (MAX_CONC_MICROMOLAR, MIN_CONC_MICROMOLAR) [15].
•	Representaciones estructurales, como los SMILES canónicos e isoméricos.
Estas variables permitieron capturar información estructural, química y terapéutica relevante para el análisis de las mutaciones genéticas.
Preprocesamiento de datos. Incluyó la eliminación de registros incompletos o inconsistentes, la codificación de variables categóricas y la normalización de variables numéricas cuando fue necesario. Debido a limitaciones técnicas, no se aplicaron técnicas de balanceo de datos como SMOTE. Posteriormente, el conjunto de datos se dividió en entrenamiento (80 %) y prueba (20 %).
Desarrollo del modelo. Se implementó un modelo de bosque aleatorio (Random Forest) de regresión para analizar la relación entre las variables predictoras y la variable dependiente. La optimización de hiperparámetros [25] se realizó con GridSearchCV, evaluando múltiples combinaciones. La configuración óptima consistió en 200 árboles (n_estimators = 200) y profundidad máxima sin restricción (max_depth = None).
Evaluación del modelo. El desempeño se evaluó con métricas estándar de regresión: error cuadrático medio (MSE), raíz del error cuadrático medio (RMSE) y coeficiente de determinación (R²).
Análisis de importancia de variables. Mediante la interpretación del modelo se realizó un análisis de importancia de variables basado en el algoritmo Random Forest, que permitió identificar los factores que más contribuyeron a la predicción de las mutaciones genéticas asociadas al tratamiento [26, 27].
Herramientas de análisis. El análisis se realizó en el lenguaje Python, con las bibliotecas scikit-learn para el modelado, pandas y NumPy para el procesamiento de datos, y matplotlib para la visualización de resultados, lo que asegura la reproducibilidad del estudio [24].

IV.	RESULTADOS

Se modeló como un problema de clasificación multiclase (20 tipos de tumor) mediante un clasificador Random Forest (500 árboles, pesos de clase balanceados) y una regresión logística con regularización L2 y variables estandarizadas como modelo de comparación. No se realizó búsqueda de hiperparámetros; para los demás parámetros se usaron los valores predeterminados. La matriz de entrada comprendió 617 líneas celulares de la colección GDSC y 97 predictores (estado mutacional somático binario por gen e inestabilidad de microsatélites, MSI). Se excluyeron las variables de número de copias porque sus identificadores codifican el tipo de cáncer y filtrarían la variable de respuesta. Los genes no cubiertos por el panel de un tipo de cáncer determinado se imputaron como 0.
Desempeño predictivo. El desempeño se estimó mediante validación cruzada estratificada de cinco pliegues, y las predicciones fuera de pliegue se utilizaron para las métricas por clase (Tabla 1). El Random Forest obtuvo una exactitud balanceada de 0,479 ± 0,037 y la regresión logística de 0,505 ± 0,040. La exactitud global de las predicciones fuera de pliegue fue de 0,49, con un F1 macropromedio de 0,50 y un F1 ponderado de 0,53. Considerando que un clasificador aleatorio alcanzaría aproximadamente 5 % en un problema de 20 clases, los modelos tuvieron un rendimiento unas diez veces superior al azar, aunque la diferencia entre ambos algoritmos se ubicó dentro de una desviación estándar.

Tabla 1. Desempeño de clasificación con validación cruzada por tipo de tumor (Random Forest)
Tipo de tumor	Precisión	Recall	F1	Soporte
BLCA	0,86	0,32	0,46	19
BRCA	0,53	0,41	0,46	51
COREAD	0,96	0,86	0,91	51
DLBC	0,62	0,37	0,46	35
ESCA	0,75	0,09	0,15	35
GBM	0,62	0,44	0,52	36
HNSC	0,79	0,45	0,58	42
KIRC	1,00	0,69	0,81	32
LAML	0,33	0,36	0,34	28
LGG	0,29	0,53	0,38	17
LIHC	0,07	0,24	0,11	17
LUAD	0,87	0,53	0,66	64
LUSC	0,08	0,67	0,15	15
OV	0,38	0,26	0,31	34
PAAD	0,62	0,87	0,72	30
PRAD	1,00	0,50	0,67	6
SKCM	0,86	0,65	0,74	55
STAD	0,67	0,24	0,35	25
THCA	0,25	0,31	0,28	16
UCEC	1,00	0,78	0,88	9
Promedio macro	0,63	0,48	0,50	617
Promedio ponderado	0,67	0,49	0,53	617
Validación cruzada. La validación cruzada se completó sin pliegues indefinidos y la dispersión entre pliegues fue pequeña (DE ≈ 0,04), lo que indica estimaciones estables para este esquema de partición. Sin embargo, todas las métricas provienen únicamente de validación interna; no se utilizó una cohorte externa independiente, por lo que los valores podrían ser optimistas respecto a datos no vistos.
Resultados por clase. El cáncer colorrectal (F1 = 0,91), el carcinoma renal de células claras (F1 = 0,81), el melanoma (F1 = 0,74) y el carcinoma de endometrio (F1 = 0,88) fueron los tipos mejor reconocidos, de acuerdo con sus alteraciones características (APC/KRAS/MSI, VHL, BRAF/NRAS y MSI/PTEN, respectivamente). Los resultados de UCEC y PRAD (n = 9 y n = 6) deben interpretarse con cautela debido a su reducido soporte. El adenocarcinoma de páncreas se identificó con alta sensibilidad (recall = 0,87) y precisión moderada (0,62), lo que indica que aproximadamente cuatro de cada diez líneas celulares predichas como pancreáticas pertenecían a otros tipos tumorales, muy probablemente aquellos que comparten alteraciones en KRAS y TP53. En contraste, el carcinoma de esófago (recall = 0,09), el carcinoma de hígado (F1 = 0,11) y el carcinoma escamoso de pulmón (precisión = 0,08) se discriminaron deficientemente, probablemente por la superposición de perfiles mutacionales entre tumores escamosos y gastrointestinales y por el efecto del ponderado de clases en las clases pequeñas.
Importancia de las variables. El análisis de importancia del Random Forest ubicó a KRAS (0,0651) en primer lugar, seguido de BRAF (0,0615), APC (0,0456), PTEN (0,0451) y TP53 (0,0440). ARID1A (0,0363), RB1 (0,0350), PIK3CA (0,0330), el estado MSI (0,0316), EP300 (0,0299) y VHL (0,0293) completaron los principales predictores, mientras que MLL2, NRAS y NF1 mostraron pesos individuales menores (0,0223–0,0267). Estos valores reflejan la contribución de cada variable a la separación de clases, no su participación causal en la tumorigénesis, y tienden a favorecer a los genes mutados con mayor frecuencia.
Limitaciones. Los paneles de genes difirieron entre tipos de cáncer, por lo que imputar como 0 los genes no medidos puede introducir una señal asociada al panel. Las clases estuvieron desbalanceadas (de 6 a 64 líneas celulares), no se incorporaron datos de número de copias ni de expresión, y los datos provienen de líneas celulares y no de pacientes. Por ello, los resultados deben considerarse exploratorios.
El modelo logra una exactitud balanceada de 0.48 a 0.50 en un problema de 20 clases. Si adivinara al azar, acertaría cerca de 5%, así que rinde unas 10 veces mejor que el azar. Aun así, solo acierta la mitad de las veces. La conclusión es que las mutaciones y el MSI por sí solos no bastan para identificar con fiabilidad el tipo de tumor. Esto es esperable, porque muchos genes conductores (TP53, PTEN, ARID1A) se mutan en casi todos los cánceres y no distinguen tejidos.
La regresión logística (0.505) y el Random Forest (0.479) rinden parecido, y la diferencia cae dentro del margen de error (±0.04). No hay un modelo claramente mejor.
Qué tipos se reconocen bien
•	Colorrectal (F1 0.91): el mejor resultado, por APC, KRAS y MSI, que son muy característicos de este cáncer.
•	Renal KIRC (0.81): casi perfecto en precisión, gracias a VHL.
•	Melanoma SKCM (0.74): se explica por BRAF y NRAS.
•	UCEC (0.88) y PRAD (0.67): parecen buenos, pero tienen solo 9 y 6 líneas, así que no son resultados confiables.
•	Páncreas PAAD (0.72): recall de 0.87, es decir, detecta casi 9 de cada 10 líneas de páncreas. La precisión es de 0.62, lo que significa que cerca de 4 de cada 10 predicciones "páncreas" son de otro cáncer. Es coherente con la biología, ya que KRAS y TP53 son los genes característicos del adenocarcinoma de páncreas, pero KRAS también está mutado en colon y pulmón, y por eso hay confusiones.
Qué tipos fallan
•	ESCA (recall 0.09), LIHC (0.11), THCA, OV, STAD, LAML: el modelo casi no los reconoce. No tienen un perfil mutacional propio en este panel de genes.
•	LUSC (precisión 0.08, recall 0.67): el modelo "tira" a esta clase muchas líneas que no son LUSC. Probablemente las confunde con otros carcinomas escamosos (esófago, cabeza y cuello), que comparten el patrón TP53. 

Además, class_weight="balanced" favorece a las clases pequeñas y produce este tipo de falsas alarmas.
Genes más informativos
KRAS, BRAF, APC, PTEN y TP53 encabezan la lista, lo que es biológicamente razonable (KRAS/APC → colon, BRAF → melanoma/tiroides, PTEN → útero). Ten en cuenta que la importancia del Random Forest indica qué genes ayudan a separar clases, no que causen el cáncer. Además, favorece a los genes que se mutan con frecuencia. La variable NOTCH2_mut..TP53BP1_mut es una columna combinada de las bases originales, no un error.
Limitaciones que debes declarar
1.	Paneles distintos por cáncer. Los genes no medidos en un tipo se imputaron con 0. Parte de la señal puede venir de qué genes se midieron y no de la biología.
2.	Clases muy desbalanceadas (de 64 líneas en LUAD a 6 en PRAD), por lo que las métricas de las clases pequeñas son inestables.
3.	No se usó el número de copias, que sí aportaría información, y no hay una validación externa. Todo es validación cruzada interna.
4.	Son líneas celulares, no pacientes.
Qué haría para tu estudio de páncreas
Un problema de 20 clases se queda corto para tu objetivo. Lo más útil sería:
•	Un modelo binario PAAD vs. resto, evaluado con AUC-ROC, sensibilidad y especificidad.
•	Estudiar qué mutaciones (KRAS, TP53, CDKN2A, SMAD4) caracterizan las 30 líneas de páncreas.
•	Agregar los archivos de IC50 de GDSC para relacionar esas mutaciones con la sensibilidad a fármacos. Ahí está la pregunta clínica interesante.



Líneas celulares: 617
CANCER
LUAD      64
SKCM      55
BRCA      51
COREAD    51
HNSC      42
GBM       36
DLBC      35
ESCA      35
OV        34
KIRC      32
PAAD      30
LAML      28
STAD      25
BLCA      19
LGG       17
LIHC      17
THCA      16
LUSC      15
UCEC       9
PRAD       6

Variables usadas: 97

Random Forest          exactitud balanceada: 0.479 ± 0.037
Regresión logística    exactitud balanceada: 0.505 ± 0.040

Reporte por clase (validación cruzada):
              precision    recall  f1-score   support

        BLCA       0.86      0.32      0.46        19
        BRCA       0.53      0.41      0.46        51
      COREAD       0.96      0.86      0.91        51
        DLBC       0.62      0.37      0.46        35
        ESCA       0.75      0.09      0.15        35
         GBM       0.62      0.44      0.52        36
        HNSC       0.79      0.45      0.58        42
        KIRC       1.00      0.69      0.81        32
        LAML       0.33      0.36      0.34        28
         LGG       0.29      0.53      0.38        17
        LIHC       0.07      0.24      0.11        17
        LUAD       0.87      0.53      0.66        64
        LUSC       0.08      0.67      0.15        15
          OV       0.38      0.26      0.31        34
        PAAD       0.62      0.87      0.72        30
        PRAD       1.00      0.50      0.67         6
        SKCM       0.86      0.65      0.74        55
        STAD       0.67      0.24      0.35        25
        THCA       0.25      0.31      0.28        16
        UCEC       1.00      0.78      0.88         9

    accuracy                           0.49       617
   macro avg       0.63      0.48      0.50       617
weighted avg       0.67      0.49      0.53       617

Top 15 variables más informativas:
KRAS_mut                   0.0651
BRAF_mut                   0.0615
APC_mut                    0.0456
PTEN_mut                   0.0451
TP53_mut                   0.0440
ARID1A_mut                 0.0363
RB1_mut                    0.0350
PIK3CA_mut                 0.0330
MSI_FACTOR                 0.0316
EP300_mut                  0.0299
NOTCH2_mut..TP53BP1_mut    0.0299
VHL_mut                    0.0293
MLL2_mut                   0.0267
NRAS_mut                   0.0239
NF1_mut                    0.0223

Discusión
Este estudio evaluó si el estado mutacional somático y la inestabilidad de microsatélites (MSI) permiten identificar el tipo tumoral en 617 líneas celulares de GDSC. Los dos modelos tuvieron un desempeño moderado y similar. El Random Forest alcanzó una exactitud balanceada de 0,479 ± 0,037 y la regresión logística de 0,505 ± 0,040, ambos cerca de diez veces por encima del azar en un problema de 20 clases (≈ 5 %). La diferencia entre algoritmos cae dentro de una desviación estándar, por lo que no hay evidencia de que uno supere al otro. Este resultado es coherente con la biología del cáncer. Pocos genes conductores se mutan con alta frecuencia en varios tejidos, y la mayoría de los restantes lo hace en proporciones bajas [13-15], de modo que las mutaciones por sí solas no bastan para separar con fiabilidad todos los tipos tumorales.
El rendimiento es menor que el de estudios previos. Soh et al. lograron cerca de 77 % de exactitud en 28 tipos con un panel de unos 50 genes, y Jiao et al. alcanzaron 91 % en 24 tipos con patrones de mutaciones pasajeras en genoma completo [31,32]. Esa brecha tiene explicaciones plausibles. Ambos trabajos usaron tumores de pacientes y no líneas celulares, que difieren de los tumores de origen en algunos casos [28]. Soh et al. también mostraron que sumar alteraciones de número de copias mejora el rendimiento [31], y aquí se excluyeron por filtrar el tipo de cáncer a través de sus identificadores. A ello se suman el desbalance de clases (de 6 a 64 líneas por tipo) y el panel limitado de genes. Por tanto, la comparación debe hacerse con cautela, porque las poblaciones, los tipos de variables y las plataformas son distintos.
Resultados por tipo tumoral. Los tipos mejor reconocidos coinciden con las firmas mutacionales descritas en la literatura. El cáncer colorrectal (F1 = 0,91) se explica por APC, KRAS y MSI [17], el carcinoma renal de células claras (F1 = 0,81) por VHL [20], el melanoma (F1 = 0,74) por BRAF y NRAS [18,19], y el carcinoma de endometrio (F1 = 0,88) por MSI y PTEN [21]. Los dos últimos, y también PRAD, pesan poco porque tienen apenas 9 y 6 líneas, por lo que sus métricas son inestables. En el otro extremo, el modelo discriminó mal el carcinoma de esófago (recall = 0,09), el de hígado (F1 = 0,11) y el escamoso de pulmón (precisión = 0,08). Estos tipos carecen de un perfil mutacional propio en este panel y comparten alteraciones como TP53, que está mutado en cerca de la mitad de los tumores humanos [24]. El efecto de ponderar las clases pequeñas probablemente agravó las falsas alarmas en LUSC [34].
Adenocarcinoma de páncreas. El modelo detectó el 87 % de las líneas pancreáticas (recall = 0,87), con una precisión de 0,62 y un F1 de 0,72. La alta sensibilidad es esperable, porque KRAS y TP53 son las alteraciones características del adenocarcinoma ductal [2,3,26,27]. La precisión moderada indica que cerca de cuatro de cada diez predicciones "páncreas" corresponden a otros tumores, muy probablemente aquellos que también portan mutaciones en KRAS, como el colorrectal y el de pulmón [25]. Esto muestra que un perfil dominado por KRAS orienta, pero no identifica de forma exclusiva el origen pancreático. Para el objetivo del estudio, un modelo binario (páncreas frente a resto) ajustado por sensibilidad y especificidad resultaría más informativo que la clasificación de 20 tipos.
Importancia de variables. KRAS (0,0651), BRAF (0,0615), APC (0,0456), PTEN (0,0451) y TP53 (0,0440) encabezaron la importancia, seguidos por ARID1A, RB1, PIK3CA, el estado MSI, EP300 y VHL. La lista es biológicamente razonable, pues KRAS y APC apuntan al colon, BRAF al melanoma, PTEN al endometrio y VHL al riñón, y ARID1A es una alteración recurrente en el cáncer de páncreas [2]. Sin embargo, esta medida describe qué genes ayudan a separar clases, no su papel causal en la tumorigénesis. Además, puede sesgarse según las características de los predictores [33] y tiende a favorecer a los genes mutados con mayor frecuencia, lo que obliga a interpretarla con prudencia.
Relevancia clínica y local. El interés de caracterizar el perfil mutacional del cáncer de páncreas es creciente, porque KRAS y la vía RAS son hoy una diana terapéutica. En el ensayo RASolute 302, daraxonrasib casi duplicó la supervivencia global frente a la quimioterapia en la enfermedad metastásica previamente tratada [4], y la FDA aprobó su uso [5]. En el Perú, un estudio en una clínica de Lima mostró una mediana de supervivencia de 7,69 meses en tumores metastásicos [8], con lo que el contexto local subraya la necesidad de mejores opciones. Cualquier extensión de este trabajo hacia el perfil molecular de pacientes peruanos requeriría datos propios, porque estos resultados provienen de líneas celulares.
Limitaciones. Primero, los datos corresponden a líneas celulares y no a pacientes, y estas pueden diferir de los tumores originales [28], aunque en general reproducen sus alteraciones oncogénicas principales [11]. Segundo, los paneles de genes difirieron entre tipos de cáncer y los genes no medidos se imputaron como 0, lo que puede introducir una señal asociada al panel y no a la biología. Tercero, las clases estuvieron desbalanceadas y no se incorporaron datos de número de copias ni de expresión. Cuarto, no se realizó búsqueda de hiperparámetros ni validación externa. Todas las métricas provienen de validación cruzada interna, que puede resultar optimista frente a datos no vistos [35]. Quinto, el análisis no incluyó la respuesta a fármacos (IC50), por lo que no se evaluó la relación entre mutaciones y tratamiento, aunque los recursos de GDSC permiten hacerlo [9-11,36]. Por todo ello, los resultados deben considerarse exploratorios.
Líneas futuras. Se recomienda construir un modelo binario para páncreas y evaluarlo con AUC-ROC, sensibilidad y especificidad. También convendría caracterizar las mutaciones (KRAS, TP53, CDKN2A, SMAD4) en las líneas pancreáticas, incorporar número de copias y expresión, y relacionar esas alteraciones con la sensibilidad a fármacos mediante los archivos de IC50 de GDSC. Una validación externa, idealmente con cohortes de pacientes, daría mayor solidez a las conclusiones.

V.	CONCLUSIONES
1.	Con el estado mutacional de 97 variables, los modelos alcanzaron una exactitud balanceada de 0,48 a 0,50 en un problema de 20 tipos tumorales, unas diez veces mejor que el azar, pero sin diferencias claras entre Random Forest y regresión logística.
2.	Las mutaciones y la MSI por sí solas no bastan para identificar con fiabilidad el tipo tumoral, porque muchos genes conductores, como TP53, PTEN y ARID1A, se alteran en casi todos los cánceres y no distinguen tejidos.
3.	Los tipos con firmas mutacionales propias (colorrectal, renal de células claras, melanoma y endometrio) se reconocieron mejor, mientras que los tumores escamosos y gastrointestinales se discriminaron deficientemente.
4.	El adenocarcinoma de páncreas se detectó con alta sensibilidad (0,87) y precisión moderada (0,62), lo que es coherente con el papel central de KRAS y TP53, aunque estos genes también se alteran en otros tumores.
5.	KRAS, BRAF, APC, PTEN y TP53 fueron las variables más informativas. Esta importancia refleja la capacidad de separar clases y no una relación causal.
6.	Los hallazgos son exploratorios, porque provienen de líneas celulares, con paneles de genes distintos, clases desbalanceadas y solo validación interna. Se recomienda un modelo específico para páncreas y la incorporación de datos de respuesta a fármacos para abordar la relación entre mutaciones y tratamiento.


REFERENCIAS

[1]	Ervik M, Laversanne M, Lam F, Colombet M, Ferlay J, Filho AM, et al. Global Cancer Observatory: Cancer Today. Pancreas fact sheet (2024 estimates, version 1.0) [Internet]. Lyon: International Agency for Research on Cancer; 2026 [citado 2026 dic 28]. Disponible en: https://gco.iarc.who.int/media/globocan/factsheets/cancers/13-pancreas-fact-sheet.pdf
[2]	Waddell N, Pajic M, Patch AM, Chang DK, Kassahn KS, Bailey P, et al. Whole genomes redefine the mutational landscape of pancreatic cancer. Nature. 2015;518(7540):495-501. doi:10.1038/nature14169
[3]	Bailey P, Chang DK, Nones K, Johns AL, Patch AM, Gingras MC, et al. Genomic analyses identify molecular subtypes of pancreatic cancer. Nature. 2016;531(7592):47-52. doi:10.1038/nature16965
[4]	O'Reilly EM, Wainberg ZA, Hendifar AE, Borad MJ, Pietrantonio F, Pant S, et al. Daraxonrasib or chemotherapy in previously treated metastatic pancreatic cancer. N Engl J Med. 2026. doi:10.1056/NEJMoa2605555
[5]	Dana-Farber Cancer Institute. FDA approves daraxonrasib for metastatic pancreatic cancer following landmark clinical trial led by Dana-Farber [Internet]. EurekAlert; 2026 [citado 2026 dic 28]. Disponible en: https://e3.eurekalert.org/news-releases/1141648
[6]	International Agency for Research on Cancer. Peru: Global Cancer Observatory fact sheet, GLOBOCAN 2022 [Internet]. Lyon: IARC; 2024 [citado 2026 dic 28]. Disponible en: https://gco.iarc.who.int/media/globocan/factsheets/populations/604-peru-fact-sheet.pdf
[7]	Cancer Research UK. Pancreatic cancer statistics [Internet]. London: Cancer Research UK; [citado 2026 dic 28]. Disponible en: https://www.cancerresearchuk.org/health-professional/cancer-statistics/statistics-by-cancer-type/pancreatic-cancer
[8]	Targarona J, Rivero L, Coayla G, Roman G, Rivas D, Legua S, et al. Sobrevida del adenocarcinoma ductal de páncreas. Rev Gastroenterol Peru. 2023;43(4):300-8. doi:10.47892/rgp.2023.434.1532
[9]	Garnett MJ, Edelman EJ, Heidorn SJ, Greenman CD, Dastur A, Lau KW, et al. Systematic identification of genomic markers of drug sensitivity in cancer cells. Nature. 2012;483(7391):570-5. doi:10.1038/nature11005
[10]	Yang W, Soares J, Greninger P, Edelman EJ, Lightfoot H, Forbes S, et al. Genomics of Drug Sensitivity in Cancer (GDSC): a resource for therapeutic biomarker discovery in cancer cells. Nucleic Acids Res. 2013;41(Database issue):D955-61. doi:10.1093/nar/gks1111
[11]	Iorio F, Knijnenburg TA, Vis DJ, Bignell GR, Menden MP, Schubert M, et al. A landscape of pharmacogenomic interactions in cancer. Cell. 2016;166(3):740-54. doi:10.1016/j.cell.2016.06.017
[12]	Breiman L. Random forests. Mach Learn. 2001;45(1):5-32. doi:10.1023/A:1010933404324     
[13]	Vogelstein B, Papadopoulos N, Velculescu VE, Zhou S, Diaz LA Jr, Kinzler KW. Cancer genome landscapes. Science. 2013;339(6127):1546-58. doi:10.1126/science.1235122
[14]	Kandoth C, McLellan MD, Vandin F, Ye K, Niu B, Lu C, et al. Mutational landscape and significance across 12 major cancer types. Nature. 2013;502(7471):333-9. doi:10.1038/nature12634
[15]	Bailey MH, Tokheim C, Porta-Pardo E, Sengupta S, Bertrand D, Weerasinghe A, et al. Comprehensive characterization of cancer driver genes and mutations. Cell. 2018;173(2):371-85.e18. doi:10.1016/j.cell.2018.02.060
[16]	Hoadley KA, Yau C, Hinoue T, Wolf DM, Lazar AJ, Drill E, et al. Cell-of-origin patterns dominate the molecular classification of 10,000 tumors from 33 types of cancer. Cell. 2018;173(2):291-304.e6. doi:10.1016/j.cell.2018.03.022
[17]	Cancer Genome Atlas Network. Comprehensive molecular characterization of human colon and rectal cancer. Nature. 2012;487(7407):330-7. doi:10.1038/nature11252
[18]	Davies H, Bignell GR, Cox C, Stephens P, Edkins S, Clegg S, et al. Mutations of the BRAF gene in human cancer. Nature. 2002;417(6892):949-54. doi:10.1038/nature00766
[19]	Cancer Genome Atlas Network. Genomic classification of cutaneous melanoma. Cell. 2015;161(7):1681-96. doi:10.1016/j.cell.2015.05.044
[20]	Cancer Genome Atlas Research Network. Comprehensive molecular characterization of clear cell renal cell carcinoma. Nature. 2013;499(7456):43-9. doi:10.1038/nature12222
[21]	Kandoth C, Schultz N, Cherniack AD, Akbani R, Liu Y, Shen H, et al. Integrated genomic characterization of endometrial carcinoma. Nature. 2013;497(7447):67-73. doi:10.1038/nature12113
[22]	Le DT, Uram JN, Wang H, Bartlett BR, Kemberling H, Eyring AD, et al. PD-1 blockade in tumors with mismatch-repair deficiency. N Engl J Med. 2015;372(26):2509-20. doi:10.1056/NEJMoa1500596
[23]	Cortes-Ciriano I, Lee S, Park WY, Kim TM, Park PJ. A molecular portrait of microsatellite instability across multiple cancers. Nat Commun. 2017;8:15180. doi:10.1038/ncomms15180
[24]	Olivier M, Hollstein M, Hainaut P. TP53 mutations in human cancers: origins, consequences, and clinical use. Cold Spring Harb Perspect Biol. 2010;2(1):a001008. doi:10.1101/cshperspect.a001008
[25]	Prior IA, Hood FE, Hartley JL. The frequency of Ras mutations in cancer. Cancer Res. 2020;80(14):2969-74. doi:10.1158/0008-5472.CAN-19-3682
[26]	Jones S, Zhang X, Parsons DW, Lin JC, Leary RJ, Angenendt P, et al. Core signaling pathways in human pancreatic cancers revealed by global genomic analyses. Science. 2008;321(5897):1801-6. doi:10.1126/science.1164368
[27]	Raphael BJ, Hruban RH, Aguirre AJ, Moffitt RA, Yeh JJ, Stewart C, et al. Integrated genomic characterization of pancreatic ductal adenocarcinoma. Cancer Cell. 2017;32(2):185-203.e13. doi:10.1016/j.ccell.2017.07.007
[28]	Domcke S, Sinha R, Levine DA, Sander C, Schultz N. Evaluating cell lines as tumour models by comparison of genomic profiles. Nat Commun. 2013;4:2126. doi:10.1038/ncomms3126
[29]	Barretina J, Caponigro G, Stransky N, Venkatesan K, Margolin AA, Kim S, et al. The Cancer Cell Line Encyclopedia enables predictive modelling of anticancer drug sensitivity. Nature. 2012;483(7391):603-7. doi:10.1038/nature11003
[30]	Ghandi M, Huang FW, Jané-Valbuena J, Kryukov GV, Lo CC, McDonald ER 3rd, et al. Next-generation characterization of the Cancer Cell Line Encyclopedia. Nature. 2019;569(7757):503-8. doi:10.1038/s41586-019-1186-3
[31]	Soh KP, Szczurek E, Sakoparnig T, Beerenwinkel N. Predicting cancer type from tumour DNA signatures. Genome Med. 2017;9(1):104. doi:10.1186/s13073-017-0493-2
[32]	Jiao W, Atwal G, Polak P, Karlic R, Cuppen E, PCAWG Tumor Subtypes and Clinical Translation Working Group, et al. A deep learning system accurately classifies primary and metastatic cancers using passenger mutation patterns. Nat Commun. 2020;11(1):728. doi:10.1038/s41467-019-13825-8
[33]	Strobl C, Boulesteix AL, Zeileis A, Hothorn T. Bias in random forest variable importance measures: illustrations, sources and a solution. BMC Bioinformatics. 2007;8:25. doi:10.1186/1471-2105-8-25
[34]	He H, Garcia EA. Learning from imbalanced data. IEEE Trans Knowl Data Eng. 2009;21(9):1263-84. doi:10.1109/TKDE.2008.239
[35]	Varma S, Simon R. Bias in error estimation when using cross-validation for model selection. BMC Bioinformatics. 2006;7:91. doi:10.1186/1471-2105-7-91
[36]	Costello JC, Heiser LM, Georgii E, Gönen M, Menden MP, Wang NJ, et al. A community effort to assess and improve drug sensitivity prediction algorithms. Nat Biotechnol. 2014;32(12):1202-12. doi:10.1038/nbt.2877
