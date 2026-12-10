# Paso 5.1 — Introducción a la Gestión de Riesgos

> **Líder del ejercicio de *tailoring*:** Manuel Restrepo


## 1. Introducción

### 1.1 Propósito del documento

Este documento define cómo el equipo llevará a cabo la **gestión de riesgos** de PetTracker, adaptando la ISO/IEC/IEEE 12207:2017 y CMMI al proyecto. Establece la estrategia, los roles, los parámetros de análisis, el tratamiento y monitoreo. 

**Insumos:**
* Línea base de requisitos (Paso 2).
* Mapa de procesos (*Gestión de riesgos 6.3.4* quedó seleccionado como proceso estratégico).
* Declaración de alcance, EDT y modelo de ciclo de vida concurrente.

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

**Propósito (6.3.4.1).** Según la norma, el propósito del proceso es *"to identify, analyze, treat and monitor the risks continually"*. Según la nota de 6.3.4.1, un riesgo positivo se conoce como oportunidad y también se gestiona en este proceso.

**Contexto que justifica la adaptación.** PetTracker depende de tres factores que el equipo no controla: el **hardware de un proveedor** (el collar y su SDK), la **red móvil** y la **constelación GNSS**. A esto se suman umbrales de calidad exigentes sobre un dispositivo de 45 g (24 h de batería reportando cada 30 s, 95 % de entrega de notificaciones) y datos de ubicación que podrían revelar la rutina y el domicilio de su dueño. Por eso:

- Se ejecutan en la Entrega 1 las actividades **a** y **c**, la **b** excepto mantener el perfil, y las tareas **d.1**, **d.3** y la parte de planificación de **d.4**.
- La implementación del tratamiento (**d.2**) y el monitoreo (**e**) requieren el proyecto en marcha: **no se ejecutan**, pero quedan **definidos** en la sección 3.7.

**Resultados esperados (6.3.4.2) y compromiso para esta entrega:**

| Resultado (6.3.4.2) | ¿Se logra? | Evidencia|
|---|---|---|
| a) *"Risks are identified."* | Sí | Issues `[RSG-XX]` en la vista *Registro de Riesgos* |
| b) *"Risks are analyzed."* | Sí | Probabilidad e impacto en cada issue; exposición = P × I (sección 3.4) |
| c) *"Risk treatment options are identified, prioritized, and selected."* | Sí | Estrategia, plan de acción y disparador en cada issue|
| d) *"Appropriate treatment is implemented."* | Se define pero no se ejecuta | Procedimiento de tratamiento (sección 3.7.1) |
| e) *"Risks are evaluated to assess changes in status and progress in treatment."* | Se define pero no se ejecuta | Procedimiento de monitoreo (sección 3.7.2) |

**Decisiones sobre las actividades y tareas (6.3.4.3):**

