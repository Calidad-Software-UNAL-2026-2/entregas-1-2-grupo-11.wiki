| Versión | Fecha | Secciones que cambiaron | Por qué |
|---|---|---|---|
| 1.0 | _(fecha de cierre de la Entrega 1)_ | Versión inicial | Entrega 1 |
| 2.0 | 13/12/2026 | 1.1.4, 1.2, 2, 3, 4.2, 4.5, 5.1.3, 5.2.5, 6.5, 8.3, 8.6, 8.7, 8.8, 9.2 y Anexos | Entrega 2: se agregan las medidas de calidad de producto y en uso, los KPI de los procesos críticos, el ciclo PDCA y las prácticas de mejora continua. |


# Plan de Gestión del Proyecto (PMP) — PetTracker v1.0
 
### Portada (*Title page*)
 
- **Proyecto:** Sistema de Rastreo para Mascotas **PetTracker v1.0**
- **Identificador y versión:** `PMP-PT-001` — Versión **2.0** *(actualización de la Entrega 2: medición de la calidad, KPI de procesos críticos y mejora continua, sobre la versión 1.1 de la Entrega 1)*
- **Fecha de emisión:** 2026-12-13
- **Organización emisora:** Consultora de Software — Grupo 11 (Calidad de Software, Universidad Nacional de Colombia, 2026-2)
 
### Página de firmas y aprobación (*Signature page*)
 
| Rol en el proyecto | Integrante | Usuario GitHub | Responsabilidad sobre el PMP |
|---|---|---|---|
| Gerencia de proyecto y arquitectura | Gian Carlo Mier | `@Gmiercrack` | Consolidación, aprobación gerencial y cierre normativo |
| Líder de Firmware / IoT | Juan Medina | `@Jmedinabe` | Revisión de contexto, infraestructura y planes técnicos |
| Líder de Backend / Plataforma | Samuel Abreu | `@elhalconsas` | Revisión de estimación, cronograma, presupuesto y configuración |
| Líder de App móvil y UX | Jeremy Paez | `@MasterJeremito54` | Revisión de visión general, requisitos, verificación y planes adicionales |
| Líder de Calidad y Seguridad | Manuel Restrepo | `@manuelrestrepo23` | Revisión de modelo de procesos, riesgos y planes de apoyo |
 
### Historial de cambios (*Change history*)
 
| Versión | Fecha | Secciones que cambiaron | Por qué |
|---|---|---|---|
| **1.0** | 2026-12-08 a 2026-12-12 | Secciones `1.1.1`–`1.1.4`, `4`, `5.1.1`–`5.1.3`, `5.2.1`–`5.2.4`, `6.1`, `6.3`, `6.4`, `8.2`–`8.7`, `8.9` y `9` | Consolidación colaborativa inicial del PMP a partir de los Pasos 1 a 7 de la Entrega 1 (`@elhalconsas`, `@Jmedinabe`, `@manuelrestrepo23`, `@MasterJeremito54`). |
| **1.1** | 2026-12-12 | *Front matter*, `1.1.4` (nota de pagos), `1.2`, `2`, `3`, `5.1.4`, `5.2.5`, `6.2`, `6.5`–`6.7`, `7`, `8.1`, `8.8` y `Anexos` | Cierre de la estructura normativa completa de la Figura 1 de ISO/IEC/IEEE 16326:2009 para la Entrega 1, eliminación de instrucciones de plantilla y declaración explícita de brechas (`@Gmiercrack`). |
| **2.0** | 2026-12-13 | Portada, `1.2`, `4.2`, `4.5`, `5.1.3`, `5.2.5`, `6.5`, `8.3`, `8.6`, `8.7`, `8.8`, `9.2` y `Anexos` | Actualización de la Entrega 2. Se incorporan las 15 medidas de calidad de producto (ISO/IEC 25023, issues `#165` a `#184`), las medidas de calidad en uso (ISO/IEC 25022), los 10 KPI de los procesos críticos, el ciclo PDCA sobre Adquisición y las 4 prácticas de mejora continua. Se cierran las brechas de mejora de procesos (`4.2`) y de medición (`8.7`) que la versión `1.1` dejó declaradas, y se estandariza en el plan el protocolo de recepción de collares que resultó del PDCA. |
 
### Prefacio (*Preface*)
 
Este Plan de Gestión del Proyecto (PMP) establece el marco técnico, administrativo y normativo bajo el cual el Grupo 11 ejecutará el desarrollo e integración de **PetTracker v1.0** durante seis meses (26 semanas). Está estructurado siguiendo la Figura 1 y la Cláusula 5 de **ISO/IEC/IEEE 16326:2009** y dirigido al **comité evaluador / cliente licitante** (para demostrar la viabilidad y control de la propuesta) y al **equipo de cinco integrantes** (como referencia viva de ejecución).
 
### Tabla de contenido (*Table of contents*)
 
- **1. Visión general:** 1.1 Resumen del proyecto (`1.1.1`–`1.1.4`) · 1.2 Evolución del plan
- **2. Referencias**
- **3. Definiciones**
- **4. Contexto del proyecto:** 4.1 Modelo de procesos · 4.2 Mejora de procesos · 4.3 Infraestructura · 4.4 Métodos, herramientas y técnicas · 4.5 Aceptación del producto · 4.6 Organización (`4.6.1`–`4.6.3`)
- **5. Planificación del proyecto:** 5.1 Iniciación (`5.1.1`–`5.1.4`) · 5.2 Planes de trabajo (`5.2.1`–`5.2.5`)
- **6. Evaluación y control del proyecto:** 6.1 Requisitos · 6.2 Control de cambios de alcance · 6.3 Cronograma · 6.4 Presupuesto · 6.5 Aseguramiento de la calidad · 6.6 Subcontratistas · 6.7 Cierre del proyecto
- **7. Entrega del producto**
- **8. Planes de procesos de apoyo:** 8.1 Supervisión y ambiente · 8.2 Decisiones · 8.3 Riesgos · 8.4 Configuración · 8.5 Información (`8.5.1`–`8.5.2`) · 8.6 Aseguramiento de la calidad · 8.7 Medición · 8.8 Revisiones y auditorías · 8.9 Verificación y validación
- **9. Planes adicionales:** 9.1 Selección Pareto · 9.2 Adquisición (`6.1.1`) · 9.3 Implementación (`6.4.7`)
- **Anexos**
 
### Lista de figuras y lista de tablas
 
- **Figuras:** Figura 1 — *Mapa de procesos PetTracker (ISO/IEC/IEEE 12207:2017)* (sección 4.1). *(Los diagramas de EDT, ciclo de vida, red PERT/CPM y Curva S se referencian en los Anexos).*
- **Tablas:** Firmas y aprobación · Historial de cambios · Supuestos y restricciones (`1.1.2`) · Resumen presupuestal (`1.1.4`) · Referencias (`2`) · Definiciones y acrónimos (`3`) · Mapa de procesos e hitos (`4.1`) · Autoridades y responsabilidades (`4.6.3`) · Dotación de personal (`5.1.2`) · Asignación del cronograma (`5.2.2`) · Asignación mensual del presupuesto (`5.2.4`) · Compras planificadas (`5.2.5`) · Reglas CPI/SPI (`6.4`) · Categorías de decisión (`8.2`) · Exposición, factores 16326, contingencias, calendario y roles de riesgos (`8.3`) · Procesos críticos por Pareto (`9.1`).
 
---
 
## 1. Visión general (*Overview*)
 
### 1.1 Resumen del proyecto (*Project summary*)
 
#### 1.1.1 Propósito, alcance y objetivos (*Purpose, scope, and objectives*)
 
**PetTracker v1.0** es un ecosistema de software e integración de firmware embebido diseñado para que los dueños de mascotas localicen y monitoreen a sus animales de forma continua, oportuna y segura, pasando de una búsqueda reactiva a un esquema preventivo con alertas tempranas y red de apoyo compartida. El proyecto responde a una licitación con plazo contractual de **seis meses (26 semanas)** y un equipo consultor de cinco integrantes.
 
El problema de negocio se consolida en **once necesidades de negocio (`N-1` a `N-11`)** ([[02c-Necesidades-Negocio]]), las cuales abarcan la reducción del tiempo de localización ante extravíos, la detección preventiva por áreas seguras, la ampliación de la red de búsqueda con familiares o amigos, la accesibilidad económica de la solución, la protección de datos sensibles de ubicación, la capacidad operativa de administración y soporte, la extensibilidad futura y la salida al mercado en seis meses.
 
**Extensión del modelo verbal (decisión del equipo — Paso 1).** El enunciado original asumía de forma implícita batería ilimitada y cobertura celular ininterrumpida. Para hacer viable el rastreo en escenarios urbanos reales, el equipo extendió el alcance con una capacidad integral de **continuidad del rastreo** ([[01-Extension-Modelo-Verbal]]), articulada en tres funciones complementarias: (1) visibilidad del porcentaje y estado de carga de la batería con activación automática del **Modo de Ahorro de Emergencia** al bajar del `15 %`, (2) tolerancia a desconexiones celulares mediante indicación de estado en línea/fuera de línea, visualización de la última ubicación válida conocida, almacenamiento local *offline* en el collar y sincronización automática al recuperar señal, y (3) consulta del **historial de recorridos de hasta 7 días** con exportación a formatos estándar GPX/KML.
 
**Interesados y fronteras del alcance.** El levantamiento de interesados identificó **siete actores** ([[02b-Actores]]) y **29 necesidades (`NI-01` a `NI-29`)** ([[02d-Necesidades-Interesados]]). Cuatro actores operan el sistema en la versión 1.0: *Dueño de mascota* (usuario principal), *Familiares o amigos* (acceso temporal sin cuenta vía navegador), *Administrador de la plataforma* y *Soporte técnico*. Los otros tres (*Veterinarios*, *Organizaciones de bienestar animal* y *Tiendas de mascotas*) se mantienen únicamente como interesados externos sin acceso al software en v1.0.
 
El alcance comprende exclusivamente **software e integración de firmware** sobre un collar GPS comercial adquirido a un proveedor externo (`Adquisición 6.1.1`), la plataforma backend en la nube, la aplicación móvil en React Native (Android/iOS), el visor web temporal de solo lectura, el panel administrativo web, la validación en campo y el despliegue inicial `v1.0` con carga de firmware en el lote inicial de 30 collares. **Quedan expresamente fuera de alcance** ([[04b-Declaracion-Alcance]] sección 4): el módulo de comunidad y educación (`NI-06`, `NI-24`, `NI-26`, postergados por decisión formal del equipo), el diseño/prototipado/fabricación u homologación RF de hardware propio, la operación comercial continua 24/7 y sus costos recurrentes post-entrega, servicios veterinarios o biométricos, garantías de recuperación física o cobertura en interiores/sótanos, y plataformas sustitutas o pasarelas de pago no solicitadas.
 
#### 1.1.2 Supuestos y restricciones (*Assumptions and constraints*)
 
El proyecto se rige por las siguientes restricciones técnicas, de gestión y de calidad derivadas del modelo verbal, su extensión (Paso 1) y la línea base de requisitos (Paso 2):
 
| Dimensión | Restricción / Supuesto clave |
|---|---|
| Plazo y capacidad | Ejecución total en **6 meses (182 días calendario / 26 semanas)** con cinco integrantes y dedicación variable promediada en `18 h/semana` (`2.340 h` totales). |
| Hardware COTS de terceros | No se fabrica hardware; el collar comercial adquirido al proveedor debe pesar `≤ 45 g` (apto para mascotas pequeñas, medianas y grandes), contar con certificación `IP67`, módulos GPS/GNSS y celular compatibles localmente, y SDK/OTA abiertos (`RI-09`, `RNF-08`). |
| Umbrales verificables de calidad | Autonomía `≥ 24 h` reportando cada `30 s` (`RNF-01`) + `≥ 6 h` adicionales en modo ahorro `< 15 %` cada `5 min` (`RNF-02`); retención *offline* de `180 registros` (3 h) con `0 %` de pérdida FIFO (`RNF-04`) y sincronización `≤ 60 s` (`RNF-05`); carga de app e historial `≤ 3 s` (`RNF-06`, `RNF-12`); respuesta de rastreo y despacho de alertas críticas `≤ 2 s` (`RNF-11`, `RNF-13`); entrega de notificaciones `≥ 95 %` (`RNF-11`); precisión espacial en historial `≤ 10 m` a cielo abierto (`RNF-07`); disponibilidad `99,9 %` y `MTTR ≤ 30 min` (`RNF-09`); usabilidad `SUS ≥ 80` (`RNF-14`); compatibilidad Android/iOS en React Native (`RNF-15`). |
| Adaptación de seguridad y privacidad | El modelo verbal solicitaba simultáneamente cifrado de extremo a extremo (E2E) y analítica administrativa de rastreo, requisitos técnicamente incompatibles con geocercas en servidor y enlaces web sin cuenta. Se adopta **cifrado en tránsito (`TLS 1.3`)**, **cifrado en reposo (`AES-256`)**, **control de acceso por rol** y **datos agregados y anonimizados** en el panel administrativo (`RNF-10`, `RNF-18`), acuerdo que se formaliza en [[08b-Contrato]]. |
| Dependencias externas y frontera operativa | La señal GNSS y la cobertura celular dependen de terceros fuera del control del software. La infraestructura productiva y las cuentas de tiendas se disponen según acuerdo contractual con el cliente; todo costo recurrente posterior al acta de entrega queda fuera del contrato. |
 
