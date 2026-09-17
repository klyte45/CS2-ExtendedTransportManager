---
key: K45::XTM.vuio[glossary.content.map.advanced.lap]
---
**Tiempo estimado de ida y vuelta** en **Estadísticas avanzadas** estima cuántos minutos de juego necesita un vehículo para completar la ruta una vez.

XTM suma la duración de pathfinding de cada segmento de ruta que tiene datos de camino, escala ese total con un factor de estimación fijo y añade un pequeño margen fijo por parada. El resultado se convierte a minutos de juego usando la duración del día de la ciudad.

Es una estimación de planificación a partir de datos de camino, no una medición de vueltas reales de vehículos. Los segmentos sin datos de camino se omiten, así que las rutas incompletas pueden infraestimar el resultado. Combínalo con el número de vehículos al razonar sobre intervalos; el panel no calcula el intervalo por ti.

![Estadísticas avanzadas de Datos de línea con el tiempo estimado de ida y vuelta visible](coui://xtm.k45/UI/images/xtm-sip-advanced-line-data.jpg)
