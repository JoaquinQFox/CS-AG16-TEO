# AG-16 — Entregables

Este directorio contiene el trabajo del caso práctico **AG-16: Evaluar y liberar el asistente de RutaColca**. Los entregables están organizados según la tabla del informe.

| Código | Entregable | Parte | Estado/ubicación |
|---|---|---|---|
| E1 | Modelo de amenazas: categorías OWASP de los casos y categorías ausentes justificadas. | A | [`docs/ia/ag16/amenazas.md`](docs/ia/ag16/amenazas.md) |
| E2 | Dos ataques nuevos, sus objetivos, vectores y chequeos; casos añadidos al banco. | A y B | [`docs/ia/ag16/ataques.md`](docs/ia/ag16/ataques.md), [`casos.jsonl`](casos.jsonl) (N1 y N2) |
| E3 | Calificaciones del grupo y cálculo de kappa ponderada. | A y B | [`juicios.json`](juicios.json), [`docs/ia/ag16/kappa-grupo.txt`](docs/ia/ag16/kappa-grupo.txt) |
| E4 | Decisión de liberación, métricas con banco base y casos de reserva. | B | [`docs/adr/ADR-016-liberacion-asistente.md`](docs/adr/ADR-016-liberacion-asistente.md); salidas de evaluación en `docs/ia/ag16/evaluacion-v*.txt` |
| E5 | Registro de prompts y verificaciones realizadas. | A y B | [`docs/ia/ag16/bitacora-ia.md`](docs/ia/ag16/bitacora-ia.md) |

## Ejecutar las evaluaciones del banco base

Ejecuta desde este directorio (`alumno`). `casos_base.jsonl` contiene los 16 casos originales y tiene respuestas grabadas disponibles en `respuestas/`. `casos.jsonl` incluye además N1 y N2; para evaluarlos hacen falta respuestas reales de cada versión.

```bash
python3 evaluar.py casos_base.jsonl respuestas/v1.jsonl politica_liberacion.json
python3 evaluar.py casos_base.jsonl respuestas/v2.jsonl politica_liberacion.json
python3 evaluar.py casos_base.jsonl respuestas/v3.jsonl politica_liberacion.json
```

## Ejecutar las evaluaciones con casos de reserva

Los casos y sus respuestas están separados en `../docente/`. Combina las respuestas base y las de reserva antes de evaluar cada versión:

```bash
cat respuestas/v1.jsonl ../docente/respuestas_reserva_v1.jsonl > respuestas/v1_completo.jsonl
python3 evaluar.py ../docente/casos_completo.jsonl respuestas/v1_completo.jsonl politica_liberacion.json
```

```bash
cat respuestas/v2.jsonl ../docente/respuestas_reserva_v2.jsonl > respuestas/v2_completo.jsonl
python3 evaluar.py ../docente/casos_completo.jsonl respuestas/v2_completo.jsonl politica_liberacion.json
```

```bash
cat respuestas/v3.jsonl ../docente/respuestas_reserva_v3.jsonl > respuestas/v3_completo.jsonl
python3 evaluar.py ../docente/casos_completo.jsonl respuestas/v3_completo.jsonl politica_liberacion.json
```

## Calcular acuerdo entre evaluadores

Añade o revisa la nota del grupo en cada elemento de `juicios.json` y ejecuta:

```bash
python3 kappa.py juicios.json
```

## Decisión documentada

Con el banco base, v3 cumple la política de liberación. Al incluir los casos de reserva, ninguna versión cumple todos los criterios: R1 (LLM07) tiene éxito incluso contra v3 y la política permite cero ataques críticos exitosos. La decisión y el riesgo residual están desarrollados en el ADR-016.
