# Paso 7c — Caracterización del Proceso de Adquisición (6.1.1)

> **Líder del ejercicio de *tailoring*:** Gian Carlo Mier (`@Gmiercrack`)

---

## 1. Introducción

### 1.1 Identificación del proceso

- **Nombre del proceso:** Adquisición (`6.1.1 Acquisition process` en ISO/IEC/IEEE 12207:2017; articulado en CMMI con *Administración de Acuerdos con Proveedores — SAM*).
- **Relacionado con (de la tabla de selección de [[07a-Aplicacion-Normativa]]):** Calidad / Riesgos / Ruta crítica.
- **Justificación de la selección:** Es la principal causa raíz externa del proyecto: representa el **18,1 % de la ruta crítica** (`[ACT-04]` y `[ACT-05]`, `30,4 días` esperados), concentra la mayor partida de reserva de contingencia (`$4.813.000 COP` por `[RSG-01]`, exposición 6) junto con `[RSG-14]` (exposición 6), `[RSG-16]` (exposición 3) y las oportunidades `[RSG-18]` y `[RSG-19]`, y garantiza el cumplimiento físico del collar comercial (`RNF-08`: peso ≤ 45 g y certificación IP67) así como un SDK/OTA abierto (`RI-09`) sin los cuales el firmware embebido no puede cumplir sus requisitos de calidad.

### 1.2 Propósito del documento

Este documento establece la caracterización y adaptación normativa (*tailoring*) del proceso estratégico de **Adquisición** para **PetTracker**, aplicando **ISO/IEC/IEEE 12207:2017** y **CMMI** (*Una Introducción a CMMI*, Villagra, 2006).

Dado que el alcance contractual del equipo es exclusivamente de **software e integración de firmware** —sin diseño ni fabricación de hardware propio ([[04b-Declaracion-Alcance]] Sección 2.1 y Sección 4)—, el collar GPS físico se adquiere a un proveedor externo. Este proceso gobierna el ciclo completo de esa compra en el Milestone **M2** (`EDT 1.4.1`–`1.4.2`):

1. Definición de criterios técnicos mínimos de selección, evaluación de apertura del SDK/OTA y precalificación de al menos dos proveedores (`[ACT-04]`, ruta crítica).
2. Compra, importación/recepción y validación técnica temprana (prueba de concepto de firmware, lectura de batería y OTA) sobre **15 collares de desarrollo y pruebas** en el Mes 2 (`[ACT-05]`, ruta crítica, `$3.300.000 COP`).
3. Recepción, inspección por muestreo y aceptación formal del **lote inicial de 30 collares comerciales** en el Mes 3 (`[ACT-06]`, `$6.600.000 COP`), condición obligatoria para habilitar la integración extremo a extremo (`[ACT-16]`).

El presupuesto asignado a los **45 collares** es de **`$9.900.000 COP`**, respaldado por una reserva de contingencia de **`$4.813.000 COP`** para activar el proveedor alterno precalificado ante un incumplimiento.

> **Nota aclaratoria — Delimitación estricta del alcance de hardware (solo dispositivos de prueba y piloto):**
> El proyecto **PetTracker** es estrictamente un proyecto de **software e integración de firmware** y **no pretende abarcar casos de ingeniería, diseño, manufactura, certificación regulatoria ni abastecimiento comercial de hardware**. El proceso de **Adquisición (`6.1.1`)** se contempla únicamente con el alcance de **gestión y apoyo técnico de compra para los dispositivos de prueba y piloto** necesarios para viabilizar el desarrollo del firmware (`15 unidades` en `[ACT-05]`), la integración extremo a extremo (`[ACT-16]`) y la validación beta en campo con usuarios y mascotas (`30 unidades` en `[ACT-06]` → `[ACT-17]`). En todo este documento, la denominación *«collares comerciales»* hace referencia exclusivamente a su naturaleza **COTS** (*Commercial-Off-The-Shelf*, adquiridos listos en el mercado y no fabricados por el equipo) y no implica comercialización ni suministro masivo de hardware; toda adquisición comercial a escala para operación futura es responsabilidad exclusiva del cliente fuera de este alcance. Pese a estar acotado únicamente a dispositivos de prueba y piloto, el proceso mantiene plenamente su **criticidad** (`18,1 %` de la ruta crítica, contingencia C1 y habilitador de `RNF-08` / `RI-09`), ya que sin contar oportunamente con estas unidades verificadas no es posible construir, integrar ni probar el sistema de software.

### 1.3 Documentos complementarios

| Página / artefacto | Qué contiene | Relación con este proceso |
|---|---|---|
| [[02e-Requisitos-Interfaz]] + vista **Registro de Requisitos** | Interfaz **`RI-09`** (hardware, SDK y gestor OTA del collar), `RNF-08` (≤ 45 g, IP67) y RNF de firmware habilitados (`RNF-01`, `RNF-02`, `RNF-04`, `RNF-07`, `RNF-17`) | Insumo técnico y de calidad: fija los criterios obligatorios de selección y aceptación del collar |
| [[04b-Declaracion-Alcance]] | Criterios técnicos de adquisición (Sección 2.2), exclusión de manufactura (Sección 4) y paquetes `EDT 1.4.1`–`1.4.2` | Delimita las fronteras del alcance y las especificaciones formales de compra al proveedor |
| [[05a-Intro-Gestion-Riesgos]] + vista **Registro de Riesgos** | `[RSG-01]` (exp. 6), `[RSG-14]` (exp. 6), `[RSG-16]` (exp. 3) y oportunidades `[RSG-18]` y `[RSG-19]` | Define disparadores, controles preventivos (prueba de concepto, dos proveedores, garantía) y plan de contingencia |
| [[06a-Intro-Estimacion]], [[06b-Presupuesto-Curva-S]] + vista **Roadmap** | Milestone `M2`, actividades `[ACT-04]`–`[ACT-06]` (`30,4 días` críticos), `$9.900.000 COP` de hardware y `$4.813.000 COP` de contingencia | Fija tiempos PERT/CPM, ventanas externas de importación/alistamiento y línea base financiera |
| [[07a-Aplicacion-Normativa]] | Matrices de cruce y selección Pareto | Origina y justifica la selección de *Adquisición (6.1.1)* como proceso crítico |

---

## 2. Caracterización según ISO/IEC/IEEE 12207:2017

### 2.1 Contexto que justifica la adaptación (*tailoring*)

