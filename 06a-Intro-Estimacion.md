# Paso 6.1 — Introducción a Estimación, Cronograma y Presupuesto

> **Líder del ejercicio de *tailoring*:** Samuel Abreu Velez (`@elhalconsas`),apollado por Manuel Restrepo (`@manuelrestrepo23`), líder del Paso 5.

## 1. Introducción

### 1.1 Propósito del documento

Este documento establece la adaptación normativa (*tailoring*) de **ISO/IEC/IEEE 12207:2017** y **CMMI** (*Una Introducción a CMMI*, Villagra, 2006) para ejecutar la **estimación de esfuerzos, la planificación del cronograma y la formulación del presupuesto** del proyecto **PetTracker** (Paso 6 de la Entrega 1). Su resultado son tres líneas base: de esfuerzo (**FPA** y **Planning Poker**), de tiempo (**PERT**, **ruta crítica** y Gantt en la vista *Roadmap*) y de costo (**presupuesto con reservas** y **curva S**), para el plazo contractual de seis meses (26 semanas).

**Insumos:**
* Línea base de requisitos (Paso 2): [[02b-Actores]], [[02c-Necesidades-Negocio]], [[02d-Necesidades-Interesados]], [[02e-Requisitos-Interfaz]] e Issues `tipo:funcional` / `tipo:no-funcional`.
* Mapa de procesos (Paso 3): [[03a-Mapa-Procesos-Caracterizacion]], donde *Planificación del proyecto (6.3.1)* y *Evaluación y control del proyecto (6.3.2)* quedaron seleccionados como procesos estratégicos.
* Alcance, EDT y ciclo de vida (Paso 4): [[04b-Declaracion-Alcance]] y [[04c-Modelo-Ciclo-Vida]].
* Gestión de riesgos (Paso 5): [[05a-Intro-Gestion-Riesgos]] y el Registro de Riesgos.

### 1.2 Documentos complementarios

| Artefacto | Qué contiene | Relación con este paso |
| --- | --- | --- |
| Issues + vista **Registro de Requisitos** | 7 módulos (`MOD-00`–`MOD-06`), 32 requisitos funcionales (`RF-01`–`RF-32`) y 17 RNF (`RNF-01`–`RNF-18`; el antiguo `RNF-03` quedó cubierto por `RNF-11`) | Base del conteo FPA y de las historias estimadas en Planning Poker |
| [[02e-Requisitos-Interfaz]] | 9 interfaces externas (`RI-01` a `RI-09`) | Define los archivos de interfaz externa (`EIF`) y parte de las transacciones (`EI`/`EO`/`EQ`) del FPA |
| [[04b-Declaracion-Alcance]] | Objetivos, restricciones (6 meses, sin fabricación de hardware ni operación 24/7) y EDT (`1.1`–`1.7`, 36 paquetes) | Paquetes de trabajo que originan los hitos y las actividades `[ACT-XX]` |
| [[04c-Modelo-Ciclo-Vida]] | Ciclo de vida concurrente en dos ramas (Rama 1: Collar/Firmware; Rama 2: Plataforma/App/Web) | Define el paralelismo y el punto de convergencia (`1.6.4`) para PERT y ruta crítica |
| [[05a-Intro-Gestion-Riesgos]] + vista **Registro de Riesgos** | Riesgos `[RSG-XX]` con su exposición | Sustenta la reserva de contingencia |
| Milestones + Issues `label:actividad` + vista **Roadmap** | 6 hitos (M1–M6), 20 actividades `[ACT-01]`–`[ACT-20]` con PERT, ruta crítica y Gantt | Cronograma derivado de este ejercicio |
| [[06b-Presupuesto-Curva-S]] | Desglose del costo base, reservas y curva S | Línea base de costo derivada de este ejercicio |
| `Estimacion-Esfuerzos-PetTracker.xlsx` (adjunto al final de esta página) | Hojas de FPA, Planning Poker, PERT/ruta crítica y presupuesto | Fuente de todos los cálculos |

---

## 2. Uso y adaptación de las normas (*tailoring*)

### 2.1 ISO/IEC/IEEE 12207:2017 — Procesos 6.3.1 y 6.3.2

