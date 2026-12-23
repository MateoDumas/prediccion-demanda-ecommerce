# Predicción de demanda en un e-commerce

¿Se puede predecir cuántas unidades se venden en una compra a partir del precio, el producto, la categoría y el mes? Es el proyecto final del curso **Machine Learning** de Talento Tech (Buenos Aires, 2026).

**Respuesta: con estos datos, no.** Ninguno de los tres modelos que entrené le ganó a predecir siempre el promedio.

![Comparación de modelos](imagenes/comparacion_modelos.png)

## Resultados

| Modelo | MAE en test | R² en test | MAE en validación cruzada |
|---|---|---|---|
| **Promedio (referencia)** | **2,45** | **0,00** | **2,20** |
| Regresión lineal | 2,49 | -0,03 | 2,24 |
| Random Forest | 2,64 | -0,24 | 2,53 |
| Gradient Boosting | 2,68 | -0,24 | 2,49 |

El MAE es el error promedio, en unidades: cuanto más bajo, mejor. Un R² de 0 o negativo indica que el modelo no mejora a predecir el promedio.

## Qué hice

1. **Exploración y limpieza:** eliminé 20 duplicados, completé valores vacíos y revisé valores atípicos por producto. Quedaron 500 registros.
2. **Preparación:** escalado, codificación de variables categóricas y selección de 10 variables.
3. **Modelado:** comparé regresión lineal, Random Forest y Gradient Boosting.
4. **Evaluación:** 20% de los datos para test, validación cruzada de 5 particiones y una referencia simple.

## Qué aprendí

- **Comparar siempre contra algo simple.** Sin la referencia, un error de 2,49 unidades puede parecer razonable.
- **Un modelo más complejo no compensa la falta de información.** Las variables casi no tienen relación con la cantidad, y los modelos de árboles dieron peor que la regresión lineal.

![Predicho contra real](imagenes/predicho_vs_real.png)

## Limitaciones y próximos pasos

- Los datos son sintéticos. El siguiente paso sería repetir el proceso con datos reales.
- El escalado y la selección de variables se hicieron antes de separar los datos de test. Lo correcto es incluirlos en un `Pipeline` de scikit-learn.
- Se podría probar con la demanda semanal por producto en lugar de la cantidad por compra.

## Cómo ejecutarlo

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook TPI_Machine_Learning_Dumas_Mateo.ipynb
```

## Archivos

| Archivo | Contenido |
|---|---|
| [`TPI_Machine_Learning_Dumas_Mateo.ipynb`](TPI_Machine_Learning_Dumas_Mateo.ipynb) | Proyecto completo |
| `datos_ventas_originales.csv` | Ventas sin limpiar (520 registros) |
| `datos_marketing_originales.csv` | Datos de marketing, usados solo en la exploración |
| `datos_ventas_limpios.csv` | Ventas después de la limpieza |
| `X_train.csv`, `X_test.csv`, `y_train.csv`, `y_test.csv` | Datos de entrenamiento y test |

## Autor

Mateo Dumas · [LinkedIn](https://www.linkedin.com/in/mateo-dumas/)
