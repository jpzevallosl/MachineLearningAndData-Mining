# Segmentación de líneas prepago de alto valor

Trabajo grupal del curso Machine Learning and Data Mining (UTP), Unidad 3: Introducción al aprendizaje no supervisado (clustering). Seguimos con la base de la Unidad 2, el caso público *Telecom Churn* de upGrad, y con la misma población: las 30,001 líneas prepago de alto valor de un operador de India. En la Unidad 2 un árbol de decisión nos dijo a qué líneas ofrecerles retención. Aquí respondemos la pregunta que quedaba abierta: ¿qué perfiles de uso existen entre esas líneas y qué oferta le conviene a cada uno? Ninguna línea trae su tipo, así que los grupos salen del comportamiento observado, con K-means y agrupamiento jerárquico.

**Grupo 3:** Elmer Ticona Solorzano, Juan Carlos Saavedra Libia, Gustavo Quijandria Cayo, Joseph Flores Baldeon y Josua Paulo Zevallos Legonía.

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `segmentacion_prepago_alto_valor.ipynb` | Notebook ejecutado, con código, resultados y justificación de cada decisión |
| `salidas/muestra_1000_lineas_segmentadas.csv` | Muestra estratificada por segmento: 1,000 líneas × 14 columnas (identificador anonimizado, 6 variables del agrupamiento, 6 de contexto y el segmento asignado) |
| `salidas/diccionario_variables.csv` | Diccionario de variables: descripción, unidad, columnas de origen y si la variable agrupa o solo describe |
| `README.md` | Este documento |

Al ejecutarse, el notebook genera además en `salidas/` la tabla de segmentos (`perfil_segmentos.csv`) y sus siete gráficos en PNG. No se versionan porque se regeneran en cada ejecución y ya están dentro del notebook.

## Cómo ejecutarlo

El notebook está pensado para Google Colab y se abre directo desde este repositorio:

https://colab.research.google.com/github/jpzevallosl/MachineLearningAndData-Mining/blob/unidad3_algoritmo_nosupervisado_clusterizacion/segmentacion_prepago_alto_valor.ipynb

La primera celda busca la base en `RUTA_DATOS` y, si no la encuentra, la descarga de Kaggle con `kagglehub`, así que basta con Entorno de ejecución → Ejecutar todo. Si la descarga pide credenciales, se resuelve con `kagglehub.login()` o cargando `KAGGLE_USERNAME` y `KAGGLE_KEY` en los secretos de Colab. Quien ya tenga `telecom_churn_data.csv` puede apuntar `RUTA_DATOS` a ese archivo. Solo usa librerías que Colab ya trae instaladas. La ejecución completa toma alrededor de un minuto con 2 núcleos y deja los resultados en la carpeta `salidas/`. El almacenamiento de Colab es temporal, así que conviene descargar esa carpeta antes de cerrar la sesión.

## ¿Sirve la base para un ejercicio de clustering?

Fue lo primero que evaluamos, antes de interpretar ningún grupo. La respuesta es que sí, con dos matices.

| Criterio | Evidencia | Lectura |
|---|---|---|
| Filas comparables | 30,001 líneas, una por fila, medidas en los mismos dos meses | Cumple |
| Variables numéricas | 6 variables de uso, sin vacíos | Cumple |
| Escala común | Sin escalar, dos variables aportan 89% de la distancia | No cumple: se corrige estandarizando |
| Sin valores extremos | Asimetría de hasta 8.2; con logaritmo baja a 1.5 | No cumple: se corrige con logaritmo |
| Estructura | Silueta de 0.27, frente a 0.20 en una copia barajada de la base | Cumple a medias: hay grupos, con fronteras difusas |
| Estabilidad | 99.3% de las líneas repite grupo al entrenar con otra mitad de la base | Cumple |
| Tamaño manejable | 450 millones de pares de líneas | K-means sí; el jerárquico, solo con una muestra |

El primer matiz es que la base necesita preparación: sin logaritmo y sin estandarizar, K-means agrupa por niveles de consumo de datos y menos de la mitad de las líneas queda en el mismo grupo. El segundo es de fondo: una silueta de 0.27 es baja. Los grupos no son islas separadas sino zonas más densas de una misma nube, así que usamos los segmentos como una forma ordenada y estable de dividir la base para decidir ofertas, no como tipos naturales de cliente.

La muestra de 1,000 líneas de la Unidad 2 no servía para esto: sus 18 variables se diseñaron para predecir la fuga (tendencias de julio frente a junio) y no para describir perfiles de uso, y al agruparlas la silueta no pasa de 0.15 con tres o más grupos. Por eso el notebook vuelve a la base completa y construye sus propias variables.

## Decisiones tomadas

Cada fila es una línea prepago de alto valor, la misma población de la Unidad 2: recarga promedio mensual de ₹478 o más en junio y julio.