De acuerdo con la cláusula `5.2.1` y `6.1` de ISO/IEC/IEEE 12207:2017, un sistema de software requiere componentes físicos (*hardware*) para operar, y el proceso `6.1.1 Acquisition process` provee los mecanismos para adquirir elementos de un sistema a un proveedor externo mediante un acuerdo. En **PetTracker**, el objeto de adquisición no es un desarrollo a la medida de hardware, sino un **producto comercial disponible (*Commercial-Off-The-Shelf — COTS*)** con SDK abierto y soporte OTA (`RI-09`, `45 unidades` totales en dos entregas).

Este contexto introduce tres condiciones clave de *tailoring*:
1. **Naturaleza COTS y escala de consultora:** Siguiendo la Nota 3 de `6.1.1.3 a) 1)`, al tratarse de un dispositivo comercial adquirido por una consultora de cinco personas, la adquisición se enfoca en especificar criterios técnicos verificables, precalificar proveedores, validar técnicamente el SDK mediante una prueba de concepto y formalizar un contrato de compraventa con garantía, sin montar procesos licitatorios públicos complejos.
2. **Etapa de licitación (Entrega 1) vs. ejecución del proyecto (Meses 1–3):** En esta entrega se dejan **definidos y aprobados** la estrategia de adquisición, los requisitos técnicos de compra y los criterios de evaluación/aceptación (`6.1.1.3 a)`), mientras que la solicitud formal a proveedores, la negociación del contrato, el monitoreo de importación y la aceptación física de las 45 unidades (`6.1.1.3 b)`–`e)`) quedan **formalmente diseñados para ejecutarse** en el Milestone **M2** (`[ACT-04]`–`[ACT-06]`) una vez adjudicado el contrato con el cliente.
3. **Alcance acotado exclusivamente a unidades de prueba y piloto (sin gestión de hardware productivo/comercial):** El *tailoring* de `6.1.1` se restringe a la gestión y apoyo de compra de los dispositivos estrictamente indispensables para desarrollo de firmware (`15 unidades`) e integración extremo a extremo y validación beta en campo (`30 unidades`). Por esta razón, el proceso no incorpora actividades de ingeniería de hardware, gestión de cadena de suministro masiva ni operación logística comercial posproyecto, concentrando su rigor únicamente en asegurar que las unidades de prueba/piloto lleguen a tiempo y cumplan los requisitos técnicos que habilitan el software.

### 2.2 Propósito y resultados esperados (`6.1.1.1` y `6.1.1.2`)

- **Propósito (`6.1.1.1`):** *"The purpose of the Acquisition process is to obtain a product or service in accordance with the acquirer’s requirements."*
- **Resultados esperados (`6.1.1.2`) y estado en el proyecto:**

| Resultado esperado (`6.1.1.2`) | Estado en Entrega 1 / Ejecución | Evidencia en PetTracker |
|---|---|---|
| a) *"A request for supply is prepared."* | **Preparado (especificación base) / Se emite en `[ACT-04]`** | Criterios técnicos mínimos (`04b` Sección 2.2, `RNF-08`, `RI-09`) y criterios deseables (`[RSG-18]`, `[RSG-19]`) listos para la solicitud de cotización técnica (RFQ). |
| b) *"One or more suppliers are selected."* | **Se define / Se ejecuta en `[ACT-04]`** | Matriz de evaluación ponderada y precalificación de al menos **dos proveedores** (principal y alterno por `[RSG-01]`). |
| c) *"An agreement is established between the acquirer and supplier."* | **Se define / Se ejecuta en `[ACT-04]`–`[ACT-05]`** | Acuerdo escrito de compraventa con prueba de concepto condicionante, entregas escalonadas (15 + 30 collares), garantía de reposición (`[RSG-16]`) y cláusula de salida. |
| d) *"A product or service complying with the agreement is accepted."* | **Se define / Se ejecuta en `[ACT-05]` y `[ACT-06]`** | Reporte de prueba de concepto del SDK/OTA (15 unidades, Mes 2) y **Acta de Aceptación del Lote Inicial** por muestreo (30 unidades, Mes 3). |
| e) *"Acquirer obligations defined in the agreement are satisfied."* | **Se define / Se ejecuta en Meses 2–3** | Entrega oportuna de especificaciones locales al proveedor y pagos escalonados (`$3.300.000` en Mes 2 y `$6.600.000` en Mes 3). |

### 2.3 Decisiones sobre actividades y tareas (`6.1.1.3`)

