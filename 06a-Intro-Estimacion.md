# Paso 6.1 — Introducción a Estimación, Cronograma y Presupuesto

Redactar una breve introducción de cómo el equipo abordará la
estimación de esfuerzos, el cronograma y el presupuesto, mediante un
ejercicio de *tailoring* de los procesos correspondientes de la norma
de ciclo de vida (ISO/IEC/IEEE 12207:2017) y de los objetivos y
prácticas específicas y genéricas del CMMI asociados a dichos procesos.

> Este ejercicio debe ser liderado por un (1) integrante del equipo,
> distinto de quien lideró el Paso 5, de modo que — junto con los tres
> (3) procesos mínimos del Paso 7 — cada uno de los cinco integrantes
> del equipo realice un ejercicio completo e independiente de
> *tailoring* de ISO/IEC/IEEE 12207 y CMMI.

## Desarrollo del tailoring

**Líder del ejercicio de tailoring:** Samuel Abreu Velez (`@elhalconsas`)

### 1. Introducción

#### 1.1 Propósito del documento
Este documento establece la adaptación normativa (*tailoring*) de **ISO/IEC/IEEE 12207:2017** y **CMMI** (*Una Introducción a CMMI*, Villagra, 2006) para ejecutar la **estimación de esfuerzos, la planificación del cronograma y la formulación del presupuesto** del proyecto **PetTracker** (Paso 6 de la Entrega 1). Toma como insumos la línea base de requisitos (`[[02b-Actores]]`–`[[02e-Requisitos-Interfaz]]` e Issues `tipo:funcional` / `tipo:no-funcional`), el mapa de procesos (`[[03a-Mapa-Procesos-Caracterizacion]]`), la declaración de alcance y EDT (`[[04b-Declaracion-Alcance]]`), el ciclo de vida concurrente (`[[04c-Modelo-Ciclo-Vida]]`) y el registro de riesgos (`[[05a-Intro-Gestion-Riesgos]]`), estableciendo las líneas base de esfuerzo (**FPA** y **Planning Poker**), tiempo (**PERT** y **ruta crítica**) y costo (**presupuesto con reservas** y **curva S**) para el plazo contractual de seis (6) meses (`26 semanas`).

#### 1.2 Documentos complementarios
| Artefacto | Qué contiene | Relación con este paso |
| ------ | ------ | ------ |
| Issues + vista **Registro de Requisitos** | Módulos, 32 requisitos funcionales (`RF-01`–`RF-32`) y 18 RNF (`RNF-01`–`RNF-18`) | Base para el conteo funcional FPA y la asignación de *Story Points* en Planning Poker |
| [[02e-Requisitos-Interfaz]] | 9 interfaces externas (`RI-01` a `RI-09`) | Define los archivos lógicos de interfaz (`EIF`) y los canales de transacción (`EI`/`EO`/`EQ`) en FPA |
| [[04b-Declaracion-Alcance]] | Objetivos, restricciones (6 meses, sin fabricación de hardware ni operación 24/7) y EDT (`1.1`–`1.7`) | Paquetes de trabajo que originan hitos y actividades `[ACT-XX]` |
| [[04c-Modelo-Ciclo-Vida]] | Ciclo de vida concurrente en dos ramas (Rama 1: Collar/Firmware; Rama 2: Plataforma/App/Web) | Define el paralelismo y el punto de convergencia (`1.6.4`) para PERT y ruta crítica |
| [[05a-Intro-Gestion-Riesgos]] + **Registro de Riesgos** | Riesgos identificados y priorizados (`[RSG-XX]`) | Sustenta la cuantificación y disparadores de la reserva de contingencia |
| Issues (`label:actividad`) + vista **Roadmap** | 7 hitos (*Milestones*), actividades `[ACT-XX]`, estimación PERT, ruta crítica y Gantt | Cronograma operativo derivado de este ejercicio de *tailoring* |
| [[06b-Presupuesto-Curva-S]] | Desglose del costo base, reservas de contingencia/gestión y curva S | Línea base financiera derivada de este ejercicio de *tailoring* |