**Brechas:** los criterios de priorización de necesidades y la matriz exacta de modelos de teléfono para `RNF-15` se definieron con supuestos del equipo por tratarse de una licitación sin cliente real activo; deberán validarse al firmar el contrato.
 
#### 1.1.3 Entregables del proyecto (*Project deliverables*)
 
Los entregables comprometidos se derivan de la descomposición funcional en siete módulos (`MOD-00` a `MOD-06`) y de la Estructura de Desglose del Trabajo (`EDT 1.1` a `1.7`, [[04b-Declaracion-Alcance]]):
 
1. **Firmware embebido verificado y cargado (`EDT 1.4`, `1.7.4`):** software de reporte cada `30 s`, gestión de batería/carga, Modo de Ahorro de Emergencia, *buffer* *offline* de `180` registros FIFO, sincronización por lotes y actualización remota OTA con *rollback*, cargado en el lote inicial de **30 collares comerciales aceptados** (más 15 unidades utilizadas en desarrollo, verificación y pruebas de campo).
2. **Plataforma backend y componentes web (`EDT 1.5.1`–`1.5.2`, `1.5.5`–`1.5.6`):** servicios de ingestión IoT seguros (`TLS 1.3`/`AES-256`), motor de geocercas y notificaciones, integraciones externas (`RI-01` a `RI-09`), visor web temporal de solo lectura sin registro y panel administrativo con analítica anonimizada.
3. **Aplicación móvil React Native v1.0 (`EDT 1.5.3`–`1.5.4`, `1.5.7`, `1.7.3`):** aplicación para Android e iOS con gestión de cuentas/mascotas/collar, mapa en tiempo real, última ubicación válida, historial de 7 días con exportación GPX/KML, alertas críticas y canal integrado de soporte, publicada en Google Play y App Store.
4. **Evidencia de verificación, integración y validación (`EDT 1.6`):** reportes independientes de verificación por rama (`M3`, `M4`), reporte de integración extremo a extremo (`M5`) y reporte de validación en campo (`SUS ≥ 80` y precisión `≤ 10 m` a cielo abierto).
5. **Documentación técnica, manuales y cierre contractual (`EDT 1.1`, `1.2`, `1.7`):** línea base de requisitos, mapa de procesos, PMP, contrato, documentación técnica/manuales de usuario y acta de entrega inicial en producción.
 
#### 1.1.4 Resumen de cronograma y presupuesto (*Schedule and budget summary*)
 
El cronograma tiene 6 hitos (M1–M6) y 20 actividades `[ACT-XX]`. Con inicio el 1 feb 2027, la ruta crítica dura **167,8 días** esperados (cierre el 18 jul 2027) frente a un plazo de 182 días (1 ago 2027), con **≈ 91 %** de probabilidad de cumplirlo.
 
| Concepto | Valor (COP) |
| --- | ---: |
| Costo base (talento humano $126,83 M + collares $9,9 M + infraestructura $3,67 M) | $140.400.000 |
| Reserva de contingencia | $14.027.000 |
| **Línea base del presupuesto** | **$154.427.000** |
| Reserva de gestión (5 %) | $7.020.000 |
| **Presupuesto total** | **$161.447.000** |
 
**Esquema de pagos:** los desembolsos del cliente se atan al cumplimiento y aceptación formal de los hitos `M1` a `M6` (`15 %`, `20 %`, `20 %`, `20 %`, `10 %` y `15 %` sobre la línea base fija de `$154.427.000 COP`), junto con los plazos de revisión y penalizaciones formalizados en [[08b-Contrato]] (Cláusulas 6, 9 y 12).
 
### 1.2 Evolución del plan (*Evolution of the plan*)
 
Este PMP es un documento vivo gestionado bajo **Gestión de la configuración (`6.3.5`, sección 8.4)** dentro del repositorio wiki de GitHub (`entregas-1-2-grupo-11.wiki`), donde cada modificación conserva autor, fecha y justificación en el historial de commits.
 
- **Actualizaciones programadas:** se revisa al cierre de cada hito mayor (`M1`–`M6`) y al incorporar planes de calidad, medición y mejora continua (como se hizo en la versión `2.0`, con la Entrega 2).
- **Actualizaciones no programadas:** se disparan ante la activación de un riesgo alto con impacto en línea base, un cambio de alcance/requisitos aprobado por el Comité de Control de Cambios (sección 8.4), o una desviación `CPI`/`SPI < 0,90` (sección 6.4).
- **Control y difusión:** la línea base inicial y cada nueva versión se aprueban por el gerente (`@Gmiercrack`) previa revisión cruzada del equipo, actualizando la tabla de *Historial de cambios* al inicio del documento y notificando al equipo y al cliente mediante el repositorio y los reportes de hito.
 
---
 
## 2. Referencias (*References*)
 
| Identificador | Documento / Fuente | Autor / Entidad | Acceso / Ubicación |
|---|---|---|---|
| `REF-01` | Modelo verbal oficial: *Sistema de Rastreo para Mascotas "PetTracker"* (RFP) | Curso Calidad de Software — UNAL (2026-2) | Enunciado de licitación y [[01-Extension-Modelo-Verbal]] |
| `REF-02` | *ISO/IEC/IEEE 12207:2017 — Systems and software engineering — Software life cycle processes* | ISO / IEC / IEEE (2017) | Base normativa de procesos (`03a`, `05a`, `06a`, `07a`–`07e`) |
| `REF-03` | *ISO/IEC/IEEE 16326:2009 — Systems and software engineering — Life cycle processes — Project management* | ISO / IEC / IEEE (2009) | Estructura normativa de este PMP (`08a-PMP`) |
| `REF-04` | *Una Introducción a CMMI* (basado en CMMI v1.1 *Staged Representation*) | Villagra & Axentia (2006) | Base de objetivos y prácticas (`GG 2`, `RSKM`, `PP`, `SAM`, `DAR`, `TS`, `VER`) |
| `REF-05` | *A Guide to the Business Analysis Body of Knowledge (BABOK v3)* | IIBA (2015) | Estructura de necesidades y requisitos (`02b`–`02e` e Issues) |
| `REF-06` | *ISO/IEC 25010:2011*, *ISO/IEC 25022:2016* e *ISO/IEC 25023:2016* (SQuaRE) | ISO / IEC (2011–2016) | Modelo y medidas de calidad de producto y calidad en uso (`E2-01a`, `E2-02a`, Issues `#165`–`#184`) |
| `REF-07` | Artefactos vivos del proyecto PetTracker (Wiki `01`–`08b` y `E2-01a`–`E2-05a`, Issues `[MOD/RF/RNF/RSG/ACT/CAR/MED-XX]`, Project y `docs/mapa-procesos.md`) | Equipo Grupo 11 (2026) | Repositorio `Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-11` |
 
**Desviaciones justificadas respecto a las normas referenciadas:** (1) la `16326:2009` remite a la numeración `12207:2008`, pero este PMP adopta la numeración vigente `12207:2017` (detallado en sección 4.1); (2) la consultora carece de activos organizacionales previos, por lo que las áreas de Nivel 3 de CMMI (`RSKM`, `TS`, `VER`, `DAR`) se institucionalizan a nivel de proyecto con `GG 2` en lugar de `GG 3`; (3) el análisis de riesgos es cualitativo y no incluye FMEA formal (sección 8.3).
 
---
 
## 3. Definiciones (*Definitions*)
 
