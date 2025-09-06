## Leave-One-Out Cross-Validation (LOOCV)

Se entrena el modelo con todas las observaciones menos una, que se usa para validación.
Se repite el proceso para todas las observaciones, promediando los errores para estimar el desempeño final.

Ventajas:
Reduce la variabilidad de los resultados al usar todas las muestras para entrenamiento y validación.
Resultados reproducibles porque no depende de una separación aleatoria.

Desventajas:
Muy costoso computacionalmente (requiere entrenar el modelo N veces).
Riesgo de overfitting, ya que se entrena casi siempre con todo el dataset.
Excepciones: en regresión por mínimos cuadrados o polinomial, el cálculo puede ser más eficiente.

## K-Fold Cross-Validation

Divide el dataset en k grupos; se entrena con k-1 y se valida con 1, repitiendo el proceso k veces.
Se promedian los errores de las k iteraciones para obtener la estimación final.

Ventajas frente a LOOCV:
Menor coste computacional (solo k iteraciones; normalmente k = 5 o 10).
Mejor balance entre bias y varianza:
LOOCV tiene bajo bias pero alta varianza por la alta correlación entre los conjuntos de entrenamiento.
K-Fold reduce la varianza al tener conjuntos de entrenamiento menos solapantes, manteniendo un bias aceptable.

Considerado más recomendable que LOOCV en la mayoría de los casos por su eficiencia y menor riesgo de overfitting.

Informacion basada en 
(https://cienciadedatos.net/documentos/30_cross-validation_oneleaveout_bootstrap)

## ¿Son aplicables estas estrategias al dataset elegido?
Teniendo en cuenta que el data set que se utilizo en este proyecto: cancer_Data.csv, es pequeño, tanto K-Fold como LOOCV son muy útiles, porque permiten que cada muestra contribuya al entrenamiento y a la validación. Porque si el dataset fuera muy grande LOOCV puede ser computacionalmente costoso (entrenar N veces). En ese caso, K-Fold con un K razonable (por ejemplo, 5 o 10) es más eficiente.

## ¿Qué beneficios tendrían frente al esquema de validación
tradicional (train/val/test)?
Train/Val/Test: aunque este es el que he usado en los modelos que he realizado, solo un split puede no representar bien la distribución del dataset.
En cambio: K-Fold / LOOCV: 
- Reduce el sesgo de la división de datos.
- Permite evaluar el modelo en todas las muestras.
- Da métricas más robustas y confiables.
- En datasets pequeños, evita desperdiciar información.



