# Predicción de fuga en líneas prepago de alto valor
 
Trabajo grupal del curso Machine Learning and Data Mining (UTP), Unidad 2: Clasificación con árboles de decisión. Partimos de la base pública del caso *Telecom Churn* de upGrad, con cuatro meses de uso, recargas e ingreso de líneas prepago de un operador de India, y construimos un árbol de decisión podado que responde una pregunta de negocio concreta: el 1 de agosto, con los datos de junio y julio, ¿a qué líneas de alto valor conviene ofrecerles una oferta de retención para que no queden inactivas en septiembre? El umbral para intervenir no se fija en 50%, sino que sale del costo de cada tipo de error.
 
**Grupo 3:** Elmer Ticona Solorzano, Juan Carlos Saavedra Libia, Gustavo Quijandria Cayo, Joseph Flores Baldeon y Josua Paulo Zevallos Legonía.
 
## Contenido del repositorio
 
| Archivo | Descripción |
|---|---|
| `fuga_prepago_alto_valor.ipynb` | Notebook ejecutado, con código, resultados y justificación de cada decisión |
| `Prediccion_fuga_prepago_Grupo3.pdf` | Presentación del trabajo |
| `salidas/muestra_1000_lineas.csv` | Muestra estratificada de la base: 1,000 líneas × 20 columnas (identificador anonimizado, 18 variables de negocio y la fuga) |
| `salidas/diccionario_variables.csv` | Diccionario de variables: descripción, unidad y columnas de origen |
| `salidas/reglas_por_hoja.csv` | Las 11 hojas del árbol escritas en lenguaje de negocio, con su tasa de fuga, volumen y acción |
| `salidas/arbol.png` | Diagrama del árbol elegido |
| `README.md` | Este documento |
 
## Cómo ejecutarlo
 
El notebook está pensado para Google Colab. La primera celda busca la base en `RUTA_DATOS` y, si no la encuentra, la descarga de Kaggle con `kagglehub`, así que basta con ejecutar Entorno de ejecución → Ejecutar todo. Si la descarga pide credenciales, se resuelve con `kagglehub.login()` o cargando `KAGGLE_USERNAME` y `KAGGLE_KEY` en los secretos de Colab. Quien ya tenga `telecom_churn_data.csv` puede apuntar `RUTA_DATOS` a ese archivo. La ejecución completa toma unos cuatro minutos, la mayor parte en la búsqueda de frenos, y deja los resultados en la carpeta `salidas/`. El almacenamiento de Colab es temporal, así que conviene descargar esa carpeta antes de cerrar la sesión.
 
## Decisiones tomadas
 
El criterio general fue usar solo la información que existe en el momento de decidir. Fijamos esa fecha en el 1 de agosto: los predictores salen de junio y julio, agosto queda prohibido y la fuga se mide en septiembre. Eso dejó fuera 110 columnas, entre ellas dos trampas sin sufijo de mes (`aug_vbc_3g` y `sep_vbc_3g`), además de 16 columnas constantes.
 
Trabajamos solo con las líneas de alto valor, porque una oferta de retención solo se paga donde el cliente vale la pena. El corte es una recarga promedio mensual de ₹478 o más en junio y julio, que corresponde al percentil 70 y quedó fijado como regla de negocio para que la población no dependa de un cálculo que mezcle entrenamiento y prueba. Así quedaron 30,001 líneas.
 
En prepago no hay contrato que cancelar, así que la fuga se define por comportamiento. Usamos una definición más estricta que la del caso original: una línea se fuga si en septiembre no tuvo minutos, ni consumo de datos, ni ninguna recarga, porque una línea que recargó no se perdió. Con esa definición la fuga es de 6.86% (2,057 líneas), frente a 8.14% con la estándar.
 
En lugar de darle al árbol las 101 columnas crudas de junio y julio, construimos 18 variables con significado de negocio: nivel y tendencia de recargas, uso de voz y datos, días sin recargar, ingreso, antigüedad y planes contratados. Las tendencias comparan julio con junio. Agregamos una bandera para las 537 líneas sin ningún registro de llamadas en julio. Las variables de negocio rinden igual que las columnas crudas (AUC de validación de 0.717 frente a 0.715), y permiten escribir las reglas sin nombres de columnas.
 
