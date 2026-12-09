# Paso 7d — Caracterización del Proceso de Implementación (6.4.7)

> **Líder del ejercicio de *tailoring*:** Juan Medina (`@Jmedinabe`)

---

## 1. Introducción

### 1.1 Identificación del proceso

- **Nombre del proceso:** Implementación (`6.4.7 Implementation process` en ISO/IEC/IEEE 12207:2017).
- **Relacionado con (de la tabla de selección de [[07a-Aplicacion-Normativa]]):** Calidad / Riesgos / Ruta crítica.
- **Justificación de la selección:** Implementación convierte el diseño en los componentes ejecutables de PetTracker y concentra riesgos de calidad y técnicos. La Rama Firmware comprende `[ACT-08]` y `[ACT-09]`, con **58,6 días esperados (34,9 % de la ruta crítica)** y holgura cero. La Rama Plataforma/App (`[ACT-12]`–`[ACT-14]`) avanza en paralelo y tiene 13,2 días de holgura antes de la convergencia. El proceso materializa controles relacionados con `[RSG-02]` (autonomía), `[RSG-03]` (pérdida de cobertura y almacenamiento), `[RSG-04]` (geocercas), `[RSG-05]`, `[RSG-06]`, `[RSG-08]`, `[RSG-09]` (OTA) y `[RSG-10]`, además de los requisitos de calidad enumerados en 07a.

### 1.2 Propósito y alcance

Este documento adapta ISO/IEC/IEEE 12207:2017 y CMMI al proceso de implementación de **PetTracker**. El proceso comprende la preparación de los entornos y las convenciones de trabajo, la construcción de los componentes de software de las dos ramas, y la gestión de sus versiones, documentación y defectos hasta que cada rama esté lista para la **Verificación (6.4.9)**.

La implementación no reemplaza el diseño (6.4.5), la verificación independiente (6.4.9) ni la integración del sistema (6.4.8). Tampoco comprende la fabricación industrial del collar ni la operación permanente después de la entrega, excluidas del alcance en [[04b-Declaracion-Alcance]].

La ejecución real se plantea para el proyecto de seis meses; en esta entrega se dejan definidos el método, las responsabilidades y los criterios de salida. El modelo de ciclo de vida ordena los trabajos de la siguiente manera:

1. **Rama Firmware:** diseño aprobado y kit de desarrollo disponible → implementación de firmware → verificación de firmware.
2. **Rama Plataforma y App:** diseño aprobado → implementación de backend, app móvil y visor web → verificación de la rama.
3. Las dos ramas se ejecutan concurrentemente y sus entregables verificados convergen en Integración (6.4.8).

### 1.3 Documentos complementarios

| Página / artefacto | Qué contiene | Relación con este proceso |
|---|---|---|
| [[07a-Aplicacion-Normativa]] | Matrices de calidad, riesgos y ruta crítica | Sustenta la selección de Implementación y prioriza sus controles |
| [[03a-Mapa-Procesos-Caracterizacion]] y `docs/mapa-procesos-rama-hardware.md` / `docs/mapa-procesos-rama-software.md` | Entradas, actividades, salidas y recursos de las dos ramas | Define la frontera operacional de Implementación |
| [[04b-Declaracion-Alcance]] | Alcance, requisitos de producto y EDT | Delimita qué componentes se implementan |
| [[04c-Modelo-Ciclo-Vida]] | Modelo concurrente de dos ramas | Define las dependencias, retornos por defectos y convergencia |
| [[02e-Requisitos-Interfaz]] y vista **Registro de Requisitos** | Interfaces `RI-01`–`RI-09`, RF y RNF | Fuente de requisitos y contratos que deben respetar los componentes |
| [[05a-Intro-Gestion-Riesgos]] + vista **Registro de Riesgos** | Riesgos `[RSG-01]`–`[RSG-20]` y acciones | Define los disparadores y las respuestas que afectan la implementación |
| [[06a-Intro-Estimacion]] + vista **Roadmap** | Actividades `[ACT-01]`–`[ACT-20]`, dependencias y responsables | Programa el trabajo, incluida la ruta crítica |
| [[06b-Presupuesto-Curva-S]] | Recursos y presupuesto | Identifica el costo de trabajo, infraestructura y herramientas |