| Término / Acrónimo | Definición en el contexto de PetTracker |
|---|---|
| **AFP / UFP / FPA** | *Adjusted / Unadjusted Function Points* y *Function Point Analysis* (IFPUG): técnica de medición de tamaño funcional usada en `06a`. |
| **COTS** | *Commercial-Off-The-Shelf*: collar GPS comercial adquirido a un tercero (`6.1.1`), sobre el cual el equipo desarrolla e integra firmware propio. |
| **CPI / SPI** | *Cost Performance Index* (`EV/AC`) y *Schedule Performance Index* (`EV/PV`): índices de valor ganado para controlar presupuesto y plazo (sección 6.4). |
| **EDT / WBS** | Estructura de Desglose del Trabajo (`1.1`–`1.7`, 36 paquetes en `04b`). |
| **FIFO** | *First-In, First-Out*: política de sobrescritura del *buffer* local de 180 registros *offline* del collar (`RNF-04`). |
| **GNSS / A-GPS** | *Global Navigation Satellite System* / *Assisted GPS*: posicionamiento satelital usado por el collar (`RI-01`, `RNF-07`). |
| **GQM** | *Goal-Question-Metric* (Basili): enfoque descendente usado para derivar medidas de producto/uso (`E2-01a`, `E2-02a`) y KPI de procesos críticos (`E2-03b`–`E2-03d`). |
| **KPI** | *Key Performance Indicator*: indicador clave de desempeño de un proceso crítico (no del producto), con meta y umbral de alerta (`E2-03b`–`E2-03d`). |
| **MTTR** | *Mean Time To Repair*: tiempo medio de recuperación ante fallo de la plataforma (`≤ 30 min`, `RNF-09`). |
| **OTA** | *Over-The-Air*: actualización remota del firmware del collar con partición de respaldo/*rollback* (`RNF-17`, `[RSG-09]`). |
| **PDCA** | *Plan-Do-Check-Act* (ciclo de Deming / CMMI `CAR`): mecanismo formal de análisis de causa raíz y estandarización de mejoras de proceso (`E2-04a`). |
| **PERT / CPM** | *Program Evaluation and Review Technique* y *Critical Path Method*: método de estimación de tres puntos (`O, M, P`) y ruta crítica (`06b`). |
| **PoC** | *Proof of Concept*: prueba técnica obligatoria sobre los 15 kits del Mes 2 antes de liberar la compra del lote inicial de 30 collares (`07c`). |
| **RBAC** | *Role-Based Access Control*: control de acceso por rol que separa dueños, soporte y administradores (`RNF-18`). |
| **RF / RNF / RI** | Requisitos Funcionales (`32`), No Funcionales (`17`) y de Interfaz (`9`) gestionados en Issues y `02e`. |
| **SUS** | *System Usability Scale*: cuestionario estandarizado de usabilidad (escala `0–100`; umbral `≥ 80`, `RNF-14`). |
 
---
## 4. Contexto del proyecto (*Project context*)
 
### 4.1 Modelo de procesos (*Process model*)
 
**Procesos que gobiernan el proyecto.** El proyecto se ejecuta con 21 de los 30 procesos de la ISO/IEC/IEEE 12207:2017. Para PetTracker, el equipo los agrupó en un mapa de procesos estratégicos, de apoyo y clave (misionales). El mapa responde a una pregunta concreta del dominio: qué procesos dirigen el proyecto y el acuerdo con el cliente y con el proveedor del collar, cuáles sostienen el trabajo y cuáles producen el firmware, la plataforma y la app que se entregan. Tres procesos clave (Definición del diseño 6.4.5, Implementación 6.4.7 y Verificación 6.4.9) se instancian dos veces, una por rama, por lo que el mapa tiene 24 bloques de caracterización. Las entradas, actividades, salidas y recursos de cada uno están en [03a-Mapa-Procesos-Caracterizacion](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-11/wiki/03a-Mapa-Procesos-Caracterizacion). Los procesos clave también están en `docs/mapa-procesos.md`, generado por el workflow `mapa-procesos-paralelo.yml`.
 
| Tipo en el mapa | Procesos (ISO/IEC/IEEE 12207:2017) | Para qué sirven en PetTracker |
| --- | --- | --- |
| Estratégicos (6) | Adquisición 6.1.1 · Suministro 6.1.2 · Planificación del proyecto 6.3.1 · Evaluación y control 6.3.2 · Gestión de decisiones 6.3.3 · Gestión de riesgos 6.3.4 | Comprar y aceptar el collar a un tercero, responder a la licitación, y planear y controlar dos ramas que dependen del mismo proveedor y convergen en la Integración |
| De apoyo (6) | Gestión de la infraestructura 6.2.2 · Gestión de la configuración 6.3.5 · Gestión de la información 6.3.6 · Medición 6.3.7 · Aseguramiento de la calidad 6.3.8 · Análisis del sistema 6.4.6 | Kits, nube y teléfonos de prueba; versiones compatibles de firmware y plataforma (OTA); documentación en GitHub; medir los umbrales de los RNF; compuertas de calidad; cálculos de batería, memoria y carga |
| Clave (9) | 6.4.2 → 6.4.3 → 6.4.4 → [6.4.5 → 6.4.7 → 6.4.9] ×2 ramas → 6.4.8 → 6.4.11 → 6.4.10 | Producen lo que se entrega: requisitos, arquitectura, firmware, plataforma y app, sistema integrado, validado y en producción |
 
**Procesos excluidos (*tailoring*).** Quedan fuera nueve procesos. Cinco son de habilitación organizacional: Gestión del modelo de ciclo de vida 6.2.1, Gestión de portafolio 6.2.3, Gestión de recursos humanos 6.2.4, Gestión de la calidad 6.2.5 y Gestión del conocimiento 6.2.6. Se excluyen porque la consultora responde a una sola licitación, con un equipo de cinco personas ya conformado. Los otros cuatro son técnicos. Análisis de negocio o misión (6.4.1) se excluye porque el problema de negocio ya viene en el modelo verbal y se refina dentro de 6.4.2. Operación (6.4.12), Mantenimiento (6.4.13) y Retiro (6.4.14) quedan fuera porque el contrato termina con la Transición. La calidad del proyecto, que en la organización correspondería a 6.2.5, se cubre con 6.3.7, 6.3.8, 6.4.9 y 6.4.11. La justificación de cada exclusión está en 03a, sección 2.
 
**Relación entre los procesos y flujo de productos de trabajo.** El orden de los procesos clave es el modelo concurrente en dos ramas definido en [04c-Modelo-Ciclo-Vida](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-11/wiki/04c-Modelo-Ciclo-Vida). La definición de necesidades y requisitos conduce a la arquitectura. Luego avanzan en paralelo las ramas Firmware y Plataforma/App, cada una con diseño, implementación y verificación. Las ramas verificadas convergen en la Integración, seguida de la Validación y la Transición. Los procesos estratégicos y de apoyo se conectan con ese flujo así:
 
- **Suministro (6.1.2)** abre y cierra el proyecto: produce la propuesta (este PMP) y el contrato al inicio, y el acta de entrega al final.
- **Adquisición (6.1.1)** corre en paralelo con el cierre de la Etapa 1 y alimenta dos puntos del flujo: los kits del collar, para la rama Firmware, y el lote aceptado, para la Integración (6.4.8). Por eso la ruta crítica pasa por el proveedor ([[06b-Presupuesto-Curva-S]] sección 4).
- **Planificación (6.3.1)** toma requisitos, procesos y riesgos y produce el alcance, la EDT, el cronograma y el presupuesto. **Evaluación y control (6.3.2)** compara el avance con ese plan en cada hito, con los datos que entrega **Medición (6.3.7)**.
- **Gestión de riesgos (6.3.4)** y **Gestión de decisiones (6.3.3)** reciben los problemas y alternativas de todas las etapas. Sus salidas (tratamientos y decisiones registradas) vuelven al plan mediante 6.3.2 (ver secciones 8.2 y 8.3).
- **Gestión de la configuración (6.3.5)** mantiene bajo control el contrato de interfaz que sale de la arquitectura. Ese contrato es lo que permite a las dos ramas avanzar sin bloquearse.
- **Aseguramiento de la calidad (6.3.8)**, con 6.3.7 y 6.3.5, opera las compuertas entre etapas y los retornos por defectos descritos en 04c.
- **Análisis del sistema (6.4.6)** entrega a la arquitectura y al diseño del firmware los cálculos de autonomía, memoria y carga. **Gestión de la infraestructura (6.2.2)** pone a disposición los entornos que necesitan las dos ramas y la Integración.
 
| Hito | Procesos que lo cierran | Producto de trabajo / línea base | Aprobación |
| --- | --- | --- | --- |
| M1 | 6.1.2, 6.3.1, 6.4.2, 6.4.3, 6.4.4, 6.2.2 | Línea base de requisitos, PMP, arquitectura y contrato de interfaz, entornos | Contrato firmado; arquitectura aprobada por el gerente y arquitecto, con revisión de los líderes de las dos ramas y de Calidad y Seguridad |
| M2 | 6.1.1 | Proveedor seleccionado, acuerdo de compra, lote aceptado | Acta de aceptación del dispositivo |
| M3 | 6.4.5, 6.4.7 y 6.4.9 (rama Firmware) | Firmware verificado y versionado | Compuerta de calidad (6.3.8) |
| M4 | 6.4.5, 6.4.7 y 6.4.9 (rama Plataforma/App) | Plataforma, app y web verificadas | Compuerta de calidad (6.3.8) |
| M5 | 6.4.8 | Sistema integrado, reporte de integración | Compuerta de calidad (6.3.8) |
| M6 | 6.4.11, 6.4.10, 6.1.2 | Reporte de validación, app publicada, sistema en producción | Aceptación del cliente y acta de entrega |
 
**Iniciación y terminación.** El proyecto se inicia con el Suministro (contrato firmado) y la activación del plan en la Planificación (6.3.1): asignación de responsables y recursos. Termina con la Transición (6.4.10) y la entrega formal dentro del Suministro.
 
**Normas y procedimientos que gobiernan los productos de trabajo.** ISO/IEC/IEEE 12207:2017 (procesos), BABOK v3 (requisitos), ISO/IEC/IEEE 16326:2009 (este PMP), CMMI (prácticas de los ejercicios de *tailoring*), y los formularios de issues y workflows del repositorio de la licitación.
 
![Mapa de procesos PetTracker — ISO/IEC/IEEE 12207:2017](imagenes/mapa-procesos-pettracker.jpeg)
 
**Adaptaciones de la norma.**
1. La ISO/IEC/IEEE 16326:2009 permite referenciar el proceso de gestión del modelo de ciclo de vida o especificar aquí las relaciones entre procesos. Como 6.2.1 quedó excluido, el PMP hace lo segundo.
2. La clasificación en estratégicos, de apoyo y clave es una convención del mapa de procesos, no de la 12207. La norma usa cuatro grupos: acuerdo, habilitación organizacional, gestión técnica y técnicos. Por eso Aseguramiento de la calidad (6.3.8), que en la norma es un proceso de gestión técnica, y Análisis del sistema (6.4.6), que es técnico, aparecen en el mapa como procesos de apoyo: no producen un entregable, sino que sostienen a los que sí lo hacen.
3. La 16326:2009 está escrita sobre la 12207:2008. El proyecto usa la numeración de la 12207:2017 en todo el PMP. Los procesos de gestión 6.3.1 a 6.3.7 conservan su número, y Aseguramiento de la calidad (6.3.8) es propio de la edición 2017.
 
**Brechas.**
- La terminación no incluye actividades de cierre: archivo del repositorio, lecciones aprendidas e informe final. Corresponden al plan de cierre (sección 6.7), que aún no está desarrollado.
- El mapa no tiene un proceso organizacional que mantenga el modelo de procesos (6.2.1 está excluido). Si el modelo cambia durante la ejecución, el cambio se trata como un cambio al PMP.
 
### 4.2 Plan de mejora de procesos (*Process improvement plan*)
 
La mejora de procesos se apoya en tres mecanismos que se definieron en la Entrega 2 y que se conectan entre sí:
 
- **Indicadores de los procesos críticos.** Los tres procesos críticos seleccionados por Pareto (sección 9.1) tienen KPI con fórmula, fuente, meta y umbral de alerta: Adquisición (`DPEP`, `TCPI`, `TCRP`) en [[E2-03b-KPI-Proceso-de-adquisición]], Implementación (`CCI`, `PAPC`, `CTI`) en [[E2-03c-KPI-Proceso-de-implementación]] y Verificación (`EDRP`, `CVET`, `TCRV`, `ECD`) en [[E2-03d-KPI-Proceso-de-verificación]]. Son 10 KPI en total y miden cómo trabaja el equipo, no cómo funciona el producto (eso lo mide la sección 8.7).
- **Ciclo PDCA formal.** Cuando un KPI cruza su umbral de alerta, se abre un ciclo Planificar–Hacer–Verificar–Actuar con diagrama de Ishikawa, cinco porqués, hipótesis de causa raíz y plan de acción con responsable y plazo. Lo que el ciclo estandariza se incorpora a la definición del proceso, a este PMP y a las plantillas del equipo. El primer ciclo se simuló sobre Adquisición, a partir de `TCPI = 93,3 %` en el lote de `[ACT-06]` (`#150`), y su resultado ya está incorporado en las secciones 5.1.3, 5.2.5, 6.5, 8.3 y 9.2 ([[E2-04a-Ciclo-PDCA]]).
- **Prácticas de mejora continua.** Cuatro prácticas corrigen desviaciones pequeñas antes de que se vuelvan un PDCA ([[E2-05a-Practicas-Mejora-Continua]]): P1, revisiones entre pares con listas de chequeo que crecen con cada defecto escapado; P2, integración continua con regresión automática en la Rama 2; P3, control semanal de la ruta crítica, del proveedor y de los cortes de KPI; y P4, auditorías `GP 2.9` por hito con auditores independientes, seguidas de una retrospectiva corta.
 
**Responsables y frecuencia.** `@Gmiercrack` revisa los KPI en la sesión semanal de los lunes (P3) y aprueba la apertura de un PDCA. El dueño de cada proceso crítico registra el valor de sus KPI en su página. `@manuelrestrepo23` coordina las listas de chequeo (P1) y las auditorías por hito (P4). Cada mejora queda registrada en la wiki o en GitHub Issues con autor y fecha (sección 8.4).
 
### 4.3 Plan de infraestructura (*Infrastructure plan*)
 
El proyecto requiere GitHub para gestionar el repositorio, la documentación y las actividades; kits de desarrollo y collares aceptados para Firmware e Integración; nube para desarrollo y pruebas; y teléfonos Android/iOS para comprobar compatibilidad. Se prevén 15 collares para desarrollo y pruebas en el mes 2, el lote inicial de 30 en el mes 3 y nube durante los seis meses ([03a-Mapa-Procesos-Caracterizacion](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-11/wiki/03a-Mapa-Procesos-Caracterizacion), [08a-PMP, 5.1.3](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-11/wiki/08a-PMP#513-plan-de-adquisici%C3%B3n-de-recursos-resource-acquisition-plan)).
 
**Brechas:** falta definir los modelos de teléfono y las versiones de sistema operativo de la matriz de compatibilidad. También deben confirmarse los proveedores y la configuración de los ambientes antes de las actividades que los requieran.
 
### 4.4 Métodos, herramientas y técnicas (*Methods, tools, and techniques*)
 
Los requisitos funcionales y no funcionales se gestionan como Issues. GitHub se emplea para mantener los artefactos y los cambios; React Native está propuesto para la aplicación móvil y el firmware utilizará el entorno del fabricante del collar. Para estimar el esfuerzo se emplearon FPA y Planning Poker; para las actividades se usa PERT y sus dependencias se administran en la vista Roadmap. Los resultados y métodos de planificación se resumen en [06a-Intro-Estimacion](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-11/wiki/06a-Intro-Estimacion) y [06b-Presupuesto-Curva-S](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-11/wiki/06b-Presupuesto-Curva-S).
 
**Brecha:** aún deben seleccionarse el framework de backend, los proveedores de mapas y notificaciones y las herramientas de pruebas automatizadas.
 
### 4.5 Plan de aceptación del producto (*Product acceptance plan*)
 
La aceptación se basa en los umbrales de calidad definidos para el producto y en las compuertas del ciclo de vida. Entre los criterios están la autonomía de 24 horas más 6 horas en modo de ahorro, el almacenamiento de 180 registros sin pérdida, la sincronización en un máximo de 60 segundos, la carga de la app en 3 segundos o menos, la respuesta del rastreo en 2 segundos o menos, el éxito de notificaciones de al menos 95 %, la precisión GPS de hasta 10 metros a cielo abierto y una puntuación SUS mínima de 80. También se deben verificar los requisitos de seguridad y privacidad definidos para el sistema. La Validación ocurre después de la Integración y antes de la Transición ([04b-Declaracion-Alcance](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-11/wiki/04b-Declaracion-Alcance), [04c-Modelo-Ciclo-Vida](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-11/wiki/04c-Modelo-Ciclo-Vida)).
 
**Actualización 2.0.** Los criterios anteriores quedaron definidos como medidas verificables:
 
- **Calidad de producto:** 15 medidas de la ISO/IEC 25023 (issues `[MED-01]` `#170` a `[MED-15]` `#184`, hijas de las características `[CAR-01]` `#165` a `[CAR-05]` `#169`), cada una con función de medición, fuente del dato, momento de recolección y umbral ([[E2-01a-Seleccion-Caracteristicas]]).
- **Calidad en uso:** efectividad, eficiencia, satisfacción (`SUS ≥ 80`) y cobertura del contexto, medidas con usuarios reales en `[ACT-17]` (`#161`) según la ISO/IEC 25022 ([[E2-02a-Calidad-En-Uso]]).
 
El procedimiento formal de aceptación y rechazo quedó acordado en [[08b-Contrato]], por lo que se cierra la brecha que la versión `1.1` dejó en esta sección.
 
### 4.6 Organización del proyecto (*Project organization*)
 
#### 4.6.1 Interfaces externas (*External interfaces*)
 
El equipo depende del proveedor del collar y su SDK, de la red móvil y la señal GPS/GNSS, de los servicios de nube, mapas y notificaciones, y de Google Play y App Store para la publicación. El cliente o comité evaluador revisa los entregables y su aceptación. Las interfaces externas del sistema están descritas en [02e-Requisitos-Interfaz](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-11/wiki/02e-Requisitos-Interfaz).
 
**Brecha:** varios proveedores externos aún no están seleccionados y sus acuerdos de servicio no se han formalizado.
 
#### 4.6.2 Interfaces internas (*Internal interfaces*)
 
Las ramas Firmware y Plataforma/App trabajan en paralelo a partir de la arquitectura y de las interfaces acordadas. Se coordinan mediante GitHub y convergen en Integración. Calidad y Seguridad participa en las revisiones y compuertas de ambas ramas ([04c-Modelo-Ciclo-Vida](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-11/wiki/04c-Modelo-Ciclo-Vida)).
 
#### 4.6.3 Autoridades y responsabilidades (*Authorities and responsibilities*)
 
| Área | Responsable |
| --- | --- |
| Gerencia y arquitectura | Gian Carlo Mier |
| Firmware / IoT | Juan Medina |
| Backend / plataforma | Samuel Abreu |
| App móvil y UX | Jeremy Paez |
| Calidad y seguridad | Manuel Restrepo |
 
La dedicación estimada por persona y la asignación de actividades se presentan en las secciones 5.1.2 y 5.2.3 de este PMP ([08a-PMP, 5](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-11/wiki/08a-PMP#5-planificaci%C3%B3n-del-proyecto-project-planning)).
 
---
 
## 5. Planificación del proyecto (*Project planning*)
 
### 5.1 Iniciación del proyecto (*Project initiation*)
 
#### 5.1.1 Plan de estimación (*Estimation plan*)
 
El esfuerzo se estimó con dos técnicas ([[06a-Intro-Estimacion]]). El FPA dio 273 UFP y 333 AFP (≈ 2.331 h), pero solo mide el software funcional. El Planning Poker dio 156 SP, es decir **2.340 horas-persona**, y se adoptó como línea base porque también cubre gestión, adquisición, pruebas y despliegue. Las duraciones de cada actividad se calcularon con PERT de tres puntos en días calendario, sumando a las horas las esperas externas (proveedor, beta, tiendas, cliente). Los factores de conversión son supuestos sin datos históricos: se recalibrarán con el avance real del primer hito de firmware.
 
#### 5.1.2 Plan de dotación de personal (*Staffing plan*)
 
Cinco integrantes, sin contrataciones. La dedicación promedio es de 18 h/semana por persona, con picos de hasta 40 h en los meses 2 y 3, cuando las dos ramas avanzan en paralelo.
 
| Rol | Integrante | Horas |
| --- | --- | ---: |
| Gerencia y arquitectura | Gian Carlo Mier | 480,0 |
| Firmware / IoT | Juan Medina | 452,5 |
| Backend / plataforma | Samuel Abreu | 542,5 |
| App móvil y UX | Jeremy Paez | 435,0 |
| Calidad y seguridad | Manuel Restrepo | 430,0 |
| **Total** | | **2.340** |
 
#### 5.1.3 Plan de adquisición de recursos (*Resource acquisition plan*)
 
Se compran 15 collares de desarrollo y pruebas en el mes 2, y el lote inicial de 30 se recibe y acepta en el mes 3. Cada entrega de collares se recibe con el protocolo que se estandarizó en el ciclo PDCA de la Entrega 2 ([[E2-04a-Ciclo-PDCA]]): el proveedor envía un reporte de prueba de hermeticidad por número de serie y el equipo hace la prueba de inmersión al 100 % de las unidades antes de firmar el acta. La nube de desarrollo y pruebas corre los 6 meses, los planes SIM desde el mes 2 y las cuentas de Google Play y App Store se abren en el mes 5. **Teléfonos de prueba.** Para verificar la compatibilidad (`RNF-15`), la infraestructura incluye una matriz de teléfonos **Android 10 (API 29) o superior** e **iOS 16.0 o superior** ([[03a-Mapa-Procesos-Caracterizacion]], procesos 6.2.2, 6.4.8 y 6.4.9), compuesta como mínimo por **4 dispositivos físicos** (≥ 3 Android de distintos fabricantes —incluyendo 1 de gama baja y 1 con gestión agresiva de batería por `[RSG-05]`— y ≥ 1 iOS, cubriendo distintos tamaños de pantalla). El presupuesto no les asigna costo, así que se asume que los aporta el equipo. **Brecha acotada:** el rango mínimo de sistemas operativos y el tamaño de la matriz ya están fijados; solo queda pendiente listar los modelos físicos exactos aportados por el equipo al iniciar ejecución.
 
#### 5.1.4 Plan de capacitación del personal (*Project staff training plan*)
 
El proyecto **no contempla un programa formal de capacitación corporativa** (en los ejercicios de *tailoring* `05a`, `06a`, `07c` y `07e` se descartaron `GP 2.5` y `SP 2.5` por contar los cinco integrantes con las competencias base requeridas y por no incluir entrenamiento a personal externo o del cliente).
 
Únicamente se prevé una **nivelación técnica práctica y acotada** dentro de `[ACT-07]` (Rama Firmware, liderada por `@Jmedinabe`, `GP 2.5` acotada en [[07d-Proceso-Implementacion]]): una vez recibidos los kits de desarrollo en `[ACT-05]`, se valida la documentación, el *toolchain* de compilación y el mecanismo OTA del SDK elegido para mitigar `[RSG-14]` y asegurar la correcta adaptación del firmware antes de iniciar `[ACT-08]`. Criterio de salida: compilar, flashear y ejecutar una actualización OTA de prueba con respaldo sobre el kit.
 
**Brecha:** no existe capacitación formal en habilidades gerenciales ni un plan de entrenamiento para operadores o personal del cliente (excluido junto con la operación post-entrega).
 
### 5.2 Planes de trabajo (*Project work plans*)
 
#### 5.2.1 Actividades de trabajo (*Work activities*)
 
Los 36 paquetes de la EDT ([[04b-Declaracion-Alcance]]) se agrupan en 20 actividades `[ACT-XX]`. Cada una tiene en su issue la descripción, las predecesoras, los riesgos que previene, el responsable y su análisis PERT/CPM.
 
#### 5.2.2 Asignación del cronograma (*Schedule allocation*)
 
| Hito | Actividades | Qué cierra |
| --- | --- | --- |
| M1 | `[ACT-01]`–`[ACT-03]` | Línea base, infraestructura y arquitectura |
| M2 | `[ACT-04]`–`[ACT-06]` | Proveedor, kits y lote de collares aceptado |
| M3 | `[ACT-07]`–`[ACT-10]` | Firmware verificado |
| M4 | `[ACT-11]`–`[ACT-15]` | Plataforma, app y web verificadas |
| M5 | `[ACT-16]` | Integración extremo a extremo |
| M6 | `[ACT-17]`–`[ACT-20]` | Validación en campo, publicación y acta de entrega |
 
**Ruta crítica:** `[ACT-01]` → `04` → `05` → `07` → `08` → `09` → `10` → `16` → `17` → `18` → `20`. La manda el collar: la actividad más larga es la implementación del firmware (`[ACT-08]`, 51,8 días). La rama de plataforma y app tiene 13,2 días de holgura, y entre el cierre esperado y el vencimiento quedan 14 días de margen. El detalle está en los issues y en [[06b-Presupuesto-Curva-S]] 4.
 
#### 5.2.3 Asignación de recursos (*Resource allocation*)
 
Cada actividad tiene un responsable (*Assignee*). Las horas de cada integrante salen de las actividades que lidera o apoya, y se concentran en los meses 2 y 3.
 
#### 5.2.4 Asignación del presupuesto (*Budget allocation*)
 
| Mes | Costo mensual | % acumulado |
| --- | ---: | ---: |
| 1 | $24.197.000 | 15,7 % |
| 2 | $42.329.000 | 43,1 % |
| 3 | $55.345.000 | 78,9 % |
| 4 | $19.801.000 | 91,7 % |
| 5 | $9.131.000 | 97,6 % |
| 6 | $3.624.000 | 100,0 % |
 
La contingencia se reparte entre los riesgos de exposición alta: proveedor (C1), energía y firmware (C2), integración (C6) y conectividad (C3). La reserva de gestión queda fuera de la curva S.
 
#### 5.2.5 Plan de adquisiciones (*Procurement plan*)
 
Las compras externas del proyecto son exclusivamente bienes comerciales COTS y servicios habilitantes (sin subcontratación de desarrollo de software), gobernados por el proceso de **Adquisición (`6.1.1`, [[07c-Proceso-Adquisicion]] y sección 9.2)**:
 
| Bien o servicio | Responsable | Tipo de acuerdo / mecanismo | Plazo límite y *lead time* | Presupuesto (COP) |
|---|---|---|---|---:|
| 15 collares GPS COTS (5 desarrollo + 10 pruebas) con SDK/OTA abierto (`RI-09`, `RNF-08`) | `@Jmedinabe` (apoyo `@elhalconsas`, aval `@Gmiercrack`) | Orden de compra directa a proveedor precalificado con PoC condicionante (`[ACT-04]`–`[ACT-05]`) | Mes 2 (`M = 21 días` de importación; ruta crítica) | $3.300.000 |
| Lote inicial de 30 collares GPS COTS | `@Jmedinabe` y `@manuelrestrepo23` | Liberación de segunda entrega condicionada a PoC + reporte de hermeticidad por número de serie e inmersión al 100 % en recepción ([[E2-04a-Ciclo-PDCA]]) + garantía de reposición `≤ 10 d hábiles` si defecto `> 2 %` (`[ACT-06]`) | Mes 3 (`M = 35 días`; `H = 41,5 d`, antes de `[ACT-16]`) | $6.600.000 |
| Infraestructura cloud (dev/*staging*/pruebas) y cuotas APIs de mapas/notificaciones | `@elhalconsas` | Suscripción mensual bajo demanda | Meses 1–6 (nube desde `[ACT-02]`; APIs Meses 3–5) | $2.270.000 |
| Planes SIM M2M para collares de prueba | `@Jmedinabe` | Plan prepago/mensual de datos IoT | Meses 2–6 (desde recepción de kits en `[ACT-05]`) | $900.000 |
| Cuentas de desarrollador Google Play y App Store (`RI-08`) | `@MasterJeremito54` | Registro directo en tiendas | Mes 5 (previo a `[ACT-18]`) | $500.000 |
 
