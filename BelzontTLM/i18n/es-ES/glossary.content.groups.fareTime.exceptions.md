---
key: K45::XTM.vuio[glossary.content.groups.fareTime.exceptions]
---
Usa **Excepciones horarias** cuando la tarifa deba diferir de la por defecto durante parte del día. **Añadir excepción** crea un rango de una hora en la primera hora sin cubrir y copia la tarifa por defecto redondeada.

Configura Inicio, Fin y Tarifa. Las horas van de 0 a 23 y ambos extremos están incluidos: de 7 a 9 se aplica de 07:00 a 09:59.

El inicio no puede ser posterior al fin, y los rangos no pueden cruzar la medianoche. Usa dos excepciones para un periodo nocturno. Las excepciones no pueden solaparse; como los extremos son inclusivos, los rangos que comparten una hora también entran en conflicto.

XTM admite como máximo 20 excepciones. Los rangos inválidos muestran una advertencia y bloquean el guardado de todos los cambios del grupo actual hasta corregirlos o eliminarlos.

Pon la tarifa de una excepción en **0** para viaje gratuito durante ese rango.

![Excepciones horarias con rangos de pago y gratuitos](coui://xtm.k45/UI/images/xtm-fare-group-hour-exceptions.jpg)
