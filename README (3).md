### README


# Clasificador de noticias con TF-IDF · AG News

## Descripción
Baseline de clasificación supervisada de texto sobre AG News (4 categorías:World", "Sports", "Business", "Sci/Tech).
Pipeline: carga -> preprocesamiento -> TF-IDF -> modelo -> evaluación.

## Cómo reproducir
pip install -r requirements.txt
jupyter notebook notebook.ipynb   # Kernel -> Restart & Run All

## Decisiones técnicas
- **Vectorización:** TF-IDF con ngram_range=(1, 2), max_features=30,000  (explorado en validación).
- **Sin fuga de datos:** el vectorizador se ajusta solo con el train; el test se usa una vez, al final.
- **Modelo:** SVM lineal.
**Justificación:**
Mejor rendimiento global: Lidera tanto en F1 macro (0.902) como en Accuracy (0.902), superando la barrera del 90%.
Excelente balance de eficiencia: Tarda solo 0.343 segundos en entrenar, lo cual es muy veloz y escala perfectamente con matrices dispersas de TF-IDF.

En espacios de alta dimensionalidad y dispersión léxica (como los generados por unigramas y bigramas en TF-IDF), los hiperplanos de margen máximo de SVM suelen encontrar mejores fronteras de decisión que los modelos lineales probabilísticos.

Modelo final seleccionado:SVM lineal, maximiza la separación de clases con el F1 macro más alto (0.900) y un tiempo de ajuste altamente eficiente.

## Resultados

modelo                  F1 macro (val)	accuracy (val)	segundos fit
Naive Bayes	            -   0.893	     -    0.894	     -     0.014
Regresión Logística	    -   0.888	     -    0.888	     -     4.223
**SVM lineal	          -   0.902	     -    0.902	     -     0.137

## Análisis de errores
Categorías que más cuestan: Sport y World entre sí, pero incluso se observa que las demas categorias son mas propensas a confundirse con las categorias World o Sport. Se confunden entre sí porque comparten vocabulario como:
Ejemplos de 'Sports' predichos como 'World':

- Bullying ZCU is cleared of racism. WHILE Zimbabwe #39;s international playing future hangs in the balance, the Zimbabwe Cricket Union has been cleared of racism by the International Cricket Council.
- Cycling: Ulmer #39;s scorching times in secret rides. New Zealand #39;s star cyclist, Sarah Ulmer, last week rode under world record time twice in an hour during a secret training session in France.
- Agent: Extortion Plot Targeted Sheffield (AP). AP - New York Yankees slugger Gary Sheffield and his wife were the targets of a blackmailer who claimed to have embarrassing sexual videotapes of her and
- Schilling, Morris face tall task. So what will Curt Schilling do for an encore tonight? Take the mound without a flu shot? Five days after baseball #39;s most inspiring comeback that didn #39;t involv
- UPDATE 2-Cricket-Malik reported for suspect action. Cricket-ICC clears Zimbabwe Cricket Union of racism October 17, 2004 14:05:37 LAHORE, Pakistan, Oct 17 (Reuters) - A special report by an Internatio


Cómo mejorarlo: trigramas, embeddings, más limpieza.