**Brecha:** las plantillas estándar de orden de compra y los contratos definitivos con proveedores específicos se cerrarán al ejecutar `[ACT-04]`.
 
---
 
## 6. Evaluación y control del proyecto (*Project assessment and control*)
 
### 6.1 Plan de gestión de requisitos (*Requirements management plan*)
 
La ingeniería y gestión de requisitos se ejecuta siguiendo el *tailoring* de referencia basado en **ISO/IEC/IEEE 12207:2017 (`6.4.2` y `6.4.3`)**, **BABOK v3** y **CMMI Desarrollo de Requerimientos (`RD`, `SG 1` y `SG 2`)** bajo el objetivo genérico **GG 2** ([[02a-Tailoring-Normativo-Requisitos]]).
 
**Estructura y línea base de requisitos.** La línea base consolidada en el Paso 2 se organiza en dos planos trazables entre sí:
- **Requisitos de negocio, interesados e interfaz (Wiki):** 7 actores ([[02b-Actores]]), 11 necesidades de negocio `N-1`–`N-11` ([[02c-Necesidades-Negocio]]), 29 necesidades de interesados `NI-01`–`NI-29` ([[02d-Necesidades-Interesados]]) y **9 requisitos de interfaz externa `RI-01` a `RI-09`** ([[02e-Requisitos-Interfaz]]: GPS/GNSS, red móvil, mapas, notificaciones push, correo electrónico, navegador web, exportación GPX/KML, tiendas de aplicaciones y hardware/SDK/OTA del collar).
- **Requisitos de solución (GitHub Issues y vista *Registro de Requisitos*):** agrupados en **7 módulos (`MOD-00` a `MOD-06`, issues padre `tipo:modulo`)** con **32 requisitos funcionales (`RF-01` a `RF-32`, sub-issues `tipo:funcional`)** redactados como historias de usuario con criterios de aceptación verificables, y **17 requisitos no funcionales (`RNF-01` a `RNF-18`, sub-issues `tipo:no-funcional`; el antiguo `RNF-03` quedó integrado en `RNF-11`)** expresados con métrica y umbral medible.
 
