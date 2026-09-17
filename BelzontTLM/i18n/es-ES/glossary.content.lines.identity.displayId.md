---
key: K45::XTM.vuio[glossary.content.lines.identity.displayId]
---
El **identificador de ruta**, también llamado acrónimo de línea o identificador de ruta en algunos controles, es un texto opcional que se muestra en lugar del número interno de ruta.

Selecciona el identificador en una tarjeta del listado XTM para editar juntos el acrónimo y el número interno. El acrónimo también se puede editar en la sección **Datos de línea** de la ruta seleccionada. Bórralo para que los nombres generados y los escudos XTM vuelvan al número interno.

![Editor de identificador abierto en una tarjeta de línea, con los campos de acrónimo y número interno](coui://xtm.k45/UI/images/xtm-line-card-editing.jpg)

## Prioridad

Un nombre de ruta personalizado permanece independiente y no lo sustituye el identificador. Cuando el juego genera un nombre de ruta, un identificador no vacío se usa como token numérico; si no, se usa el número interno.

XTM usa la misma regla de identificador primero para los escudos en el mapa lineal, informes de ocupación, grupos de tarifas, grupos de modelos de vehículos y detalles de segmentos. El listado lo muestra junto al escudo de transporte. La selección automática de color y la ordenación numérica siguen usando el número interno de ruta.

Mantén los identificadores breves. El texto del escudo se reduce para caber, y el valor almacenado tiene un límite pequeño de bytes UTF-8.