| Actividad / tarea (6.3.4.3) | Decisión | Cómo se aplicará en PetTracker |
|---|---|---|
| **a) Plan risk management** — a.1 *"Define the risk management strategy."* | **Se aplica** | Sección 3 de esta página. Siguiendo la nota de la tarea, la estrategia tomará en cuenta los riesgos del proveedor del collar. |
| a.2 *"Define and record the context of the Risk Management process."* | **Se aplica** | La nota de la tarea pide registrar tres cosas: las perspectivas de los interesados (3.2), las categorías de riesgo (3.3) y los objetivos y restricciones con referencia a [[04b-Declaracion-Alcance]]. Según la otra nota el contexto también incluirá oportunidades. |
| **b) Manage the risk profile** — b.1 *"Define and record the risk thresholds and conditions under which a level of risk may be accepted."* | **Se aplica** | Escalas, una matriz 3 × 3, umbrales de exposición y condiciones de aceptación (sección 3.4). |
| b.2 *"Establish and maintain a risk profile."* | **Aplicamos establecer pero solo definimos el mantenimiento** | El perfil se establecerá con los issues `[RSG-XX]` y la vista *Registro de Riesgos*. Mantenerlo es parte del monitoreo (sección 3.7.2). |
| b.3 *"Periodically provide the relevant risk profile to stakeholders based upon their needs."* | **Se aplica una vez - periodicidad definida** | En la Entrega 1, el perfil se presentará al comité evaluador en la sustentación. Durante la ejecución, se presentará al cliente en cada revisión de hito. |
| **c) Analyze risks** — c.1 *"Identify risks in the categories described in the risk management context."* | **Se aplica** | Se recorre cada categoría de 3.3 contra cada etapa de [[04c-Modelo-Ciclo-Vida]] (3.6). |
| c.2 *"Estimate the likelihood of occurrence and consequences of each identified risk."* | **Se aplica (cualitativamente)** | Escalas Baja/Media/Alta del formulario.|
| c.3 *"Evaluate each risk against its risk thresholds."* | **Se aplica** | Cada riesgo quedará clasificado como de exposición baja, media o alta. |
| c.4 *"For each risk that does not meet its risk threshold, define and record recommended treatment strategies and measures."* | **Se aplica** | Estrategia y plan de acción en cada issue. Según la nota de la tarea, las medidas informan sobre la efectividad del tratamiento: para cada riesgo se definirá un **disparador** observable. |
| **d) Treat risks** — d.1 *"Identify recommended alternatives for risk treatment."* | **Se aplica** | Campo *Estrategia de respuesta* (evitar / transferir / mitigar / aceptar) y plan preventivo o de contingencia. |
| d.2 *"Implement risk treatment alternatives for which the stakeholders determine that actions should be taken to make a risk acceptable."* | **Se define, no se ejecuta** | Procedimiento de la sección 3.7.1. |
| d.3 *"When the stakeholders accept a risk that does not meet its threshold, consider it a high priority and monitor it continually to determine if future risk treatment actions are necessary or if its priority has changed."* | **Se aplica como regla** | Regla de aceptación excepcional de la sección 3.4. |
| d.4 *"Once a risk treatment is selected, coordinate management action."* | **Se aplica (planificación) · se define (ejecución)** | En la planificación, cada riesgo se enlazará con su paquete de la EDT, la reserva de contingencia y, si aplica, una cláusula del contrato. Para la ejecución, la sección 3.7.1 define quién aprueba el uso de reservas y cuándo se escala al cliente. |
| **e) Monitor risks** — e.1 *"Continually monitor risks and the risk management context for changes and evaluate the risks when their state has changed."* | **Se define, no se ejecuta** | Revisiones con frecuencia según la exposición; revisión del contexto al cerrar cada etapa (3.7.2). |
|  e.2 *"Implement and monitor measures to evaluate the effectiveness of risk treatments."* | **Se define, no se ejecuta** | La efectividad se medirá con el valor del disparador después del tratamiento y con la exposición residual (3.7.2). |
|  e.3 *"Continually monitor for the emergence of new risks and sources throughout the life cycle."*| **Se define, no se ejecuta** | Momentos fijos para identificar riesgos nuevos y apertura libre de issues `[RSG-XX]` (3.7.2). |

### 2.3 CMMI — Objetivo y prácticas genéricas

Se buscará el objetivo **GG 2 Institucionalizar un proceso administrado** (*Una Introducción a CMMI*), para que la gestión de riesgos dependa de un registro compartido y no de la memoria de una persona.

| Práctica (nombre textual) | Decisión | Cómo se cumple |
|---|---|---|
| **GP 2.2 Planificar el proceso** | Aplica | Plan del proceso (3.6) |
| **GP 2.3 Proveer recursos** | Aplica | Formulario *Riesgo*, vista *Registro de Riesgos*, tiempo de los dueños de riesgo y la reserva de contingencia que se dimensionará en el Paso 6 |
| **GP 2.4 Asignar responsabilidades** | Aplica | Roles (3.5) y *Assignee* de cada issue |
| **GP 2.6 Administrar la configuración** | Aplica | Historial de la wiki y de los issues. Los riesgos no se borran |
| **GP 2.7 Identificar e involucrar a los interesados** | Aplica | Perspectivas de los interesados (3.2) |
| **GP 2.10 Revisar el estado con la alta gerencia** | Se aplica una vez · periodicidad definida | En la Entrega 1, el perfil de riesgos se presenta al comité evaluador en la sustentación (b.3). Durante la ejecución, se revisa con el cliente en cada hito y los riesgos de exposición 9 se escalan en un máximo de 2 días hábiles (3.7.1) |
| **SG1 Preparar la gestión del riesgo** (SP 1.1 *Determinar fuentes y categorías de riesgo*; SP 1.2 *Definir parámetros de riesgo*; SP 1.3 *Establecer una estrategia para la gestión del riesgo*) | Aplica | Secciones 3.1 a 3.4 |
| **SG2 Identificar y analizar riesgos** (SP 2.1 *Identificar riesgos*; SP 2.2 *Evaluar, categorizar y priorizar riesgos*) | Aplica | Registro de Riesgos |
| **SG3 Mitigar riesgos** (SP 3.1 *Desarrollar planes de mitigación de riesgo*) | Aplica | Plan de acción en cada issue |
| SP 3.2 *Implementar planes de mitigación de riesgo* | Se define, no se ejecuta | Sección 3.7.1 |
| PP SP 2.2 *Identificar los riesgos del proyecto* | Aplica | Cumplido por el Paso 5, como remite 04a |
| PMC SP 1.3 *Monitorear los riesgos del proyecto* | Se define, no se ejecuta | Sección 3.7.2 |