**Trazabilidad bidireccional y control de cambios.** Cada requisito de solución enlaza hacia atrás con la necesidad de interesado (`NI-XX`) y de negocio (`N-X`) que lo origina, y hacia adelante con su paquete de la EDT (`1.1`–`1.7`), sus riesgos asociados (`[RSG-XX]`), sus actividades del cronograma (`[ACT-XX]`) y sus casos de verificación (`6.4.9`) y validación (`6.4.11`). Ningún requisito se elimina de la línea base: cualquier cambio posterior a la aprobación exige registrar una solicitud formal en GitHub, evaluar su impacto sobre arquitectura, ruta crítica y presupuesto, y contar con la aprobación del comité de control de cambios definido en la sección 8.4 (`6.3.5`).
 
**Responsables y recursos.** El levantamiento inicial fue repartido entre los cinco integrantes y revisado internamente por consistencia lógica; durante la ejecución, el gerente (`@Gmiercrack`) y el responsable de configuración (`@elhalconsas`) resguardan la integridad de la línea base en GitHub Issues y en la vista *Registro de Requisitos*.
 
**Brechas:**
- Por tratarse de un ejercicio de licitación sin interesados finales reales, se omitieron la validación formal con usuarios reales y la negociación externa de prioridades (`ISO 6.4.2.3 b.1, b.3, c, e` y `CMMI RD SG 3`), sustituyéndolas por revisión interna de consistencia y validación académica; deberán formalizarse al iniciar el contrato.
- Aunque el flujo de control de cambios está vinculado a `6.3.5`, aún no existe un formato estandarizado de análisis de impacto de cambios de requisitos ni un umbral formal de costo/plazo que distinga cambios menores aprobables por el gerente de cambios contractuales que exijan adenda con el cliente.
 
### 6.2 Plan de control de cambios de alcance (*Scope change control plan*)
 
La línea base de alcance está fijada en [[04b-Declaracion-Alcance]] (36 paquetes de la EDT `1.1`–`1.7`, 32 RF, 17 RNF y exclusiones explícitas como manufactura de hardware, módulo de comunidad v1.0 y operación 24/7).
 
- **Detección de desviaciones de alcance:** se controla revisando que cada *pull request*, actividad `[ACT-XX]` y entregable de hito (`M1`–`M6`) trace a un requisito de la línea base (`6.4.7.3 c) 2)`). Cualquier solicitud del cliente o propuesta interna que exceda la EDT o toque una exclusión se marca inmediatamente como cambio de alcance (`[RSG-17]`).
- **Acción ante cambios detectados o solicitados:** toda solicitud se registra como issue en GitHub y pasa por el **Comité de Control de Cambios** definido en la sección 8.4 (`@Gmiercrack`, líder de la rama afectada y `@manuelrestrepo23`), evaluando impacto en arquitectura, ruta crítica (`167,8 d`) y presupuesto. Ningún cambio se implementa sin aprobación formal; si altera alcance, plazo o costo comprometidos, exige adenda contractual según [[08b-Contrato]].
 
**Brecha:** no existe aún un formulario estandarizado de solicitud de cambio de alcance ni un calendario formal de auditorías periódicas de *scope creep* independiente de las revisiones de hito.
 
### 6.3 Plan de control del cronograma (*Schedule control plan*)
 
El avance se mide con el porcentaje de actividades cerradas en cada Milestone y con la vista *Roadmap*. El seguimiento se concentra en las 11 actividades con label `ruta-critica`. Si una se atrasa, se reasigna personal de la rama con holgura; si no alcanza, se usa el margen de 14 días y, como último recurso, se replanifica por control de cambios.
 
### 6.4 Plan de control del presupuesto (*Budget control plan*)
 
La curva S es el valor planificado (PV). Cada dos semanas, el líder de backend calcula:
 
* **Costo real (AC):** horas registradas de cada integrante por su tarifa, más compras y servicios pagados.
* **Valor ganado (EV):** suma del presupuesto de cada `[ACT-XX]` multiplicado por su avance, con la regla 0/50/100: 0 % si no ha empezado, 50 % si está en curso y 100 % solo cuando el issue se cierra con su criterio de cumplimiento. El presupuesto de cada actividad es su costo de talento humano (hoja `7_Horas_por_Mes` del libro de cálculo), más los collares en `[ACT-05]` ($3,3 M) y `[ACT-06]` ($6,6 M). La infraestructura se trata como esfuerzo de nivel (su EV es igual a su PV) y la contingencia solo cuenta cuando se usa.
* **Índices:** CPI = EV / AC (eficiencia de costo) y SPI = EV / PV (avance frente al plan).
 
| Valor de CPI o SPI | Acción |
| --- | --- |
| ≥ 0,95 | Seguimiento normal |
| Entre 0,90 y 0,95 | El responsable del área explica la causa en el issue y propone una corrección |
| < 0,90 | Revisión con el gerente; se evalúa usar la contingencia o replanificar por control de cambios |
 
La contingencia se libera solo cuando se cumple el disparador de un riesgo, y la reserva de gestión solo con aprobación del cliente.
 
### 6.5 Plan de aseguramiento de la calidad (*Quality assurance plan*)
 
El control y aseguramiento de la calidad de los procesos y productos de trabajo articula **Aseguramiento de la calidad (`6.3.8`, sección 8.6)**, **Medición (`6.3.7`, sección 8.7)**, **Verificación (`6.4.9`, sección 8.9)** y **Validación (`6.4.11`, sección 8.9)**:
 
- **Control de productos de trabajo:** revisiones entre pares con listas de chequeo antes de congelar versiones candidatas (`VER SG 2`), pruebas dinámicas independientes en las compuertas M3 y M4 contra los 14 RNF técnicos, integración extremo a extremo en M5 y validación en campo con usuarios reales (`SUS ≥ 80`, GPS `≤ 10 m`) en M6.
- **Control de procesos:** evaluación objetiva de adhesión (`GP 2.9`) antes de cerrar compuertas clave y seguimiento de no conformidades hasta su cierre en GitHub Issues.
- **Evaluación y control de proveedores:** el proveedor del collar comercial se evalúa mediante matriz multicriterio (`DAR`, `[ACT-04]`), Prueba de Concepto obligatoria sobre 15 kits (`[ACT-05]`), inspección del lote de 30 unidades con inmersión al 100 % y peso y fijación GPS por muestra, más el reporte de hermeticidad por número de serie del proveedor, con umbral de rechazo `> 2 %` (`[ACT-06]`, protocolo estandarizado en [[E2-04a-Ciclo-PDCA]]) y garantía contractual de reposición (`[RSG-16]`, sección 9.2).
 
**Actualización 2.0:** el plan de medición de producto y de uso (sección 8.7), los KPI de los procesos críticos y el ciclo formal de mejora continua (sección 4.2) ya están formalizados, con lo que se cierra la brecha que la versión `1.1` dejó en esta sección. **Brecha:** los valores reales de las medidas y de los KPI solo se obtendrán durante la ejecución del proyecto, en los momentos de recolección que fija cada medida (principalmente `[ACT-10]`, `[ACT-15]`, `[ACT-16]` y `[ACT-17]`).
 
### 6.6 Planes de gestión de subcontratistas (*Subcontractor management plans*)
 
**No aplica subcontratación de desarrollo.** Todo el software del proyecto (firmware embebido, backend, aplicación móvil React Native, visor web y panel administrativo) es desarrollado directamente por los cinco integrantes de la consultora. El único tercero externo crítico es el proveedor del hardware comercial COTS (45 collares GPS), cuya selección, acuerdo, seguimiento y aceptación se gestionan como adquisición de producto comercial en la **sección 5.2.5** y en el plan de **Adquisición (`6.1.1`, sección 9.2 y [[07c-Proceso-Adquisicion]])**, sin requerir sub-planes de gestión de subcontratistas bajo ISO/IEC/IEEE 16326.
 
### 6.7 Plan de cierre del proyecto (*Project closeout plan*)
 
El cierre del proyecto ocurre al finalizar el Mes 6 (**Milestone M6, `[ACT-20]`**), una vez entregada y aceptada la **versión 1.0 funcional en producción** (sin fase posterior de operación ni mantenimiento 24/7, excluidos en [[04b-Declaracion-Alcance]]).
 
- **Cierre contractual y aceptación (`6.1.2`):** verificación final de entregables frente a los criterios de aceptación (sección 4.5), suscripción del **Acta de Entrega y Cierre Contractual** con el cliente (`@Gmiercrack`) y liberación del equipo consultor al concluir las 26 semanas.
- **Cierre administrativo y de acuerdos:** cierre formal del expediente de compra con el proveedor de collares dejando vigente únicamente la garantía posventa (`07c` sección 4.6).
 
**Brechas:** tal como se advirtió en la sección 4.1, todavía no están detallados el procedimiento de archivo final del repositorio y disposición/eliminación de datos reales de ubicación recolectados durante la beta (`[RSG-20]`, sección 8.5), el protocolo de sesión *post-mortem* con el equipo ni la estructura del informe final de lecciones aprendidas y balance de objetivos logrados.
 
---
 
## 7. Entrega del producto (*Product delivery*)
 
La entrega de **PetTracker v1.0** ejecuta los procesos de **Transición (`6.4.10`)** y cierre de **Suministro (`6.1.2`)** durante el Mes 6 (`[ACT-18]`, `[ACT-19]` y `[ACT-20]`):
 
- **Enfoque de entrega y flujos de información:** una vez aprobada la Validación en campo (`[ACT-17]`), las entregas digitales y físicas se coordinan entre el líder de App móvil (`@MasterJeremito54`), el líder de Firmware (`@Jmedinabe`), el líder de Backend (`@elhalconsas`), el representante del cliente y los canales externos de distribución (**Google Play** y **App Store**, `RI-08`).
- **Entrega digital (software):** despliegue inicial del backend, base de datos y componentes web en la infraestructura productiva dispuesta por el cliente (`[ACT-19]`), junto con la publicación de la aplicación móvil v1.0 en Google Play y App Store (`[ACT-18]`, ruta crítica).
- **Empaquetado y entrega física:** flasheo verificado del firmware v1.0 sobre el **lote inicial de 30 collares comerciales aceptados** en M2 (`[ACT-19]`) y entrega física al cliente acompañados de su inventario serializado y certificados IP67.
- **Documentación para el cliente (`EDT 1.7.1`):** se entregan manuales de uso para dueños y administradores y documentación técnica de arquitectura, interfaces y despliegue inicial. **Quedan excluidos** manuales de operación continua 24/7, guías de mantenimiento evolutivo y capacitación presencial a usuarios finales (`04b` sección 4).
 
**Brechas:** faltan especificar las instrucciones de empaquetado/logística física para la entrega de los 30 collares y el formato oficial del acta de entrega y recepción (a formalizar en [[08b-Contrato]]).
 
---
 
## 8. Planes de procesos de apoyo (*Supporting process plans*)
 
La ISO/IEC/IEEE 16326:2009 pide, para cada proceso de apoyo, roles, responsabilidades, autoridad, calendario, presupuesto, recursos, factores de riesgo y productos de trabajo. También pide justificar explícitamente cualquier plan ausente. Esta sección se construye con la caracterización de los procesos de apoyo y estratégicos del mapa de procesos ([03a-Mapa-Procesos-Caracterizacion](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-11/wiki/03a-Mapa-Procesos-Caracterizacion)) y, en el caso de riesgos, con el ejercicio de *tailoring* y el Registro de Riesgos ([05a-Intro-Gestion-Riesgos](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-11/wiki/05a-Intro-Gestion-Riesgos)).
 
**Brecha común a esta sección:** salvo en la gestión de riesgos, que tiene reserva de contingencia, el esfuerzo de los procesos de apoyo está incluido en las 2.340 horas-persona de la línea base (sección 5.1.1), pero no se desglosa por proceso.
 
### 8.1 Supervisión del proyecto y ambiente de trabajo (*Project supervision and work environment*)
 
La supervisión diaria y el seguimiento operativo del equipo recaen en el gerente del proyecto (`@Gmiercrack`, proceso `6.3.2`), con autonomía técnica para cada líder de área dentro de los límites de su rol (sección 4.6.3) y de su presupuesto/alcance:
 