---

## 2. Caracterización según ISO/IEC/IEEE 12207:2017

### 2.1 Contexto que justifica la adaptación (*tailoring*)

El propósito de `6.4.7.1` es *“to realize a specified system element”*. En PetTracker, el sistema se concreta en software embebido para un collar comercial y en una plataforma con aplicaciones de usuario. El proyecto no construye su propio hardware; por eso el firmware depende del SDK y del kit adquirido (`RI-09`), mientras la plataforma y la app se construyen conforme a la arquitectura y a los contratos de interfaz aprobados.

El ciclo de vida permite que ambas ramas trabajen en paralelo sobre las interfaces definidas en la arquitectura. Para mantenerlas compatibles, cada rama usa control de versiones, mantiene la trazabilidad requisito–componente y registra las dependencias de interfaz. Los componentes no se consideran listos para Integración hasta superar su Verificación (6.4.9). Las actividades de fabricación, operación continua y mantenimiento posterior quedan fuera del alcance.

### 2.2 Decisiones sobre actividades (`6.4.7.3`)

Los nombres de las actividades se conservan en inglés para facilitar su correspondencia con la edición normativa. Las citas breves identifican la actividad seleccionada; las decisiones y su ejecución se adaptan al alcance de PetTracker.

| Actividad de la norma | Decisión | Justificación en PetTracker |
|---|---|---|
| **a) “Prepare for implementation”** | **Se aplica, con alcance de proyecto** | Antes de codificar se confirma que el diseño y sus interfaces están aprobados, se dispone de las herramientas y entornos por rama, y se acuerdan convenciones de repositorio, revisión, compilación y registro de defectos. No se crea un proceso organizacional estándar: el equipo es temporal y el alcance es un proyecto único. |
| **b) “Perform implementation”** | **Se aplica en las dos ramas** | Se construyen los componentes descritos en el diseño. Firmware implementa el ciclo de reporte, consumo, almacenamiento local, sincronización y actualización remota; Plataforma/App implementa servicios de ingestión y rastreo, alertas, privacidad, paneles e interfaces móviles/web definidos en el alcance. |
| **c) “Manage results of implementation”** | **Se aplica** | Cada cambio produce una versión identificable y revisable; se mantienen trazabilidad, documentación técnica y registros de defectos. La entrega a Verificación incluye el código y la versión compilada, requisitos cubiertos, instrucciones de compilación/despliegue en pruebas y defectos conocidos. |

La preparación, construcción y gestión de resultados son aplicables porque el proyecto entrega software que debe integrarse desde dos ramas independientes. No se adopta una cadena de aprobación corporativa ni documentación propia de una organización de desarrollo de gran escala; se usan controles proporcionados al equipo de cinco integrantes, con GitHub y los entornos presupuestados para desarrollo, *staging* y pruebas.

### 2.3 Resultados del proceso en el proyecto

Los resultados que se esperan de la implementación son:

| Resultado para PetTracker | Evidencia / criterio de salida |
|---|---|
| Estrategia de implementación por rama definida | Plan breve de trabajo, rama responsable, herramientas, dependencias de interfaz y orden de construcción documentados |
| Componentes de firmware construidos | Código y compilaciones identificadas para las funciones incluidas en `[ACT-08]` y `[ACT-09]` |
| Componentes de plataforma y aplicaciones construidos | Backend, app móvil y visor web implementados conforme a la arquitectura y entregables de la EDT |
| Resultados bajo control de versiones | Revisiones de código, historial Git, versiones compilables y matriz de trazabilidad requisito–componente |
| Paquetes listos para verificación por rama | Entrega reproducible al responsable de Calidad/Seguridad, con instrucciones, resultados de comprobaciones de construcción y defectos abiertos |

Estos criterios no sustituyen los resultados de Verificación: las medidas de calidad y los criterios de aceptación se demuestran en las actividades y casos de prueba de 6.4.9, Integración y Validación.

---

## 3. Caracterización según CMMI

