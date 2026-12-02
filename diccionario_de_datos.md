# Diccionario de datos

Conjunto: `data/raw/OsNRAMP5_simulaciones_iones.xlsx` · **240 registros × 33 columnas** · 4 hojas

Cada registro es **una simulación independiente**: un ion divalente situado en el poro de una variante de OsNRAMP5, con los contactos que establece con los diez residuos coordinantes del canal y la energía libre de unión resultante.

> Los datos son **simulados con fines didácticos**. Reproducen la lógica fisicoquímica del sistema (teoría HSAB, saturación energética, cooperatividad entre residuos y penalización geométrica) pero no proceden de experimentos ni de dinámica molecular real.

---

## Diseño experimental

Factorial completo y balanceado: **6 variantes × 4 iones × 10 réplicas = 240**.

Las 10 réplicas de cada celda **no son copias**: cada una es una configuración de contactos distinta, con su propio ΔG. Hay **238 valores de ΔG distintos en 240 filas**.

---

## Hoja `Simulaciones` (240 × 33)

### Identificación

| Columna | Tipo | Valores | Descripción |
|---|---|---|---|
| `Proteína` | Categórica | WT, M235A, M235L, A232V, D60A, S248A | Variante simulada. **No entra al modelo**: es la identidad de la mutación y permitiría memorizar en vez de aprender. |
| `Ion` | Categórica | Cd, Fe, Mn, Zn | Ion divalente simulado. Entra al modelo codificado en 4 columnas binarias. |

### Descriptores de contacto (10 columnas, una por residuo)

| Columna | Tipo | Rango | Descripción |
|---|---|---|---|
| `Met53`, `Asp60`, `Gly62`, `Asn63`, `Thr66`, `Gln69`, `Asp225`, `Ala232`, `Met235`, `Ser248` | Binaria | 0 / 1 | 1 si el residuo coordina al ion en esa simulación; 0 si no. |

### Energía de cada contacto (10 columnas)

| Columna | Tipo | Unidad | Descripción |
|---|---|---|---|
| `<Residuo>F (kcal/mol)` — p. ej. `Met235F (kcal/mol)` | Continua | kcal/mol | Energía del contacto. **Más negativa = más fuerte.** Vale exactamente `0.0` cuando no hay contacto. |

### Distancia ion–residuo (10 columnas)

| Columna | Tipo | Unidad | Descripción |
|---|---|---|---|
| `<Residuo>D (Å)` — p. ej. `Met235D (Å)` | Continua | ångström | Distancia mínima entre el ion y el residuo. Con contacto ≈ 2.0–3.3 Å; sin contacto > 3.6 Å. |

### Variable objetivo

| Columna | Tipo | Unidad | Rango observado | Descripción |
|---|---|---|---|---|
| `ΔG_unión (kcal/mol)` | Continua | kcal/mol | −33.7 a +7.5 | Energía libre de unión del ion a esa variante en esa configuración. **Más negativa = unión más favorable.** Un valor positivo significa unión termodinámicamente desfavorable. |

**Estadísticos:** media −15.88 · mediana −17.56 · desviación 9.82 · IQR/1.35 = 9.08 · asimetría γ₁ = 0.67 · curtosis γ₂ = −0.37.

---

## Variables derivadas (creadas en el notebook, no están en el Excel)

Calculadas **fila por fila** con sumas y mínimos sobre las columnas de esa misma simulación, de modo que no mezclan información entre registros.

| Variable | Fórmula | Significado |
|---|---|---|
| `n_contactos` | Σ de las 10 binarias | Número de coordinación del ion |
| `E_total` | Σ de las 10 energías | Energía de interacción acumulada |
| `d_min` | mín. de las 10 distancias | Proximidad del contacto más cercano |
| `n_S` | `Met53 + Met235` | Contactos con **azufre** (ligando blando) |
| `n_O` | `Asp60 + Asn63 + Asp225 + Gln69 + Thr66 + Ser248` | Contactos con **oxígeno** (ligando duro) |
| `E_S` | Σ energías de los residuos de azufre | Contribución del azufre a la unión |
| `E_O` | Σ energías de los residuos de oxígeno | Contribución del oxígeno a la unión |
| `Afinidad_reducida` | `1` si `ΔG_unión > −15`, si no `0` | Objetivo de la Tarea B. Clase positiva = la mutación debilitó la unión (39.6 % de los registros) |

---

## Hoja `Mutaciones`

Una fila por variante, con el residuo sustituido y su papel en el diseño.

| Variante | Residuo afectado | Papel |
|---|---|---|
| **WT** | — | Silvestre, referencia para el cálculo de ΔΔG |
| **M235A** | Met235 → Ala | Elimina el tioéter. Candidato principal |
| **M235L** | Met235 → Leu | Conserva el volumen, elimina el azufre |
| **A232V** | — (cambio de volumen) | Modifica la geometría del poro sin tocar un coordinante |
| **D60A** | Asp60 → Ala | Elimina un oxígeno coordinante. Control de inespecificidad |
| **S248A** | Ser248 → Ala | Residuo periférico. **Control negativo** |

---

## Hojas `Resumen` y `Leyenda`

`Resumen` contiene tablas dinámicas con los promedios por variante e ion. `Leyenda` documenta la nomenclatura de las columnas. Ninguna de las dos se usa en el análisis: el notebook lee únicamente la hoja `Simulaciones` y, para mostrarla, la hoja `Mutaciones`.

---

## Química del sistema (teoría HSAB)

La selectividad del poro depende del balance entre dos tipos de ligando:

| Ion | Carácter HSAB | Ligando preferido | Residuos |
|---|---|---|---|
| **Cd²⁺** | Blando | Azufre (tioéter) | Met53, **Met235** |
| **Mn²⁺** | Duro | Oxígeno (carboxilato, amida) | Asp60, Asn63, Asp225, Gln69, Thr66 |
| Fe²⁺, Zn²⁺ | Intermedio | Mixto | Ambos grupos |

Los datos reproducen esa firma: Met235 coordina al Cd²⁺ en el 55 % de las simulaciones y al Mn²⁺ solo en el 18 %, mientras que Asp60 hace lo contrario.

---

## Archivo de salida

`data/processed/predicciones_OsNRAMP5.csv` — **200 filas** (las 5 mutaciones no silvestres × 4 iones × 10 réplicas), generado al ejecutar el notebook.

| Columna | Descripción |
|---|---|
| `Proteína`, `Ion` | Identificación de la interacción |
| `ΔG real (kcal/mol)` | Valor observado en la simulación |
| `ΔG predicho (kcal/mol)` | Predicción de XGBoost, con esa mutación **excluida** del entrenamiento |
| `Error absoluto` | Diferencia en valor absoluto entre ambos |