*No seleccionadas:* GP 2.1 y GP 2.5, por ser de la organización o de entrenamiento formal, que no aplican a un proyecto académico. GP 2.8 y GP 2.9 evalúan el proceso mientras se ejecuta, por lo que no aplican en la Entrega 1; el monitoreo de los riesgos sí se define en 3.7.2 (PMC SP 1.3).

### 2.4 Limitaciones y adaptaciones razonadas

1. **RSKM sin activos organizacionales.** RSKM es del nivel 3 y supone procesos estándar de la organización. Como somos una consultora sin esos activos, RSKM se aplica a nivel de proyecto, con GG 2 y no con GG 3.
2. **Criterios de prioridad definidos por el equipo.** La nota de b.2 dice que la prioridad se basa en criterios de los interesados. Como la licitación no tiene un cliente con quien acordarlos, el equipo los definió a partir de las perspectivas de 3.2 y de los umbrales de los RNF. Se validarán con el cliente al firmar el contrato.
3. **Oportunidades en un formulario de amenazas.** El formulario *Riesgo* solo ofrece estrategias para amenazas. Las oportunidades se registran con el mismo formulario y la palabra **"Oportunidad"** en el título. Se marca la estrategia simétrica (Explotar → Evitar, Compartir → Transferir, Mejorar → Mitigar, Aceptar → Aceptar) y la real se escribe al inicio del plan. Esta equivalencia es **convención del equipo**, no de la norma.
4. **Análisis solo cualitativo.** Lo permite la rúbrica. Entre riesgos de igual exposición se priorizan los de la Etapa 3 de [[04c-Modelo-Ciclo-Vida]], porque están en la ruta crítica.

---

## 3. Estrategia de gestión de riesgos

### 3.1 Enfoque

Cada riesgo será un issue `[RSG-XX]` creado con el formulario *Riesgo* (label `riesgo`), con su dueño en *Assignee* y visible en la vista *Registro de Riesgos* del Project (filtro `label:riesgo`). Cada riesgo se traza a los requisitos (RF/RNF/RI) y al paquete de la EDT que afecta.

### 3.2 Perspectivas de los interesados (a.2, nota 1)

| Interesado | Qué le preocupa |
|---|---|
| Dueño de la mascota | Alertas tardías o perdidas, batería en el momento crítico y exposición de su ubicación |
| Familiar o amigo que recibe el enlace | Que el enlace funcione en una emergencia sin cuenta, y que se pueda revocar |
| Cliente que licita | Plazo, costo, reputación ante una filtración y que el contrato refleje lo entregado |
| Administrador de la plataforma | Disponibilidad, atención de incidentes y acceso controlado a los datos |
| Proveedor del collar | Plazos de fabricación, garantía del lote y soporte del SDK |

### 3.3 Categorías de riesgo (a.2, nota 1; SP 1.1)

La nota 1 de a.2 pide categorías que incluyan las áreas técnicas del sistema y faciliten la identificación a lo largo del ciclo de vida. Por eso salen de PetTracker y no de una lista genérica.