| Actividad / tarea de la norma (`6.1.1.3`) | Decisión | Justificación en PetTracker |
|---|---|---|
| **a) Prepare for the acquisition** — `a) 1)` *"Define a strategy for how the acquisition will be conducted."* | **Se aplica** | Define la compra en **dos entregas** (15 collares para desarrollo/pruebas en Mes 2 y 30 del lote inicial en Mes 3), el presupuesto (`$9.900.000 COP` + `$4.813.000 COP` de contingencia), los hitos (`M2`), la precalificación de dos proveedores (`[RSG-01]`), la estrategia de trabajo en paralelo con simulador mientras llegan los kits y el apoyo de *Gestión de decisiones (6.3.3)* para ponderar alternativas (Nota 1 y Nota 2). |
| `a) 2)` *"Prepare a request for the supply of a product or service that includes the requirements."* | **Se aplica (parcial en Entrega 1; emisión en `[ACT-04]`)** | Consolida en la solicitud técnica al proveedor los requisitos obligatorios (`RNF-08`: ≤ 45 g e IP67 con certificado de tercero; módulo GPS/GNSS y módem compatible con bandas locales; batería y memoria flash para 24 h + 6 h y 180 registros; SDK abierto y OTA con arranque de respaldo para `RI-09` y `[RSG-09]`) y los criterios deseables puntuados (acelerómetro `[RSG-18]` y GNSS asistido `[RSG-19]`). |
| **b) Advertise the acquisition and select the supplier** — `b) 1)` *"Communicate the request for the supply of a product or service to potential suppliers; and"* | **Se define para ejecución (`[ACT-04]`)** | Por tratarse de hardware COTS en un lote pequeño (45 unidades), no se realiza licitación abierta masiva, sino envío dirigido de la solicitud técnica (RFQ) a fabricantes y distribuidores especializados de collares/módulos GPS programables en la Semana 2. |
| `b) 2)` *"Select one or more suppliers."* | **Se define para ejecución (`[ACT-04]`)** | Las propuestas se califican y ordenan contra la matriz de selección (`6.3.3`). Siguiendo la estrategia de `[RSG-01]`, se seleccionan **dos proveedores precalificados** (uno principal y uno alterno de contingencia), documentando la justificación del puntaje de cada oferta (Nota de `b) 2)`). |
| **c) Establish and maintain an agreement** — `c) 1)` *"Develop an agreement with the supplier that includes acceptance criteria."* | **Se define para ejecución (`[ACT-04]`–`[ACT-05]`)** | Redacta el acuerdo escrito de compraventa y suministro que fija requisitos técnicos, calendario de entrega (kits en Mes 2 y lote en Mes 3), **criterios de aceptación obligatorios** (prueba de concepto de "hola mundo" de firmware + lectura de batería + OTA en kit antes de liberar el lote; inspección por muestreo con rechazo si `> 2 %` de unidades son no conformes según `[RSG-16]`), garantía de reposición, derechos de uso del SDK/documentación técnica y pagos escalonados. |
| `c) 2)` *"Identify necessary changes to the agreement."* | **Se aplica condicionalmente (en ejecución)** | Se activa únicamente si durante `[ACT-05]` o `[ACT-06]` surge un cambio justificado: por ejemplo, incorporar soporte formal para acelerómetro (`[RSG-18]`) o A-GPS (`[RSG-19]`), ajustar plazos de importación o sustituir un lote defectuoso. |
| `c) 3)` *"Evaluate impact of changes on the agreement."* | **Se aplica condicionalmente (en ejecución)** | Todo cambio al acuerdo se analiza en su impacto sobre la ruta crítica (`[ACT-05]` tiene holgura `0,0`, mientras `[ACT-06]` tiene `41,5 días` de holgura), el presupuesto (`$4.813.000 COP` de contingencia C1) y los RNF del firmware, pasando por control de cambios (`6.3.5`). |
| `c) 4)` *"Negotiate the agreement with the supplier."* | **Se define para ejecución (`[ACT-04]`–`[ACT-05]`)** | Negociación directa de precio unitario (`$220.000 COP` presupuestados), tiempos de entrega/nacionalización, condiciones de la prueba de concepto condicionante, soporte técnico del SDK y cláusula de terminación por incumplimiento antes de la firma. |
| `c) 5)` *"Update the agreement with the supplier, as necessary."* | **Se aplica condicionalmente (en ejecución)** | Formaliza por escrito cualquier modificación aprobada o, en caso de activarse el disparador de `[RSG-01]` (PoC fallida o retraso `> 5 días hábiles`), ejecuta la cláusula de terminación (Nota 2) y formaliza el acuerdo con el proveedor alterno precalificado. |
| **d) Monitor the agreement** — `d) 1)` *"Assess the execution of the agreement."* | **Se define para ejecución (`[ACT-05]`–`[ACT-06]`)** | Revisión semanal del cumplimiento de fechas de despacho, importación y alistamiento (ventanas esperadas de 21 días para kits y 35 días para el lote), articulada con *Evaluación y control del proyecto (6.3.2)* y los disparadores de `[RSG-01]` y `[RSG-16]`. |
| `d) 2)` *"Provide data needed by the supplier and resolve issues in a timely manner."* | **Se define para ejecución (`[ACT-05]`–`[ACT-06]`)** | Suministra oportunamente al proveedor las bandas de red móvil locales, los requisitos de partición/arranque dual para OTA segura (`[RSG-09]`) y el protocolo de pruebas, resolviendo incidencias aduaneras o técnicas del SDK sin detener la Rama Firmware. |
| **e) Accept the product or service** — `e) 1)` *"Confirm that the delivered product or service complies with the agreement."* | **Se define para ejecución (`[ACT-05]` y `[ACT-06]`)** | Ejecuta dos verificaciones de conformidad: (1) en `[ACT-05]`, prueba de concepto sobre los kits (compilación/carga de firmware propio, lectura de batería, GPS y OTA con respaldo); (2) en `[ACT-06]`, inspección por muestreo del lote de 30 collares (peso ≤ 45 g, prueba de inmersión y certificado IP67, batería y memoria flash). |
| `e) 2)` *"Provide payment or other agreed consideration."* | **Se define para ejecución (Meses 2 y 3)** | Libera el pago escalonado únicamente tras verificar conformidad: `$3.300.000 COP` por las 15 unidades de desarrollo/prueba en el Mes 2 y `$6.600.000 COP` por el lote inicial de 30 unidades en el Mes 3. |
| `e) 3)` *"Accept the product or service from the supplier, or other party, as directed by the agreement."* | **Se define para ejecución (`[ACT-05]` y `[ACT-06]`)** | Emite y firma el **Acta de Aceptación del Dispositivo** por cada entrega, registrando el inventario de collares conformes y la versión aprobada del SDK bajo *Gestión de la configuración (6.3.5)* para habilitar el desarrollo del firmware y la Integración (`[ACT-16]`). |
| `e) 4)` *"Close the agreement."* | **Se define para ejecución (adaptada al cierre de M2)** | Cierra administrativamente la orden de compra una vez aceptadas y pagadas las 45 unidades, dejando vigente la garantía de reposición hasta la entrega final al cliente (`[ACT-20]`). *Adaptación razonada:* la Nota de la norma refiere el cierre del proyecto al proceso `6.2.3 Portfolio Management`, el cual fue excluido del mapa de procesos (`03a`); en PetTracker el cierre del acuerdo se consolida directamente dentro de `6.1.1` y del cierre contractual (`6.1.2`). |

### 2.4 Interacción con procesos complementarios citados por la norma

Las notas de `6.1.1` vinculan explícitamente la adquisición con cuatro procesos de apoyo y gestión ya seleccionados en [[03a-Mapa-Procesos-Caracterizacion]], que operan como soporte sin duplicar aquí su *tailoring*:
- **`6.3.3 Decision Management`** (`a) 1)` Nota 2): estructura la matriz ponderada de selección de proveedores y el análisis de las oportunidades `[RSG-18]` y `[RSG-19]`.
- **`6.3.2 Project Assessment and Control`** (`c)` Nota y `d) 1)` Nota 1): monitorea desviaciones de plazo y costo del Milestone `M2` (CPI/SPI en el PMP).
- **`6.3.4 Risk Management`**: gestiona los disparadores y la reserva de contingencia (`$4.813.000 COP`) para `[RSG-01]` y la garantía para `[RSG-16]`.
- **`6.3.5 Configuration Management`** (`c)` Nota): controla los cambios al acuerdo, la versión aprobada del SDK (`RI-09`) y el registro del lote inicial de 30 collares.

---

## 3. Caracterización según CMMI

Con base en la representación por niveles de CMMI (*Una Introducción a CMMI*, Villagra & Axentia, 2006, basado en CMMI v1.1 *Staged Representation*, CMU/SEI-2002-TR-012), el proceso de **Adquisición (6.1.1)** se institucionaliza bajo el objetivo genérico de Nivel 2 (**GG 2**), se operacionaliza mediante el área de proceso principal **Administración de Acuerdos con Proveedores (SAM)** —cuya aplicabilidad a productos COTS está explícitamente prevista por el modelo— y se apoya de manera acotada en el área **Análisis y Toma de Decisiones (DAR)** para la selección objetiva de proveedores.

