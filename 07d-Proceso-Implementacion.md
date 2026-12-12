# Paso 7d — Caracterización del Proceso de Implementación (6.4.7)

> **Líder del ejercicio de *tailoring*:** Juan Medina (`@Jmedinabe`)

---

## 1. Introducción

### 1.1 Identificación del proceso

- **Nombre del proceso:** Implementación (`6.4.7 Implementation process` en ISO/IEC/IEEE 12207:2017; articulado en CMMI con *Solución Técnica — TS*).
- **Relacionado con (de la tabla de selección de [[07a-Aplicacion-Normativa]]):** Calidad / Riesgos / Ruta crítica.
- **Justificación de la selección:** Es la principal causa raíz técnica: concentra el **34,9 % de toda la ruta crítica** (`[ACT-08]` y `[ACT-09]`, `58,6 días` esperados con holgura `0,0`) más la ruta subcrítica de plataforma/app (`[ACT-12]`–`[ACT-14]`, `H = 13,2 días`), alberga el único riesgo de exposición máxima del proyecto (`[RSG-02]`, exposición 9: autonomía) junto con `[RSG-03]` (pérdida de cobertura y almacenamiento), `[RSG-04]` (geocercas), `[RSG-05]`, `[RSG-06]`, `[RSG-08]`, `[RSG-09]` (OTA) y `[RSG-10]`, y construye en código los mecanismos que materializan los RNF de firmware, backend y aplicación móvil (`RNF-01`–`RNF-18`, excepto `RNF-08` físico cubierto en `6.1.1`).

### 1.2 Propósito y alcance

Este documento adapta **ISO/IEC/IEEE 12207:2017** y **CMMI** (*Una Introducción a CMMI*, Villagra, 2006) al proceso de implementación de **PetTracker**. El proceso comprende la preparación de la estrategia, entornos y convenciones de construcción, la realización en código de los componentes de software de las dos ramas, y la gestión de sus resultados, trazabilidad, líneas base y defectos hasta que cada rama quede empaquetada y lista para **Verificación (`6.4.9`, [[07e-Proceso-Verificacion]])**.

La implementación no reemplaza el diseño (`6.4.5`), la verificación independiente (`6.4.9`) ni la integración del sistema (`6.4.8`). Tampoco comprende la fabricación industrial del collar ni la operación permanente 24/7 después de la entrega, excluidas del alcance en [[04b-Declaracion-Alcance]].

La ejecución real se plantea para el proyecto de seis meses (26 semanas); en esta entrega quedan definidos el método, las restricciones, las responsabilidades y los criterios de salida. El modelo de ciclo de vida ([[04c-Modelo-Ciclo-Vida]]) ordena el trabajo así:

1. **Rama 1 — Firmware:** diseño aprobado (`[ACT-07]`) y kits de desarrollo aceptados (`[ACT-05]`) → implementación de firmware (`[ACT-08]`, `[ACT-09]`) → verificación independiente de firmware (`[ACT-10]`, cierre de M3).
2. **Rama 2 — Plataforma, App y Web:** diseño aprobado (`[ACT-11]`) e infraestructura lista (`[ACT-02]`) → implementación de backend, app móvil React Native, visor web y panel administrativo (`[ACT-12]`–`[ACT-14]`) → verificación independiente de la rama (`[ACT-15]`, cierre de M4).
3. Ambas ramas avanzan concurrentemente y sus entregables verificados convergen en Integración (`6.4.8`, `[ACT-16]`).

### 1.3 Documentos complementarios