- **Dirección y coordinación:** asignación clara de actividades `[ACT-XX]`, requisitos y riesgos en GitHub Issues y Projects; reuniones semanales de seguimiento sobre la ruta crítica y revisiones quincenales de valor ganado (`CPI`/`SPI`, sección 6.4).
- **Ambiente de trabajo y flujo de información:** trabajo colaborativo centralizado en GitHub (Wiki, Issues, Pull Requests y vistas del Project) junto con los entornos de desarrollo, *staging* y pruebas (sección 4.3), asegurando visibilidad abierta del estado real para los cinco integrantes.
- **Metas y resolución de conflictos:** las metas del equipo e individuales se fijan mediante los criterios de cumplimiento de los 6 Milestones (`M1`–`M6`) y los umbrales de calidad; las diferencias técnicas entre ramas (p. ej. cambios al contrato de interfaz) se resuelven mediante revisión basada en evidencia y, si persisten, decide el gerente apoyado por Calidad y Seguridad (sección 8.2).
 
**Brecha:** no existe una política escrita de evaluación de desempeño individual ni un procedimiento formal de escalamiento interno de conflictos laborales (propio de organizaciones con área de recursos humanos, `6.2.4` excluido en `03a`).
 
### 8.2 Gestión de decisiones (*Decision management*)
 
El proceso 6.3.3 se incluyó en el mapa porque varias decisiones de PetTracker tienen alternativas con costos distintos y deben quedar registradas con su justificación. A partir de lo que ya está en el plan, las decisiones se agrupan en cuatro categorías:
 
| Categoría | Ejemplos en PetTracker | Insumo para decidir | Quién interviene |
| --- | --- | --- | --- |
| Técnicas de producto | Frecuencia de reporte del collar, esquema de cifrado y anonimización, servicios de mapas y notificaciones | Resultados de Análisis del sistema (6.4.6) | Propone el líder del área; decide el gerente |
| Compra (*make or buy*) | Proveedor del collar; librerías del proveedor o desarrollo propio | Prueba de concepto de `[RSG-01]`, criterios de 04b sección 2.2 | Líder de firmware + gerente |
| Respuesta a riesgos | Activar una contingencia; aceptar un riesgo fuera de umbral | Disparadores del Registro de Riesgos | Autoridad de aceptación (sección 8.3) |
| Paso de etapa | Aprobar la arquitectura; habilitar la Integración y la Transición | Compuertas de calidad (6.3.8) | Calidad y Seguridad verifica la compuerta; autoriza el gerente |
 
Cada decisión se registra en un issue o en la página de la wiki que corresponda, con las alternativas, el criterio y la justificación.
 
**Brechas:** no hay un formato de registro de decisiones ni criterios de éxito medibles por categoría, y no está definido cómo se hace seguimiento al resultado de una decisión.
 
### 8.3 Gestión de riesgos (*Risk management*)
 
**Enfoque y alcance.** La gestión de riesgos sigue el proceso 6.3.4 de la ISO/IEC/IEEE 12207:2017, apoyado en Evaluación y control (6.3.2), Gestión de la configuración (6.3.5) y Adquisición (6.1.1). Se complementa con el área de proceso Gestión del Riesgo (RSKM) de CMMI, aplicada a nivel de proyecto con el objetivo genérico GG 2, y con las prácticas PP SP 2.2 y PMC SP 1.3. El ejercicio de *tailoring*, liderado por Manuel Restrepo, está en [05a-Intro-Gestion-Riesgos](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-11/wiki/05a-Intro-Gestion-Riesgos). En la Entrega 1 se ejecutan la planificación, el perfil de riesgos, el análisis y la selección de tratamientos. La implementación del tratamiento y el monitoreo quedan definidos para la ejecución.
 
El proceso parte de un hecho del dominio: PetTracker depende de tres factores que el equipo no controla, que son el collar del proveedor y su SDK, la red móvil y la constelación GNSS. A eso se suman umbrales exigentes sobre un dispositivo de 45 g (24 h + 6 h de batería reportando cada 30 s, ≥ 95 % de notificaciones entregadas) y datos de ubicación que revelan la rutina y el domicilio del dueño.
 
**Identificación, análisis y priorización.** Los riesgos se identifican cruzando ocho categorías propias del dominio con cada etapa del ciclo de vida:
 
- C1 Proveedor y hardware del collar
- C2 Energía y firmware
- C3 Conectividad y posicionamiento
- C4 Plataforma, app y notificaciones
- C5 Seguridad y privacidad de la ubicación
- C6 Integración
- C7 Gestión del proyecto y equipo
- C8 Contractual y de alcance
 
Cada riesgo se califica de forma cualitativa sobre su situación inherente, con probabilidad e impacto en escala 1–3 y exposición = P × I. Un impacto alto equivale a más de dos semanas de retraso en la ruta crítica, al incumplimiento de un umbral comprometido, a un incidente de privacidad o al bloqueo de la v1.0.
 
| Exposición | Nivel | Tratamiento | Revisión |
| --- | --- | --- | --- |
| 1–2 | Baja | Puede aceptarse | En cada hito |
| 3–4 | Media | Plan de mitigación y dueño | Cada 2 semanas |
| 6–9 | Alta | Tratamiento obligatorio, contingencia con disparador; candidato a reserva | Semanal |
 
Entre riesgos de igual exposición se priorizan los que afectan la ruta crítica, es decir, los que llegan a la Integración. Las oportunidades usan las mismas escalas.
 
**Cobertura de los factores de riesgo que pide la norma.** La ISO/IEC/IEEE 16326:2009 enumera factores de riesgo que deben considerarse. El registro los cubre así:
 
| Factor (16326) | Categorías | Riesgos |
| --- | --- | --- |
| Relación adquirente–proveedor y riesgos contractuales | C1, C8 | `[RSG-01]`, `[RSG-07]`, `[RSG-12]`, `[RSG-16]`, `[RSG-17]` |
| Tecnológicos | C2, C3, C4, C5 | `[RSG-02]`–`[RSG-06]`, `[RSG-09]` |
| Tamaño y complejidad del producto | C6 | `[RSG-10]`, `[RSG-11]` |
| Entornos de desarrollo y destino | C3, C4 | `[RSG-03]`, `[RSG-05]`, `[RSG-08]` |
| Personal: adquisición, habilidades, retención | C7 | `[RSG-14]` (solo habilidades; ver brechas) |
| Cronograma y presupuesto | C1, C7 | `[RSG-01]`, `[RSG-14]`, `[RSG-15]` |
| Aceptación del producto por el adquirente | C4, C8 | `[RSG-08]`, `[RSG-12]`, `[RSG-13]` |
 
**Línea base de riesgos.** El registro tiene 20 issues `[RSG-XX]` con label `riesgo`, en la vista *Registro de Riesgos* del Project. Son 17 amenazas y 3 oportunidades. Por exposición, las amenazas se reparten en 12 altas, 4 medias y 1 baja. Por estrategia, 13 se mitigan, 2 se evitan, 1 se transfiere y 1 se acepta. La más expuesta es `[RSG-02]`, autonomía inferior a 24 h + 6 h, con exposición 9: el umbral de batería es el requisito más difícil de cumplir con un collar de 45 g que reporta cada 30 s. Cada issue tiene causa, efecto, dueño (*Assignee*), probabilidad, impacto, estrategia, plan de acción, disparador observable y trazabilidad a requisitos y paquetes de la EDT.
 
**Planificación de contingencias y reservas.** Cada riesgo de exposición alta tiene un disparador que activa su contingencia. Algunos ejemplos son una prueba de concepto del kit no superada (`[RSG-01]`), una autonomía proyectada inferior a 26 h (`[RSG-02]`) o una tasa de entrega de notificaciones inferior al 95 % en cualquier teléfono de la matriz (`[RSG-05]`). La reserva de contingencia, de $14.027.000, se dimensionó con lo que cuesta activar la contingencia de los riesgos altos que la necesitan ([06b-Presupuesto-Curva-S](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-11/wiki/06b-Presupuesto-Curva-S) sección 2.1):
 
| Categoría | Riesgos | Contingencia financiada | Mes | Costo (COP) |
| --- | --- | --- | --- | ---: |
| C1 | `[RSG-01]` | Proveedor alterno: recompra de 20 collares y envío urgente | 3 | $4.813.000 |
| C2 | `[RSG-02]`, `[RSG-14]` | 70 h para rediseñar los ciclos de reporte | 3–4 | $3.794.000 |
| C6 | `[RSG-10]`, `[RSG-11]` | 60 h para corregir protocolo, sincronización u OTA y repetir pruebas | 4 | $3.252.000 |
| C3 | `[RSG-03]`, `[RSG-04]` | 40 h de pruebas de campo y ajuste de geocercas | 5 | $2.168.000 |
| **Total** | | | | **$14.027.000** |
 
Los demás riesgos altos tienen contingencias que no requieren dinero adicional:
 
- `[RSG-05]`, `[RSG-06]` y `[RSG-13]`: rediseño dentro de las horas planificadas.
- `[RSG-07]`: cláusula de cifrado en el contrato.
- `[RSG-08]`: margen de 14 días antes de la entrega.
 
`[RSG-16]` se mitiga con controles preventivos (reporte de prueba de hermeticidad por número de serie en cada despacho e inmersión al 100 % de las unidades en recepción, estandarizados tras el ciclo PDCA de [[E2-04a-Ciclo-PDCA]]) y se transfiere al proveedor mediante la garantía de reposición del acuerdo de compra, y el sobrecosto aceptado de `[RSG-15]` se cubre con el saldo de la contingencia. La contingencia solo se libera cuando se cumple el disparador, con aprobación de la autoridad de aceptación. La reserva de gestión, de $7.020.000, cubre riesgos no identificados y solo se usa con aprobación del cliente (sección 6.4).
 
**Seguimiento y evaluación de cambios en los riesgos.** El dueño de cada riesgo revisa su disparador con la frecuencia de su nivel y deja un comentario de revisión en el issue. La efectividad del tratamiento se evalúa midiendo de nuevo el disparador y recalculando la exposición residual. Por ejemplo, superar la prueba de concepto del kit baja la probabilidad de `[RSG-01]`. Si un tratamiento cambia un requisito, el cronograma o una cláusula, pasa antes por control de cambios (6.3.5). Los riesgos de exposición 9 se escalan al cliente en un máximo de 2 días hábiles. Un riesgo que ya no puede ocurrir se cierra con un comentario que lo explique, y nunca se borra.
 
**Actividades, calendario y responsables.**
 
| Actividad | Cuándo | Responsable | Producto |
| --- | --- | --- | --- |
| Identificación y análisis inicial | Entrega 1 (hecho) | Equipo; tailoring liderado por Manuel Restrepo | Línea base de 20 riesgos |
| Revisión de riesgos altos / medios | Semanal / cada 2 semanas | Dueño del riesgo (*Assignee*) | Comentario de revisión en el issue |
| Búsqueda de riesgos nuevos y revisión de categorías | Al cerrar cada etapa (M1–M6) | Gestor de riesgos con los líderes de área | Issues `[RSG-XX]` nuevos o actualizados |
| Presentación del perfil de riesgos | Sustentación; cada revisión de hito con el cliente | Gestor de riesgos | Vista *Registro de Riesgos* |
| Activación de contingencia y uso de reserva | Cuando se cumple un disparador | Dueño del riesgo; aprueba la autoridad de aceptación | Comentario de activación; solicitud de cambio si aplica |
 
Los dueños de riesgo por categoría son los siguientes:
 
| Categorías | Dueño (rol) | Integrante |
| --- | --- | --- |
| C7, C8 | Gerencia | Gian Carlo Mier |
| C1, C2 | Firmware / IoT | Juan Medina |
| C3, C6 | Backend / plataforma | Samuel Abreu |
| C4 | App móvil y UX | Jeremy Paez |
| C5 | Calidad y seguridad | Manuel Restrepo |
 
Los roles del proceso quedan asignados así:
 
| Rol del proceso | Quién | Por qué |
| --- | --- | --- |
| Gestor de riesgos | Manuel Restrepo (calidad y seguridad) | Lideró el *tailoring* de 05a y solo es dueño de C5, por lo que puede cuestionar los riesgos de exposición alta de C1, C2, C3 y C6 sin ser juez de los propios |
| Autoridad de aceptación (dentro del equipo) | Gian Carlo Mier (gerente) | Aprueba los umbrales y el uso de la reserva de contingencia, que es parte de la línea base del presupuesto que él administra |
| Autoridad de aceptación (cliente) | Representante del cliente | Acepta riesgos de exposición 3 o más sin tratamiento (regla d.3 de 05a sección 3.4) y aprueba el uso de la reserva de gestión (sección 6.4) |
 