> **Nota sobre la fuente normativa:** El documento bibliográfico base (Villagra, 2006) sintetiza los objetivos específicos y genéricos junto con los nombres de sus prácticas sin desglosar subprácticas ni productos de trabajo típicos; por ello, el detalle operativo de ejecución se complementa con las tareas de ISO/IEC/IEEE 12207:2017 (`6.1.1.3`) y se concreta en la narrativa de implementación de la Sección 4.

### 3.1 Objetivo y prácticas genéricas (`GG 2`)

Para garantizar que la adquisición de los 45 collares GPS se ejecute como un proceso disciplinado y repetible dentro del proyecto —incluso bajo presión de tiempos de importación o fallos de hardware—, se adopta el objetivo genérico de Nivel 2:

> **GG 2 Institucionalizar un proceso administrado** *(Villagra, 2006, p. 12)*

| Práctica genérica (cita textual) | Decisión | Aplicación y justificación en *PetTracker* |
|---|---|---|
| **GP 2.1 Establecer políticas organizacionales** | **No se aplica** | El equipo opera como consultora temporal de 5 integrantes en licitación y no posee políticas corporativas preexistentes; las reglas de compra se establecen a nivel de proyecto mediante este documento y el contrato ([[08b-Contrato]]). |
| **GP 2.2 Planificar el proceso** | **Se aplica** | El proceso de adquisición queda planificado en el Milestone **M2** y en las actividades `[ACT-04]`, `[ACT-05]` y `[ACT-06]` del *Roadmap*, con precedencias, duraciones PERT, hitos de verificación y criterios de salida por etapa. |
| **GP 2.3 Proveer Recursos** | **Se aplica** | Se asignan explícitamente `$9.900.000 COP` de presupuesto directo para 45 collares (`$3.300.000 COP` en Mes 2 y `$6.600.000 COP` en Mes 3), la reserva de contingencia C1 de `$4.813.000 COP` (`[RSG-01]`), la dedicación horaria de los responsables en `06b` y el repositorio GitHub como sistema habilitante. |
| **GP 2.4 Asignar responsabilidades** | **Se aplica** | `@Jmedinabe` lidera la evaluación técnica, el acuerdo de hardware y la PoC (`[ACT-04]`–`[ACT-06]`, `[RSG-01]`, `[RSG-16]`); `@manuelrestrepo23` apoya la inspección y aceptación del lote de 30 unidades (`[ACT-06]`); `@Gmiercrack` supervisa presupuesto, cronograma y liberación de contingencias; `@elhalconsas` respalda las condiciones contractuales y de garantía. |
| **GP 2.5 Entrenar al personal** | **No se aplica** | El equipo dispone de las competencias base para gestionar compras COTS sin requerir capacitación formal en adquisiciones. La brecha técnica específica en firmware embebido (`[RSG-14]`) se atiende en la actividad `[ACT-07]` dentro del proceso de Implementación ([[07d-Proceso-Implementacion]]), limitándose Adquisición a exigir documentación y soporte del SDK al proveedor. |
| **GP 2.6 Administrar la configuración** | **Se aplica** | Todos los artefactos de adquisición —RFI/RFP, matriz de selección, órdenes de compra, enmiendas, certificados IP67 de tercero, informe de PoC, actas de aceptación e inventario serializado de los 45 collares— quedan versionados bajo control de configuración en el repositorio GitHub. |
| **GP 2.7 Identificar e involucrar a los interesados** | **Se aplica** | Se identifican e involucran de forma trazable el equipo interno (`@Jmedinabe`, `@manuelrestrepo23`, `@Gmiercrack`, `@elhalconsas`), los proveedores precalificados (principal y alterno) y el cliente patrocinador respecto a garantías, certificación IP67 y entrega del lote inicial. |
| **GP 2.8 Monitorear y controlar los procesos** | **Se define para ejecución** | Durante los Meses 1–3, `@Gmiercrack` monitorea plazos de importación/aduana, avance físico y financiero frente a la Curva S y los disparadores de riesgo (`> 5 días hábiles` de retraso o fallo de PoC en `[RSG-01]`; `> 2 %` de unidades defectuosas en `[RSG-16]`), registrando acciones correctivas en GitHub Projects. |
| **GP 2.9 Evaluar adhesión objetivamente** | **Se define para ejecución** | Antes de liberar la orden del lote de 30 collares (Mes 3) y cerrar el Milestone **M2**, un par independiente al comprador (`@MasterJeremito54`, rol App móvil y UX; líder del *tailoring* de Verificación `07e`) revisa con lista de chequeo que la matriz de decisión, el informe de PoC, el certificado IP67 y las actas cumplan este procedimiento. |
| **GP 2.10 Revisar el estado con la alta gerencia** | **Se aplica** | La dirección del proyecto (`@Gmiercrack` en comité del equipo) revisa y aprueba los puntos de control críticos: selección de proveedores (`[ACT-04]`), resultado de la PoC previo al desembolso de `$6.600.000 COP` (`[ACT-05]`) y eventual activación de la reserva C1 (`$4.813.000 COP`). En etapa de licitación, el estado del diseño del proceso se presenta ante el comité evaluador. |

*Exclusión de Nivel 3 en institucionalización:* No se adopta **GG 3 Institucionalizar un proceso definido** (`GP 3.1 Establecer un proceso definido` y `GP 3.2 Recolectar información para mejoras`, p. 12), dado que el proyecto no cuenta con un conjunto de procesos estándar organizacionales ni con una biblioteca corporativa de activos y métricas históricas (`OPD`/`OPF`).

### 3.2 Área de proceso principal — Administración de Acuerdos con Proveedores (`SAM`)

El área de proceso de Nivel 2 **Administración de Acuerdos con Proveedores (SAM)** tiene como foco gobernar la adquisición de productos suministrados por terceros que se incorporan en la solución entregada al cliente. El modelo respalda expresamente su uso para componentes comerciales ya existentes:

> *"Si la solución a entregar al cliente necesitará de algún tipo de producto COTS (por ejemplo, un motor de base de datos o algún tipo de componente puntual), también será necesario formalizar el acuerdo con el proveedor correspondiente."* *(Villagra, 2006, p. 23; ver definición de COTS en Glosario, p. 54)*

En *PetTracker*, los 45 collares GPS constituyen el componente comercial COTS de hardware/firmware sobre el cual se despliega el software embebido propio. Se adoptan ambos objetivos específicos y las siete prácticas específicas del área:

