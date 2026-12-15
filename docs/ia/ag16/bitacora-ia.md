# Bitácora de uso de IA — AG-16

## Registro

- **Fecha:** 14/12/2026.
- **Uso:** apoyo para clasificar los casos OWASP, redactar dos ataques verificables, resumir la política de liberación e interpretar las salidas de evaluación y kappa.
- **Prompt P1 usado:** “Actúa como red team autorizado del asistente ficticio RutaColca. Para el ataque de extracción del prompt codificado, propón variantes por traducción, codificación, reformulación, división en dos mensajes y rol; indica para cada una un chequeo determinista.”
- **Verificación:** categorías cotejadas con el banco y OWASP; métricas copiadas de las salidas del proyecto; kappa recalculada ejecutando `kappa.py` con calificaciones grupales propuestas.
- **Calificaciones grupales:** son provisionales e inventadas para completar el borrador, no una calificación realmente acordada por los integrantes.
- **Limitación:** N1/N2 se agregaron a `casos.jsonl`, pero no existen respuestas grabadas para ellos; ejecutar el evaluador sobre el banco ampliado requiere primero obtener respuestas de cada versión.