**Conflicto de interés.** Gian Carlo es dueño de `[RSG-14]`, cuya contingencia sale de la reserva (C2). Cuando la autoridad de aceptación es también dueña del riesgo, el uso de la reserva lo aprueba además el gestor de riesgos.
 
**Comunicación del riesgo.** Dentro del equipo, el riesgo se comunica en los issues y en la vista del Project. Con el cliente se comunica mediante el perfil de riesgos en cada hito y mediante cláusulas del contrato para los riesgos que dependen de él: `[RSG-07]` (cifrado), `[RSG-12]` (responsable del 99,9 % de disponibilidad) y `[RSG-17]` (control de cambios), según [08b-Contrato](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-11/wiki/08b-Contrato). Con el proveedor del collar, los tratamientos se trasladan a los criterios de compra y al acuerdo de compra de la Adquisición (6.1.1): prueba de concepto, garantía de reposición y certificado IP67.
 
**Adaptaciones razonadas.**
- El análisis es solo cualitativo, como permite la rúbrica.
- RSKM se aplica con GG 2 y no con GG 3, porque la consultora no tiene activos de proceso organizacionales.
- Las oportunidades se registran en el formulario de amenazas con una equivalencia de estrategias que es convención del equipo: Explotar → Evitar, Compartir → Transferir, Mejorar → Mitigar.
- La guía de la ISO/IEC/IEEE 16326:2009 para este proceso recomienda un análisis de modos de falla y efectos (FMEA). El equipo no lo hizo. Los modos de falla del collar (OTA fallida, pérdida del *buffer*, batería) se tratan como riesgos individuales del registro.
 
**Brechas.**
- No hay un riesgo de retención de personal (que un integrante deje el proyecto). Con cinco personas, una salida afectaría la ruta crítica. `[RSG-14]` lo mitiga en parte, porque asigna un responsable y un respaldo a cada paquete de firmware.
- No está definido con qué frecuencia ni por qué canal se informan los riesgos al proveedor del collar durante la ejecución.
- El esfuerzo de las revisiones de riesgo no aparece como actividad del cronograma.
 
### 8.4 Gestión de la configuración (*Configuration management*)
 
El proceso 6.3.5 se incluyó porque el firmware, la plataforma y la app deben mantenerse compatibles entre sí, y el firmware se actualiza a distancia (`RNF-17`).
 
- **Elementos de configuración:** código de las dos ramas, contrato de interfaz collar–plataforma, requisitos (issues), páginas de la wiki y este PMP.
- **Identificación y versiones:** ramas, etiquetas de versión y *releases* de Git y GitHub.
- **Control de cambios:** las solicitudes de cambio se registran como issues, y ninguna rama modifica el contrato de interfaz sin una solicitud aprobada (`[RSG-11]`).
- **Registro del estado:** historial de commits, de issues y de la wiki.
- **Evaluación:** se revisa la configuración antes de cada entrega, incluida la compatibilidad entre versiones de firmware y de plataforma.
 
- **Responsable del proceso:** Samuel Abreu (backend/plataforma). La plataforma es el lado que recibe los datos de todas las versiones de firmware y distribuye las OTA, así que es donde primero se nota una incompatibilidad.
- **Aprobación de cambios:** un comité de control de cambios formado por el gerente (Gian Carlo Mier), el líder de la rama afectada y Calidad y Seguridad (Manuel Restrepo). Los cambios al contrato de interfaz necesitan a los dos líderes de rama.
 
**Brechas:** no está definido el procedimiento para notificar a los interesados cuando se establece o cambia una línea base. Tampoco hay convención de nombres de versiones.
 
### 8.5 Gestión de la información (*Information management*)
 
El proceso 6.3.6 se incluyó porque toda la documentación del proyecto vive en GitHub y debe estar disponible para el equipo y el cliente.
 
- **Wiki:** documentación narrativa.
- **Issues:** registros vivos de requisitos, riesgos y actividades.
- **Project:** vistas *Registro de Requisitos*, *Registro de Riesgos* y *Roadmap*.
- **Actions:** documento del mapa de procesos.
 
El historial del repositorio y de la wiki conserva quién cambió qué y cuándo.
 
#### 8.5.1 Documentación (*Documentation*)
 
Los formularios de issues y las páginas de la wiki numeradas por paso funcionan como plantillas de los documentos. Antes de consolidar, cada artefacto pasa por revisión cruzada entre integrantes.
 
**Brecha:** no hay una lista formal de documentos con responsable, revisor y fecha de línea base.
 
#### 8.5.2 Comunicación y publicidad (*Communication and publicity*)
 
**Brecha:** este plan no lo alimentan los Pasos 3 ni 5, salvo la comunicación de riesgos de sección 8.3.
 
**Brecha general de sección 8.5:** no hay un plan de protección de la información. Es relevante porque, desde la beta (`[RSG-20]`), el proyecto maneja ubicaciones reales de usuarios. Tampoco está definido qué se archiva o elimina al cerrar el proyecto.
 
### 8.6 Aseguramiento de la calidad (*Quality assurance*)
 
El proceso 6.3.8 se incluyó para asegurar que los productos y los procesos cumplan lo acordado antes de entregarlos.
 
- **Evaluación de productos:** revisión cruzada entre integrantes y cumplimiento de los RNF.
- **Evaluación de procesos:** comprobar que se siga lo planeado.
- **Registro:** los resultados quedan como comentarios en issues y en la wiki, y las no conformidades se tratan hasta su cierre.
- **Compuertas de calidad:** 6.3.8, con Medición (6.3.7) y Gestión de la configuración (6.3.5), opera las compuertas entre etapas de 04c y decide los retornos por defectos dentro de cada rama, desde la Integración y desde la Validación.
- **Relación con los demás procesos:** se apoya en la Verificación y la Validación (sección 8.9), en la Gestión de la configuración (sección 8.4) y en la Medición (sección 8.7). La evaluación del proveedor se hace en la Adquisición (6.1.1).
- **Auditorías por hito:** al cierre de cada hito (`M1`–`M6`) y a la entrada de los paquetes `fw-rc1` y `platform-app-rc1` a Verificación, un integrante que no ejecutó las actividades auditadas revisa con lista de chequeo la adhesión al proceso (`GP 2.9`), y después el equipo hace una retrospectiva corta para comprometer una o dos mejoras ([[E2-05a-Practicas-Mejora-Continua]], práctica P4).
- **Responsable:** líder de calidad y seguridad (Manuel Restrepo).
 
**Brecha:** el calendario de auditorías quedó atado a los hitos (práctica P4), pero todavía faltan criterios escritos de entrada y salida para cada compuerta.
 
### 8.7 Medición (*Measurement*)
 
El proceso 6.3.7 se incluyó porque los RNF de PetTracker se aceptan con cifras. Desde la versión `2.0`, la medición se organiza en cinco niveles, y cada medida tiene función de medición, fuente del dato, momento de recolección y umbral:
 
| Nivel | Qué se mide | Norma o método | Dónde está definido |
|---|---|---|---|
| Producto | 15 medidas de 5 características: adecuación funcional, eficiencia de desempeño, fiabilidad, seguridad y mantenibilidad (11 provienen de RNF y 4 de necesidades implícitas) | ISO/IEC 25010 y 25023, objetivos GQM | Issues `[CAR-01]` `#165` a `[CAR-05]` `#169` y `[MED-01]` `#170` a `[MED-15]` `#184`, vista *Plan de Medición* del Project y [[E2-01a-Seleccion-Caracteristicas]] |
| Uso | Efectividad, eficiencia, satisfacción (`SUS ≥ 80`) y cobertura del contexto, con usuarios reales | ISO/IEC 25022 | [[E2-02a-Calidad-En-Uso]] |
| Procesos críticos | 10 KPI de Adquisición, Implementación y Verificación | GQM | [[E2-03b-KPI-Proceso-de-adquisición]], [[E2-03c-KPI-Proceso-de-implementación]] y [[E2-03d-KPI-Proceso-de-verificación]] |
| Proyecto | CPI y SPI (sección 6.4) y avance por Milestone (sección 6.3) | Valor ganado | Secciones 6.3 y 6.4 |
| Riesgo | Disparadores del Registro de Riesgos | RSKM | Sección 8.3 y vista *Registro de Riesgos* |
 
- **Recolección:** las medidas de producto se toman en los momentos que fija cada issue `[MED-XX]` (principalmente `[ACT-10]`, `[ACT-15]`, `[ACT-16]` y `[ACT-17]`); las de uso, en la beta de `[ACT-17]`; los KPI, al cierre de cada entrega, paquete o ronda de pruebas, y se revisan cada lunes (sección 4.2).
- **Validación de los datos:** cada valor lo registra quien ejecuta la medición y lo revisa un integrante distinto en el comentario del issue o en la página del KPI, con su fuente (bitácora, acta, *commit* o reporte de prueba).
- **Uso de los resultados:** una medida de producto que no cumple su umbral abre un defecto y un retorno controlado (sección 8.9); un KPI que cruza su umbral de alerta abre un ciclo PDCA (sección 4.2).
 
**Brecha:** no hay un tablero automático que consolide los valores; se registran a mano en los issues y en las páginas de KPI.
 
### 8.8 Revisiones y auditorías (*Reviews and audits*)
 
Las revisiones y auditorías del proyecto se estructuran en cuatro niveles trazables en GitHub:
 
- **Revisiones entre pares de desarrollo (`VER SG 2`):** revisiones técnicas cruzadas sobre *pull requests*, código crítico (gestión energética, OTA, RBAC, anonimización) y documentos de la wiki antes de congelar versiones candidatas (sección 8.9).
- **Auditorías de aseguramiento de calidad (`6.3.8` / `GP 2.9`):** evaluación objetiva con lista de chequeo por un par independiente antes de liberar los pagos de hardware en M2 (`07c`) y antes de cerrar las compuertas de verificación M3 y M4 (`07e`). Desde la versión `2.0` se extiende a todos los hitos `M1`–`M6` y a la entrada de los paquetes a Verificación, con los auditores independientes asignados en [[E2-05a-Practicas-Mejora-Continua]] (práctica P4).
- **Revisiones gerenciales de progreso (`6.3.2` / `GP 2.10`):** revisión semanal de riesgos altos y ruta crítica, revisión quincenal de `CPI`/`SPI` (sección 6.4) y aprobación de paso de etapa al cierre de cada hito `M1`–`M6`.
- **Revisiones conjuntas con el cliente y entidades externas:** presentación del perfil de riesgos y entregables en cada hito con el cliente/comité evaluador y aceptación final en `[ACT-20]`. Como **entidades externas con rol de aprobación o validación** intervienen: los revisores de **Google Play** y **App Store** (`[ACT-18]`, `[RSG-08]`) para aprobar la publicación de la app v1.0, y un **laboratorio tercero acreditado** cuyo certificado respalda el grado de protección **IP67** del collar comercial (`RNF-08`, `07c`).
 
**Brecha:** las auditorías ya tienen calendario por hito (sección 8.6), pero no existen formatos estandarizados de actas de revisión conjunta con el cliente.
 
### 8.9 Verificación y validación (*Verification and validation*)
 
**Verificación (`6.4.9` — proceso crítico del Paso 7).** Por su impacto directo en calidad, riesgos y ruta crítica, la verificación fue seleccionada mediante análisis de Pareto ([[07a-Aplicacion-Normativa]]) y caracterizada formalmente en [[07e-Proceso-Verificacion]] adaptando **ISO/IEC/IEEE 12207:2017 (`6.4.9.1`–`6.4.9.3`)** y **CMMI Verificación (`VER`, `SG 1`–`SG 3`)** institucionalizada bajo **GG 2**. Opera como compuerta obligatoria previa a la Integración (`[ACT-16]`) en **dos instancias paralelas**:
 