| Categoría | Fuente en PetTracker | Artefactos |
|---|---|---|
| **C1. Proveedor y hardware del collar** | Compra a un tercero; firmware atado a su SDK y a su OTA | `RI-09`, 04b sección 2.2, EDT 1.4.1–1.4.2 |
| **C2. Energía y firmware** | Collar de ≤ 45 g con reporte cada 30 s | `RNF-01`, `RNF-02` |
| **C3. Conectividad y posicionamiento** | Red móvil y GNSS, fuera del control del software | `RI-01`, `RI-02`, `RNF-04`, `RNF-05`, `RNF-07` |
| **C4. Plataforma, app y notificaciones** | Push de Android/iOS, rendimiento y tiendas | `RI-04`, `RI-08`, `RNF-11`, `RNF-13`–`RNF-15` |
| **C5. Seguridad y privacidad de la ubicación** | La ubicación revela rutina y domicilio; enlaces sin cuenta | `RNF-10`, `RNF-18`, `RF-27`, `RF-28` |
| **C6. Integración** | Dos ramas que convergen en la Integración (6.4.8) | 04c Etapa 3, EDT 1.6.4 |
| **C7. Gestión del proyecto y equipo** | Equipo de 5 personas, 6 meses | EDT 1.1, 04b |
| **C8. Contractual y de alcance** | Modelo verbal incompleto y requisitos adaptados (cifrado E2E, 99,9 %) | 01, 04b secciones 2.3 y 4, 08b |

### 3.4 Parámetros, umbrales y aceptación (b.1; SP 1.2)

> El **perfil de riesgos** (b.2) es el registro de todos los riesgos con su estado, prioridad y tratamiento. Lo que el equipo y el cliente están dispuestos a aceptar son los **umbrales** de esta sección (b.1), que el perfil incluye.

**Probabilidad:** Baja (1), Media (2), Alta (3). Se califica el riesgo **inherente**, es decir, la situación actual antes de aplicar el plan de acción del riesgo. Cuenta como situación actual lo que ya está en los requisitos, en el alcance ([[04b-Declaracion-Alcance]]) y en el modelo de ciclo de vida ([[04c-Modelo-Ciclo-Vida]]); no cuentan las acciones del plan de cada riesgo.

| Nivel | Criterio |
|---|---|
| Baja (1) | En productos o proyectos similares ocurre rara vez; para que ocurra tendría que fallar algo que normalmente funciona. |
| Media (2) | Ocurre en una parte importante de productos o proyectos similares; que ocurra o no depende de algo aún sin resolver (p. ej., qué collar se compre). |
| Alta (3) | Es lo esperable en el dominio: la causa ya está presente y lo incierto es su magnitud. |

Para las oportunidades se usan los mismos criterios, aplicados a la condición favorable.

**Impacto:** Bajo (1): retraso menor de 1 semana fuera de la ruta crítica. Medio (2): retraso de 1 a 2 semanas o degradación de un RNF no contractual. Alto (3): retraso de más de 2 semanas en la ruta crítica, incumplimiento de un umbral comprometido (24 h + 6 h de batería, ≥ 95 % de notificaciones, 0 % de pérdida en el buffer, SUS ≥ 80), incidente de privacidad o bloqueo de la v1.0.

**Exposición = P × I**, con valores 1, 2, 3, 4, 6 y 9:

| Exposición | Nivel | Condición |
|---|---|---|
| 1–2 | Baja | Se puede aceptar; se revisa en cada hito |
| 3–4 | Media | Requiere plan de mitigación y dueño; revisión cada 2 semanas |
| 6–9 | Alta | Tratamiento obligatorio y contingencia con disparador; revisión semanal; candidato a la reserva del Paso 6 |

**Prioridad entre riesgos de exposición alta (SP 2.2).** La exposición no basta para ordenarlos, porque varios riesgos comparten el mismo valor. Entre riesgos de exposición alta se priorizan primero los que afectan la ruta crítica, es decir, la Integración en la Etapa 3 de [[04c-Modelo-Ciclo-Vida]] (limitación 4 de 2.4). Para el Paso 6 queda la instrucción de dimensionar la reserva de contingencia según lo que cueste activar la contingencia de cada riesgo alto, de modo que no todos reciban la misma partida.

**Regla de aceptación excepcional (d.3):** si el cliente acepta un riesgo de exposición 3 o más sin tratarlo, la decisión se registra como comentario en el issue y el riesgo pasa a revisión semanal.

**Oportunidades:** mismas escalas, con el impacto leído como beneficio. Las de exposición 4 o más tienen plan y dueño.

### 3.5 Roles

**Roles del proceso**