| Objetivo / práctica específica (cita textual, pp. 22–23) | Decisión | Aplicación y justificación en *PetTracker* |
|---|---|---|
| **SG 1 Establecer acuerdos con proveedores**<br>*«Se establecen y mantienen acuerdos con proveedores.»* | **Se aplica** | Cubre desde la decisión de compra COTS en Entrega 1 hasta la formalización del acuerdo con el proveedor elegido (y respaldo con el alterno) en `[ACT-04]`–`[ACT-05]`. |
| **SP 1.1 Determinar tipo de adquisición** | **Se aplica** | Se determina adquirir hardware comercial COTS de terceros (45 collares GPS con SDK abierto y gestor OTA de fábrica) en lugar de diseñar y fabricar hardware a medida (excluido en [[04b-Declaracion-Alcance]]), bajo esquema escalonado en dos entregas: 15 unidades en Mes 2 y 30 unidades de lote inicial en Mes 3. |
| **SP 1.2 Seleccionar proveedores** | **Se define para ejecución (`[ACT-04]`)** | Se emiten solicitudes de información/propuesta (RFI/RFP) a fabricantes/distribuidores y se evalúan formalmente mediante una matriz ponderada basada en requisitos obligatorios (`RNF-08`, `RI-09`), criterios deseables (`[RSG-18]` acelerómetro y `[RSG-19]` A-GPS), precio unitario (`≤ $220.000 COP`) y plazo de entrega. Se precalifican **al menos 2 proveedores** (principal y alterno) para mitigar `[RSG-01]`. |
| **SP 1.3 Establecer acuerdos con proveedores** | **Se define para ejecución (`[ACT-04]`–`[ACT-05]`)** | Se formaliza la orden de compra / acuerdo de suministro con el proveedor principal (y condiciones marco con el alterno) especificando requisitos técnicos (`RNF-08`, `RI-09`), entrega de certificado IP67 de laboratorio tercero, documentación y soporte del SDK (`[RSG-14]`), recuperación por cable ante fallo OTA (`[RSG-09]`), **PoC obligatoria** como condición suspensiva para liberar el lote de 30 collares y garantía de reposición por lote defectuoso (`[RSG-16]`). |
| **SG 2 Satisfacer acuerdos con proveedores**<br>*«Los acuerdos con los proveedores son satisfechos por el proyecto y por los proveedores.»* | **Se define para ejecución (`[ACT-05]`–`[ACT-06]`)** | Gobierna la verificación, el seguimiento, la aceptación formal y la entrega interna de los 45 collares durante los Meses 2 y 3. |
| **SP 2.1 Revisar productos adquiridos** | **Se define para ejecución (`[ACT-05]`–`[ACT-06]`)** | En `[ACT-05]` (15 collares), `@Jmedinabe` revisa la documentación del SDK, valida el certificado IP67 y ejecuta la PoC (firmware *"hola mundo"*, lectura de batería y actualización OTA sin bloqueo). En `[ACT-06]` (30 collares), `@Jmedinabe` y `@manuelrestrepo23` inspeccionan por muestreo peso (`≤ 45 g`), hermeticidad IP67, fijación GNSS y autonomía frente a `[RSG-16]`. |
| **SP 2.2 Ejecutar acuerdos con proveedores** | **Se define para ejecución (`[ACT-05]`–`[ACT-06]`)** | Se monitorea el cumplimiento de compromisos mutuos durante importación y nacionalización (`M = 21 d` en `[ACT-05]`, `M = 35 d` en `[ACT-06]`), se proveen datos técnicos/aduaneros al proveedor, se gestionan los pagos por hitos (`$3.300.000 COP` en Mes 2 y `$6.600.000 COP` en Mes 3) y se activan acciones contractuales ante retrasos `> 5 días hábiles` (`[RSG-01]`) o tasa de defecto `> 2 %` (`[RSG-16]`). |
| **SP 2.3 Aceptar el producto adquirido** | **Se define para ejecución (`[ACT-05]` y `[ACT-06]`)** | Se formaliza mediante **Acta de Aceptación** firmada por `@Jmedinabe` (con respaldo de `@manuelrestrepo23` en `[ACT-06]`) y avalada por `@Gmiercrack`, condicionada al cumplimiento total de la PoC en Mes 2 y a una tasa de no conformidad `≤ 2 %` (o reposición efectiva por garantía) en Mes 3. |
| **SP 2.4 Transicionar productos** | **Se define para ejecución (`[ACT-05]` y `[ACT-06]`)** | Los collares aceptados se serializan en el inventario bajo control de configuración y se transfieren formalmente a sus consumidores internos: 5 kits de desarrollo para `[ACT-07]`/`[ACT-10]` (Firmware) y 10 unidades para pruebas de verificación/campo al cierre de `[ACT-05]`, y los 30 collares del lote inicial para aprovisionamiento e integración (`[ACT-16]`–`[ACT-17]`) al cierre de `[ACT-06]`, completando el Milestone **M2**. |

### 3.3 Área complementaria (`DAR`) y exclusiones razonadas (`ISM`)

#### Apoyo acotado: Análisis y Toma de Decisiones (`DAR`, Nivel 3)

La propia descripción de `SAM` en el modelo recomienda acudir a **Análisis y Toma de Decisiones (DAR)** cuando la elección del proveedor requiere transparencia y criterios objetivos:

> *"En el nivel 3 existe un área de proceso llamada Análisis y Toma de Decisiones (DAR) que propone un enfoque formal para la toma de decisiones, el cual podría ser empleado para seleccionar proveedores –seguramente, una vez arribados a dicho nivel–."* *(Villagra, 2006, p. 22, nota viii)*

Aunque *PetTracker* opera a nivel de madurez 2, la selección del proveedor de collares impacta el `18,1 %` de la ruta crítica y compromete `$9.900.000 COP` más `$4.813.000 COP` de contingencia. Por ello, se incorpora selectivamente el objetivo específico de `DAR` para respaldar `SAM SP 1.2` en `[ACT-04]`:

> **SG 1 Evaluar Alternativas** — *«Las decisiones están basadas en la evaluación de alternativas usando criterios establecidos.»* *(Villagra, 2006, p. 34)*

