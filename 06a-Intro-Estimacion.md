### Paso 6.1 — Introducción a Estimación, Cronograma y Presupuesto

Redactar una breve introducción de cómo el equipo abordará la estimación de esfuerzos, el cronograma y el presupuesto, mediante un ejercicio de *tailoring* de los procesos correspondientes de la norma de ciclo de vida (ISO/IEC/IEEE 12207:2017) y de los objetivos y prácticas específicas y genéricas del CMMI asociados a dichos procesos.

Este ejercicio debe ser liderado por un (1) integrante del equipo, distinto de quien lideró el Paso 5, de modo que — junto con los tres (3) procesos mínimos del Paso 7 — cada uno de los cinco integrantes del equipo realice un ejercicio completo e independiente de *tailoring* de ISO/IEC/IEEE 12207 y CMMI.

#### Desarrollo del tailoring

##### 1. Introducción
###### 1.1 Propósito del documento
Este documento formaliza, bajo criterios normativos, cómo el equipo aborda la **estimación de esfuerzos, la construcción del cronograma y la definición del presupuesto** del proyecto **PetTracker** (Paso 6 de la Entrega 1). Toma como insumos directos la línea base de requisitos aprobada en el Paso 2, el mapa de procesos caracterizado en el Paso 3 (`[[03a-Mapa-Procesos-Caracterizacion]]`), la declaración de alcance y la Estructura de Desglose del Trabajo (`[[04b-Declaracion-Alcance]]`), el modelo de ciclo de vida concurrente (`[[04c-Modelo-Ciclo-Vida]]`) y el análisis de riesgos del Paso 5 (`[[05a-Intro-Gestion-Riesgos]]`). Su propósito es establecer una línea base cuantitativa de esfuerzo (mediante **FPA** y **Planning Poker**), tiempo (hitos, **PERT** y **ruta crítica**) y costo (**presupuesto con reservas de contingencia y de gestión** y **curva S**) que habilite una oferta técnica y económica defendible para los 6 meses de ejecución del proyecto.

###### 1.2 Documentos complementarios de esta sección
| Página / artefacto | Qué contiene | Relación con este documento |
| ------ | ------ | ------ |
| Issues + vista **Registro de Requisitos** | Requisitos funcionales por módulo y RNF verificables | Base para la identificación de funciones de datos y transaccionales en FPA y asignación de Story Points en Planning Poker |
| [[03a-Mapa-Procesos-Caracterizacion]] | Mapa de procesos (estratégicos, de apoyo y clave) | Marco organizacional y técnico donde se insertan los procesos de planificación y control |
| [[04a-Tailoring-Normativo-Planificacion-Proyecto]] | Tailoring de referencia de planificación del proyecto | Establece la actividad 6.3.1.3 a) ya ejecutada y delega expresamente a este paso la actividad 6.3.1.3 b) |
| [[04b-Declaracion-Alcance]] | Objetivos, restricciones (6 meses, alcance de software + adquisición de collar), exclusiones y EDT/WBS (`1.1` a `1.7`) | Descomposición de entregables y paquetes de trabajo que originan los hitos y actividades del cronograma |
| [[04c-Modelo-Ciclo-Vida]] | Modelo de ciclo de vida concurrente (Rama 1: Collar/Firmware; Rama 2: Plataforma/App/Web) | Define el paralelismo y los puntos de convergencia para el análisis PERT y de ruta crítica |
| [[05a-Intro-Gestion-Riesgos]] + vista **Registro de Riesgos** | Riesgos identificados y priorizados del proyecto | Insumo directo para dimensionar la reserva de contingencia del presupuesto y las holguras del cronograma |
| Issues (`label:actividad`) + vista **Roadmap** | Hitos, actividades `[ACT-XX]`, estimación PERT, ruta crítica y diagrama de Gantt | Desarrollo operativo del cronograma derivado de este tailoring |
| [[06b-Presupuesto-Curva-S]] | Estructura de costos, reservas de contingencia y de gestión, y curva S | Desarrollo operativo del presupuesto derivado de este tailoring |

--------------------------------------------------------------------------------

##### 2. Uso y adaptación de las normas (*tailoring*)

