---
key: K45::XTM.vuio[glossary.content.lines.listing.cards]
---
## Identidad y apariencia

La franja diagonal de color muestra el **identificador de ruta**. Un acrónimo no vacío tiene prioridad; si no, se muestra el número interno de ruta. Selecciona el identificador para editar ambos valores.

![Tarjeta de línea con la franja de identificador, escudo, nombre, tipo, estadísticas y franja de horario](coui://xtm.k45/UI/images/xtm-line-card-anatomy.jpg)

El pequeño escudo debajo muestra el icono de transporte. Su forma sigue el modo de transporte, las rutas de carga reciben una insignia de carga, y el servicio solo diurno, solo nocturno o desactivado recibe una insignia de estado de color.

Selecciona el escudo para abrir el selector de color. Elegir un color crea una anulación de color fijo. Cuando la ruta tiene una paleta asignada y la tarjeta reconoce una anulación fija, **Restaurar el color de la paleta** devuelve el control al coloreado automático.

Selecciona el nombre de la ruta para renombrarla in situ. Al salir del editor se confirma un nombre modificado y no vacío; Escape cancela la edición.

![Controles de edición de la tarjeta con el editor de identificador, el campo de nombre y el selector de color](coui://xtm.k45/UI/images/xtm-line-card-editing.jpg)

## Tipo y detalles

Debajo del nombre, la tarjeta identifica el tipo localizado de línea de pasajeros o ruta de carga. Selecciona **Detalles** para enfocar esa ruta y abrir su panel de información.

## Longitud, demanda y vehículos

Una tarjeta activada muestra la longitud de la ruta seguida de su estadística mensual de pasajeros o carga. Los valores de pasajeros se formatean como un recuento con la etiqueta de pasajeros del modo. Los valores de carga se formatean como un peso localizado.

La fila siguiente muestra el número de vehículos activos de la ruta y un rango histórico de ocupación. El rango es la ocupación efectiva mínima y máxima encontrada en las paradas de la ruta y en seis franjas de cuatro horas. Se ignoran las franjas anteriores a ayer.

El rango usa porcentajes con un decimal. Su color de fondo sigue el valor máximo, lo que facilita detectar rutas muy ocupadas. Una ruta nueva o sin historial usable puede mostrar **0.0%~0.0%**.

Las tarjetas desactivadas siguen mostrando la longitud de la ruta, pero ocultan la estadística de pasajeros o carga y sustituyen los datos de vehículos y ocupación por **Línea desactivada**.

## Controles de servicio

La franja inferior cambia la ruta directamente entre Día y noche, Solo día, Solo noche y Desactivada. El botón resaltado es el estado actual. Cambiar estos controles también actualiza qué filtro de estado de servicio incluye la tarjeta.