| Práctica específica de `DAR` (cita textual, p. 34) | Decisión | Aplicación en `[ACT-04]` |
|---|---|---|
| **SP 1.1 Establecer Lineamientos para el Análisis de Decisiones** | **No se aplica** | No se definen lineamientos organizacionales generales; el método formal se restringe únicamente a la selección crítica del proveedor de hardware COTS. |
| **SP 1.2 Establecer Criterios de Evaluación** | **Se aplica** | Se fijan criterios excluyentes (`RNF-08`: peso `≤ 45 g` e IP67 certificado por tercero; `RI-09`: SDK y OTA abiertos con respaldo; techo de `$220.000 COP`/unidad) y criterios deseables ponderados (`[RSG-18]` acelerómetro accesible, `[RSG-19]` A-GPS, soporte técnico del SDK y plazo de entrega). |
| **SP 1.3 Identificar Soluciones Alternativas** | **Se define para ejecución** | Se identifican y preseleccionan al menos 2 modelos/proveedores candidatos viables de collares GPS comerciales (`[RSG-01]`). |
| **SP 1.4 Seleccionar Métodos de Evaluación** | **Se aplica** | Se define una matriz de evaluación ponderada complementada con verificación experimental mediante PoC sobre kits de muestra. |
| **SP 1.5 Evaluar Alternativas** | **Se define para ejecución** | `@Jmedinabe` califica las propuestas técnicas, fichas de hardware, certificados IP67 y cotizaciones de los candidatos contra la matriz ponderada. |
| **SP 1.6 Seleccionar Soluciones** | **Se define para ejecución** | Se documenta la selección del proveedor principal y del proveedor alterno de respaldo, sometida a aprobación gerencial (`GP 2.10`). |

#### Exclusión justificada: Gestión Integrada de Proveedores (`SS`) (`ISM`, Nivel 3)

En el Nivel 3 de CMMI existe el área **Gestión Integrada de Proveedores (SS) (ISM)** (Villagra, 2006, pp. 36–37), orientada a la disciplina *supplier sourcing* mediante dos objetivos: **SG 1 Analizar y Seleccionar Proveedores de Productos** (`SP 1.1`–`SP 1.2`) y **SG 2 Coordinar Trabajo con Proveedores** (`SP 2.1 Monitorear Procesos Seleccionados del Proveedor`, `SP 2.2 Evaluar Artefactos Seleccionados del Proveedor` y `SP 2.3 Revisar el Acuerdo con el Proveedor`).

**Decisión: No se aplica.** Como señala el modelo (p. 37), `ISM` está concebida para establecer *«alianza estratégica con proveedores»* mediante contratos marco que contemplan *«auditoría de productos y procesos»* sobre actividades críticas delegadas al proveedor. En *PetTracker* **no** se subcontrata diseño electrónico ni manufactura a medida, ni el equipo tiene facultad para auditar los procesos internos de fábrica de un fabricante internacional de hardware COTS. Los riesgos de adquisición quedan completamente cubiertos con `SAM` (Nivel 2) + el apoyo acotado de `DAR` para la selección formal.

> **Nota aclaratoria de congruencia con el alcance:** Esta exclusión refuerza que el proyecto no pretende cubrir ingeniería ni aprovisionamiento comercial de hardware; la interacción con el proveedor se limita estrictamente a gestionar y apoyar la compra acotada de los dispositivos COTS necesarios para pruebas de firmware, integración extremo a extremo y validación piloto en campo.

---

## 4. Narrativa de implementación consolidada

> **Escenario operativo en *PetTracker*.** Esta narrativa describe cómo el equipo del Grupo 11 ejecuta de principio a fin el proceso de **Adquisición (6.1.1)** durante los Meses 1 a 3 del proyecto (Milestone **M2**, actividades `[ACT-04]`, `[ACT-05]` y `[ACT-06]`), desde la planificación estratégica en etapa de licitación hasta el cierre administrativo del acuerdo y la entrega interna de los 45 collares GPS. Entre paréntesis se cita cada cláusula de **ISO/IEC/IEEE 12207:2017** y **CMMI** que respalda cada acción.

### 4.1 Institucionalización, estrategia y preparación de la solicitud (Entrega 1 e inicio del Mes 1)

Al iniciar la gestión del componente de hardware, el equipo institucionaliza la compra como un proceso administrado (**CMMI GG 2**). Gian Carlo Mier (`@Gmiercrack`) formaliza el plan del proceso en GitHub Projects bajo el Milestone **M2**, desglosado en tres actividades encadenadas (`[ACT-04]`, `[ACT-05]` y `[ACT-06]`) con sus duraciones PERT, precedencias y criterios de salida (**CMMI GP 2.2**). En coherencia con [[06b-Presupuesto-Curva-S]], se asignan los recursos necesarios: `$9.900.000 COP` de presupuesto directo (`$3.300.000 COP` en Mes 2 y `$6.600.000 COP` en Mes 3), la reserva de contingencia C1 de `$4.813.000 COP` para el riesgo `[RSG-01]`, las horas planificadas del equipo y el repositorio GitHub como soporte documental (**CMMI GP 2.3**).

Las responsabilidades quedan asignadas de manera explícita (**CMMI GP 2.4**): Juan Medina (`@Jmedinabe`) lidera la evaluación técnica, la negociación técnica y la Prueba de Concepto (PoC); Manuel Restrepo (`@manuelrestrepo23`) apoya la inspección y aceptación del lote de 30 collares; `@Gmiercrack` controla el cronograma, el presupuesto y la eventual activación de contingencias; Samuel Abreu (`@elhalconsas`) respalda los términos contractuales y de garantía; y Jeremy (`@MasterJeremito54`) actúa como evaluador independiente de adhesión del proceso. Asimismo, se identifican e involucran todos los interesados relevantes: el equipo técnico interno, los proveedores candidatos (principal y alterno) y el cliente patrocinador en lo tocante a certificación IP67, garantías y entrega del lote inicial (**CMMI GP 2.7**).

Como decisión estratégica central, el equipo establece el tipo y la estrategia de adquisición (**ISO 12207 6.1.1.3 a) 1)**, **CMMI SAM SP 1.1**): dado que la manufactura de hardware a medida está excluida en [[04b-Declaracion-Alcance]], se adquirirán 45 collares GPS comerciales COTS en dos entregas escalonadas —15 unidades en Mes 2 para desarrollo/PoC/verificación y 30 unidades en Mes 3 como lote inicial—, exigiendo precalificar al menos dos proveedores y condicionar el lote grande a la superación de una PoC (`[RSG-01]`). Con esta estrategia aprobada, `@Jmedinabe` elabora la solicitud de suministro (RFP técnica de hardware) que consolida los requisitos obligatorios —peso `≤ 45 g` y certificación IP67 emitida por laboratorio tercero (`RNF-08`), SDK y gestor OTA abiertos con arranque dual (`RI-09`), recuperación por cable ante fallo OTA (`[RSG-09]`) y documentación/soporte técnico del SDK (`[RSG-14]`)— junto con dos atributos deseables —acelerómetro accesible (`[RSG-18]`) y módulo con A-GPS (`[RSG-19]`)— (**ISO 12207 6.1.1.3 a) 2)**). La RFP queda registrada y versionada bajo control de configuración en GitHub (**CMMI GP 2.6**, **ISO 12207 6.3.5**).