**Contexto que justifica la adaptación.** El Paso 4 ejecutó la actividad `6.3.1.3 a)` (*Define the project*). En este paso se ejecutan las tareas 1 a 6 de `6.3.1.3 b)` (*Plan project and technical management*) y la tarea 7 de forma parcial, porque el plan consolidado es el PMP del Paso 8. Del proceso `6.3.2` solo se toman dos tareas de `6.3.2.3 b)` para dejar definida la línea base contra la que se medirá el avance (curva S e hitos). La activación del proyecto (`6.3.1.3 c)`) y el seguimiento real no se ejecutan, porque el equipo está formulando una propuesta de licitación y el proyecto todavía no ha arrancado.

**Proceso principal — `6.3.1 Project planning process`**

* **Propósito (`6.3.1.1`):** *"The purpose of the Project Planning process is to produce and coordinate effective and workable plans."*
* **Resultados (`6.3.1.2`):**

| Resultado (6.3.1.2) | ¿Se logra en el Paso 6? | Evidencia |
| --- | --- | --- |
| a) *"Objectives and plans are defined."* | Sí | Estimación (esta página), cronograma (*Roadmap*) y presupuesto ([[06b-Presupuesto-Curva-S]]) |
| b) *"Roles, responsibilities, accountabilities, authorities are defined."* | Sí | Roles por paquete de la EDT y tarifas por rol (sección 2.1, tarea 4; [[06b-Presupuesto-Curva-S]]) |
| c) *"Resources and services necessary to achieve the objectives are formally requested and committed."* | Parcial | Se definen y se presupuestan; la solicitud formal ocurre al firmar el contrato |
| d) *"Plans for the execution of the project are activated."* | No | Depende de la firma del contrato (actividad c, no aplicada) |

**Proceso complementario — `6.3.2 Project assessment and control process`**

* **Propósito (`6.3.2.1`):** *"The purpose of the Project Assessment and Control process is to assess if the plans are aligned and feasible; determine the status of the project, technical and process performance; and direct execution to help ensure that the performance is according to plans and schedules, within projected budgets, to satisfy technical objectives."*
* **Resultado que se prepara (`6.3.2.2`):** a) *"Performance measures or assessment results are available."* En la Entrega 1 solo se deja la línea base (valor planificado de la curva S e hitos) contra la que se calcularán esas medidas durante la ejecución.

**Decisiones sobre actividades y tareas:**

| Cláusula ISO/IEC/IEEE 12207:2017 | Decisión | Justificación en PetTracker |
| --- | --- | --- |
| **6.3.1.3 a) Define the project** | **Insumo previo** | Ejecutada en el Paso 4 ([[04b-Declaracion-Alcance]] y [[04c-Modelo-Ciclo-Vida]]): objetivos, restricciones, alcance, EDT (`1.1`–`1.7`) y ciclo de vida concurrente. |
| **6.3.1.3 b) Plan project and technical management** — tarea 1: *"Define and maintain a project schedule based on management and technical objectives and work estimates."* | **Se aplica** | Los paquetes de la EDT se convierten en actividades `[ACT-XX]` con duraciones PERT y ruta crítica dentro de 26 semanas, en la vista *Roadmap*. |
| tarea 2: *"Define achievement criteria for the life cycle stage decision gates, delivery dates, and major dependencies on external inputs or outputs."* | **Se aplica** | Los 6 hitos (M1–M6) de la sección 4, cada uno con semana y criterio de cumplimiento. La dependencia externa principal es la entrega y aceptación de los collares del proveedor (`6.1.1`). |
| tarea 3: *"Define the costs and plan a budget."* | **Se aplica** | Costo base de $139.930.000 COP, reserva de contingencia (10 %), reserva de gestión (5 %) y curva S mensual ([[06b-Presupuesto-Curva-S]]). |
| tarea 4: *"Define roles, responsibilities, accountabilities, and authorities."* | **Se aplica** | Cinco roles (Gerencia/Arquitectura, Firmware/IoT, Backend/Plataforma, App móvil/UX y Calidad/Seguridad), los mismos de [[05a-Intro-Gestion-Riesgos]], asignados a paquetes de la EDT y a actividades `[ACT-XX]` (*Assignee*), con su tarifa en el presupuesto. |
| tarea 5: *"Define the infrastructure and services required."* | **Se aplica** | Ambientes de desarrollo, *staging* y pruebas (`EDT 1.1.6`), servicios en la nube, planes SIM M2M para los collares de prueba, APIs externas y cuentas de desarrollador. |
| tarea 6: *"Plan the acquisition of materials and enabling systems and services supplied from outside the project."* | **Se aplica** | Compra de 45 collares comerciales (`6.1.1`, `EDT 1.4.1–1.4.2`): 15 en el mes 2 para desarrollo, verificación y campo, y 30 del lote inicial en el mes 4, antes de la integración. Incluye las cuentas de Google Play y App Store (`RI-08`). |
| tarea 7: *"Generate and communicate a plan for project and technical management and execution, including reviews."* | **Parcial** | Se publican la estimación, el *Roadmap* y el presupuesto como planes parciales y se revisan con el docente/monitor; el plan consolidado es el PMP ([[08a-PMP]]) del Paso 8. |
| **6.3.1.3 c) Activate the project** — tareas 1 *"Obtain authorization for the project."*, 2 *"Submit requests and obtain commitments for necessary resources to perform the project."* y 3 *"Implement project plans."* | **No se aplica** | Ocurren con la firma del contrato y el arranque real, fuera de esta etapa de propuesta. |
| **6.3.2.3 b) Assess the project** — tarea 3: *"Assess project and technical status against appropriate plans to determine actual and projected cost, schedule, and performance variances."* | **Parcial (solo línea base)** | La curva S queda como valor planificado (PV) para calcular las variaciones de costo y cronograma durante la ejecución. |
| tarea 6: *"Assess progress using measured achievement and milestone completion."* | **Parcial (solo línea base)** | Los 6 Milestones (M1–M6) y sus criterios (sección 4) son los puntos de control. El porcentaje de issues cerrados de cada Milestone será la medida de avance. |