---

### 2. Uso y adaptación de las normas (*tailoring*)

#### 2.1 ISO/IEC/IEEE 12207:2017 — Procesos 6.3.1 (*Project planning process*) y 6.3.2 (*Project assessment and control process*)
En el Paso 4 (`[[04a-Tailoring-Normativo-Planificacion-Proyecto]]`) se ejecutó la actividad `6.3.1.3 a)` (*Define the project*). En este paso se ejecuta íntegramente `6.3.1.3 b)` (*Plan project and technical management*) y se aplican parcialmente dos tareas de `6.3.2.3 b)` (*Assess the project*) para definir la línea base de medición de desempeño (curva S e hitos), omitiendo la activación y ejecución operativa por tratarse de una propuesta de planificación inicial.

**Proceso principal — `6.3.1 Project planning process`:**
* **Propósito (`6.3.1.1`):** *"The purpose of the Project Planning process is to produce and communicate effective and workable plans."*
* **Resultados esperados (`6.3.1.2`):** *"As a result of the successful implementation of the Project Planning process: a) The project plans are defined and available; b) Roles, responsibilities, accountabilities, and authorities are defined; c) Resources and services necessary to achieve the project objectives are formally requested and committed; d) Project plans are activated."*

**Proceso complementario — `6.3.2 Project assessment and control process`:**
* **Propósito (`6.3.2.1`):** *"The purpose of the Project Assessment and Control process is to determine the status of the project and ensure that the project performs according to plans and schedules, within projected budgets, and it satisfies technical objectives."*
* **Resultados esperados (`6.3.2.2`):** *"As a result of the successful implementation of the Project Assessment and Control process: a) Performance measures are made available; b) The adequacy of roles, responsibilities, accountabilities, and authorities is assessed; c) The adequacy of resources and services is assessed; d) Project performance is analyzed; e) Deviations from project plans and schedules are recorded, analyzed, and reported; f) Project plans are updated as needed; g) Corrective action is taken when project achievement is not projecting satisfaction of planned targets; h) Project actions are authorized to proceed to the next milestone or event."*