Se adopta **GG 2** — *«Institucionalizar un proceso administrado»* — con las prácticas genéricas que hacen repetible y controlable la implementación. Para el trabajo técnico, se selecciona **SG 3** — *«Implementar el diseño»* — del área de proceso **Solución Técnica (TS)**. El diseño ya se desarrolla en 6.4.5; por lo tanto, no se duplican aquí los objetivos de selección de soluciones ni de desarrollo del diseño. La fuente de CMMI empleada por el equipo es *Una Introducción a CMMI* (Villagra, 2006).

### 3.1 Objetivo y prácticas genéricas (`GG 2`)

| Práctica genérica | Decisión | Aplicación en PetTracker |
|---|---|---|
| **GP 2.1** — *«Establecer políticas organizacionales»* | **No se aplica** | La consultora del caso no dispone de políticas corporativas de desarrollo que deban institucionalizarse. Las reglas específicas de este proyecto se establecen en este tailoring y en los repositorios. |
| **GP 2.2** — *«Planificar el proceso»* | **Se aplica** | El trabajo se distribuye por rama y por actividades del Roadmap: firmware (`[ACT-08]`, `[ACT-09]`) y plataforma/app (`[ACT-12]`–`[ACT-14]`), con dependencias y criterios de salida hacia Verificación. |
| **GP 2.3** — *«Proveer recursos»* | **Se aplica** | Se asignan cinco roles, GitHub, herramientas de desarrollo de firmware, *frameworks* de backend y app, infraestructura de desarrollo/*staging*/pruebas y servicios externos presupuestados. |
| **GP 2.4** — *«Asignar responsabilidades»* | **Se aplica** | `@Jmedinabe` lidera Firmware/IoT; `@elhalconsas`, Backend/Plataforma; `@MasterJeremito54`, App móvil/UX; `@manuelrestrepo23`, Calidad/Seguridad; y `@Gmiercrack`, Gerencia/Arquitectura y resolución de dependencias entre ramas. |
| **GP 2.5** — *«Entrenar al personal»* | **Se aplica de forma acotada** | Antes de la implementación de firmware, se atiende la brecha de conocimiento asociada a `[RSG-14]` mediante la preparación técnica prevista en `[ACT-07]`: uso del SDK, herramientas de compilación y recuperación/OTA. La capacitación no se extiende a un programa organizacional. |
| **GP 2.6** — *«Administrar la configuración»* | **Se aplica** | Código, configuraciones, dependencias, compilaciones, documentación, interfaces y versiones se controlan en Git. Los cambios de requisitos o diseño se trazan y aprueban antes de incorporarse a una versión candidata. |
| **GP 2.7** — *«Identificar e involucrar a los interesados»* | **Se aplica** | Se involucran los responsables de las dos ramas, Arquitectura, Calidad/Seguridad, el responsable de Integración y el cliente en las revisiones de requisitos e interfaces aplicables. |
| **GP 2.8** — *«Monitorear y controlar los procesos»* | **Se define para ejecución** | Durante el desarrollo, Gerencia revisa el avance de las actividades y los riesgos, en particular `[RSG-02]` y el hito de Firmware sin holgura; se registran desviaciones y acciones en GitHub Projects. |
| **GP 2.9** — *«Evaluar objetivamente la adhesión»* | **Se aplica en las compuertas** | Calidad/Seguridad revisa que los componentes respeten los requisitos, convenciones de control de versiones y evidencia de construcción antes de aceptar el paquete para Verificación. La revisión de código no reemplaza las pruebas independientes de 6.4.9. |
| **GP 2.10** — *«Revisar el estado con la alta gerencia»* | **Se aplica** | `@Gmiercrack` revisa los hitos de implementación, bloqueos de interfaz, riesgos de alto impacto y decisión de pasar cada rama a Verificación. Los cambios que afecten alcance, plazo o presupuesto se escalan conforme al plan del proyecto. |

### 3.2 Área de proceso principal — Solución Técnica (`TS`)

Se selecciona únicamente el objetivo de TS que transforma el diseño en componentes implementados. La descripción de los trabajos de TS se limita a estas prácticas; la verificación formal y la integración del producto se mantienen en sus procesos propios.

