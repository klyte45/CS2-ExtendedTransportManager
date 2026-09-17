---
key: K45::XTM.vuio[glossary.content.start.settings.localization]
---
## Traducciones integradas

XTM carga el inglés como idioma base para cada configuración regional del juego admitida. El paquete actual también contiene traducciones CSV al portugués (Brasil) y al coreano.

Cuando falta una clave traducida o está en blanco, se usa el valor CSV en inglés.

## Archivos CSV

El **i18n.csv** principal contiene columnas de idioma. Un archivo de idioma aparte, como **ko-KR.csv**, solo se usa cuando ese idioma no tiene columna en el archivo principal.

Los archivos CSV están separados por tabulaciones y requieren una fila de encabezado. Mantén sin cambios los marcadores de posición de formato, como las llaves. Usa las secuencias literales \n y \t cuando un valor CSV necesite un salto de línea o una tabulación.

## Cuerpos del glosario en Markdown

Las entradas largas del glosario usan un archivo Markdown por clave en **i18n/en-US**. Otros idiomas pueden superponer entradas individuales en su propia carpeta de idioma. Si falta un archivo Markdown traducido, se conserva automáticamente el cuerpo en inglés.

Cada archivo Markdown requiere un frontmatter con **key:** o **entry:** seguido de la clave de localización ensamblada.

Los cuerpos Markdown se cargan después de las entradas CSV, así que un archivo Markdown anula un valor CSV con la misma clave.

## Probar traducciones

Usa **Ir a la carpeta de traducciones** para abrir el directorio i18n instalado de XTM. Tras editar un archivo, usa **Recargar traducciones** para eliminar y reconstruir todas las fuentes de localización de XTM sin reiniciar el juego.

![Página de opciones con la carpeta de traducciones y los botones de recarga junto a los accesos al foro, repositorio y carpeta de registro](coui://xtm.k45/UI/images/xtm-settings-localization-support.jpg)

Si el texto ya abierto no se actualiza visualmente, cierra y vuelve a abrir ese panel tras recargar.