| Cláusula ISO/IEC/IEEE 12207:2017 | Decisión | Justificación en PetTracker |
| ------ | ------ | ------ |
| **6.3.1.3 a) Define the project** | **Insumo previo** | Ejecutado en el Paso 4 (`[[04b-Declaracion-Alcance]]` y `[[04c-Modelo-Ciclo-Vida]]`), entregando los objetivos, restricciones, alcance, EDT (`1.1`–`1.7`) y ciclo de vida concurrente. |
| **6.3.1.3 b) Plan project and technical management — tarea 1:** *"Define and maintain a project schedule based on management and technical objectives and work estimates."* | **Se aplica** | Traduce los paquetes de la EDT (`1.1`–`1.7`) y las estimaciones de esfuerzo en hitos y actividades `[ACT-XX]` con duraciones PERT y ruta crítica dentro del límite de 26 semanas (6 meses) en GitHub Projects (*Roadmap*). |
| **6.3.1.3 b) tarea 2:** *"Define achievement criteria for the life cycle stage decision gates, delivery dates and major dependencies on external inputs or outputs."* | **Se aplica** | Establece los 7 hitos (*Milestones*) y criterios de verificación para cada compuerta (cierre de arquitectura, aceptación del lote de collares `6.1.1`, convergencia en integración E2E `1.6.4`, validación en campo `1.6.5` y liberación `v1.0`). |
| **6.3.1.3 b) tarea 3:** *"Define the costs and plan a budget."* | **Se aplica** | Cuantifica el costo base (`$139.930.000 COP`), la reserva de contingencia (`10 %`), la reserva de gestión (`5 %`) y la distribución mensual de la Curva S (`[[06b-Presupuesto-Curva-S]]`). |
| **6.3.1.3 b) tarea 4:** *"Define roles, responsibilities, accountabilities, and authorities."* | **Se aplica (operativo)** | Asigna los 5 roles técnicos del equipo (Gerencia/Arquitectura, Firmware/IoT, Backend/Cloud, App Móvil/UX y QA/Seguridad) a los paquetes EDT, actividades `[ACT-XX]` y tarifas horarias en el presupuesto. |
| **6.3.1.3 b) tarea 5:** *"Define the infrastructure and services required."* | **Se aplica** | Define los ambientes de desarrollo, *staging* y pruebas (`EDT 1.1.6`), servicios cloud/geoespaciales, planes SIM M2M, APIs externas y matrices de dispositivos móviles requeridos durante los 6 meses. |
| **6.3.1.3 b) tarea 6:** *"Plan the acquisition of materials and enabling systems and services supplied from outside the project."* | **Se aplica (acotada)** | Programa la compra del lote inicial de 45 collares GPS comerciales (`6.1.1`, `EDT 1.4.1–1.4.2`) y el registro de cuentas de desarrollador en Google Play y App Store (`RI-08`), excluyendo operación 24/7 post-entrega. |
| **6.3.1.3 b) tarea 7:** *"Generate and communicate a plan for project and technical management and execution, including reviews."* | **Parcial** | Publica la estimación (`06a`), el *Roadmap* y el presupuesto (`06b`) como líneas base parciales revisadas por el equipo y el docente/monitor, para su consolidación integral en el PMP (`[[08a-PMP]]`) en el Paso 8. |
| **6.3.1.3 c) Activate the project:** *"Obtain authorization for the project, submit requests for required resources, and implement project plans."* | **No se aplica** | Corresponde a la autorización contractual y arranque operativo real, fuera del alcance de esta etapa de formulación y oferta. |
| **6.3.2.3 b) Assess the project — tarea 3:** *"Assess project and technical status against appropriate plans to determine actual and projected cost, schedule, and performance variances."* | **Parcial (solo línea base)** | Establece la Curva S (`[[06b-Presupuesto-Curva-S]]`) como línea base de valor planificado (PV) para calcular futuras variaciones de costo y cronograma durante la ejecución; no se ejecuta seguimiento real en la Entrega 1. |
| **6.3.2.3 b) Assess the project — tarea 6:** *"Assess progress using measured achievement and milestone completion."* | **Parcial (solo línea base)** | Define los 7 *Milestones* y métricas de avance en el *Roadmap* como puntos de control futuros; el seguimiento operativo se documenta como regla de gobierno en `[[08a-PMP]]`. |

---

#### 2.2 CMMI — Objetivo y prácticas genéricas (`GG 2`)
Se aplica el objetivo genérico **`GG 2 Institucionalizar un proceso administrado`**: *"El proceso se institucionaliza como un proceso administrado"* (*Una Introducción a CMMI*, Villagra, 2006), garantizando que las estimaciones, el cronograma y el presupuesto sean trazables, reproducibles y controlados como líneas base.