| Objetivo / práctica específica | Decisión | Aplicación en PetTracker |
|---|---|---|
| **SG 3** — *«Implementar el diseño»* | **Se aplica** | Las soluciones y diseños aprobados se convierten en componentes compilables en las dos ramas. |
| **SP 3.1** — *«Implementar el diseño»* | **Se aplica** | Cada responsable construye los componentes de su rama según sus descripciones, requisitos asignados, interfaces y restricciones. Los cambios se revisan y quedan asociados a requisitos y versiones concretas. |
| **SP 3.2** — *«Desarrollar documentación de soporte del producto»* | **Se aplica, con alcance proporcional** | Se prepara documentación suficiente para compilar, configurar y desplegar en el entorno de pruebas, explicar las interfaces, identificar parámetros y entregar los componentes a Verificación e Integración. No se redactan manuales operativos de producción que estén fuera del alcance. |

**Interacción con otras áreas y procesos.** La gestión detallada de líneas base y cambios se mantiene en Gestión de la Configuración (6.3.5); la evaluación objetiva de los componentes, en Verificación (6.4.9); la unión de las ramas, en Integración (6.4.8); y el seguimiento de riesgos, en Gestión de Riesgos (6.3.4). Estos procesos complementan la implementación sin duplicar su tailoring.

---

## 4. Narrativa de implementación consolidada

> **Escenario operativo en PetTracker.** La narrativa describe la ejecución propuesta durante la etapa de construcción del ciclo de vida de seis meses. Las dos ramas avanzan en paralelo después del diseño; entre paréntesis se indican las cláusulas que respaldan cada acción.

### 4.1 Preparación de las ramas y asignación del trabajo

Antes de iniciar la construcción, `@Gmiercrack` confirma que cada rama cuenta con el diseño aprobado, requisitos asignados y contratos de interfaz acordados. Se establece como estrategia mantener dos flujos concurrentes, Firmware y Plataforma/App, y utilizar el mismo repositorio Git con ramas y revisiones para que sus cambios puedan integrarse sin perder trazabilidad (**ISO 12207 `6.4.7.3 a)`**, **CMMI GG 2**, **GP 2.2**, **TS SP 3.1**).

`@Gmiercrack` coordina las dependencias y el avance; `@Jmedinabe` implementa Firmware/IoT; `@elhalconsas` desarrolla Backend/Plataforma; `@MasterJeremito54` construye la App móvil/UX; y `@manuelrestrepo23` realiza revisiones de Calidad/Seguridad y prepara la recepción de los paquetes para Verificación (**CMMI GP 2.4**, **GP 2.7**). El entorno de trabajo incluye el kit de desarrollo del collar y su SDK para Firmware, los *frameworks* y servicios definidos para Plataforma/App, GitHub y los entornos de desarrollo y pruebas presupuestados (**CMMI GP 2.3**).

Antes de `[ACT-08]`, `@Jmedinabe` completa la preparación técnica contemplada en `[ACT-07]` para reducir la brecha de conocimiento sobre el SDK y OTA relacionada con `[RSG-14]`. El equipo acuerda convenciones para cambios revisables, identificación de compilaciones, documentación de configuración y registro de defectos. Estas reglas hacen que una compilación pueda reconstruirse y que su relación con el requisito de origen sea comprobable (**ISO 12207 `6.4.7.3 a)`**, **CMMI GP 2.5**, **GP 2.6**).

### 4.2 Construcción del firmware y tratamiento de riesgos

En `[ACT-08]`, `@Jmedinabe` implementa sobre el kit y el SDK real el ciclo de reporte de ubicación cada 30 segundos, la operación de ahorro de emergencia, el almacenamiento local FIFO de hasta 180 registros y la sincronización al recuperar cobertura. Cada componente se vincula con los requisitos de firmware y sus interfaces, especialmente `RI-09`. En `[ACT-09]` se implementa la actualización remota con mecanismo de recuperación/ *rollback* para reducir el riesgo de dejar el dispositivo inutilizable (**ISO 12207 `6.4.7.3 b)`**, **CMMI TS SP 3.1**).

