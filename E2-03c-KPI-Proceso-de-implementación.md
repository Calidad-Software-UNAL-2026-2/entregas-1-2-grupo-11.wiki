# Entrega 2 — Paso 3c — KPI del proceso de Implementación

---

## 1. Identificación del proceso

- *Proceso:* Implementación (6.4.7).
- *Caracterización en la Entrega 1:* [[07d-Proceso-Implementacion]].
- *Por qué fue crítico:* El proceso es una causa raíz técnica porque concentra el 34,9 % de la ruta crítica mediante las actividades [ACT-08] y [ACT-09]. Incluye además las actividades subcríticas [ACT-12] a [ACT-14]. Alberga el riesgo de máxima exposición [RSG-02] y otros riesgos relacionados con autonomía, cobertura, geocercas, notificaciones, OTA, sincronización y privacidad. Además, materializa los requisitos técnicos de calidad de firmware, backend y aplicaciones móviles.

## 2. Objetivo GQM

"Analizar el proceso de Implementación con el propósito de controlarlo y mejorarlo con respecto a su cumplimiento programado, calidad de salida y trazabilidad desde el punto de vista del equipo de desarrollo y gestión del proyecto, en el contexto de PetTracker."

> *Objetivo:* Mantener bajo control la construcción de los componentes de software y firmware para entregar, dentro del cronograma, componentes completos, trazables y listos para ser recibidos por el proceso de Verificación.

## 3. Preguntas

| # | Pregunta | Origen |
|---|---|---|
| P1 | ¿Las actividades de implementación finalizan dentro de las fechas planificadas sin comprometer la ruta crítica? | [ACT-08], [ACT-09], [ACT-12], [ACT-13], [ACT-14] y [RSG-02] |
| P2 | ¿Los componentes implementados llegan a Verificación completos y sin defectos bloqueantes conocidos? | [RSG-09], [RSG-10], RNF-01, RNF-02, RNF-04, RNF-05 y RNF-17 |
| P3 | ¿Existe trazabilidad completa entre requisitos, contratos de interfaz, código, versiones candidatas y defectos conocidos? | RNF-01 a RNF-18, RI-01 a RI-09, [ACT-10] y [ACT-15] |

## 4. KPI

| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| KPI-1 — Cumplimiento de cierre de implementación | P1 | Número de actividades de implementación cerradas en la fecha programada / Número total de actividades de implementación programadas × 100. Las actividades consideradas son [ACT-08], [ACT-09], [ACT-12], [ACT-13] y [ACT-14]. Una actividad se considera cerrada cuando sus componentes están empaquetados y tienen la documentación mínima requerida. | Porcentaje | 100 % | < 90 % | [ACT-08] y [ACT-09] no tienen holgura en la ruta crítica. Por ello, todos los entregables deberían cerrarse a tiempo. Se fijó 90 % como umbral tolerante, equivalente a que como máximo una actividad pierda su fecha comprometida. |
| KPI-2 — Primera aceptación de paquetes candidatos | P2 | Número de paquetes `fw-rc o platform-app-rc aceptados por Verificación sin devolución bloqueante / Número total de paquetes candidatos enviados × 100`. La devolución se registra como bloqueante cuando obliga a corregir el código o repetir el paquete antes de continuar. | Porcentaje | 100 % | < 90 % | Las dos ramas deben entregar versiones reproducibles y completas a [ACT-10] y [ACT-15]. La meta es evitar retrabajo, y el umbral 90 % permite detectar desviaciones cuando al menos un paquete presenta defectos repetidos o bloqueantes. |
| KPI-3 — Cobertura de trazabilidad de implementación | P3 | Número de elementos implementados vinculados a un requisito o contrato de interfaz / Número total de elementos implementados incluidos en la línea base × 100. Los elementos incluyen módulos, pull requests, componentes compilados, versiones candidatas y defectos encontrados. | Porcentaje | 100 % | < 95 % | Una implementación sin trazabilidad puede dejar requisitos sin realizar o producir código fuera de alcance. Se espera cobertura total para ambas ramas. El umbral 95 % permite detectar y corregir omisiones antes de integrar el sistema. |

> *Nota:* Estos KPI miden el funcionamiento del proceso de Implementación: cumplimiento de actividades, calidad de los entregables y trazabilidad. No miden directamente características del producto final.