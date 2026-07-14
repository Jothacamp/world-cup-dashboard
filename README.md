# Dashboard: Estadísticas históricas de los Mundiales de Fútbol (1930-2022)

Proyecto de portafolio de análisis de datos. Explora las 22 ediciones completas de la Copa del Mundo masculina de la FIFA para responder preguntas como quién ha metido más goles en la historia, qué Mundial fue el más "violento" en tarjetas rojas, y cómo ha evolucionado el nivel ofensivo del torneo.

## Contenido
- `world_cup_dashboard.ipynb`: notebook con el análisis completo (EDA, visualizaciones, conclusiones).
- `data/world_cups.csv`: dataset por torneo: sede, campeón, finalista, partidos, goles, goles/partido, goleador del torneo, tarjetas rojas.
- `data/top_scorers_alltime.csv`: goleadores históricos acumulados de todos los Mundiales.

## Principales hallazgos
- Qatar 2022 tiene el récord de goles totales (172), pero Suiza 1954 sigue siendo el más ofensivo por partido (5.38 goles/partido).
- Miroslav Klose es el goleador histórico acumulado (16 goles en 4 mundiales), seguido de Ronaldo Nazario (15) y Gerd Müller (14).
- Alemania 2006 es el Mundial con más tarjetas rojas de la historia (28).
- Brasil lidera el historial de títulos (5), seguido de Alemania e Italia (4 cada uno).

## Fuentes
FIFA/IOC oficial, Statista, Transfermarkt (goles y goleadores); Wikipedia *List of FIFA World Cup red cards* y The Analyst/Opta (tarjetas rojas). El sistema de tarjetas se introdujo recién en 1970, por lo que no hay datos comparables de tarjetas rojas para 1930-1966.

**Nota:** el Mundial 2026 está en curso al momento de este análisis y se excluyó del dataset por no estar finalizado.