Durante el trabajo, el equipo controla los cambios y conserva en Git la versión del código, las dependencias y las compilaciones correspondientes. Se mantienen los requisitos de autonomía (`RNF-01`, operación de 24 h; `RNF-02`, modo de ahorro), almacenamiento (`RNF-04`) y sincronización (`RNF-05`) como trazabilidad y criterios que deberá demostrar Verificación. Los riesgos de autonomía `[RSG-02]`, pérdida de cobertura `[RSG-03]` y actualización OTA `[RSG-09]` se registran y escalan si sus disparadores se presentan; implementar el mecanismo no se considera por sí solo evidencia de que el umbral ya fue satisfecho (**CMMI GP 2.6**, **GP 2.8**).

### 4.3 Construcción de Plataforma y App

En paralelo, las actividades `[ACT-12]`–`[ACT-14]` materializan los diseños de backend/plataforma, app móvil y visor web. `@elhalconsas` implementa ingestión y servicios de rastreo; `@MasterJeremito54` implementa las experiencias móviles y web; ambos respetan los contratos de interfaz, los controles de acceso, la privacidad y las decisiones de seguridad acordadas. Las funcionalidades cubren mapas y ubicación, geocercas y alertas, datos compartidos con acceso autorizado y funciones administrativas contempladas en el alcance (**ISO 12207 `6.4.7.3 b)`**, **CMMI TS SP 3.1**).

La implementación incorpora los requisitos de calidad de plataforma y aplicaciones como objetivos verificables: tiempo de carga de la app (≤ 3 s, `RNF-12`), respuesta del rastreo (≤ 2 s, `RNF-13`), notificaciones (`RNF-11`), compatibilidad Android/iOS (`RNF-15`), seguridad (`RNF-10`) y privacidad/roles (`RNF-18`). La disponibilidad y recuperabilidad (`RNF-09`) se abordan mediante la arquitectura y configuración acordadas, y se evalúan en sus entornos y pruebas correspondientes; el equipo no presume operación 24/7, excluida del alcance. Calidad/Seguridad revisa los componentes y los riesgos aplicables, entre ellos los de privacidad y entrega de notificaciones (`[RSG-06]`, `[RSG-08]`, `[RSG-10]`), sin reemplazar las pruebas de Verificación (**CMMI GP 2.8**, **GP 2.9**).

### 4.4 Gestión de resultados, documentación y entrega a Verificación

Al completar cada bloque, los desarrolladores actualizan la documentación técnica necesaria: instrucciones de compilación, configuración del entorno, interfaces utilizadas, dependencias y limitaciones conocidas. Las revisiones de código y los cambios quedan versionados; cada defecto se registra con pasos para reproducirlo, componente afectado, requisito relacionado y estado. Cuando un defecto requiere modificar el diseño o un requisito, no se corrige mediante un cambio informal: se remite al responsable de configuración y se evalúa su impacto antes de generar una nueva versión (**ISO 12207 `6.4.7.3 c)`**, **CMMI TS SP 3.2**, **GP 2.6**).

Al finalizar, cada rama entrega a Verificación (6.4.9) una versión identificada y reproducible, los requisitos trazados a sus componentes, la documentación mínima y los defectos abiertos. Calidad/Seguridad confirma que el paquete está completo y que las compilaciones se pueden repetir; la verificación ejecuta entonces los casos y medidas definidos para esa rama. Si encuentra un defecto bloqueante, este vuelve a Implementación para corrección y se genera una nueva versión que debe verificarse de nuevo. Ninguna rama se declara lista para Integración (6.4.8) hasta superar su compuerta de Verificación (**ISO 12207 `6.4.7.3 c)`**, **CMMI GP 2.9**, **GP 2.10**).

### 4.5 Verificación de cobertura normativa

| Marco normativo | Cláusulas seleccionadas | Secciones donde se integran |
|---|---|---|
| **ISO/IEC/IEEE 12207:2017 (`6.4.7`)** | Propósito `6.4.7.1`; actividades `6.4.7.3 a)`–`c)` | `4.1` a `4.4` |
| **CMMI — Nivel 2 (`GG 2`)** | `GP 2.2`–`GP 2.10`, excepto `GP 2.1` | `4.1` a `4.4` |
| **CMMI — Solución Técnica (`TS`)** | `SG 3`, `SP 3.1` y `SP 3.2` | `4.1` a `4.4` |