| Rol | Función | Integrante |
|---|---|---|
| **Gestor de riesgos** | Coordina el proceso, convoca las revisiones y presenta el perfil | `@manuelrestrepo23` |
| **Autoridad de aceptación (equipo)** | Aprueba umbrales y el uso de la reserva de contingencia | `@Gmiercrack` |
| **Autoridad de aceptación (cliente)** | Acepta riesgos de exposición 3 o más sin tratamiento (regla d.3, sección 3.4) y aprueba el uso de la reserva de gestión | Representante del cliente |
| **Dueño del riesgo** (*Assignee*) | Vigila el disparador, comenta cada revisión y activa la contingencia | Según la categoría (tabla siguiente) |

El gestor de riesgos solo es dueño de la categoría C5, de modo que puede cuestionar los riesgos de exposición alta de las demás categorías sin evaluar los propios. Cuando la autoridad de aceptación del equipo es también dueña del riesgo (por ejemplo, `[RSG-14]`, cuya contingencia sale de la reserva de C2), el uso de la reserva lo aprueba además el gestor de riesgos.

**Roles de área (dueños de riesgo)**

El equipo de trabajo decidió asignar un rol a cada uno de los miembros del equipo para asignar un encargado en los issues.

| Rol de área | Riesgos que le corresponden | Miembro del equipo |
|---|---|---|
| Gerente de proyecto | C7 y C8 | `@Gmiercrack` |
| Líder de firmware / IoT | C1 y C2 | `@Jmedinabe` |
| Líder de backend / plataforma | C3 y C6 | `@elhalconsas` |
| Líder de app móvil y UX | C4 | `@MasterJeremito54` |
| Líder de calidad y seguridad | C5 | `@manuelrestrepo23` |



### 3.6 Plan del proceso (GP 2.2)

1. **Preparar** (a.1, a.2, b.1): el gestor publica esta estrategia.
2. **Identificar** (c.1): se recorre cada categoría de 3.3 contra cada etapa de [[04c-Modelo-Ciclo-Vida]].
3. **Analizar y evaluar** (c.2, c.3): probabilidad, impacto y exposición.
4. **Definir respuesta** (c.4, d.1): estrategia, plan de acción y disparador.
5. **Registrar** (b.2): un issue `[RSG-XX]` por riesgo, con su dueño en *Assignee*.
6. **Criterio de salida:** todos los riesgos registrados con dueño. Ese conjunto es la línea base de riesgos.

### 3.7 Tratamiento y monitoreo durante la ejecución

> No se ejecuta en la Entrega 1. Se define para cuando el proyecto esté en marcha.

**Tratamiento (d.2, d.4; SP 3.2).** Las acciones preventivas se convierten en actividades `[ACT-XX]` del cronograma. Si se cumple un disparador, el dueño ejecuta la contingencia y la autoridad de aceptación aprueba el uso de la reserva. Si el tratamiento cambia un requisito o una cláusula, pasa por control de cambios antes de ejecutarse. Los riesgos de exposición 9 se escalan al cliente en un máximo de 2 días hábiles.

**Monitoreo (e.1–e.3; b.2 mantener; PMC SP 1.3).** Los riesgos de exposición alta se revisan cada semana y los de media cada 2 semanas, con un comentario de revisión en el issue. La efectividad se mide volviendo a medir el disparador. Al cerrar cada etapa se revisan las perspectivas y categorías y se buscan riesgos nuevos. Los cambios de estado de cada riesgo se registran con comentarios en el issue. Cuando un riesgo ya no puede ocurrir, el issue se cierra con un comentario que lo explique; nunca se borra.

---

## 4. Narrativa de implementación: cómo se lleva a cabo la gestión de riesgos

> **Caso concreto.** Se sigue un riesgo real del registro, `[RSG-01]` *SDK u OTA del collar del proveedor cerrado o insuficiente, o demora en la entrega de kits*, desde la preparación del proceso hasta su monitoreo. Entre paréntesis se indica la cláusula de la ISO/IEC/IEEE 12207:2017 o la práctica de CMMI que respalda cada decisión. Lo que ocurre durante la ejecución del proyecto se narra como se haría, porque en la Entrega 1 solo se define.

### 4.1 Un proceso administrado, con recursos y responsables

El equipo decidió que la gestión de riesgos no dependería de la memoria de una persona, sino de un proceso administrado con un registro compartido (**GG 2 Institucionalizar un proceso administrado**). `@manuelrestrepo23` lideró el ejercicio y dejó escrito el plan del proceso, con sus seis pasos y su criterio de salida (sección 3.6; **GP 2.2 Planificar el proceso**). Como recursos, el equipo dispuso del formulario *Riesgo*, la vista *Registro de Riesgos* del Project, el tiempo de cada dueño de riesgo y, para los riesgos de exposición alta, la reserva de contingencia que se dimensionará en el Paso 6 (**GP 2.3 Proveer recursos**). Cada categoría de riesgo quedó a cargo de un rol de área (sección 3.5), y la categoría C1, que incluye al proveedor del collar, quedó a cargo de `@Jmedinabe` como líder de firmware e IoT (**GP 2.4 Asignar responsabilidades**).