| Práctica genérica (`GG 2`) | Decisión | Aplicación en PetTracker |
| ------ | ------ | ------ |
| **GP 2.1 Establecer una política organizacional** | **No se aplica** | La consultora académica no cuenta con políticas organizacionales formales previas; la disciplina de ejecución se rige por las reglas de la rúbrica y este plan (criterio alineado con `[[04a-Tailoring-Normativo-Planificacion-Proyecto]]`). |
| **GP 2.2 Planificar el proceso** | **Se aplica** | Samuel Abreu define la secuencia de trabajo del Paso 6: *tailoring* normativo → conteo FPA y sesión de Planning Poker → modelado PERT y ruta crítica en *Roadmap* → presupuesto, reservas y Curva S. |
| **GP 2.3 Proveer recursos** | **Se aplica** | Se habilitan el repositorio y Project de GitHub (*Roadmap*, *Milestones*, formulario `actividad.yml`), el libro de cálculo `Estimacion-Esfuerzos-PetTracker.xlsx`, la EDT (`04b`), el ciclo de vida (`04c`) y el registro de riesgos (`05a`). |
| **GP 2.4 Asignar responsabilidades** | **Se aplica** | Ejercicio liderado por **Samuel Abreu (`@elhalconsas`)** (distinto de Manuel Restrepo, líder del Paso 5), con participación de los 5 integrantes en las rondas de estimación y asignación por paquetes EDT. |
| **GP 2.5 Entrenar al personal** | **No se aplica** | Los integrantes ya dominan las técnicas de FPA (IFPUG), Planning Poker, PERT/CPM y Curva S, por lo que no se requiere capacitación previa. |
| **GP 2.6 Administrar la configuración** | **Se aplica** | El libro `Estimacion-Esfuerzos-PetTracker.xlsx`, los issues `[ACT-XX]` y la página `[[06b-Presupuesto-Curva-S]]` quedan versionados en GitHub como **Línea Base de Desempeño** (alcance-tiempo-costo). |
| **GP 2.7 Identificar e involucrar a los interesados** | **Se aplica** | Participación consensuada de los 5 integrantes en Planning Poker y estimación PERT, junto con validación de criterios frente a las necesidades de los interesados (`[[02d-Necesidades-Interesados]]`). |
| **GP 2.8 Monitorear y controlar el proceso** | **No se aplica** | Corresponde al seguimiento de ejecución activa del proyecto, fuera del alcance de la formulación inicial. |
| **GP 2.9 Evaluar objetivamente la adherencia** | **No se aplica** | Las auditorías formales de aseguramiento de calidad sobre la ejecución del proceso quedan fuera del alcance de este paso. |
| **GP 2.10 Revisar el estado con la alta gerencia** | **Se aplica** | El equipo presenta la estimación de esfuerzos, el cronograma (*Roadmap*) y la Curva S al docente/monitor —quien en el escenario de licitación actúa como **alta gerencia / comité evaluador**— antes de consolidar la línea base (en coherencia con `[[04a-Tailoring-Normativo-Planificacion-Proyecto]]` y en sustitución de `SG 3`). |

---

#### 2.3 CMMI — Área de proceso `Planificación del Proyecto (PP)`
Se ejecutan en profundidad completa los objetivos específicos **`SG 1`** y **`SG 2`** del área de proceso **Planificación del Proyecto (PP)** (*Una Introducción a CMMI*, Villagra, 2006):

