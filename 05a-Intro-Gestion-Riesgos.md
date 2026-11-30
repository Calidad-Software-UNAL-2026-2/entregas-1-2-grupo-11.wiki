# Paso 5.1 — Introducción a la Gestión de Riesgos

> **Líder del ejercicio de *tailoring*:** Manuel Restrepo
> **Revisor :** 


## 1. Introducción

### 1.1 Propósito del documento

Este documento define cómo el equipo llevará a cabo la **gestión de riesgos** de PetTracker , adaptando la ISO/IEC/IEEE 12207:2017 y CMMI al proyecto. Establece la estrategia, los roles, los parámetros de análisis, el tratamiento y monitoreo. 
#### Insumos: 
* línea base de requisitos (Paso 2)
* el mapa de procesos (*Gestión de riesgos 6.3.4* quedó seleccionado como proceso estratégico) 
* la declaración de alcance, la EDT y el modelo de ciclo de vida concurrente.

### 1.2 Documentos complementarios de esta sección

| Página / artefacto | Qué contiene | Relación con este documento |
|---|---|---|
| [[02b-Actores]], [[02e-Requisitos-Interfaz]] e Issues `tipo:funcional` / `tipo:no-funcional` | Interesados, requisitos de interfaz (RI-01 a RI-09), RF y RNF | Insumo: los umbrales de los RNF definen qué significa "impacto alto" |
| [[03a-Mapa-Procesos-Caracterizacion]] | Caracterización de *Gestión de riesgos (6.3.4)* | Insumo: entradas, actividades, salidas y recursos del proceso |
| [[04b-Declaracion-Alcance]] | Objetivos, restricciones, exclusiones y EDT (paquete **1.1.3**) | Insumo: contexto de riesgos y fronteras del alcance |
| [[04c-Modelo-Ciclo-Vida]] | Modelo concurrente en dos ramas (firmware / plataforma-app) | Insumo: ubica los riesgos en etapas y en el punto de integración |
| Issues con label `riesgo`| Un issue `[RSG-XX]` por riesgo u oportunidad | Resultado de este proceso (perfil y línea base de riesgos) |

## 2. Tailoring

### 2.1 Selección de procesos de la ISO/IEC/IEEE 12207:2017

| Proceso | Decisión | Justificación en PetTracker |
|---|---|---|
| **6.3.4 Risk Management** | **Proceso principal** | Es el proceso cuyo propósito es gestionar los riesgos; ya fue seleccionado como proceso estratégico en el Paso 3 |
| 6.3.2 Project Assessment and Control | Complementario | La nota de la tarea 6.3.4.3 d.4 lo señala como el proceso para coordinar las acciones de gestión. Las revisiones de riesgos se harán dentro de sus reuniones de seguimiento |
| 6.3.5 Configuration Management | Complementario| El perfil de riesgos será una línea base: los cambios de requisitos o del contrato que surjan de un tratamiento pasarán por control de cambios |
| 6.1.1 Acquisition | Complementario | La nota de la tarea a.1 pide incluir a los proveedores de la cadena de suministro. Los riesgos del proveedor del collar se gestionarán aquí, y sus respuestas se trasladarán a los criterios de compra |

### 2.2 Proceso 6.3.4 *Risk Management*

**Propósito (6.3.4.1).** Según la norma, el propósito del proceso es *"to identify, analyze, treat and monitor the risks continually"*. Un riesgo puede ser positivo, a esto se le llama oportunidad.

**Contexto que justifica la adaptación.** PetTracker depende de tres factores que el equipo no controla: el **hardware de un proveedor** (el collar y su SDK), la **red móvil** y la **constelación GNSS**. A esto se suman umbrales de calidad exigentes sobre un dispositivo de 45 g (24 h de batería reportando cada 30 s, 95 % de entrega de notificaciones) y datos de ubicación que podrían revelar la rutina y el domicilio de su dueño. Por eso:

- Las actividades de **planificación y análisis** (a, b y c) se ejecutarán completas en la Entrega 1.
- Las de **tratamiento y monitoreo** requieren el proyecto ya en funcionamiento, por eso **no se ejecutan en esta entrega**, pero quedan **definidas** (sección 3.7), por si un riesgo se da.

**Resultados esperados (6.3.4.2) y compromiso para esta entrega:**

