# Datos

| Carpeta | Contenido |
|---|---|
| `raw/` | `OsNRAMP5_simulaciones_iones.xlsx` — conjunto original, 240 registros × 33 columnas, 4 hojas (51 KB) |
| `processed/` | `predicciones_OsNRAMP5.csv` — 200 predicciones generadas al ejecutar el cuaderno |

El archivo pesa 51 KB, muy por debajo del límite de GitHub, así que se versiona directamente: no hace falta ningún script de descarga.

**Cada fila del Excel es una interacción individual**: una variante de la proteína, un ion y una configuración de contactos concreta, con su propio ΔG de unión. Hay 238 valores de ΔG distintos en 240 filas.

La descripción completa de cada columna está en [`../docs/diccionario_de_datos.md`](../docs/diccionario_de_datos.md).

> Los datos son **simulados con fines didácticos**: reproducen la lógica fisicoquímica del sistema pero no son resultados experimentales.