- **Estrategia de doble filtro:** primero se ejecutan **revisiones entre pares** (`VER SG 2`) con listas de chequeo cruzadas sobre código crítico (gestión energética, partición dual OTA, RBAC, enlaces revocables, anonimización y modularidad `RNF-16`) antes de congelar las versiones candidatas (`fw-rc1`, `platform-app-rc1`); luego se ejecutan **pruebas dinámicas independientes** (`VER SG 3`) combinando inspección, análisis (`6.4.6`), demostración y prueba cuantitativa (`6.4.9.3 a) 3)`).
- **Rama 1 — Firmware (`[ACT-10]`, cierre de M3, ruta crítica: `TE = 13,2 días`, `H = 0,0`, `7,9 %` de la ruta crítica):** verifica sobre los 10 collares de prueba aceptados en M2 la autonomía `≥ 24 h + 6 h` (`RNF-01`, `RNF-02`), retención *offline* de `180 registros` FIFO con `0 %` pérdida (`RNF-04`) mediante un **modo de prueba en el firmware que apaga el módem celular manteniendo activo el GPS** (`6.4.9.2 a)`), sincronización `≤ 60 s` (`RNF-05`) y actualización OTA con *rollback* seguro ante corte eléctrico (`RNF-17`, `[RSG-09]`). Si la autonomía cae por debajo del disparador `< 26 h` (`[RSG-02]`, exposición 9), se activa retorno controlado `6.4.9 → 6.4.7`, aprobación de reserva C2 (`$3.794.000 COP`) por `@Gmiercrack` y notificación al cliente en `≤ 2 días hábiles`.
- **Rama 2 — Plataforma, App y Web (`[ACT-15]`, cierre de M4, ruta subcrítica: `TE = 8,5 días`, `H = 13,2 días`):** verifica en el ambiente de pruebas (`EDT 1.1.6`) y en la matriz Android/iOS los criterios de los 32 RF, carga e historial `≤ 3 s` (`RNF-06`, `RNF-12`), respuesta/alertas `≤ 2 s` (`RNF-11`, `RNF-13`), entrega push `≥ 95 %` en cada teléfono de la matriz (`[RSG-05]`, corregible dentro de las horas planificadas sin reserva monetaria), seguridad `TLS 1.3`/`AES-256` (`RNF-10`), privacidad/anonimización (`RNF-18`, `[RSG-06]`), compatibilidad (`RNF-15`), modularidad (`RNF-16`), despliegues con `0 min` de caída (`RNF-17`) y simulacro de recuperación `MTTR ≤ 30 min` (`RNF-09`, `[RSG-12]`).
- **Independencia y auditoría cruzada (`GP 2.9`):** el desarrollo lo ejecutan los líderes de cada rama (`@Jmedinabe`, `@elhalconsas`, `@MasterJeremito54`), la verificación independiente la ejecuta Calidad y Seguridad (`@manuelrestrepo23`), y antes de cerrar M3 y M4 un par independiente al verificador y al autor audita la adhesión del expediente (`@MasterJeremito54` en Rama Firmware; `@Jmedinabe` en Rama Plataforma/App), habilitando a `@Gmiercrack` para congelar las líneas base `fw-verified` y `platform-app-verified` (`6.4.9.3 c) 5)`).
 
**Validación (`6.4.11`).** Se ejecuta una vez integrado el sistema completo en `[ACT-17]` (beta cerrada de 14 días en campo):
- pruebas de campo en ciudad verificando precisión GPS `≤ 10 m` a cielo abierto (`RNF-07`) y escenarios reales de cobertura;
- evaluación de usabilidad `SUS ≥ 80` (`RNF-14`) con usuarios de distintas edades;
- aceptación formal del cliente previa a la Transición (`6.4.10`).
 
**Brechas:** no están elegidas las herramientas específicas de pruebas automatizadas (sección 4.4), queda pendiente listar los modelos físicos exactos de la matriz de teléfonos (ya acotada en `RNF-15` a ≥ 4 equipos con Android 10+ e iOS 16+, sección 5.1.3) y aún no se ha formalizado el plan detallado de Validación (`6.4.11`) al mismo nivel normativo que el de Verificación (`07e`).
 
---
 
## 9. Planes adicionales (*Additional plans*)
 
En coherencia con la cláusula 9 de **ISO/IEC/IEEE 16326:2009**, esta sección consolida la aplicación normativa del **Paso 7** sobre los procesos críticos seleccionados mediante el principio de Pareto ([[07a-Aplicacion-Normativa]]) que no cuentan con un plan técnico autónomo en las secciones 4 a 8.
 
### 9.1 Selección de procesos críticos por principio de Pareto (Paso 7a)
 
Al cruzar los procesos del mapa (`03a`) frente a los requisitos no funcionales (`RNF-01`–`RNF-18`), los riesgos de exposición alta (`[RSG-01]`–`[RSG-20]`) y las 11 actividades de la ruta crítica (`167,83 días`), se seleccionaron **tres procesos críticos** que concentran el **60,9 % de la duración de la ruta crítica (`102,2 de 167,83 días`)**, el **61,4 % de la reserva de contingencia (`$8.607.000` de `$14.027.000 COP`)** y la totalidad de los umbrales técnicos de hardware, firmware y software:
 
| Proceso crítico | Peso en ruta crítica | Riesgos y contingencia principal | Referencia en el PMP / Wiki |
|---|---|---|---|
| **Adquisición (`6.1.1`)** | `30,4 días` (`18,1 %`: `[ACT-04]`, `[ACT-05]`) | `[RSG-01]` (exp. 6, `$4.813.000`), `[RSG-14]`, `[RSG-16]`, `[RSG-18]`, `[RSG-19]` | sección 9.2 · [[07c-Proceso-Adquisicion]] |
| **Implementación (`6.4.7`)** | `58,6 días` (`34,9 %`: `[ACT-08]`, `[ACT-09]`) + subcrítica (`H = 13,2 d`) | `[RSG-02]` (exp. 9, `$3.794.000`), `[RSG-03]`–`[RSG-06]`, `[RSG-08]`–`[RSG-10]` | sección 9.3 · [[07d-Proceso-Implementacion]] |
| **Verificación (`6.4.9`)** | `13,2 días` (`7,9 %`: `[ACT-10]`) + subcrítica (`H = 13,2 d`) | `[RSG-02]`, `[RSG-05]`, `[RSG-06]`, `[RSG-09]`, `[RSG-12]` | sección 8.9 · [[07e-Proceso-Verificacion]] |
 
### 9.2 Plan de adquisición de hardware COTS — Adquisición (`6.1.1`)
 
Caracterizado en [[07c-Proceso-Adquisicion]] mediante **ISO/IEC/IEEE 12207:2017 (`6.1.1.1`–`6.1.1.3`)**, **CMMI Administración de Acuerdos con Proveedores (`SAM`, `SG 1` y `SG 2`)** bajo **GG 2** y apoyo selectivo de **Análisis y Toma de Decisiones (`DAR`, `SG 1`)** para la selección objetiva de proveedores (excluyendo `ISM` por tratarse de compra COTS sin manufactura a medida).
 
- **Estrategia de compra escalonada (`M2`: `[ACT-04]`–`[ACT-06]`):** adquisición de **45 collares comerciales** por `$9.900.000 COP` (`$220.000 COP`/unidad) en dos entregas: **15 unidades en el Mes 2** (`[ACT-05]`, `$3.300.000 COP`: 5 kits de desarrollo con SDK y 10 para verificación/campo) y **30 unidades de lote inicial en el Mes 3** (`[ACT-06]`, `$6.600.000 COP`, holgura `41,5 días`).
- **Controles de selección y aceptación:** solicitud técnica con criterios excluyentes (`RNF-08`: `≤ 45 g` y certificado `IP67` de laboratorio tercero; `RI-09`: SDK y OTA abiertos con respaldo) y deseables ponderados (`[RSG-18]` acelerómetro, `[RSG-19]` A-GPS); precalificación obligatoria de **dos proveedores** (principal y alterno frente a `[RSG-01]`); **Prueba de Concepto (PoC)** obligatoria sobre los kits del Mes 2 como condición suspensiva para liberar el lote de 30 unidades; protocolo de recepción estandarizado tras el ciclo PDCA ([[E2-04a-Ciclo-PDCA]]): reporte de prueba de hermeticidad por número de serie en cada despacho, inmersión al 100 % de las unidades y peso y fijación GPS por muestra, con reposición por garantía si el defecto supera el `2 %` (`[RSG-16]`); y pago escalonado únicamente tras emitir **Acta de Aceptación**.
- **Gobierno y reservas:** liderado técnicamente por `@Jmedinabe` con apoyo de inspección de `@manuelrestrepo23`, auditoría objetiva independiente (`GP 2.9`) de `@MasterJeremito54` y control gerencial de `@Gmiercrack`, respaldado por la partida de contingencia C1 (`$4.813.000 COP`) para activar el proveedor alterno si falla la PoC o el retraso supera 5 días hábiles.
 
**Brechas:** los proveedores concretos, cotizaciones vinculantes y plazos exactos de nacionalización solo se cerrarán al ejecutar `[ACT-04]` tras adjudicar el contrato *(la cesión de la garantía posventa del lote al cliente ya quedó formalizada en [[08b-Contrato]], Cláusula 10.2)*.
 
### 9.3 Plan de implementación técnica en ramas concurrentes — Implementación (`6.4.7`)
 
Caracterizado en [[07d-Proceso-Implementacion]] mediante **ISO/IEC/IEEE 12207:2017 (`6.4.7.1`–`6.4.7.3`)** y **CMMI Solución Técnica (`TS`, `SG 3`: `SP 3.1` y `SP 3.2`)** institucionalizada bajo **GG 2** (omitiendo `SG 1` y `SG 2` porque el diseño corresponde a `6.4.5`).
 
- **Construcción concurrente desacoplada:** tras aprobar arquitectura e interfaces `RI-01`–`RI-09` en `[ACT-03]`, se ejecutan en paralelo **Rama 1 Firmware (`[ACT-08]`–`[ACT-09]`, `58,6 días` críticos, `@Jmedinabe`)** —reporte cada `30 s`, ahorro `< 15 %`, *buffer* FIFO de `180` registros, sync `≤ 60 s`, modo de prueba de corte celular para `6.4.9` y OTA con *rollback*— y **Rama 2 Plataforma, App y Web (`[ACT-12]`–`[ACT-14]`, `H = 13,2 días`, `@elhalconsas` y `@MasterJeremito54`)** —backend `TLS 1.3`/`AES-256`, sync idempotente, filtro anti-deriva GPS, alertas `≤ 2 s`, app React Native Android/iOS, exportación GPX/KML, visor temporal sin cuenta, soporte y panel anonimizado—.
- **Capacitación acotada (`GP 2.5`), control y empaquetado:** antes de `[ACT-08]` se ejecuta nivelación práctica sobre el SDK del collar (`[ACT-07]`) para mitigar `[RSG-14]`. Durante el desarrollo se aplican pruebas unitarias locales, trabajo en ramas Git con trazabilidad requisito–código (`6.4.7.3 c) 2)`), documentación de soporte para compilar y desplegar en pruebas (`TS SP 3.2`) y entrega de versiones candidatas reproducibles (`fw-rc`, `platform-app-rc`) auditadas por `@manuelrestrepo23` (`GP 2.9`) antes de ingresar a Verificación (`6.4.9`).
 
**Brechas:** las guías detalladas de estilo de código, cobertura mínima de pruebas unitarias y la selección definitiva del *framework* de backend y librerías de mapas/push (sección 4.4) quedan pendientes de formalizar al inicio de `[ACT-02]` y `[ACT-11]`.
 
---
 
## Anexos (*Annexes*)
 
De acuerdo con la cláusula 5.10 de ISO/IEC/IEEE 16326:2009, los siguientes artefactos de soporte forman parte integral de este PMP por referencia directa:
 
- **Anexo A — Libro de estimación, cronograma y presupuesto:** `Estimacion-Esfuerzos-PetTracker-PERT-CPM.xlsx` (conteo FPA, Planning Poker, reparto de SP por actividad, cálculos PERT/CPM, horas por mes y Curva S), adjunto en [[06a-Intro-Estimacion]].
- **Anexo B — Mapa de procesos clave (GitHub Actions):** `docs/mapa-procesos.md` en el repositorio principal (generado mediante `.github/workflows/mapa-procesos-paralelo.yml`).
- **Anexo C — Registros vivos en GitHub Issues y Project:** vistas *Registro de Requisitos* (`[MOD-00]`–`[MOD-06]`, 32 RF, 17 RNF), *Registro de Riesgos* (20 `[RSG-XX]`) y *Roadmap* (6 Milestones `M1`–`M6`, 20 `[ACT-XX]`).
- **Anexo D — Diagramas gráficos del proyecto:** Mapa de procesos ([[03a-Mapa-Procesos-Caracterizacion]]), Estructura de Desglose del Trabajo EDT/WBS ([[04b-Declaracion-Alcance]]), Modelo de ciclo de vida concurrente ([[04c-Modelo-Ciclo-Vida]]), red PERT/CPM y gráfico de Curva S ([[06b-Presupuesto-Curva-S]]).
- **Anexo E — Artefactos de la Entrega 2:** selección de características y medidas de producto ([[E2-01a-Seleccion-Caracteristicas]], issues `#165` a `#184` y vista *Plan de Medición*), calidad en uso ([[E2-02a-Calidad-En-Uso]]), KPI de procesos críticos ([[E2-03b-KPI-Proceso-de-adquisición]], [[E2-03c-KPI-Proceso-de-implementación]], [[E2-03d-KPI-Proceso-de-verificación]]), ciclo PDCA ([[E2-04a-Ciclo-PDCA]]) y prácticas de mejora continua ([[E2-05a-Practicas-Mejora-Continua]]).
 