Describimos cada línea con seis variables de uso, promediadas entre junio y julio para que un mes atípico pese menos: minutos salientes, minutos entrantes, porcentaje de los minutos salientes que va a larga distancia nacional, consumo de datos, número de recargas y minutos en roaming. Dejamos fuera del agrupamiento el monto de recarga y el ARPU, que miden valor y no forma de uso, la antigüedad y la fuga de septiembre. Esas variables se usan al final para describir a cada grupo sin haber influido en cómo se formó.

Sí hace falta escalar, a diferencia del caso de clase, donde todas las variables eran porcentajes del día. Aplicamos logaritmo a las cinco variables de volumen, porque K-means resume con promedios y los consumos extremos arrastran los centros, y luego estandarizamos las seis para que pesen lo mismo.

Usamos distancia euclidiana. Sobre las variables escaladas ordena los pares casi igual que la Manhattan (correlación de rangos de 0.97), y es la distancia que minimizan los dos algoritmos de la unidad.

K-means segmenta toda la base, con 50 arranques y semilla fija. El agrupamiento jerárquico compara todos los pares, así que lo aplicamos con enlace de Ward sobre una muestra de 2,000 líneas, como contraste. De los cuatro enlaces probados, Ward fue el único que entregó grupos de tamaño utilizable: el simple deja 1,995 de las 2,000 líneas en un solo grupo.

Elegimos k = 5. Es lo que indica el codo: hasta ahí cada grupo nuevo reduce la inercia en 13% o más, y desde el sexto, cerca de 8%. La silueta es casi la misma con 4 y con 5 grupos y cae con 6. Entre 4 y 5 decidió la interpretación: con k = 5 se separan 4,430 líneas que hablan mucho y no navegan, que con k = 4 quedaban repartidas y que piden otra oferta.

## Resultados

| Segmento | Líneas | Perfil (medianas al mes) | Acción sugerida | Fuga en septiembre |
|---|---|---|---|---|
| Solo datos | 3,012 (10.0%) | 3 minutos salientes y 712 MB; 71% de su recarga va a datos | Paquete de datos mensual con renovación; las ofertas de minutos no le sirven | 11.3% |
| Datos y voz local | 10,294 (34.3%) | 210 minutos salientes, 2% a larga distancia, y 591 MB | Combo de datos con minutos locales | 4.1% |
| Voz local sin datos | 4,430 (14.8%) | 606 minutos salientes y 386 entrantes, 90% sin datos; 45 meses de antigüedad | Bolsa de minutos locales y un primer paquete de datos de prueba | 3.9% |
| Larga distancia | 6,729 (22.4%) | 1,009 minutos salientes, 91% a larga distancia; 14 recargas de ₹50 | Bolsa de larga distancia nacional, con bono por recargar montos mayores | 9.8% |
| Viajeros | 5,536 (18.5%) | 87 minutos en roaming, 582 salientes, 68% a larga distancia | Paquete de roaming nacional que incluya minutos de larga distancia | 8.4% |

La fuga de septiembre no participó en el agrupamiento y aun así va de 3.9% a 11.3% según el segmento, con 6.9% en toda la base. Las dos unidades se complementan: el árbol dice a qué líneas ofrecerles retención y el segmento dice qué ofrecerles.

## Validación

Los grupos se repiten: al entrenar K-means por separado en dos mitades de la base, 99.3% de las líneas cae en el mismo segmento. Ward y K-means coinciden en 80.6% de la muestra de 2,000 líneas, y entre 64% y 86% al repetir con otras diez muestras. Reconocen los mismos perfiles y discrepan en los bordes. No es una validación independiente, porque ambos usan las mismas variables y la misma distancia: muestra cuánto depende el resultado del método.

El notebook se ejecutó en tres entornos locales distintos (scikit-learn 1.4.1 con pandas 2.1.4, scikit-learn 1.6.1 con pandas 2.2.3, y scikit-learn 1.10.0 con pandas 3.1.2) y dio exactamente los mismos resultados, desde las tablas hasta la muestra.

## Limitaciones

Los segmentos son una partición útil de una nube continua: 3.1% de las líneas queda más cerca de otro segmento que del suyo, y una línea de frontera puede cambiar de grupo con otro método o con otra muestra. La elección de variables es del grupo y condiciona el resultado: las seis pesan lo mismo y tres de ellas describen la voz. Las acciones son hipótesis de negocio, porque la base no registra cómo respondió ninguna línea a una oferta. La relación con la fuga es descriptiva, no causal. Y los perfiles describen a esta base, líneas prepago de alto valor de un solo *circle* de India en 2014, no a otro mercado.

## Fuente de los datos

Sharma, S. (2022). *Telecom Churn Dataset* [Dataset]. Kaggle. https://www.kaggle.com/datasets/shivam131019/telecom-churn-dataset

La base proviene del caso de estudio *Telecom Churn* de upGrad: un operador no identificado, un solo *circle* de India, junio a septiembre de 2014, con 99,999 líneas × 226 columnas y números de celular anonimizados. La licencia no está declarada, así que la usamos con fines académicos y no incluimos la base completa en este repositorio: el notebook la descarga de Kaggle y aquí solo está la muestra de 1,000 líneas exigida como entregable.