### 2.2 CMMI — Objetivo y prácticas genéricas (`GG 2`)

Se persigue **GG 2 Institucionalizar un proceso administrado**: *"El proceso se institucionaliza como un proceso administrado"* (Villagra, 2006), para que la estimación, el cronograma y el presupuesto queden trazables y controlados como líneas base, y no dependan de una sola persona.

| Práctica genérica | Decisión | Aplicación en PetTracker |
| --- | --- | --- |
| **GP 2.1 Establecer una política organizacional** | No se aplica | La consultora no tiene políticas organizacionales formales; el trabajo se rige por la rúbrica y por este plan (mismo criterio de [[04a-Tailoring-Normativo-Planificacion-Proyecto]]). |
| **GP 2.2 Planificar el proceso** | Se aplica | Secuencia del Paso 6: *tailoring* → FPA y Planning Poker → PERT y ruta crítica en el *Roadmap* → presupuesto, reservas y curva S. Criterio de salida: las tres líneas base revisadas por el equipo. |
| **GP 2.3 Proveer recursos** | Se aplica | Repositorio y Project de GitHub (Milestones, formulario *Actividad de cronograma*, vista *Roadmap*), el libro `Estimacion-Esfuerzos-PetTracker.xlsx` y 90 h/semana del equipo. |
| **GP 2.4 Asignar responsabilidades** | Se aplica | Samuel Abreu lidera el paso; los 5 integrantes estiman en Planning Poker y cada rol responde por las actividades de sus paquetes de la EDT. |
| **GP 2.5 Entrenar al personal** | No se aplica | Igual que en 04a: en un contexto de implementación hipotético el entrenamiento depende de los recursos reales; las técnicas se repasaron con el material del curso antes de la sesión. |
| **GP 2.6 Administrar la configuración** | Se aplica | El libro de cálculo, los issues `[ACT-XX]` y las páginas 06a y 06b quedan versionados en GitHub como línea base de alcance, tiempo y costo; cualquier cambio posterior se justifica en el historial. |
| **GP 2.7 Identificar e involucrar a los interesados** | Se aplica | Los 5 integrantes estiman por consenso; las necesidades de [[02d-Necesidades-Interesados]] se usan para priorizar historias. |
| **GP 2.8 Monitorear y controlar el proceso** | No se aplica | Corresponde a la ejecución; en esta entrega solo se deja la línea base (6.3.2.3 b, tareas 3 y 6). |
| **GP 2.9 Evaluar objetivamente la adherencia** | No se aplica | Las auditorías de aseguramiento de calidad se harán durante la ejecución (proceso 6.3.8). |
| **GP 2.10 Revisar el estado con la alta gerencia** | Se aplica | La estimación, el *Roadmap* y la curva S se presentan al docente/monitor, que en el escenario de licitación actúa como comité evaluador, antes de consolidarlos (como en 04a, en lugar de `SG 3`). |

### 2.3 CMMI — Área de proceso Planificación del Proyecto (PP)