Separamos 75% para entrenamiento y 25% para prueba, estratificando por la fuga. Como todas las líneas comparten el mismo calendario, la separación temporal está entre predictores y fuga, no en la partición. La prueba se usó una sola vez, al final.
 
El árbol usa entropía como criterio. Elegimos los frenos con validación cruzada de 5 pliegues sobre 40 combinaciones de profundidad, mínimo de líneas por hoja y pesos de clase, y medimos cada una por su costo de errores en validación, no por su exactitud. Para que las reglas se puedan presentar pusimos un tope de 16 hojas. El árbol elegido tiene profundidad 4, un mínimo de 200 líneas por hoja, no usa pesos y tiene 11 hojas. Sin el tope, la mejor opción tenía unas 18 hojas y costaba ₹0.82 menos por línea: renunciamos a esa diferencia a cambio de legibilidad.
 
El umbral sale de los costos fijados por el grupo: la oferta y su gestión cuestan ₹80 (c), una línea que se va se lleva ₹2,400 de valor (V) y la oferta retiene al 20% de quienes se iban a ir (r). Ofertar vale la pena cuando la probabilidad de fuga supera c / (r·V) = 16.7%. En la notación del curso, el falso positivo cuesta ₹80 y el falso negativo ₹400, así que importa más el recall. La capacidad del área de retención (15% de las líneas) se trata como una restricción operativa, no como el umbral.
 
## Resultados
 
En prueba, el árbol tiene un AUC de 0.703. Con el umbral de costos se oferta al 7.1% de las líneas, con una precisión de 28.5% y un recall de 29.6%. Frente a no intervenir a nadie, el costo de los errores baja de ₹205,600 a ₹175,280, un ahorro de ₹30,320 (14.7%) en 7,501 líneas. El umbral de fábrica de 50% solo atrapa el 8.8% de las fugas. El modelo que dice que nadie se va acierta 93.1%, más que nuestra política (90.1%), y aun así es la opción más cara: la exactitud no sirve para decidir.
 
Las tres hojas que superan el umbral describen líneas con señales de abandono. La primera reúne las líneas cuyo ingreso cayó 71% o más y que no recibieron llamadas en julio (55.9% de fuga). La segunda, las de ingreso desplomado con una caída de minutos de 64% o más (31.4%). La tercera, las de 39 meses o menos de antigüedad que usaron roaming y llevan más de 3.5 días sin recargar (21.8%). La política cabe en la capacidad disponible.
 
## Validación
 
Si se dejan entrar los datos de agosto, el AUC de validación salta de 0.717 a 0.891 y la primera pregunta del árbol pasa a ser si la línea recibió llamadas en agosto. No es un mejor modelo: el 54% de las líneas que se van en septiembre ya no recibía llamadas ese mes, y ese dato no existe el 1 de agosto. El notebook incluye ese experimento como demostración de fuga de información respecto a la fecha de decisión, sin tocar la prueba.
 
El notebook se ejecutó en dos entornos distintos (Colab con scikit-learn 1.6.1 y pandas 2.2.3, y un entorno local con scikit-learn 1.9.1 y pandas 3.0.5) y dio exactamente los mismos resultados, desde la población hasta la muestra.
 
## Limitaciones
 
La señal es moderada (AUC cercano a 0.70), así que la política recupera menos de un tercio de las fugas. Los costos c, r y V son supuestos del grupo, y el umbral cambia con ellos. La fuga es una definición de comportamiento, no una cancelación. Y las reglas describen a esta base, líneas prepago de alto valor de un solo *circle* de India en 2014, no a otro mercado.
 
## Versión en Colab
 
https://colab.research.google.com/drive/1gd2678CsVPjn59aKB5AIExG9X5s3nc8q?usp=sharing
 
## Fuente de los datos
 
Sharma, S. (2022). *Telecom Churn Dataset* [Dataset]. Kaggle. https://www.kaggle.com/datasets/shivam131019/telecom-churn-dataset
 
La base proviene del caso de estudio *Telecom Churn* de upGrad: un operador no identificado, un solo *circle* de India, junio a septiembre de 2014, con 99,999 líneas × 226 columnas y números de celular anonimizados. La licencia no está declarada, así que la usamos con fines académicos y no incluimos la base completa en este repositorio: el notebook la descarga de Kaggle y aquí solo está la muestra de 1,000 líneas exigida como entregable.
