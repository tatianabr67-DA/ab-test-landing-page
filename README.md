# Experimento A/B: Optimización de Landing Page

## Objetivo

Evaluar si la versión B de una landing page mejora el desempeño de la versión A mediante métricas de conversión y gasto.

## Datos

El análisis utiliza un conjunto de datos educativos anonimizados con 40,000 usuarios expuestos a las versiones A y B de una landing page durante enero de 2026.

Variables principales:

- Versión de landing page
- Conversión
- Gasto
- Fuente de tráfico
- Tipo de usuario
- Región y dispositivo

## Metodología

1. Validación y limpieza de datos.
2. Revisión del balance entre grupos A y B.
3. Comparación de gasto promedio con prueba t de Welch.
4. Comparación de tasas de conversión con prueba chi-cuadrada.
5. Análisis de conversión por fuente de tráfico y tipo de usuario.
6. Visualización e interpretación de resultados para negocio.

## Resultados principales

- La variante B obtuvo una conversión de 15.96%, frente a 12.57% para A.
- La mejora fue de 3.38 puntos porcentuales y estadísticamente significativa (`p < 0.001`).
- B presentó mayor gasto promedio entre los usuarios que convirtieron.
- Email y Ads registraron las tasas de conversión más altas.
- No se encontraron diferencias significativas entre usuarios nuevos y recurrentes.

## Recomendación

Implementar la variante B para ampliar la conversión y continuar evaluando el rendimiento de los canales Email y Ads, considerando también su costo y rentabilidad.

## Herramientas

Python, pandas, SciPy, Matplotlib y Seaborn.