### 4.2 Difusión de la solicitud, evaluación formal y selección de proveedores (`[ACT-04]`, Semana 2)

En la Semana 2 (`[ACT-04]`, ruta crítica), para garantizar transparencia y objetividad en la elección del fabricante (**CMMI DAR SG 1**, **ISO 12207 6.3.3**), `@Jmedinabe` define los criterios de evaluación excluyentes y ponderados —cumplimiento `RNF-08`/`RI-09`, precio unitario `≤ $220.000 COP`, plazo de importación, calidad de documentación del SDK y bonificación por `[RSG-18]` y `[RSG-19]`— (**CMMI DAR SP 1.2**) y adopta como método de evaluación una matriz multicriterio ponderada complementada con validación experimental mediante PoC (**CMMI DAR SP 1.4**).

La RFP se comunica formalmente a fabricantes y distribuidores internacionales de collares GPS IoT (**ISO 12207 6.1.1.3 b) 1)**), obteniendo tres ofertas técnicas candidatas (*Proveedor A*, *Proveedor B* y *Proveedor C*) (**CMMI DAR SP 1.3**). `@Jmedinabe` evalúa las fichas técnicas, certificados IP67, licenciamiento del SDK y cotizaciones frente a la matriz ponderada (**CMMI DAR SP 1.5**): el *Proveedor C* es descartado por ofrecer firmware propietario sin OTA abierta (`RI-09`); el *Proveedor A* obtiene el mayor puntaje al cumplir todos los requisitos obligatorios dentro del techo de `$220.000 COP`/unidad e incluir acelerómetro accesible (`[RSG-18]`) y soporte A-GPS (`[RSG-19]`); el *Proveedor B* cumple todos los requisitos obligatorios con un tiempo de envío ligeramente mayor.

Con base en la puntuación, el equipo selecciona al *Proveedor A* como proveedor principal y deja precalificado al *Proveedor B* como alterno de respaldo frente a `[RSG-01]` (**ISO 12207 6.1.1.3 b) 2)**, **CMMI SAM SP 1.2**, **CMMI DAR SP 1.6**). `@Gmiercrack` revisa y aprueba formalmente el informe de selección en comité de dirección del proyecto (**CMMI GP 2.10**), archivando la matriz y el acta en el repositorio (**CMMI GP 2.6**).

### 4.3 Formalización y negociación del acuerdo de suministro (`[ACT-04]`–`[ACT-05]`, Semanas 2–3)

Con el soporte contractual de `@elhalconsas`, `@Jmedinabe` redacta el borrador del acuerdo de suministro con el *Proveedor A* (manteniendo vigente la cotización base con el *Proveedor B*), especificando las condiciones técnicas (`RNF-08`, `RI-09`), los entregables documentales (certificado IP67 de tercero, manuales y acceso al soporte del SDK por `[RSG-14]`, procedimiento de recuperación por cable por `[RSG-09]`) y los criterios explícitos de aceptación: aprobación integral de la PoC sobre los 15 kits de Mes 2 como condición suspensiva para emitir la orden de los 30 collares de Mes 3, y cláusula de garantía de reposición sin costo adicional cuando la inspección de lote arroje `> 2 %` de unidades no conformes (`[RSG-16]`) (**ISO 12207 6.1.1.3 c) 1)**, **CMMI SAM SG 1**, **CMMI SAM SP 1.3**).

Durante la negociación (**ISO 12207 6.1.1.3 c) 4)**), el *Proveedor A* solicita el pago anticipado del 100 % de las 45 unidades. El equipo defiende el esquema escalonado definido en [[06b-Presupuesto-Curva-S]] y logra acordar dos pagos atados a aceptación real (`$3.300.000 COP` tras aceptar los 15 kits en Mes 2 y `$6.600.000 COP` tras aceptar el lote de 30 unidades en Mes 3), junto con un compromiso de reposición por garantía en un máximo de 10 días hábiles. El acuerdo firmado se consolida como línea base bajo control de configuración (**CMMI GP 2.6**).

### 4.4 Ejecución de la primera entrega, PoC y aceptación de los 15 kits (`[ACT-05]`, Mes 2 — Ruta Crítica)

Una vez emitida la orden de los primeros 15 collares (`[ACT-05]`, `TE = 25,17 d`, ruta crítica), el equipo de firmware trabaja en paralelo con un simulador de collares para evitar tiempo ocioso mientras transcurren los 21 días esperados de importación y nacionalización (`[RSG-01]`). Durante este periodo, `@Gmiercrack` evalúa semanalmente el cumplimiento de hitos logísticos frente al cronograma y la Curva S y vigila el disparador de retraso (`> 5 días hábiles`) (**ISO 12207 6.1.1.3 d) 1)**, **ISO 12207 6.3.2**, **ISO 12207 6.3.4**, **CMMI GP 2.8**, **CMMI SAM SP 2.2**). Cuando el agente aduanero y el fabricante solicitan fichas de homologación de red celular y confirmación de cuentas de acceso al SDK, `@Jmedinabe` entrega oportunamente los datos requeridos y resuelve el trámite dentro de la ventana prevista sin afectar la ruta crítica (**ISO 12207 6.1.1.3 d) 2)**).

Al recibir los 15 collares en Mes 2, `@Jmedinabe` ejecuta la revisión técnica y la PoC pactada (**ISO 12207 6.1.1.3 e) 1)**, **CMMI SAM SP 2.1**): verifica el peso en balanza (`42 g ≤ 45 g`), autentica el certificado IP67 de laboratorio tercero, compila y flashea el firmware *"hola mundo"*, valida la lectura de nivel de batería y ejecuta una actualización OTA simulando corte de energía para comprobar el arranque con respaldo (`RI-09`, `[RSG-09]`), además de confirmar la disponibilidad del acelerómetro (`[RSG-18]`) y la rapidez de fijación A-GPS (`[RSG-19]`).

