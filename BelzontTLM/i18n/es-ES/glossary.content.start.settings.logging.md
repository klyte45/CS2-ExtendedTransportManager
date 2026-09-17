---
key: K45::XTM.vuio[glossary.content.start.settings.logging]
---
## Niveles de registro

**Normal** registra información ordinaria, advertencias y errores, y se recomienda para el juego habitual.

**Debug** añade mensajes de diagnóstico de las funciones de XTM. **Trace** añade actividad detallada de eventos, localización, serialización y procesamiento. **Verbose** es extremadamente ruidoso y solo debería usarse brevemente cuando se solicite.

Cada entrada del registro XTM incluye el identificador XTM, la versión completa del mod y el nivel del mensaje.

## Seguimientos de pila y ventanas emergentes de error

Los controles de seguimiento de pila y de ventanas emergentes de error están disponibles cuando se selecciona el registro Debug, Trace o Verbose. Los seguimientos de pila añaden detalle de ubicación de código a las excepciones registradas. Las ventanas emergentes de error permiten que los errores del registrador XTM aparezcan en la IU del juego.

Volver al registro Normal desactiva ambos efectos.

![Sección de registro de las opciones XTM con el selector de nivel, seguimientos de pila y ventanas emergentes de error](coui://xtm.k45/UI/images/xtm-settings-diagnostics.jpg)

## Informar de un problema

Anota la versión del mod, selecciona Debug, reproduce el problema una vez y usa **Ir a la carpeta de registro**. Envía el registro de XTM junto con los pasos que provocaron el problema y las versiones relevantes del juego y del mod.

Usa Trace solo cuando Debug no baste. Evita dejar Verbose activado. Devuelve el registro a Normal tras recopilar el informe.
