PREDICCIÓN DE CANCER DE MAMA CON MODELOS DE ML Y DP.

1. Análisis preliminar del problema

En este dataset nos encontramos con un problema de clasificación binaria: predecir si un tumor es maligno (M) o benigno (B). Donde tenemos 569 filas y 33 columnas, de las cual la nombrada "diagnosis" será el target, con valores M (Malignant = maligno) y B (Benign = benigno).
Se hizo una caracterización de las variables de la siguiente manera: 
Numéricas continuas: todas las medidas (ej: radius_mean, area_worst, etc.)
Categóricas: diagnosis (nuestro target).
ID: id (numerica, pero se elimina).
Columna vacía: Unnamed: 32 (se elimina).

PROTOCOLO DE DE ADQUISICIÓN DE DATOS: 
Este dataset proviene del Wisconsin Breast Cancer Dataset (WBCD).
Se basa en imágenes digitalizadas de una aspiración con aguja fina (FNA) de una masa mamaria, en esta el médico utiliza una aguja hueca muy fina adherida a una jeringa para extraer (aspirar) una pequeña cantidad de tejido o líquido de la región que causa sospecha. Luego se examina la muestra de la biopsia para saber si tiene células cancerosas, así lo afirma Radiological Society of North America (2019).
De las imágenes se extraen características (radio, textura, perímetro, área, suavidad, etc.) calculadas sobre los núcleos celulares.