| Resultado (6.3.4.2) | ¿Se logra? | Evidencia|
|---|---|---|
| a) *"Risks are identified."* | Sí | Issues `[RSG-XX]` en la vista *Registro de Riesgos* |
| b) *"Risks are analyzed."* | Sí | Probabilidad, impacto y exposición en cada issue |
| c) *"Risk treatment options are identified, prioritized, and selected."* | Sí | Estrategia, plan de acción y disparador en cada issue|
| d) *"Appropriate treatment is implemented."* | Se define pero no se ejecuta | Procedimiento de tratamiento (sección 3.7.1) |
| e) *"Risks are evaluated to assess changes in status and progress in treatment."* | Se define pero no se ejecuta | Procedimiento de monitoreo (sección 3.7.2) |

**Decisiones sobre las actividades y tareas (6.3.4.3):**

| Actividad / tarea (6.3.4.3) | Decisión | Cómo se aplicará en PetTracker |
|---|---|---|
| **a) Plan risk management** — a.1 *"Define the risk management strategy."* | **Se aplica** | Sección 3 de esta página. Siguiendo la nota de la tarea, la estrategia tomara en cuenta los riesgos del proveedor del collar. |
| a.2 *"Define and record the context of the Risk Management process."* | **Se aplica** | La nota la tarea pide registrar tres cosas: las perspectivas de los interesados (3.2), las categorías de riesgo (3.3) y los objetivos y restricciones con referencia a [[04b-Declaracion-Alcance]]. Según la otra nota el contexto también incluirá oportunidades. |
| **b) Manage the risk profile** — b.1 Definir y registrar los umbrales y las condiciones bajo las que un nivel de riesgo puede aceptarse | **Se aplica** | Escalas, una matriz 3 × 3, umbrales de exposición y condiciones de aceptación (sección 3.4). |
| b.2 *"Establish and maintain a risk profile."* | **Aplicamos establecer pero solo definimos el mantenimiento** | El perfil se establecerá con los issues `[RSG-XX]` y la vista *Registro de Riesgos*. Mantenerlo es parte del monitoreo (sección 3.7.2). |
| b.3 Proveer periódicamente el perfil a los interesados según sus necesidades | **Se aplica una vez - periodicidad definida** | En la Entrega 1, el perfil se presentará al comité evaluador en la sustentación. Durante la ejecución, se presentará al cliente en cada revisión de hito. |
| **c) Analyze risks** — c.1 *"Identify risks in the categories described in the risk management context."* | **Se aplica** | Sesión de identificación del equipo que recorrerá cada categoría de 3.3 contra cada etapa de [[04c-Modelo-Ciclo-Vida]]. |
| c.2 *"Estimate the likelihood of occurrence and consequences of each identified risk."* | **Se aplica (cualitativamente)** | Escalas Baja/Media/Alta del formulario.|
| c.3 *"Evaluate each risk against its risk thresholds."* | **Se aplica** | Cada riesgo quedará clasificado como de exposición baja, media o alta. |
| c.4 Definir y registrar estrategias de tratamiento y medidas para cada riesgo que no cumpla su umbral | **Se aplica** | Estrategia y plan de acción en cada issue. Según la nota de la tarea, las medidas informan sobre la efectividad del tratamiento: para cada riesgo se definirá un **disparador** observable. |
| **d) Treat risks** — d.1 *"Identify recommended alternatives for risk treatment."* | **Se aplica** | Campo *Estrategia de respuesta* (evitar / transferir / mitigar / aceptar) y plan preventivo o de contingencia. |
|  d.2 *"Implement risk treatment alternatives"*  | **Se define, no se ejecuta** | Procedimiento de la sección 3.7.1.
|  d.3 *"consider it a high priority and monitor it continually"* | **Se aplica como regla** | Regla de aceptación excepcional de la sección 3.4. |
|  d.4 *"Once a risk treatment is selected, coordinate management action."* | **Se aplica (planificación) · se define (ejecución)** | En la planificación, cada riesgo se enlazará con su paquete de la EDT, la reserva de contingencia y, si aplica, una cláusula del contrato. Para la ejecución, la sección 3.7.1 define quién aprueba el uso de reservas y cuándo se escala al cliente. |
|  **e) Monitor risks** — e.1 *"Continually monitor risks and the risk management context for changes"*  | **Se define, no se ejecuta** | Revisiones con frecuencia según la exposición; revisión del contexto al cerrar cada etapa (3.7.2). |
|  e.2 *"Implement and monitor measures to evaluate the effectiveness of risk treatments."* | **Se define, no se ejecuta** | La efectividad se medirá con el valor del disparador después del tratamiento y con la exposición residual (3.7.2). |
|  e.3 *"Continually monitor for the emergence of new risks and sources throughout the life cycle."*| **Se define, no se ejecuta** | Momentos fijos para identificar riesgos nuevos y apertura libre de issues `[RSG-XX]` (3.7.2). |