### 4.2 Estrategia y contexto: el proveedor del collar dentro del alcance del proceso

Al definir la estrategia (**a.1** *"Define the risk management strategy."*; **SP 1.3 Establecer una estrategia para la gestión del riesgo**), el equipo aplicó la nota de la tarea, que pide considerar a los proveedores de la cadena de suministro. En PetTracker eso no es un detalle: el equipo no fabrica hardware, y todo el firmware depende del SDK y de la OTA de un collar comprado a un tercero (`RI-09`). Por eso la gestión de riesgos se coordina con el proceso de Adquisición (6.1.1). Al registrar el contexto (**a.2** *"Define and record the context of the Risk Management process."*), el equipo anotó la preocupación del proveedor por sus plazos de fabricación y el soporte del SDK (sección 3.2), y creó la categoría **C1. Proveedor y hardware del collar** (sección 3.3; **SP 1.1 Determinar fuentes y categorías de riesgo**). También fijó los parámetros con los que se calificaría cualquier riesgo: los criterios de probabilidad, la escala de impacto y los umbrales de exposición de la sección 3.4 (**b.1** *"Define and record the risk thresholds and conditions under which a level of risk may be accepted."*; **SP 1.2 Definir parámetros de riesgo**).

### 4.3 Identificar el riesgo

Para identificar riesgos, el equipo cruzó cada categoría con cada etapa del modelo de ciclo de vida (**c.1** *"Identify risks in the categories described in the risk management context."*; **SP 2.1 Identificar riesgos**; **PP SP 2.2 Identificar los riesgos del proyecto**). Al cruzar C1 con el cierre de la Etapa 1 de [[04c-Modelo-Ciclo-Vida]], donde empieza la compra de los kits, apareció el riesgo: en el segmento de GPS de bajo costo que menciona el modelo verbal, muchos fabricantes entregan firmware cerrado o un SDK que no da acceso a la gestión de energía del módem y del GNSS, y los kits se importan con un plazo que controla el proveedor. `@Jmedinabe` lo registró como el issue `[RSG-01]`, con su causa, su efecto y su trazabilidad a `RI-09`, `RNF-01`, `RNF-02`, `RNF-04`, `RNF-17` y a los paquetes 1.4.1 y 1.4.2 de la EDT.

### 4.4 Analizar y evaluar el riesgo

`@Jmedinabe` estimó la probabilidad y el impacto con los parámetros de la sección 3.4 (**c.2** *"Estimate the likelihood of occurrence and consequences of each identified risk."*). La probabilidad es **Media**: el problema ocurre en una parte importante de los collares de bajo costo, pero que ocurra o no depende de un collar que todavía no se ha elegido. El impacto es **Alto**: sin un SDK que permita cargar firmware propio y hacer OTA, se bloquea toda la rama de firmware (EDT 1.4) y, con ella, la integración (1.6.4), que está en la ruta crítica, con un retraso estimado de más de 3 semanas si hay que cambiar de proveedor a mitad de la Etapa 2. La exposición resultó 2 × 3 = **6**, en el nivel alto (**c.3** *"Evaluate each risk against its risk thresholds."*; **SP 2.2 Evaluar, categorizar y priorizar riesgos**). Según la sección 3.4, eso obliga a darle tratamiento, a definir una contingencia con disparador y a revisarlo cada semana.

### 4.5 Definir el tratamiento

Como el riesgo supera el umbral aceptable, el equipo definió su tratamiento (**c.4** *"For each risk that does not meet its risk threshold, define and record recommended treatment strategies and measures."*; **d.1** *"Identify recommended alternatives for risk treatment."*; **SP 3.1 Desarrollar planes de mitigación de riesgo**). La estrategia elegida fue **mitigar**, con tres acciones preventivas: precalificar al menos dos proveedores con los criterios de [[04b-Declaracion-Alcance]] (sección 2.2), exigir antes de comprar el lote una prueba de concepto en el kit (cargar un firmware propio mínimo, leer el nivel de batería y hacer una OTA) y pedir los kits en paralelo con el cierre de la Etapa 1. Mientras llegan, la rama de firmware trabaja sobre un simulador del collar que implementa el contrato de interfaz. Como contingencia, si la prueba de concepto falla, se activa el proveedor alterno precalificado y se replanifica la rama de firmware. Para saber cuándo activarla, `@Jmedinabe` definió un **disparador** observable: *prueba de concepto no superada, o kits sin entregar en la fecha acordada más 5 días hábiles*.

