---
key: K45::XTM.vuio[glossary.content.statistics.occupancy.howCalculated]
---
XTM registra la ocupación histórica cuando un vehículo de pasajeros o de carga termina de subir y empieza a desplazarse hacia su siguiente parada. La muestra pertenece al segmento dirigido que comienza en la parada de salida.

Cada segmento tiene seis franjas: **00:00–04:00**, **04:00–08:00**, **08:00–12:00**, **12:00–16:00**, **16:00–20:00** y **20:00–24:00**. **Hora actual** selecciona la franja que contiene la hora de simulación actual. **Media diaria** es la media simple de las franjas no obsoletas.

## Suavizado sesgado a picos

Una muestra por encima del valor guardado lo sustituye de inmediato. Una muestra inferior mezcla el 70% del valor anterior con el 30% de la nueva. La capacidad sigue la misma regla. Así se muestra rápido un pico de afluencia, mientras que salidas más tranquilas reiteradas reducen el historial de forma gradual.

Una franja se vuelve obsoleta cuando su última muestra es anterior a ayer. Las franjas obsoletas aparecen como huecos en el gráfico y se excluyen de medias, rangos del listado y clasificaciones. Los valores de mapa faltantes u obsoletos aparecen actualmente como 0%.

![Historial de ocupación de segmento con seis franjas de cuatro horas y la media diaria no obsoleta](coui://xtm.k45/UI/images/xtm-linear-map-segment-detail.jpg)
