# Análisis del dataset Fish Market

Análisis exploratorio y regresión lineal para evaluar en qué medida la longitud de un pez permite predecir su peso.

**Autor:** Antonio Miguel Rodriguez Basilico Narducci

## Datos

- 159 ejemplares de 7 especies: Bream, Roach, Whitefish, Parkki, Perch, Pike y Smelt.
- Variables numéricas: `Weight` (g), `Length1`, `Length2`, `Length3`, `Height` y `Width` (cm).

## Contenido del análisis

1. Resumen estadístico de las variables numéricas.
2. Asimetría y curtosis de `Weight`.
3. Visualizaciones: histograma del peso, boxplot por especie, frecuencia por especie y relación longitud-peso.
4. Regresión lineal simple (peso frente a longitud).

## Resultados principales

- `Weight` tiene asimetría positiva (1.09) y curtosis en exceso de 0.82. La media (398.33 g) supera bastante a la mediana (273 g).
- El dataset está desbalanceado: Perch (56) y Bream (35) suman más de la mitad de los ejemplares.
- La relación longitud-peso es curva, aproximadamente cúbica, y varía según la especie.

| Modelo | R² (test) |
|---|---|
| `Peso = -464.13 + 32.44 × Longitud` | 0.8116 |

## Limitaciones

A pesar del R², el modelo predice pesos negativos en peces muy pequeños y subestima los más pesados (por encima de 900 g).

## Próximos pasos

- Aplicar una transformación logarítmica o polinómica.
- Incorporar `Height`, `Width` y la especie, comparando con el R² ajustado.