### 2.3 CMMI — Objetivo y prácticas genéricas

Se buscara **GG 2 Institucionalizar un proceso administrado** (*Una Introducción a CMMI*, sección *Objetivos y Prácticas Genéricas*). La idea es que la gestión de riesgos no dependa de la memoria de una persona, sino de un registro con roles y un procedimiento.

| Práctica genérica | Decisión | Cómo se cumplirá en el proyecto |
|---|---|---|
| **GP 2.2 Planificar el proceso** | Aplica | Plan del proceso de la sección 3.6: pasos, orden y criterio de salida |
| **GP 2.3 Proveer Recursos** | Aplica | Formulario *Riesgo* de GitHub, vista *Registro de Riesgos* con los campos *Exposición* y *Estado del riesgo*, esta página de la wiki y una sesión de identificación con todo el equipo |
| **GP 2.4 Asignar responsabilidades** | Aplica | Roles del proceso y matriz de responsabilidades (sección 3.5). El dueño de cada riesgo será el *Assignee* del issue (§1.6 de la rúbrica) |
| **GP 2.6 Administrar la configuración** | Aplica | Historial de la wiki y de los issues. Los riesgos nunca se borran: se cierran con un comentario que lo justifica |
| **GP 2.7 Identificar e involucrar a los interesados** | Aplica | Perspectivas de los interesados (sección 3.2), usadas para anclar la escala de impacto |
| **GP 2.9 Evaluar adhesión objetivamente** | Aplica | El revisor independiente verificará que cada issue cumpla los criterios de la sección 3.6 antes de considerarlo parte de la línea base |
| **GP 2.10 Revisar el estado con la alta gerencia** | Aplica | El perfil se presentará al comité evaluador en la sustentación y, durante la ejecución, al cliente en cada hito |

*No se seleccionaron:* GP 2.1, porque no se definen políticas de organización en este proyecto. GP 2.5, porque no se espera entrenamiento formal; la falta de conocimiento en firmware se trata con el riesgo `RSG-14`. GP 2.8, porque monitorear el desempeño del proceso es parte de la ejecución.

### 2.4 CMMI — Área de proceso Gestión del Riesgo (RSKM)

| Objetivo / práctica | Decisión | Aplicación en PetTracker |
|---|---|---|
| **SG1 Preparar la Gestión del Riesgo** — *"Se establece y mantiene una estrategia para identificar, analizar y mitigar riesgos."* | **Aplica** | Sección 3 |
| SP 1.1 Determinar Fuentes y Categorías de Riesgo | Aplica | 8 categorías propias del dominio (3.3) |
| SP 1.2 Definir Parámetros de Riesgo | Aplica | Escalas ancladas a los RNF y umbrales de exposición (3.4) |
| SP 1.3 Establecer una Estrategia para la Gestión del Riesgo | Aplica | Secciones 3.1 y 3.6 |
| **SG2 Identificar y Analizar Riesgos** — *"Los riesgos son identificados y analizados para determinar su importancia relativa."* | **Aplica** | Registro de Riesgos |
| SP 2.1 Identificar Riesgos | Aplica | Sesión de identificación y un issue por riesgo, trazado a RF/RNF/RI y a la EDT |
| SP 2.2 Evaluar, Categorizar y Priorizar Riesgos | Aplica | Exposición P × I y vista ordenada por exposición |
| **SG3 Mitigar Riesgos** — *"Los riesgos son manejados y mitigados para reducir su impacto negativo en los objetivos."* | **Aplica: planes completos · implementación definida** | |
| SP 3.1 Desarrollar Planes de Mitigación de Riesgo | Aplica | Plan de acción y disparador en cada issue |
| SP 3.2 Implementar Planes de Mitigación de Riesgo | Se define, no se ejecuta | Procedimiento de tratamiento (3.7.1) |

**Prácticas de nivel 2 que RSKM complementa:**

| Práctica | Decisión | Justificación |
|---|---|---|
| PP — SP 2.2 Identificar los riesgos del proyecto | **Aplica** | En [[04a-Tailoring-Normativo-Planificacion-Proyecto]] esta práctica quedó remitida al Paso 5; aquí se cumple |
| PMC — SP 1.3 Monitorear los riesgos del proyecto | **Se define, no se ejecuta** | Coherente con la actividad e) de la 12207 (3.7.2) |
