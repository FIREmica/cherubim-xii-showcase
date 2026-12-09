# Demostración conceptual — de una prueba fallida a una propuesta revisable

> **Escenario ilustrativo con datos ficticios.** No es una demostración en vivo, una captura del motor privado, un caso real de cliente ni una integración funcional con GitHub.

Imaginemos que un desarrollador encuentra una prueba unitaria fallida en una aplicación de ejemplo. El objetivo es comprender el fallo y proponer una corrección sin conceder acceso de escritura irrestricto a la IA.

![Flujo ilustrado de revisión con datos ficticios](assets/supervised-workflow.svg)

## 1. Definir el objetivo

**Tarea:** investigar una prueba ficticia de validación.
**Permitido:** analizar el resultado de ejemplo y proponer una modificación.
**No permitido:** desplegar, acceder a secretos, modificar archivos ajenos al problema ni fusionar código.

Los roles de planificación y conocimiento organizarían la tarea, separando las evidencias de las hipótesis.

## 2. Diagnosticar antes de proponer

| Evidencia ficticia | Observación de ejemplo |
| --- | --- |
| Resultado esperado | Rechazar una entrada vacía |
| Resultado observado | Se acepta la entrada vacía |
| Alcance | Una prueba de validación ficticia |
| Hipótesis | Falta una comprobación eficaz de entrada vacía |

La hipótesis no se trata como causa confirmada. Haría falta examinar la implementación correspondiente.

## 3. Proponer una corrección acotada

Los roles de diagnóstico e ingeniería podrían sugerir revisar la condición de validación y añadir una prueba de regresión. Gobernanza revisaría el alcance permitido.

**Propuesta:** rechazar entradas vacías y añadir una prueba focalizada, previa confirmación de la hipótesis.

**Estado:** pendiente de aprobación humana. Esta demostración no ejecuta cambios, fusiones ni despliegues.

## 4. Evaluar y conservar el aprendizaje

Si se autorizara una implementación real, se compararían los resultados anteriores con la prueba de regresión. Se registrarían los recursos y los resultados, distinguiendo las hipótesis de las observaciones. El aprendizaje propuesto seguiría sujeto a controles de revisión y memoria.

## Qué existe realmente

El motor privado tiene evidencia interna de planificación supervisada, experimentos acotados con modelos locales, diagnóstico persistente, revisión de propuestas y memoria controlada. Este escenario de ingeniería es ilustrativo: la GitHub App y el flujo automatizado de pull requests todavía no están disponibles.

[Validación](VALIDATION.md) · [Roles](ARCHITECTURE.md) · [Solicitar acceso anticipado](https://github.com/FIREmica/cherubim-xii-showcase/issues/new?template=early-access.yml)

[English walkthrough](DEMO.md)