| Objetivo / práctica (PP) | Decisión | Aplicación en PetTracker |
| --- | --- | --- |
| **SG 1 Establecer estimaciones:** *"Se establecen y mantienen estimaciones de los parámetros de planificación del proyecto."* | **Se aplica** | Tamaño funcional, complejidad relativa, esfuerzo en horas-persona y costo. |
| SP 1.1 Estimar el alcance del proyecto | Insumo previo | Ejecutada en [[04b-Declaracion-Alcance]] (EDT `1.1`–`1.7`). |
| SP 1.2 Estimar atributos de las tareas y de los productos del proyecto | Se aplica | Tamaño funcional con FPA (268 UFP / 327 AFP) y complejidad relativa con Planning Poker (156 SP). |
| SP 1.3 Definir el ciclo de vida del proyecto | Insumo previo | Ejecutada en [[04c-Modelo-Ciclo-Vida]]. |
| SP 1.4 Estimar esfuerzo y costo del proyecto | Se aplica | 2.340 horas-persona (18 h/semana por integrante durante 26 semanas), valorizadas por rol, más hardware, infraestructura y reservas ([[06b-Presupuesto-Curva-S]]). |
| **SG 2 Desarrollar el plan de proyecto:** *"Se establece y mantiene un plan de proyecto como base para administrar el proyecto."* | **Se aplica** | Cronograma, hitos, ruta crítica, recursos y presupuesto en el tiempo. |
| SP 2.1 Establecer el cronograma y el presupuesto del proyecto | Se aplica | 6 Milestones (M1–M6), 20 actividades `[ACT-XX]` con PERT ($t_e = \frac{O + 4M + P}{6}$) y ruta crítica en 26 semanas, y curva S de $153.923.000 COP. |
| SP 2.2 Identificar los riesgos del proyecto | Insumo previo | Ejecutada en [[05a-Intro-Gestion-Riesgos]]; los riesgos de exposición alta definen la reserva de contingencia. |
| SP 2.3 Planificar la administración de datos del proyecto | Parcial | Se define dónde vive cada dato y cómo se trazan entre sí: el libro de cálculo es la fuente, los issues `[ACT-XX]` copian los valores PERT y 06a/06b publican los resúmenes. |
| SP 2.4 Planificar recursos necesarios para el proyecto | Se aplica | 90 h/semana del equipo, compra de 45 collares (`6.1.1`) y ambientes de prueba (`1.1.6`). |
| SP 2.5 Planificar la adquisición de conocimiento y habilidades | No se aplica | No se planifica formación externa (coherente con GP 2.5). |
| SP 2.6 Planificar la participación de los interesados en el proyecto | No se aplica | La gestión formal de comunicaciones con el cliente se define en el PMP. |
| SP 2.7 Establecer el plan del proyecto | No se aplica en este paso | Se ejecuta en el Paso 8 ([[08a-PMP]]). |
| **SG 3 Obtener el compromiso con el plan** (SP 3.1–SP 3.3) | No se aplica | Se sustituye por GP 2.10, como en [[04a-Tailoring-Normativo-Planificacion-Proyecto]]. |

### 2.4 Limitaciones y adaptaciones razonadas

1. **Fuente de CMMI.** *Una Introducción a CMMI* (Villagra, 2006) se basa en CMMI v1.1 y solo trae el enunciado de los objetivos y el nombre de las prácticas. Por eso los objetivos se citan textualmente y las prácticas por su nombre.
2. **Las dos técnicas no miden lo mismo.** El FPA mide solo el tamaño funcional del software (RF e interfaces). El Planning Poker cubre también gestión, adquisición, pruebas y despliegue (paquetes `1.1`–`1.7`). Por eso la diferencia del 2,23 % entre ambas solo confirma que el orden de magnitud es razonable; no valida una estimación con la otra. Se adopta Planning Poker como línea base porque es la única que cubre todo el alcance.
3. **Sin doble conteo.** Las historias `RF-XX` y los paquetes `1.4` y `1.5` de la EDT describen trabajo parecido. En la sesión, los paquetes de la EDT se estimaron solo por el trabajo que no cubre ningún RF (integración con el SDK, OTA, ambientes, integración y despliegue).
4. **Factores de conversión declarados como supuestos.** No hay datos históricos de la consultora. Los 7 h/AFP se tomaron como supuesto para un sistema híbrido IoT, nube y móvil, y los 15 h/SP salen de la capacidad del equipo (90 h/semana) dividida entre la velocidad supuesta de 6 SP por semana. Los dos valores se recalibrarán con la velocidad real de las primeras semanas de ejecución.
5. **Dedicación parcial.** Cada integrante dedica 18 h/semana, por eso las 2.340 horas-persona caben en 26 semanas.