### 4.6 Coordinar el tratamiento con el resto del plan

Con el tratamiento elegido, el equipo lo conectó con la planificación (**d.4** *"Once a risk treatment is selected, coordinate management action."*). `[RSG-01]` quedó enlazado a los paquetes 1.4.1 y 1.4.2 de la EDT, donde se definen los criterios de compra y se reciben los collares, y al proceso de Adquisición (6.1.1), que es el que ejecuta la precalificación y la prueba de concepto. Las acciones preventivas quedan como insumo para el Paso 6, donde se convertirán en actividades del cronograma. Como la exposición es alta, la contingencia queda como candidata a la reserva de contingencia del Paso 6, que deberá cubrir el costo de cambiar de proveedor. La misma evaluación de proveedores sirve además para aprovechar las oportunidades `[RSG-18]` y `[RSG-19]`, porque puede puntuar si el collar trae acelerómetro o GNSS asistido. Con esto, `[RSG-01]` quedó en el perfil de riesgos como parte de la línea base (**b.2** *"Establish and maintain a risk profile."*).

### 4.7 Tratamiento y monitoreo durante la ejecución

Esta parte se define en la Entrega 1 y se ejecutaría con el proyecto en marcha (sección 3.7). Como la exposición es alta, `@Jmedinabe` revisaría el riesgo cada semana y dejaría un comentario de revisión en el issue (**e.1** *"Continually monitor risks and the risk management context for changes and evaluate the risks when their state has changed."*; **PMC SP 1.3 Monitorear los riesgos del proyecto**). Si el disparador se cumple, `@Jmedinabe` activaría el proveedor alterno y la autoridad de aceptación aprobaría el uso de la reserva de contingencia (**d.2** *"Implement risk treatment alternatives for which the stakeholders determine that actions should be taken to make a risk acceptable."*; **SP 3.2 Implementar planes de mitigación de riesgo**). Si la contingencia obligara a cambiar un requisito o el cronograma, el cambio pasaría por control de cambios antes de ejecutarse. Después del tratamiento, la efectividad se mediría volviendo a observar el disparador y recalculando la exposición residual: una prueba de concepto superada, por ejemplo, haría bajar la probabilidad (**e.2** *"Implement and monitor measures to evaluate the effectiveness of risk treatments."*). Al cerrar cada etapa, el equipo revisaría de nuevo las categorías en busca de riesgos nuevos (**e.3** *"Continually monitor for the emergence of new risks and sources throughout the life cycle."*). Cuando el lote de collares quede aceptado y el riesgo ya no pueda ocurrir, el issue se cerraría con un comentario que lo explique, sin borrarlo.

### 4.8 Configuración y revisión con la alta gerencia

Todo el recorrido de `[RSG-01]` queda en el historial del issue y de esta página, y ningún riesgo se borra (**GP 2.6 Administrar la configuración**). El perfil de riesgos, con `[RSG-01]` entre los de exposición alta, se presenta al comité evaluador en la sustentación, y durante la ejecución se presentaría al cliente en cada revisión de hito (**b.3** *"Periodically provide the relevant risk profile to stakeholders based upon their needs."*; **GP 2.10 Revisar el estado con la alta gerencia**). Las perspectivas de los interesados de la sección 3.2 son las que dan sentido a esa presentación: al cliente le importan el plazo y el costo, y este riesgo afecta a los dos (**GP 2.7 Identificar e involucrar a los interesados**).

### 4.9 Resultado

Con `[RSG-01]` como hilo conductor, el proceso recorre todas las actividades seleccionadas de la 6.3.4: la planificación (a), el perfil de riesgos (b), el análisis (c), el tratamiento (d) y el monitoreo (e), estas dos últimas definidas para la ejecución. El mismo recorrido se aplicó a los 20 riesgos del registro, que forman la línea base de riesgos de PetTracker.