| Objetivo / práctica CMMI (`PP`) | Decisión | Aplicación en PetTracker |
| ------ | ------ | ------ |
| **SG 1 Establecer estimaciones:** *"Se establecen y mantienen estimaciones de los parámetros de planificación del proyecto."* | **Se aplica** | Cuantifica formalmente el tamaño funcional, la complejidad relativa, el esfuerzo en horas-persona y el costo del proyecto. |
| **SP 1.1 Estimar el alcance del proyecto** | **Insumo previo** | Ya ejecutado en `[[04b-Declaracion-Alcance]]` mediante la delimitación de fronteras y la EDT (`1.1`–`1.7`). |
| **SP 1.2 Estimar atributos de las tareas y de los productos del proyecto** | **Se aplica** | Determina el tamaño funcional mediante **FPA** (`268 UFP` / `327 AFP` con `VAF = 1,22`) y la complejidad relativa de requisitos y paquetes técnicos mediante **Planning Poker** (`156 Story Points`). |
| **SP 1.3 Definir el ciclo de vida del proyecto** | **Insumo previo** | Ya ejecutado en `[[04c-Modelo-Ciclo-Vida]]` (modelo concurrente con bifurcación en Rama Firmware y Rama Plataforma/App). |
| **SP 1.4 Estimar esfuerzo y costo del proyecto** | **Se aplica** | Convierte los `327 AFP` (`2.289 h`) y `156 SP` (`2.340 h`) en esfuerzo por rol (`18 h/semana` por integrante durante 26 semanas) y valoriza talento humano, hardware (`6.1.1`), infraestructura y reservas (`[[06b-Presupuesto-Curva-S]]`). |
| **SG 2 Desarrollar el plan de proyecto:** *"Se establece y mantiene un plan de proyecto como base para administrar el proyecto."* | **Se aplica** | Integra cronograma, hitos, ruta crítica, asignación de recursos y presupuesto escalonado en el tiempo. |
| **SP 2.1 Establecer el cronograma y el presupuesto del proyecto** | **Se aplica** | Construye el cronograma en GitHub Projects (*Roadmap*) con 7 *Milestones*, actividades `[ACT-XX]`, tiempos PERT ($t_e = \frac{O + 4M + P}{6}$) y **ruta crítica** en 26 semanas (`130 días laborables`), articulado con la **Curva S** (`$153.923.000 COP`). |
| **SP 2.2 Identificar los riesgos del proyecto** | **Insumo previo** | Ya ejecutado en `[[05a-Intro-Gestion-Riesgos]]` y en los Issues `[RSG-XX]`; alimenta directamente el cálculo de la reserva de contingencia. |
| **SP 2.3 Planificar la administración de datos del proyecto** | **Parcial** | Define la estructura y trazabilidad entre los archivos fuente de estimación (`Estimacion-Esfuerzos-PetTracker.xlsx`), Issues `[ACT-XX]`, *Roadmap* y Wiki (`06a`, `06b`). |
| **SP 2.4 Planificar recursos necesarios para el proyecto** | **Se aplica** | Balancea la dedicación semanal de los 5 integrantes (`90 h/semana` totales) y programa la adquisición del lote inicial de 45 collares GPS comerciales (`6.1.1`) y ambientes de prueba (`1.1.6`). |
| **SP 2.5 Planificar la adquisición de conocimiento y habilidades** | **No se aplica** | No se contemplan planes de formación externa durante los 6 meses del proyecto. |
| **SP 2.6 Planificar la participación de los interesados en el proyecto** | **No se aplica** | La gestión formal de comunicaciones externas queda fuera del alcance de esta entrega. |
| **SP 2.7 Establecer el plan del proyecto** | **No se aplica en este paso** | La consolidación integral de todos los planes parciales en el Plan de Gestión del Proyecto (PMP) se realiza en el Paso 8 (`[[08a-PMP]]`). |
| **SG 3 Obtener el compromiso de los interesados acerca del plan de proyecto** (`SP 3.1`–`SP 3.3`): *"Se obtienen y mantienen compromisos con el plan de proyecto."* | **No se aplica** | Se sustituye por la práctica genérica **`GP 2.10`** (revisión con el docente/comité evaluador), manteniendo plena coherencia con `[[04a-Tailoring-Normativo-Planificacion-Proyecto]]`. |

---

### 3. Cómo aborda el equipo la estimación, el cronograma y el presupuesto