---

## 3. Narrativa de implementación: cómo aborda el equipo la estimación, el cronograma y el presupuesto

Con el alcance, la EDT, el ciclo de vida y el registro de riesgos ya establecidos como insumos (**6.3.1.3 a)**, **SP 1.1**, **SP 1.3** y **SP 2.2**), el equipo decidió que la planificación no dependería de una sola persona, sino de un proceso administrado (**GG 2**). Samuel Abreu asumió el liderazgo del paso (**GP 2.4**) y dejó escrito el orden de trabajo: primero este *tailoring*, después la estimación con dos técnicas, luego el cronograma y por último el presupuesto, con el criterio de salida de tener las tres líneas base revisadas (**GP 2.2**). Como recursos se habilitaron el libro `Estimacion-Esfuerzos-PetTracker.xlsx`, los Milestones, el formulario *Actividad de cronograma* y la vista *Roadmap*, además de las 90 horas semanales del equipo (**GP 2.3**). También se definió cómo se moverían los datos: el libro de cálculo es la fuente, los issues copian sus valores y la wiki publica los resúmenes (**SP 2.3**).

Para estimar el tamaño y el esfuerzo (**SG 1**, **SP 1.2**, **SP 1.4**), el equipo usó dos técnicas. Con el **Análisis de Puntos de Función (IFPUG)** contó 7 archivos lógicos internos, 3 archivos de interfaz externa y 42 transacciones (19 EI, 13 EO y 10 EQ), para 268 UFP. Las 14 características generales sumaron un TDI de 57, alto por la telemetría cada 30 s, el *buffer* offline de 180 registros, las alertas en menos de 2 s y el cifrado; eso dio un VAF de 1,22 y 327 AFP, es decir, unas 2.289 horas-persona del desarrollo funcional. Después, los cinco integrantes hicieron una sesión de **Planning Poker** sobre las 32 historias y los paquetes técnicos de la EDT, buscando consenso en cada carta (**GP 2.7**), y obtuvieron 156 SP, equivalentes a 2.340 horas-persona. Como el Poker cubre todo el alcance, se adoptó como línea base.

Con el esfuerzo definido, el equipo armó el cronograma (**SG 2**, **SP 2.1**). Los entregables de la EDT se agruparon en seis Milestones que siguen las etapas del ciclo de vida, de M1 (línea base y arquitectura) a M6 (validación y despliegue), cada uno con su semana y su criterio de cumplimiento (**6.3.1.3 b) 2)**), y los paquetes se descompusieron en 20 actividades `[ACT-XX]` con estimaciones PERT optimista, más probable y pesimista en días (**6.3.1.3 b) 1)**). Las actividades respetan la bifurcación del ciclo de vida: la Rama 1 (compra de collares y firmware) y la Rama 2 (backend, app, visor web y panel) avanzan en paralelo y se unen en la integración `1.6.4`. Cada actividad quedó asignada a un rol (**6.3.1.3 b) 4)**), con la infraestructura que necesita (**6.3.1.3 b) 5)**), y la compra de los collares quedó programada en dos tandas: 15 en el mes 2 y 30 del lote inicial en el mes 4 (**6.3.1.3 b) 6)**, **SP 2.4**). Al calcular holguras, la ruta crítica quedó en la cadena que depende del collar: arquitectura → kits de desarrollo y validación del SDK → firmware offline y sincronización → verificación del firmware → integración → validación en campo → carga del lote y v1.0.

Luego, el equipo valorizó las horas por rol y sumó los collares y la infraestructura, para un costo base de $139.930.000 COP (**6.3.1.3 b) 3)**). Agregó una reserva de contingencia del 10 %, calculada a partir de los riesgos de exposición alta del Paso 5, y una reserva de gestión del 5 % fuera de la línea base. La curva S mensual que resulta (**[[06b-Presupuesto-Curva-S]]**) es el valor planificado contra el que se medirán las variaciones de costo y cronograma (**6.3.2.3 b) 3)**), y los Milestones son los puntos donde se medirá el avance (**6.3.2.3 b) 6)**). Finalmente, todo quedó versionado en GitHub como línea base (**GP 2.6**) y se presentó al docente/monitor, que hace de comité evaluador (**GP 2.10**). La consolidación en un único plan queda para el PMP del Paso 8, por eso la tarea **6.3.1.3 b) 7)** y **SP 2.7** se aplican allí y no aquí; la activación del proyecto (**6.3.1.3 c)**) solo ocurrirá si se gana la licitación.