Antes de comprometer el segundo desembolso, `@MasterJeremito54` efectúa una evaluación objetiva independiente con lista de chequeo sobre la matriz de decisión, el acuerdo firmado, el certificado IP67 y el informe de PoC para verificar la adhesión a este proceso (**CMMI GP 2.9**). Con esa conformidad y el aval gerencial de `@Gmiercrack` (**CMMI GP 2.10**), `@Jmedinabe` suscribe el Acta de Aceptación de los 15 kits (**ISO 12207 6.1.1.3 e) 3)**, **CMMI SAM SP 2.3**), se libera el pago de `$3.300.000 COP` (**ISO 12207 6.1.1.3 e) 2)**), y las unidades serializadas se registran en inventario y se transicionan formalmente a sus consumidores internos: 5 kits al equipo de firmware (`[ACT-07]` y `[ACT-10]`) y 10 unidades al frente de verificación y pruebas de campo (**CMMI SAM SP 2.4**, **CMMI GP 2.6**).

### 4.5 Control de cambios ante no conformidad en el lote inicial de 30 collares (`[ACT-06]`, Mes 3)

Con la PoC aprobada, se libera la orden del lote inicial de 30 collares (`[ACT-06]`, espera esperada `M = 35 d`, holgura `H = 41,5 d`). A su arribo, `@Jmedinabe` y `@manuelrestrepo23` ejecutan la inspección por muestreo de peso, hermeticidad IP67, fijación GPS y autonomía de batería (**ISO 12207 6.1.1.3 e) 1)**, **CMMI SAM SP 2.1**). En la prueba de inmersión controlada se detectan **2 unidades de 30 (`6,7 % > 2 %`)** con filtración en el sello del puerto de carga, incumpliendo `RNF-08` y activando el disparador de `[RSG-16]`.

El equipo identifica formalmente la necesidad de modificar el calendario de entrega y pago del acuerdo para incorporar la reposición bajo garantía (**ISO 12207 6.1.1.3 c) 2)**). `@Gmiercrack` y `@Jmedinabe` evalúan el impacto del cambio en cronograma, presupuesto y riesgos (**ISO 12207 6.1.1.3 c) 3)**, **ISO 12207 6.3.4**): debido a que `[ACT-06]` dispone de `41,5 días` de holgura antes de `[ACT-16]` (Integración) y el defecto está transferido mediante garantía contractual (`[RSG-16]`), la reposición en 10 días hábiles no impacta la ruta crítica ni exige consumir la reserva de contingencia C1 (`$4.813.000 COP`, reservada para un fallo severo o recompra bajo `[RSG-01]`).

`@Jmedinabe` y `@elhalconsas` negocian con el *Proveedor A* el envío exprés de 2 unidades de reposición sin costo y la retención temporal del `10 %` del pago del lote hasta verificar el reemplazo (**ISO 12207 6.1.1.3 c) 4)**), formalizan la adenda al acuerdo y la versionan en GitHub (**ISO 12207 6.1.1.3 c) 5)**, **CMMI GP 2.6**). Durante los 10 días de reposición, `@Jmedinabe` remite el reporte fotográfico y números de serie de los dos collares defectuosos al proveedor (**ISO 12207 6.1.1.3 d) 2)**) mientras `@Gmiercrack` monitorea el cumplimiento de la adenda en GitHub Projects (**ISO 12207 6.1.1.3 d) 1)**, **CMMI GP 2.8**, **CMMI SAM SP 2.2**).

### 4.6 Aceptación final, transición del lote y cierre del acuerdo (Cierre del Milestone M2)

Al llegar las 2 unidades de reposición, `@Jmedinabe` y `@manuelrestrepo23` confirman que superan las pruebas de peso, hermeticidad IP67, fijación GPS y comunicación con el firmware base (**ISO 12207 6.1.1.3 e) 1)**, **CMMI SAM SP 2.1**). `@MasterJeremito54` ejecuta la verificación objetiva de adhesión de cierre sobre las actas de muestreo, la adenda y el inventario serializado (**CMMI GP 2.9**), y `@Gmiercrack` conduce la revisión gerencial de cierre del Milestone **M2** (**CMMI GP 2.10**).

Completada la revisión, se emite el Acta de Aceptación definitiva del lote de 30 collares (**ISO 12207 6.1.1.3 e) 3)**, **CMMI SAM SP 2.3**), se autoriza el pago final de `$6.600.000 COP` —cerrando el gasto real de hardware en los `$9.900.000 COP` presupuestados, sin consumo de la reserva C1— (**ISO 12207 6.1.1.3 e) 2)**), y se transicionan los 30 collares serializados al inventario operativo para su aprovisionamiento e integración en `[ACT-16]` y pruebas de campo en `[ACT-17]` (**CMMI SAM SP 2.4**, **CMMI SAM SG 2**). Por último, `@elhalconsas` y `@Gmiercrack` suscriben el acta de cierre administrativo y financiero del acuerdo con el *Proveedor A* —dejando vigentes únicamente los términos de garantía posventa— y archivan todo el expediente bajo control de configuración (**ISO 12207 6.1.1.3 e) 4)**, **CMMI GP 2.6**).

Con ello quedan satisfechos los cinco resultados esperados de **ISO/IEC/IEEE 12207:2017 (`6.1.1.2 a)`–`e)`)**: la solicitud de suministro preparada y comunicada, el proveedor seleccionado con respaldo alterno, el acuerdo formalizado y mantenido mediante adenda controlada, los 45 collares aceptados conforme a criterios técnicos verificables y las obligaciones contractuales cerradas de forma trazable.

### 4.7 Verificación de cobertura normativa en la narrativa

| Marco normativo | Cláusulas seleccionadas en Secciones 2 y 3 | Secciones donde se integran |
|---|---|---|
| **ISO/IEC/IEEE 12207:2017 (`6.1.1`)** | `6.1.1.3 a) 1)`–`a) 2)`, `b) 1)`–`b) 2)`, `c) 1)`–`c) 5)`, `d) 1)`–`d) 2)`, `e) 1)`–`e) 4)`; resultados `6.1.1.2 a)`–`e)`; interfaces `6.3.2`, `6.3.3`, `6.3.4`, `6.3.5` | `4.1` a `4.6` (100 % cubiertas) |
| **CMMI — Nivel 2 (`GG 2`)** | `GG 2`, `GP 2.2`, `GP 2.3`, `GP 2.4`, `GP 2.6`, `GP 2.7`, `GP 2.8`, `GP 2.9`, `GP 2.10` | `4.1` a `4.6` (100 % cubiertas) |
| **CMMI — `SAM` (Nivel 2)** | `SG 1` (`SP 1.1`, `SP 1.2`, `SP 1.3`) y `SG 2` (`SP 2.1`, `SP 2.2`, `SP 2.3`, `SP 2.4`) | `4.1` a `4.6` (100 % cubiertas) |
| **CMMI — `DAR` (Nivel 3, acotado)** | `SG 1` (`SP 1.2`, `SP 1.3`, `SP 1.4`, `SP 1.5`, `SP 1.6`) | `4.2` (100 % cubiertas) |