1. **Institucionalización y apertura del proceso (`GG 2`, `GP 2.2`, `GP 2.3`, `GP 2.4`):** Con la declaración de alcance y EDT (`[[04b-Declaracion-Alcance]]`), el ciclo de vida concurrente (`[[04c-Modelo-Ciclo-Vida]]`) y el registro de riesgos (`[[05a-Intro-Gestion-Riesgos]]`) establecidos como línea base, **Samuel Abreu (`@elhalconsas`)** asumió el liderazgo del Paso 6 (`GP 2.4`), definiendo un flujo en cuatro etapas (`GP 2.2`) y habilitando el libro de cálculo `Estimacion-Esfuerzos-PetTracker.xlsx`, la plantilla `actividad.yml` y la vista *Roadmap* en GitHub Projects (`GP 2.3`).
2. **Estimación de tamaño y esfuerzo por doble método (`ISO 6.3.1.3 b) 3)`, `CMMI SG 1`, `SP 1.2`, `SP 1.4`, `GP 2.7`):** Para evitar sesgos de una sola técnica, el equipo aplicó dos métodos independientes sobre los 32 requisitos funcionales (`RF-01`–`RF-32`), las 9 interfaces (`RI-01`–`RI-09`) y los 36 paquetes de la EDT (`1.1`–`1.7`):
   * Primero, mediante **Análisis de Puntos de Función (FPA — IFPUG)**, se identificaron 7 archivos lógicos internos (`ILF`: usuarios, mascotas/collares, telemetría operativa, geocercas, historial/buffer *offline*, alertas y enlaces/soporte), 3 archivos de interfaz externa (`EIF`: cartografía `RI-03`, tramas GNSS/celular `RI-01/RI-02` y telemetría/SDK del collar `RI-09`) y 42 funciones transaccionales (`19 EI`, `13 EO`, `10 EQ`), obteniendo `268 UFP`. Al evaluar las 14 características generales del sistema (`TDI = 57`, penalizadas por telemetría cada `30 s`, memoria *offline* FIFO de `180` registros, alertas de geocerca `≤ 2 s` y cifrado `TLS 1.3`/`AES-256`), se obtuvo $VAF = 1,22$ y `327 AFP`, que a una productividad calibrada de `7 h/AFP` arrojaron **`2.289 horas-persona`**.
   * Segundo, los 5 integrantes ejecutaron una sesión consensuada de **Planning Poker** (`GP 2.7`) en escala de Fibonacci modificada (`1, 2, 3, 5, 8`) cubriendo tanto las historias de usuario (`RF-01`–`RF-32`) como los paquetes técnicos y de gestión de la EDT (`1.1`–`1.7`), totalizando `156 Story Points` que, a razón de `15 h/SP`, equivalen a **`2.340 horas-persona`**. La brecha entre ambos métodos es de apenas **`+2,23 %`**, por lo que se adoptó **`2.340 horas-persona`** como línea base conservadora.
3. **Estructuración del cronograma concurrente, PERT y Ruta Crítica (`ISO 6.3.1.3 b) 1), 2), 4), 5), 6)`, `CMMI SG 2`, `SP 2.1`, `SP 2.4`):** A partir de la EDT (`1.1`–`1.7`), los paquetes de trabajo se descompusieron en **7 Hitos (*Milestones*)** (`6.3.1.3 b) 2)`) y actividades `[ACT-XX]` (`6.3.1.3 b) 1)`), respetando la bifurcación del ciclo de vida (`[[04c-Modelo-Ciclo-Vida]]`) entre la **Rama 1** (compra del lote de 45 collares comerciales `6.1.1` y firmware embebido `1.4`) y la **Rama 2** (backend, app React Native, enlace web temporal y panel administrativo `1.5`), que convergen en la **integración extremo a extremo (`1.6.4`)** y las **pruebas de campo (`1.6.5`)**. Cada actividad recibió estimaciones PERT ($O$, $M$, $P$ y $t_e = \frac{O + 4M + P}{6}$), asignando roles (`6.3.1.3 b) 4)`), infraestructura (`6.3.1.3 b) 5)`) y adquisiciones (`6.3.1.3 b) 6)`), hasta determinar la **ruta crítica** (`label:ruta-critica`) dentro del horizonte contractual de **26 semanas (`130 días laborables`)** con carga balanceada de `90 h/semana` (`18 h/semana` por integrante, `SP 2.4`).
4. **Valorización presupuestal, reservas y consolidación de línea base (`ISO 6.3.1.3 b) 3), 7)`, `ISO 6.3.2.3 b) 3), 6)`, `GP 2.6`, `GP 2.10`):** Las `2.340 horas-persona` se valorizaron según las tarifas horarias de los 5 roles (`$126.360.000 COP`), sumando la adquisición de los 45 collares comerciales (`$9.900.000 COP`) y la infraestructura/tiendas (`$3.670.000 COP`) para fijar un **Costo Base de `$139.930.000 COP`**. A este monto se incorporó una **reserva de contingencia del `10 %` (`$13.993.000 COP`)** trazada a los riesgos de exposición alta (`6–9`) del Paso 5 (`[[05a-Intro-Gestion-Riesgos]]`), conformando la **Línea Base del Presupuesto de `$153.923.000 COP`** distribuida mensualmente en la **Curva S** (`[[06b-Presupuesto-Curva-S]]`, `ISO 6.3.2.3 b) 3)` y `b) 6)`), más una **reserva de gestión del `5 %` (`$6.996.500 COP`)** para un presupuesto total de **`$160.919.500 COP`**. Finalmente, los artefactos quedaron versionados en GitHub (`GP 2.6`) y listos para su revisión con el docente/comité evaluador (`GP 2.10`, `ISO 6.3.1.3 b) 7)`).