| Página / artefacto | Qué contiene | Relación con este proceso |
|---|---|---|
| [[07a-Aplicacion-Normativa]] | Matrices de calidad, riesgos y ruta crítica (selección Pareto) | Sustenta la selección de Implementación y prioriza sus controles |
| [[03a-Mapa-Procesos-Caracterizacion]] y `docs/mapa-procesos.md` | Entradas, actividades, salidas y recursos de las dos ramas | Define la frontera operacional de Implementación en ambas ramas |
| [[04b-Declaracion-Alcance]] | Alcance, umbrales de calidad, exclusiones y paquetes `EDT 1.4.3`–`1.4.5` y `1.5.1`–`1.5.7` | Delimita qué componentes de software se implementan |
| [[04c-Modelo-Ciclo-Vida]] | Modelo concurrente en dos ramas y retornos `6.4.9 → 6.4.7` | Define dependencias, compuertas y tratamiento de defectos |
| [[02e-Requisitos-Interfaz]] y vista **Registro de Requisitos** | Interfaces `RI-01`–`RI-09`, 32 RF y 17 RNF | Fuente de requisitos y contratos que deben realizar los componentes |
| [[05a-Intro-Gestion-Riesgos]] + vista **Registro de Riesgos** | Riesgos `[RSG-01]`–`[RSG-20]`, disparadores y contingencia C2 (`$3.794.000 COP`) | Define controles preventivos en código y respuestas ante desvíos |
| [[06a-Intro-Estimacion]] + vista **Roadmap** | Actividades `[ACT-08]`, `[ACT-09]` y `[ACT-12]`–`[ACT-14]`, dependencias y responsables | Programa el trabajo, incluida la porción principal de la ruta crítica |
| [[06b-Presupuesto-Curva-S]], [[07c-Proceso-Adquisicion]] y [[07e-Proceso-Verificacion]] | Presupuesto, entrega de 5 kits con SDK en M2 y criterios de recepción en Verificación | Asegura recursos, entradas físicas de firmware y compuerta de salida |

---

## 2. Caracterización según ISO/IEC/IEEE 12207:2017

### 2.1 Contexto que justifica la adaptación (*tailoring*)

En PetTracker el sistema se realiza mediante firmware embebido sobre un collar comercial COTS y una plataforma en la nube con aplicaciones móvil y web. Como el proyecto no fabrica hardware propio, la Rama Firmware está condicionada por las restricciones tecnológicas del SDK, la memoria flash y el gestor OTA del fabricante (`RI-09`), mientras la Rama Plataforma/App está condicionada por React Native (Android/iOS), los contratos de interfaz y las exigencias de seguridad (`TLS 1.3`/`AES-256`) y privacidad (`RNF-18`).

Para que ambas ramas avancen en paralelo sin bloquearse ni degradar la integración, el *tailoring* aplica controles ligeros pero estrictos para un equipo de cinco personas: control de versiones en GitHub, convenciones de compilación reproducible, trazabilidad requisito–componente e inclusión de facilidades de prueba en el código (como el modo controlado de apagado de módem celular con GPS activo requerido por [[07e-Proceso-Verificacion]]). En la Entrega 1 quedan definidas la estrategia, las restricciones y la planificación de sistemas habilitantes (`6.4.7.3 a) 1)`–`a) 3)`), mientras que el acceso operativo, la codificación y la gestión de resultados (`6.4.7.3 a) 4)`, `b)` y `c)`) quedan diseñados para ejecutarse en los Meses 2 a 4.

### 2.2 Propósito y resultados esperados (`6.4.7.1` y `6.4.7.2`)

- **Propósito (`6.4.7.1`):** *"The purpose of the Implementation process is to realize a specified system element."*
- **Resultados esperados (`6.4.7.2`) y estado en el proyecto:**

