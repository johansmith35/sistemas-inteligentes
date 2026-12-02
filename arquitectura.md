# Arquitectura del flujo de análisis

Guía técnica del recorrido completo, del Excel a las predicciones.

---

## Diagrama general

```
          data/raw/OsNRAMP5_simulaciones_iones.xlsx
                        240 simulaciones
                               │
          ┌────────────────────┴────────────────────┐
          │ BLOQUE 1  Revisión estadística          │  describe · γ₁/γ₂ · VIF · Spearman
          │ BLOQUE 2  Control de calidad            │  24 reglas · 3 métodos de outliers
          │           Experimento de imputación     │  mediana vs KNN vs MICE
          └────────────────────┬────────────────────┘
                               │
                    BLOQUE 3 · preparación
          7 variables derivadas  +  definición de las 2 tareas
                               │
          ┌────────────────────┴────────────────────┐
     TAREA A (regresión)                   TAREA B (clasificación)
     objetivo: ΔG_unión                    objetivo: Afinidad_reducida
          │                                         │
   split 80/20 estratificado            split 80/20 estratificado
   por variante × ion                   por clase
          │                                         │
  ┌───────┴────────┐                      ┌─────────┴───────┐
  │  Pipeline      │                      │  Pipeline       │
  │  KFold(5)      │                      │  StratifiedKFold(5) │
  │  MLP · XGBoost │                      │  MLP · XGBoost  │
  └───────┬────────┘                      └─────────┬───────┘
          │                                         │
  MAE·RMSE·MedAE·R²            Acc·BalAcc·F1·MCC·ROC-AUC·PR-AUC
  + tiempos de cómputo                 + matrices de confusión
          │                                         │
          └────────────────────┬────────────────────┘
                               │
                 OBJETIVO 2 · dejar una mutación fuera
            ranking de selectividad · Spearman ρ
                               │
           data/processed/predicciones_OsNRAMP5.csv
```

---

## Los pasos del pipeline

Todo el preprocesamiento vive dentro de un único objeto `Pipeline` de scikit-learn.

### Paso 1 — Entrada

**37 variables numéricas** (10 binarias de contacto + 10 energías + 10 distancias + 7 derivadas) y **1 categórica** (`Ion`).

La columna `Proteína` **se excluye a propósito**. Es la identidad de la variante: si entrara, el modelo podría memorizar el ΔG medio de cada mutante en vez de aprender la relación fisicoquímica. Al excluirla, la mutación influye solo a través de los contactos que modifica, y eso es lo que hace posible el Objetivo 2.

### Paso 2 — `ColumnTransformer`: dos ramas en paralelo

| Rama | Transformador | Qué hace |
|---|---|---|
| Numéricas (37) | `StandardScaler` | Lleva cada variable a media 0 y desviación 1 |
| Categórica (1) | `OneHotEncoder` | Convierte `Ion` en 4 columnas de 0 y 1: Cd, Fe, Mn, Zn |

El escalado es **obligatorio para la red neuronal**, que depende de las magnitudes: sin él, una distancia de hasta 12 Å pesaría más que una variable binaria de 0 o 1 solo por su tamaño. XGBoost es invariante a transformaciones monótonas y no lo necesita, pero se mantiene el mismo pipeline para que la comparación sea equitativa.

### Paso 3 — Concatenación

Las dos ramas se unen en una matriz de **41 columnas** (37 escaladas + 4 del one-hot), lista para entrenar.

### Paso 4 — Modelo

`MLPRegressor` / `MLPClassifier` o `XGBRegressor` / `XGBClassifier`, como último paso del mismo `Pipeline`.

---

## Por qué importa que los cuatro pasos vayan juntos

Si el escalado se ajustara **antes** de partir los datos, la media y la desviación se calcularían con el conjunto de prueba incluido, y esa información se filtraría al modelo. Al estar dentro del `Pipeline`, en cada una de las 5 particiones de la validación cruzada el escalado **se reajusta usando únicamente los datos de entrenamiento de esa partición**.

Las tres barreras contra la fuga de datos:

1. **Fuera la identidad de la variante.** `Proteína` no entra al modelo.
2. **Partición antes de tocar nada.** El 20 % se aparta y no se usa para escalar, elegir hiperparámetros ni decidir el modelo. Se emplea una sola vez, al final.
3. **Preprocesamiento dentro del `Pipeline`.** Las 7 variables derivadas, además, se calculan fila por fila, así que tampoco mezclan información entre simulaciones.

---

## Validación

| Tarea | Partición | Estratificación | Validación cruzada |
|---|---|---|---|
| A — Regresión | 80/20 | por `Proteína × Ion` (24 estratos) | `KFold(5, shuffle=True)` |
| B — Clasificación | 80/20 | por clase | `StratifiedKFold(5, shuffle=True)` |

**Objetivo 2 — dejar una mutación fuera.** Un esquema distinto y más exigente: se saca una variante completa (sus 40 simulaciones) del entrenamiento, se entrena con las cinco restantes y se le pide predecir la que falta. Se repite para las cinco mutaciones no silvestres. Mide la capacidad real de extrapolar a una mutación nunca observada.

---

## Elección de la arquitectura de la red

Dos experimentos encadenados, ambos con validación cruzada de 5 particiones sobre el conjunto de entrenamiento:

1. **Tamaño** — cinco configuraciones: (8), (16), (32), (64) y (32, 16). Gana **(32, 16)**: 48 neuronas ocultas y 1889 parámetros, con MAE de 1.188.
2. **Activación** — las cuatro de scikit-learn con ese tamaño fijo:

   | Función | Ecuación | MAE CV |
   |---|---|---|
   | `identity` | f(x) = x | 1.940 |
   | `logistic` | f(x) = 1 / (1 + e⁻ˣ) | 1.401 |
   | `tanh` | f(x) = (eˣ − e⁻ˣ) / (eˣ + e⁻ˣ) | 1.564 |
   | **`relu`** | f(x) = máx(0, x) | **1.188** |

   `identity` es matemáticamente equivalente a una regresión lineal, así que su fila mide **cuánto se gana por usar una red no lineal**: casi un 40 %.

---

## Métodos descartados y por qué

| Método | Motivo |
|---|---|
| CNN, MobileNet, YOLO | Diseñados para imágenes, con estructura espacial. Estos datos son una tabla. |
| Modelos lineales como predictor final | Se conservan como **control**: la activación `identity` cumple ese papel y muestra que la relación no es aditiva. |
| Random Forest, SVM, CART | El trabajo se limitó deliberadamente a dos métodos para profundizar en ambos en vez de comparar superficialmente seis. |