---

## Estimación de esfuerzos (FPA + Planning Poker)

_Desarrollar en una hoja de cálculo externa (Excel/Sheets) y adjuntarla
arrastrándola a este editor. Debajo, agregar la tabla-resumen con los
resultados finales de ambas técnicas._

### Resumen de resultados

| Técnica | Resultado | Observaciones |
|---|---|---|
| FPA | **268 UFP / 327 AFP ≈ 2.289 horas-persona** *(~286,1 días-persona)* | Conteo funcional IFPUG sobre los 32 requisitos funcionales (`RF-01`–`RF-32`) y las 9 interfaces externas (`RI-01`–`RI-09`): **7 ILF** (`63 UFP`), **3 EIF** (`17 UFP`), **19 EI** (`80 UFP`), **13 EO** (`69 UFP`) y **10 EQ** (`39 UFP`). Ajustado mediante 14 Características Generales del Sistema con $TDI = 57$ y **$VAF = 0,65 + (0,01 \times 57) = 1,22$** (`268 × 1,22 = 326,96 ≈ 327 AFP`) y productividad calibrada de **$7\text{ h/AFP}$** para sistemas híbridos IoT-cloud-móvil. |
| Planning Poker | **156 Story Points (SP) ≈ 2.340 horas-persona** *(26 semanas × 90 h/semana)* | Estimación colaborativa de los 5 integrantes en escala de Fibonacci modificada (**1, 2, 3, 5, 8**) sobre las historias de usuario (`RF-01`–`RF-32`) y paquetes no funcionales/técnicos de la EDT (`1.1`–`1.7`: gestión, arquitectura, adquisición `6.1.1`, QA E2E y despliegue `v1.0`). Calibrado a **$15\text{ h/SP}$** (`6 SP/semana`), con brecha de solo **$+2,23\%$** frente a FPA; **adoptado como línea base oficial**. |

> **Nota metodológica sobre `3 EIF` frente a las `9` interfaces de `[[02e-Requisitos-Interfaz]]`:** Bajo las reglas de conteo IFPUG, únicamente se clasifican como **Archivos de Interfaz Externa (`EIF`)** las fuentes o modelos de datos lógicos externos referenciados de solo lectura por la aplicación (`E-01` Cartografía y capas de mapas `RI-03`, `E-02` Tramas satelitales GPS/GNSS y red celular `RI-01`/`RI-02`, y `E-03` Telemetría/SDK del collar `RI-09`). Las demás interfaces de `02e` corresponden a canales de salida o plataformas operativas externas (`RI-04` Push FCM/APNs, `RI-05` Correo SMTP, `RI-06` Navegador web público, `RI-07` Exportación GPX/KML y `RI-08` Google Play / App Store), las cuales se contabilizan dentro de las transacciones (`EI`, `EO`, `EQ`) para evitar doble conteo.

[Estimacion-Esfuerzos-PetTracker.xlsx](https://github.com/user-attachments/files/35818316/Estimacion-Esfuerzos-PetTracker.xlsx)

---

> El cronograma (hitos, actividades, PERT, ruta crítica) se gestiona en
> el Project del equipo, vista "Roadmap". El presupuesto y la curva S
> se documentan en [[06b-Presupuesto-Curva-S]].