###### 2.1 ISO/IEC/IEEE 12207:2017 — Proceso 6.3.1 Planificación del Proyecto y Proceso 6.3.2 Evaluación y Control del Proyecto
**Contexto que justifica la adaptación.** En el Paso 4 se ejecutó la primera actividad del proceso **6.3.1 Planificación del Proyecto** (*6.3.1.3 a) Definir el proyecto*), consolidando objetivos, restricciones (plazo de 6 meses, exclusión de fabricación de hardware y exclusión de operación comercial 24/7), alcance, modelo de ciclo de vida concurrente y EDT (`1.1` a `1.7`). En este Paso 6 se retoma **6.3.1** para ejecutar íntegramente su segunda actividad (**6.3.1.3 b) Planificar la gestión del proyecto y la gestión técnica**), completando así las variables de esfuerzo, tiempo y costo. Adicionalmente, se articula de forma acotada el proceso **6.3.2 Evaluación y Control del Proyecto** únicamente en lo necesario para definir la línea base de medición del desempeño (curva S) que permitirá controlar el avance y el presupuesto una vez inicie la ejecución, omitiendo la ejecución real de seguimiento dado que el alcance de la Entrega 1 corresponde a la fase de licitación y planificación inicial.

| Cláusula ISO/IEC/IEEE 12207:2017 | Decisión | Justificación |
| ------ | ------ | ------ |
| **6.3.1.3 b) Planificar la gestión del proyecto y la gestión técnica** — tarea 1: *"Definir y mantener un cronograma del proyecto basado en los objetivos de gestión y técnicos, y en las estimaciones de trabajo"* | **Se aplica** | Traduce los paquetes de trabajo de la EDT (`1.1` a `1.7`) y las ramas concurrentes (`04c`) en hitos y actividades (`[ACT-XX]`), aplicando estimación PERT de tres valores (optimista, más probable, pesimista) y análisis de ruta crítica dentro del horizonte contractual de 6 meses. |
| **6.3.1.3 b)** — tarea 2: *"Definir los logros del proyecto y los criterios de entrada y salida de las etapas"* | **Se aplica** | Formaliza los hitos (*Milestones*) de cierre de cada paquete mayor de la EDT (p. ej., cierre de arquitectura, aceptación de collares comerciales `6.1.1`, convergencia en integración extremo a extremo `1.6.4` y despliegue inicial `v1.0`) con criterios verificables de transición. |
| **6.3.1.3 b)** — tarea 3: *"Definir y mantener las estimaciones de costo y esfuerzo del proyecto"* | **Se aplica** | Exige respaldar el presupuesto con métodos objetivos y reproducibles. El equipo combina una técnica algorítmica funcional (**Análisis de Puntos de Función — FPA**) con una técnica de consenso experto (**Planning Poker**), integrando reservas de contingencia (vinculadas a los riesgos del Paso 5) y reservas de gestión. |
| **6.3.1.3 b)** — tarea 4: *"Identificar y planificar los recursos necesarios para el proyecto, incluyendo personal, instalaciones, herramientas y sistemas habilitantes"* | **Se aplica** | Determina la capacidad en horas-persona del equipo multidisciplinario de 5 integrantes (roles de arquitectura, firmware embebido, backend/cloud, móvil React Native/web y QA/gestión), así como la infraestructura de desarrollo/pruebas (`1.1.6`) y el lote inicial de collares comerciales (`1.4.1–1.4.2`). |
| **6.3.1.3 b)** — tarea 5: *"Identificar las interacciones con otras organizaciones y los requisitos de adquisición"* | **Se aplica (acotada)** | Incorpora en el cronograma y en el flujo de caja los hitos de adquisición de collares GPS comerciales (`6.1.1`, paquetes `1.4.1` y `1.4.2`) y la provisión de cuentas/servicios externos (Google Play, App Store, mapas, notificaciones push y correo) sin asumir operación comercial 24/7 post-entrega. |
| **6.3.1.3 b)** — tarea 6: *"Generar y comunicar el plan consolidado para la ejecución del proyecto"* | **Parcial (insumo para Paso 8)** | Los productos de este paso (estimaciones, Roadmap PERT/Gantt y presupuesto/curva S) se publican como líneas base parciales en la wiki y en GitHub Projects, quedando listos para su consolidación formal en el PMP (`[[08a-PMP]]`) bajo ISO 16326:2009. |
| **6.3.1.3 c) Activar el proyecto** | **No se aplica** | Implica la autorización formal de gasto y arranque operativo de ejecución tras la firma del contrato, fuera del alcance de esta etapa de planificación y oferta. |
| **6.