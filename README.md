# Territorio acústico de Grallaria ridgelyi · V13

https://jocoacoustics.github.io/analisis_preliminar_jocotoco_2026/

## Cambio científico principal

- Anclas: `confidence >= 0.20`.
- Apoyos: cualquier `confidence >= 0.05`.
- Se comparan una corona y multicorona continua Voronoi–Delaunay.
- Una corona exterior solo entra mediante una cadena positiva contigua; el primer fallo detiene esa rama.
- Tolerancias sincronizadas: 1, 5, 10, 15, 30, 45 y 60 s.
- Supervivencia Kaplan–Meier, hazard espacial y modelos censurados para el alcance operacional.
- Codetección binomial monotónica y análisis de confianza condicionada por distancia.
- Superficies 50/95 % actualizadas con pesos leave-one-day-out de supervivencia.
- Mezcla bayesiana espacio-temporal para territorios; HDBSCAN queda como auditoría.
- Protocolos simulados sobre eventos consolidados.

## Resultados de la ejecución

- Eventos: 294
- Multi-sensor continuos: 8
- Territorios persistentes candidatos: 3
- Patrón: Múltiples territorios acústicos candidatos con actividad concurrente.
- Cota inferior de fuentes: 4
- Protocolo recomendado: 60/0

Abra `index.html` mediante un servidor HTTP local o GitHub Pages.