| Resultado esperado (`6.4.7.2`) | Estado en Entrega 1 / Ejecución | Evidencia en PetTracker |
|---|---|---|
| a) *"Implementation constraints that influence the requirements, architecture, or design are identified."* | **Se logra en Entrega 1** | Restricciones de SDK/partición dual OTA (`RI-09`), presupuesto energético en `≤ 45 g`, modo de prueba de corte celular con GPS activo para verificación FIFO, React Native multiplataforma e incompatibilidad del cifrado E2E estricto con geocercas en servidor (resuelta con `TLS 1.3` + `AES-256` + RBAC). |
| b) *"Any enabling systems or services needed for implementation are available."* | **Planificado / Disponible en Meses 1–2** | Repositorio GitHub y ambientes cloud/CI (`[ACT-02]`), 5 kits de desarrollo del collar con SDK aceptados en M2 (`[ACT-05]`, `$1.100.000 COP`), toolchain embebido, React Native y servicios externos en modo desarrollo. |
| c) *"A system element is realized."* | **Se define / Se ejecuta en `[ACT-08]`–`[ACT-09]` y `[ACT-12]`–`[ACT-14]`** | Firmware compilado (reporte 30 s, ahorro `< 15 %`, 180 registros FIFO, sync `≤ 60 s` y OTA con *rollback*) y servicios backend, app móvil, visor web temporal y panel administrativo construidos. |
| d) *"A system element is packaged or stored in accordance with an agreement."* | **Se define / Se ejecuta al cierre de cada bloque** | Binarios de firmware firmados, imágenes/paquetes desplegables y documentación de soporte almacenados como *release candidates* identificables en GitHub para su entrega formal a Verificación (`6.4.9`). |
| e) *"Traceability of the implemented system elements is established."* | **Se define / Se ejecuta en Meses 2–4** | Trazabilidad bidireccional mantenida en GitHub entre `RF`/`RNF`/`RI`, elementos de diseño, *commits*/*pull requests*, versiones compiladas y defectos corregidos. |

### 2.3 Decisiones sobre actividades y tareas (`6.4.7.3`)

| Actividad / tarea de la norma (`6.4.7.3`) | Decisión | Justificación en PetTracker |
|---|---|---|
| **a) Prepare for implementation** — `a) 1)` *"Define an implementation strategy."* | **Se aplica** | Define la construcción concurrente en dos ramas desacopladas por los contratos `RI-01`–`RI-09`, estándares de ramas/*pull requests* en Git, pruebas unitarias locales obligatorias antes de entregar a `6.4.9`, uso de simulador mientras arriban los kits en `[ACT-05]` y reglas de empaquetado reproducible, sin burocracia de gran corporación. |
| `a) 2)` *"Identify constraints from the implementation strategy and technology on the system requirements, architecture definition, design definition, or implementation procedures."* | **Se aplica** | Identifica y traslada al diseño y procedimientos las restricciones del SDK/memoria/arranque dual del collar (`RI-09`, `[RSG-01]`, `[RSG-09]`), los modos de bajo consumo (`[RSG-02]`), el modo de prueba de desconexión celular para verificar `RNF-04`, las políticas de segundo plano de Android/iOS para notificaciones (`[RSG-05]`) y las reglas de publicación en tiendas (`[RSG-08]`). |
| `a) 3)` *"Identify and plan for the necessary implementation enabling systems or services."* | **Se aplica** | Planifica y presupuesta en [[06b-Presupuesto-Curva-S]] los sistemas habilitantes de construcción: 5 collares con SDK para desarrollo (`$1.100.000 COP`, Mes 2), nube de desarrollo y *staging* (`$1.800.000 COP`, `EDT 1.1.6`), repositorios y pipelines CI/CD en GitHub, entorno React Native y acceso de desarrollo a APIs de mapas, push y correo. |
| `a) 4)` *"Obtain or acquire access to the implementation enabling systems or services to be used."* | **Se define para ejecución** | Se ejecuta al cierre de `[ACT-02]` (entornos cloud y CI/CD operativos en Mes 1) y `[ACT-05]` (recepción y transición interna de los 5 kits de desarrollo y credenciales del SDK en Mes 2 para arrancar `[ACT-08]`). |
| **b) Perform implementation** — `b) 1)` *"Realize or adapt system elements according to the strategy, constraints, and defined implementation procedures."* | **Se define para ejecución (`[ACT-08]`–`[ACT-09]` y `[ACT-12]`–`[ACT-14]`)** | Materializa en código ambas ramas: en **Rama 1**, reporte GPS cada `30 s`, lectura de batería/carga, ahorro automático `< 15 %` (cada `5 min`), *buffer* FIFO de `180` registros, sync `≤ 60 s`, modo de prueba celular y OTA con *rollback*; en **Rama 2**, ingestión `TLS 1.3`, persistencia `AES-256`, sync idempotente, filtro anti-deriva GPS, geocercas/alertas `≤ 2 s`, app React Native, exportación GPX/KML, visor temporal sin cuenta, soporte y panel anonimizado. |
| **c) Manage results of implementation** — `c) 1)` *"Record implementation results and any anomalies encountered."* | **Se define para ejecución** | Registra compilaciones generadas, resultados de comprobaciones unitarias/de construcción y cualquier anomalía de SDK, librerías o diseño como Issues en GitHub, incluyendo la resolución y re-empaquetado de defectos devueltos desde Verificación (`6.4.9 → 6.4.7`). |
| `c) 2)` *"Maintain traceability of the implemented system elements."* | **Se define para ejecución** | Vincula cada módulo, *pull request* y versión compilada con los requisitos (`RF-01`–`RF-32`, `RNF-01`–`RNF-18`, `RI-01`–`RI-09`) y paquetes de la EDT que realiza, asegurando que ningún requisito quede sin implementación ni código huérfano fuera de alcance. |
| `c) 3)` *"Provide key artifacts and information items that have been selected for baselines."* | **Se define para ejecución** | Entrega bajo *Gestión de la configuración (6.3.5)* las versiones candidatas etiquetadas (`fw-rc` y `platform-app-rc`), notas de compilación/despliegue en pruebas, matriz de requisitos cubiertos y registro de defectos conocidos para habilitar `[ACT-10]` y `[ACT-15]`. |

### 2.4 Interacción con procesos complementarios

- **`6.1.1 Adquisición` ([[07c-Proceso-Adquisicion]]):** entrega los 5 kits de desarrollo con SDK abierto y soporte OTA validados en la PoC de `[ACT-05]`.
- **`6.4.4 Definición de la arquitectura` y `6.4.5 Definición del diseño`:** proveen los contratos de interfaz y diseños detallados por rama.
- **`6.3.5 Gestión de la configuración`:** gobierna el versionado en Git, las etiquetas candidatas y cualquier solicitud de cambio si una anomalía exige tocar interfaces o requisitos.
- **`6.4.9 Verificación` ([[07e-Proceso-Verificacion]]):** recibe los paquetes reproducibles de ambas ramas y devuelve defectos bloqueantes mediante retornos controlados.
- **`6.3.4 Gestión de riesgos` y `6.3.2 Evaluación y control`:** monitorean el avance de `[ACT-08]` y `[ACT-09]` (`34,9 %` de la ruta crítica) y los disparadores de `[RSG-02]`, `[RSG-09]`, `[RSG-10]` y `[RSG-14]`.

---

## 3. Caracterización según CMMI

Se adopta **GG 2** — *«Institucionalizar un proceso administrado»* — con las prácticas genéricas que hacen repetible y controlable la construcción. Para la ingeniería técnica se selecciona **SG 3** del área de proceso **Solución Técnica (TS)** (*Una Introducción a CMMI*, Villagra, 2006, p. 31).

> **Adaptación razonada de nivel de madurez y alcance de `TS`:** En CMMI, `TS` pertenece al Nivel 3, pero ante la ausencia de procesos estándar organizacionales en la consultora se institucionaliza a nivel de proyecto con **GG 2** (excluyendo **GG 3**, en coherencia con [[05a-Intro-Gestion-Riesgos]] Sección 2.4). Asimismo, dado que la selección de alternativas y el diseño detallado corresponden a `6.4.4`/`6.4.5`, de `TS` se aplica exclusivamente **SG 3** (*Implementar el Diseño*), sin duplicar aquí `SG 1` ni `SG 2`.

### 3.1 Objetivo y prácticas genéricas (`GG 2`)

| Práctica genérica (cita textual, p. 12) | Decisión | Aplicación en PetTracker |
|---|---|---|
| **GP 2.1 Establecer políticas organizacionales** | **No se aplica** | La consultora no dispone de políticas corporativas preexistentes de desarrollo; las reglas de codificación, versionado y entrega a pruebas se fijan en este documento y en el repositorio del proyecto. |
| **GP 2.2 Planificar el proceso** | **Se aplica** | El trabajo se estructura por rama en las actividades del *Roadmap*: Firmware (`[ACT-08]` con `TE = 51,8 d` y `[ACT-09]` con `TE = 6,8 d`, ambas en ruta crítica) y Plataforma/App (`[ACT-12]`–`[ACT-14]`, `H = 13,2 d`), con precedencias y criterios de salida hacia Verificación. |
| **GP 2.3 Proveer Recursos** | **Se aplica** | Se asignan las horas presupuestadas de los cinco roles en [[06b-Presupuesto-Curva-S]], 5 kits de desarrollo con SDK (`$1.100.000 COP`), GitHub, herramientas de compilación embebida, React Native, nube de desarrollo/*staging* (`$1.800.000 COP`) y respaldo de contingencia C2 (`$3.794.000 COP`). |
| **GP 2.4 Asignar responsabilidades** | **Se aplica** | `@Jmedinabe` lidera la implementación de Firmware/IoT (`[ACT-08]`, `[ACT-09]`); `@elhalconsas` lidera Backend/Plataforma (`[ACT-12]`) y apoya web; `@MasterJeremito54` lidera App móvil React Native y frontends web (`[ACT-13]`, `[ACT-14]`); `@manuelrestrepo23` verifica condiciones de entrada a `6.4.9`; y `@Gmiercrack` coordina dependencias entre ramas y control del cronograma. |
| **GP 2.5 Entrenar al personal** | **Se aplica de forma acotada** | Previo a `[ACT-08]`, se atiende la brecha técnica en firmware embebido (`[RSG-14]`) mediante la nivelación práctica sobre el SDK, toolchain de compilación y partición OTA prevista en `[ACT-07]`, sin constituir un programa de capacitación corporativo. |
| **GP 2.6 Administrar la configuración** | **Se aplica** | Código fuente, scripts de construcción, dependencias, binarios candidatos, documentación técnica e interfaces se controlan en Git; todo cambio a requisitos o contratos de interfaz pasa por control de cambios antes de incorporarse. |
| **GP 2.7 Identificar e involucrar a los interesados** | **Se aplica** | Se involucran de forma coordinada los líderes de ambas ramas, Arquitectura/Gerencia, Calidad/Seguridad y el responsable de Integración en la resolución de dependencias de interfaz y entregas candidatas. |
| **GP 2.8 Monitorear y controlar los procesos** | **Se define para ejecución** | Durante los Meses 2 a 4, `@Gmiercrack` monitorea semanalmente el avance de `[ACT-08]` y `[ACT-09]` (holgura `0,0`) y de `[ACT-12]`–`[ACT-14]`, vigilando los disparadores de `[RSG-02]`, `[RSG-09]`, `[RSG-10]` y `[RSG-14]` en GitHub Projects. |
| **GP 2.9 Evaluar adhesión objetivamente** | **Se define para ejecución (en compuerta de entrega)** | Antes de aceptar un paquete en Verificación, `@manuelrestrepo23` comprueba con lista de chequeo que la entrega cumple convenciones de versionado, compilación limpia reproducible, documentación de soporte y trazabilidad a requisitos, sin sustituir las pruebas dinámicas de `6.4.9`. |
| **GP 2.10 Revisar el estado con la alta gerencia** | **Se aplica** | `@Gmiercrack` revisa el cierre de los bloques de implementación, eventuales bloqueos del SDK, consumo de reserva C2 y autorización de paso de cada rama a Verificación; en etapa de licitación el diseño del proceso se presenta al comité evaluador. |

### 3.2 Área de proceso principal — Solución Técnica (`TS`)

| Objetivo / práctica específica (cita textual, p. 31) | Decisión | Aplicación en PetTracker |
|---|---|---|
| **SG 3 Implementar el Diseño**<br>*«Los diseños de producto y de componentes del producto son implementados.»* | **Se aplica** | Transforma los diseños aprobados de `[ACT-07]` y `[ACT-11]` en componentes de software compilables, probados unitariamente y documentados en ambas ramas. |
| **SP 3.1 Implementar el Diseño** | **Se aplica** | Cada responsable codifica y realiza pruebas unitarias de los módulos de su rama respetando los diseños, contratos `RI-01`–`RI-09`, restricciones de energía/memoria y controles de seguridad y privacidad, manteniendo cada cambio vinculado a su requisito. |
| **SP 3.2 Desarrollar la Documentación de Soporte del Producto** | **Se aplica, con alcance proporcional** | Elabora la documentación técnica indispensable para compilar, flashear/desplegar en pruebas, configurar variables e interfaces y entregar los paquetes a Verificación (`6.4.9`) e Integración (`6.4.8`), dejando los manuales finales de usuario para Transición (`[ACT-19]`, `EDT 1.7.1`) y excluyendo manuales de operación 24/7 post-entrega. |

---

## 4. Narrativa de implementación consolidada

> **Escenario operativo en *PetTracker*.** La narrativa describe cómo el equipo ejecuta el proceso de **Implementación (6.4.7)** durante los **Meses 2 a 4** del proyecto en sus dos ramas paralelas (`[ACT-08]`–`[ACT-09]` en Rama 1 y `[ACT-12]`–`[ACT-14]` en Rama 2) hasta entregar versiones reproducibles a Verificación (`6.4.9`). Entre paréntesis se indican las cláusulas de **ISO/IEC/IEEE 12207:2017** y **CMMI** que respaldan cada acción.

### 4.1 Institucionalización, estrategia, restricciones y sistemas habilitantes (Cierre de Mes 1 e inicio de Mes 2)

Con la arquitectura y los contratos de interfaz `RI-01`–`RI-09` aprobados en `[ACT-03]`, el equipo gestiona la construcción como un proceso administrado (**CMMI GG 2**). `@Gmiercrack` activa la planificación de las dos ramas concurrentes en el *Roadmap* —`[ACT-08]` (`TE = 51,8 d`) y `[ACT-09]` (`TE = 6,8 d`) en ruta crítica para Firmware, y `[ACT-12]`–`[ACT-14]` (`H = 13,2 d`) para Plataforma/App— (**CMMI GP 2.2**), asignando responsabilidades claras entre `@Jmedinabe` (Firmware/IoT), `@elhalconsas` (Backend/Plataforma), `@MasterJeremito54` (App móvil React Native y web), `@manuelrestrepo23` (Calidad/Seguridad) y la coordinación técnica de Gerencia (**CMMI GP 2.4**, **GP 2.7**).

El equipo formaliza la estrategia de implementación concurrente (**ISO 12207 6.4.7.3 a) 1)**): trabajo en ramas Git con *pull requests* vinculados a requisitos, pruebas unitarias locales obligatorias, uso de simulador de telemetría mientras llegan los kits físicos y compilaciones reproducibles. Asimismo, consolida las restricciones tecnológicas que condicionan el código y los procedimientos (**ISO 12207 6.4.7.2 a)**, **6.4.7.3 a) 2)**): límites de consumo y memoria del collar de `≤ 45 g` sobre el SDK (`RI-09`), partición dual para OTA con *rollback* (`[RSG-09]`), inclusión de un modo de prueba controlado que apaga el módem celular conservando el GPS activo para verificar `RNF-04`, gestión de canales prioritarios de notificaciones en Android/iOS (`[RSG-05]`) y cifrado `TLS 1.3`/`AES-256` con RBAC.

En paralelo, se planifican y habilitan los recursos y sistemas de soporte presupuestados (**ISO 12207 6.4.7.2 b)**, **6.4.7.3 a) 3)**, **a) 4)**, **CMMI GP 2.3**): `@elhalconsas` deja operativos los repositorios, pipelines CI/CD y ambientes cloud de desarrollo/*staging* desde `[ACT-02]`, y al cierre de `[ACT-05]` `@Jmedinabe` recibe los 5 kits de desarrollo aceptados (`$1.100.000 COP`) con acceso completo al SDK. Antes de abrir `[ACT-08]`, `@Jmedinabe` completa la nivelación práctica sobre el SDK, compilación embebida y recuperación OTA prevista en `[ACT-07]` para mitigar `[RSG-14]` (**CMMI GP 2.5**), dejando versionadas las guías y reglas de repositorio (**CMMI GP 2.6**).

### 4.2 Realización de la Rama 1 — Firmware del collar (`[ACT-08]` y `[ACT-09]`, Ruta Crítica)

En `[ACT-08]`, `@Jmedinabe` codifica y prueba unitariamente sobre los kits físicos y el SDK (`RI-09`) la máquina de estados de reporte GPS cada `30 s`, la lectura de nivel de batería y estado de carga, la entrada automática al Modo de Ahorro de Emergencia al bajar del `15 %` (reporte cada `5 min`), el *buffer* local FIFO de `180 registros` para zonas sin red móvil, la sincronización por lotes al recuperar señal (`≤ 60 s`) y el modo de prueba de desconexión celular requerido por Verificación (**ISO 12207 6.4.7.2 c)**, **6.4.7.3 b) 1)**, **CMMI TS SG 3**, **SP 3.1**). Acto seguido, en `[ACT-09]` implementa el cliente de actualización remota OTA con comprobación de integridad y *rollback* automático a la partición previa si la actualización se interrumpe (`RNF-17`, `[RSG-09]`) (**ISO 12207 6.4.7.3 b) 1)**, **CMMI TS SP 3.1**).

Dado que `[ACT-08]` y `[ACT-09]` representan el `34,9 %` de la ruta crítica sin holgura, `@Gmiercrack` monitorea semanalmente su avance en GitHub Projects y vigila junto con `@Jmedinabe` las mediciones preliminares de consumo y sincronización asociadas a `[RSG-02]`, `[RSG-03]` y `[RSG-10]` (**CMMI GP 2.8**, **ISO 12207 6.3.2**, **6.3.4**). Cada anomalía encontrada con APIs de ahorro de energía del SDK se documenta en Issues junto con su ajuste técnico y su trazabilidad a `RNF-01`, `RNF-02`, `RNF-04` y `RNF-05`, manteniendo código y binarios bajo control de versiones (**ISO 12207 6.4.7.3 c) 1)**, **c) 2)**, **CMMI GP 2.6**).

### 4.3 Realización de la Rama 2 — Plataforma, App Móvil y Web (`[ACT-12]`–`[ACT-14]`)

De forma concurrente, el equipo construye los elementos de la Rama 2 respetando estrictamente los contratos de interfaz (**ISO 12207 6.4.7.2 c)**, **6.4.7.3 b) 1)**, **CMMI TS SG 3**, **SP 3.1**):
- En `[ACT-12]`, `@elhalconsas` implementa el backend con ingestión IoT sobre `TLS 1.3`, almacenamiento cifrado `AES-256` (`RNF-10`), recepción idempotente de lotes *offline* (sin duplicar ni perder coordenadas, `[RSG-10]`), filtro de deriva GPS (`[RSG-04]`), motor de geocercas y despacho de alertas `≤ 2 s` (`RNF-11`, `RNF-13`), arquitectura desacoplada para futuros módulos (`RNF-16`), despliegue continuo sin caída (`RNF-17`) e integración con mapas, push y correo (`RI-03`–`RI-05`).
- En `[ACT-13]`, `@MasterJeremito54` construye la aplicación móvil en React Native para Android e iOS (`RNF-15`): registro con validación de correo, perfiles de mascota, vinculación QR del collar, mapa en vivo y última ubicación válida con marca de tiempo, geocercas, historial de 7 días con carga `≤ 3 s` (`RNF-06`, `RNF-12`) y exportación GPX/KML (`RI-07`), manejo prioritario de notificaciones (`[RSG-05]`, `[RSG-08]`) y canal integrado de soporte.
- En `[ACT-14]`, `@MasterJeremito54` y `@elhalconsas` implementan el visor web temporal de solo lectura sin cuenta (con expiración y revocación inmediata) y el panel administrativo web con control de acceso por rol y analítica estrictamente agregada y anonimizada (`RNF-18`, `[RSG-06]`).

Durante toda la construcción de la Rama 2 se registran los resultados de compilación/CI y anomalías encontradas, conservando la trazabilidad de cada *pull request* hacia sus `RF`, `RNF` y `RI` (**ISO 12207 6.4.7.2 e)**, **6.4.7.3 c) 1)**, **c) 2)**, **CMMI GP 2.6**, **GP 2.8**).

### 4.4 Empaquetado, documentación de soporte y entrega a Verificación (`6.4.9`)

Al cerrar los bloques de cada rama, los responsables redactan y actualizan la documentación técnica de soporte proporcional al proyecto: instrucciones paso a paso de compilación y flasheo/despliegue en el entorno de pruebas, parámetros de configuración, contratos de interfaz utilizados y limitaciones o defectos menores conocidos (**CMMI TS SP 3.2**). Si algún hallazgo de implementación o un retorno posterior desde Verificación (`6.4.9 → 6.4.7`, como el ajuste energético de `[RSG-02]` o de canales push de `[RSG-05]`) requiriera alterar el diseño o un contrato de interfaz, se tramita formalmente mediante *Gestión de la configuración (6.3.5)* antes de generar una nueva versión candidata (**CMMI GP 2.6**).

Finalmente, cada rama empaqueta y almacena en GitHub sus artefactos candidatos seleccionados para línea base (`fw-rc1` y `platform-app-rc1`) con su matriz de trazabilidad y notas de entrega (**ISO 12207 6.4.7.2 d)**, **e)**, **6.4.7.3 c) 2)**, **c) 3)**). `@manuelrestrepo23` evalúa objetivamente con lista de chequeo que ambos paquetes cumplan las reglas de versionado, reproducibilidad de compilación, documentación de soporte y trazabilidad (**CMMI GP 2.9**), y `@Gmiercrack` revisa el estado de cierre de implementación y autoriza formalmente su ingreso a las actividades de Verificación independiente `[ACT-10]` y `[ACT-15]` (**CMMI GP 2.10**).

### 4.5 Verificación de cobertura normativa en la narrativa

| Marco normativo | Cláusulas seleccionadas en Secciones 2 y 3 | Secciones donde se integran |
|---|---|---|
| **ISO/IEC/IEEE 12207:2017 (`6.4.7`)** | `6.4.7.3 a) 1)`–`a) 4)`, `b) 1)`, `c) 1)`–`c) 3)`; propósito `6.4.7.1` y resultados `6.4.7.2 a)`–`e)`; interfaces `6.1.1`, `6.3.2`, `6.3.4`, `6.3.5`, `6.4.4`, `6.4.5`, `6.4.9` | `4.1` a `4.4` (100 % cubiertas) |
| **CMMI — Nivel 2 (`GG 2`)** | `GG 2`, `GP 2.2`, `GP 2.3`, `GP 2.4`, `GP 2.5` (acotada), `GP 2.6`, `GP 2.7`, `GP 2.8`, `GP 2.9`, `GP 2.10` | `4.1` a `4.4` (100 % cubiertas) |
| **CMMI — Solución Técnica (`TS`)** | `SG 3` (`SP 3.1` y `SP 3.2`) | `4.1` a `4.4` (100 % cubiertas) |