---

## 4. Hitos del cronograma (Milestones)

| Milestone | Paquetes EDT | Actividades | Semana de cierre | Criterio de cumplimiento |
| --- | --- | --- | --- | --- |
| M1 — Línea Base, Arquitectura e Infraestructura | `1.1`, `1.2`, `1.3`, `1.1.6` | `[ACT-01]`–`[ACT-03]` | 4 | Línea base de planificación aprobada, entornos de desarrollo y pruebas con CI/CD listos, y arquitectura, interfaces y esquema de seguridad aprobados (punto de bifurcación de las ramas) |
| M2 — Adquisición y Aceptación de Collares (6.1.1) | `1.4.1`, `1.4.2` | `[ACT-04]`–`[ACT-06]` | 16 | Proveedor seleccionado, kits de desarrollo y SDK validados (mes 2) y lote inicial de collares aceptado antes de la integración |
| M3 — Rama 1: Firmware Verificado | `1.3.3`, `1.4.3`–`1.4.5`, `1.6.1` | `[ACT-07]`–`[ACT-10]` | 18 | Firmware verificado: 24 h + 6 h de autonomía, 180 registros sin pérdida, sincronización ≤ 60 s y OTA con *rollback* |
| M4 — Rama 2: Plataforma, App y Web Verificadas | `1.3.4`, `1.5`, `1.6.2`, `1.6.3` | `[ACT-11]`–`[ACT-15]` | 18 | Backend, app, visor web y panel verificados: carga ≤ 3 s, respuesta ≤ 2 s, notificaciones ≥ 95 %, seguridad y MTTR |
| M5 — Integración Extremo a Extremo (Join) | `1.6.4` | `[ACT-16]` | 22 | Collar, firmware, red móvil, backend y app integrados sin defectos críticos bloqueantes |
| M6 — Validación en Campo y Despliegue v1.0 | `1.6.5`, `1.7` | `[ACT-17]`–`[ACT-20]` | 26 | Validación en campo (precisión ≤ 10 m, SUS ≥ 80), app publicada, plataforma en producción, firmware cargado en el lote inicial y acta de entrega firmada |

> La gestión del proyecto (`1.1`: seguimiento, riesgos y configuración) continúa durante las 26 semanas; en M1 solo se cierra su línea base.

---

## 5. Estimación de esfuerzos (FPA + Planning Poker)

El detalle de ambas técnicas está en el libro de cálculo adjunto:

[Estimacion-Esfuerzos-PetTracker.xlsx](https://github.com/user-attachments/files/35818316/Estimacion-Esfuerzos-PetTracker.xlsx)

### Resumen de resultados

| Técnica | Resultado | Observaciones |
| --- | --- | --- |
| FPA (IFPUG) | **268 UFP / 327 AFP ≈ 2.289 horas-persona** | **7 ILF** (63 UFP), **3 EIF** (17 UFP), **19 EI** (80 UFP), **13 EO** (69 UFP) y **10 EQ** (39 UFP). TDI = 57, $VAF = 0,65 + 0,01 \times 57 = 1,22$; $268 \times 1,22 = 326,96 \approx 327$ AFP. Productividad supuesta: 7 h/AFP. Mide solo el desarrollo funcional. |
| Planning Poker | **156 SP ≈ 2.340 horas-persona** | Escala Fibonacci modificada (1, 2, 3, 5, 8) sobre las 32 historias y el trabajo técnico de la EDT no cubierto por RF. Equivalencia supuesta: 15 h/SP (6 SP/semana con 90 h/semana). Cubre todo el alcance: **línea base adoptada**. |

> **Nota sobre los 3 EIF frente a las 9 interfaces de [[02e-Requisitos-Interfaz]].** Según IFPUG, solo son EIF los datos lógicos externos que la aplicación consulta y no mantiene: cartografía (`RI-03`), datos de posicionamiento y red celular (`RI-01`/`RI-02`) y telemetría del SDK del collar (`RI-09`). Las demás interfaces son canales de salida o plataformas (`RI-04` notificaciones, `RI-05` correo, `RI-06` navegador, `RI-07` exportación GPX/KML y `RI-08` tiendas) y se cuentan dentro de las transacciones, para no contarlas dos veces.

---

> El cronograma (Milestones, actividades `[ACT-XX]`, PERT, ruta crítica y Gantt) se gestiona en el Project del equipo, vista **Roadmap**. El presupuesto y la curva S se documentan en [[06b-Presupuesto-Curva-S]].
