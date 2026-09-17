---
key: K45::XTM.vuio[glossary.content.groups.incompatibilities.external]
---
Para cada línea miembro, XTM espera que la lista de modelos de vehículos coincida exactamente con las composiciones del grupo, incluido el orden y los modelos principales y secundarios. Acciones del juego base u otro mod pueden entrar en conflicto al reescribir esa lista.

XTM comprueba periódicamente las líneas gestionadas y normalmente vuelve a aplicar las composiciones del grupo tras una discrepancia. Los conflictos de precio de billete se tratan por separado; este supervisor solo controla la selección de modelos.

## Límite de conflicto

**Tras la decimosexta discrepancia detectada, XTM deja de aplicar el grupo de modelos de vehículos en esa línea concreta.** Las primeras quince discrepancias pueden provocar una nueva aplicación; el resto de miembros siguen con normalidad.

Actualmente no hay ninguna advertencia de conflicto visible. Elimina o desactiva la fuente de los cambios conflictivos y, a continuación, edita el grupo o quita y vuelve a asignar la línea afectada para reanudar la aplicación. Recargar la ciudad también borra este estado de conflicto transitorio.
