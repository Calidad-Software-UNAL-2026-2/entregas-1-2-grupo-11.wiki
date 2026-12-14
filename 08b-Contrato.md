# Contrato de Desarrollo de Software e Integración de Firmware — PetTracker v1.0

> **Nota académica:** Este contrato sigue la estructura didáctica vista en clase (*Gestión de Proveedores y Acuerdos*, Calidad de Software — UNAL), adaptada al dominio IoT/móvil, a los riesgos (`[RSG-01]`–`[RSG-20]`) y a las líneas base del Plan de Gestión del Proyecto ([[08a-PMP]]). En una ejecución comercial real debe someterse a revisión jurídica formal.

---

## I. Identificación de las Partes y Preámbulo

En la ciudad de **Medellín, Antioquia (República de Colombia)**, a los **[día]** días del mes de **[mes]** de **2027**, celebran el presente **Contrato de Desarrollo de Software e Integración de Firmware (Modalidad Precio Fijo con Pagos por Hitos)**, de una parte:

- **EL CLIENTE:** **[Razón Social de la Entidad Licitante / Patrocinador]**, identificada con NIT **[Número de NIT]**, domiciliada en **[Dirección, Ciudad]**, representada legalmente por **[Nombre del Representante Legal]**, identificado con cédula de ciudadanía **[Número de CC]**, en adelante denominado **«el Cliente»**; y de otra parte,
- **EL PROVEEDOR:** **Consultora de Software — Grupo 11 (PetTracker)**, domiciliada en Medellín, Colombia, representada para efectos de este acuerdo por **Gian Carlo Mier (`@Gmiercrack`)** en calidad de Gerente de Proyecto, junto con el equipo consultor integrado por **Juan Medina (`@Jmedinabe`)**, **Samuel Abreu (`@elhalconsas`)**, **Jeremy Paez (`@MasterJeremito54`)** y **Manuel Restrepo (`@manuelrestrepo23`)**, en adelante denominado **«el Proveedor»**.

### Preámbulo

El Cliente abrió un proceso de licitación (RFP) con el fin de contar con una solución tecnológica accesible, confiable y segura para localizar y monitorear mascotas en tiempo real, pasando de una búsqueda reactiva ante extravíos a un modelo preventivo con alertas tempranas, continuidad ante pérdidas de cobertura y red de apoyo compartida. El Proveedor presentó una propuesta técnica y económica consolidada en el Plan de Gestión del Proyecto ([[08a-PMP]]), acreditando capacidad técnica y metodológica para ejecutar el alcance dentro del plazo de seis (6) meses. En consecuencia, las partes acuerdan regirse por las siguientes cláusulas:

---

## II. Qué se entrega (Objeto, Alcance y Cooperación)

### Cláusula 1 — Objeto del Contrato

El Proveedor se obliga a diseñar, desarrollar, integrar, verificar, validar en campo y desplegar inicialmente en producción el ecosistema de software e integración de firmware denominado **«PetTracker v1.0»**, de conformidad estricta con las especificaciones funcionales, no funcionales, de interfaz y criterios objetivos de aceptación definidos en el **Anexo 1** (línea base de `32 RF`, `17 RNF` y `9 RI`) y con la planificación establecida en [[08a-PMP]], documentos que forman parte integral de este contrato.

### Cláusula 2 — Alcance y Exclusiones Expresas

1. **Incluido en el alcance (`EDT 1.1`–`1.7`, [[04b-Declaracion-Alcance]]):**
   - **Adquisición de hardware COTS e integración de firmware (`6.1.1`, `6.4.7`):** selección y compra de 45 collares GPS comerciales (`15` para desarrollo, verificación y pruebas de campo; **`30` como lote inicial entregado al Cliente** con el firmware v1.0 cargado y certificado `IP67` de laboratorio tercero), desarrollo del firmware embebido (reporte cada `30 s`, Modo de Ahorro de Emergencia `< 15 %`, *buffer* local FIFO de `180` registros, sincronización por lotes y actualización remota OTA con *rollback*).
   - **Plataforma backend y componentes web:** servicios de ingestión IoT seguros, motor de geocercas y despacho de alertas, integraciones externas (`RI-01`–`RI-09`), visor web temporal de solo lectura sin cuenta y panel administrativo con analítica agregada y anonimizada.
   - **Aplicación móvil React Native v1.0 (Android e iOS):** gestión de cuentas, perfiles, vinculación QR, mapa en tiempo real, última ubicación válida, historial de 7 días con exportación GPX/KML, notificaciones críticas y canal integrado de soporte, publicada en Google Play y App Store.
   - **Verificación, integración y validación en campo:** reportes de verificación independiente por rama (`M3`, `M4`), reporte de integración extremo a extremo (`M5`), beta cerrada de 14 días (`M6`, `SUS ≥ 80` y precisión `≤ 10 m`) y documentación técnica/manuales de usuario (`EDT 1.7.1`).
2. **Expresamente excluido del alcance ([[04b-Declaracion-Alcance]] Sección 4):**
   - Diseño electrónico, prototipado, manufactura industrial u homologación RF de hardware propio.
   - Operación comercial continua 24/7, mesa de ayuda permanente, mantenimiento evolutivo y costos recurrentes posteriores a la firma del Acta de Entrega Final (servidores productivos, planes de datos SIM M2M, cuotas de APIs de mapas/push/correo y renovaciones de cuentas de tiendas).
   - Módulo de comunidad y educación para dueños (`NI-06`, `NI-24`, `NI-26`), postergado fuera de la versión 1.0.
   - Servicios veterinarios, monitoreo biométrico/de salud, pasarelas de pago no solicitadas y garantías de recuperación física de la mascota o de señal celular/satelital en interiores, túneles o sótanos.

> **Nota aclaratoria sobre el alcance del hardware COTS ([[07c-Proceso-Adquisicion]]):** El objeto de este contrato es estrictamente de **software e integración de firmware** y no abarca ingeniería, diseño, manufactura, certificación regulatoria ni abastecimiento comercial de hardware. La gestión y apoyo de compra de los 45 collares comerciales COTS (`15` unidades para desarrollo/verificación y `30` unidades del lote inicial/piloto) se circunscribe exclusivamente a disponer de los dispositivos físicos necesarios para desarrollar el firmware, ejecutar la integración extremo a extremo (`[ACT-16]`) y realizar la validación beta en campo (`[ACT-17]`), transfiriéndose al Cliente el lote piloto ya verificado al cierre sin que el Proveedor asuma rol de fabricante ni distribuidor comercial de hardware. Queda expresamente excluida del alcance cualquier compra masiva, importación o suministro comercial recurrente de collares para la operación futura del Cliente.

### Cláusula 3 — Cooperación entre las Partes y Trazabilidad

Ambas partes se comprometen a cooperar activamente para el cumplimiento del cronograma:
- **Obligaciones del Cliente:** designar un representante con autoridad de decisión y aceptación; proveer oportunamente los accesos a su infraestructura productiva y credenciales administrativas para el despliegue en el Mes 6 (`[ACT-19]`); emitir observaciones o aprobaciones dentro de los plazos pactados en la Cláusula 9; y aprobar oportunamente eventuales cambios o uso de la reserva de gestión.
- **Obligaciones del Proveedor:** ejecutar el proyecto bajo [[08a-PMP]], mantener trazabilidad bidireccional auditable entre requisitos (`RF`/`RNF`/`RI`), módulos y evidencias de prueba en el repositorio del proyecto, y reportar semanalmente el estado de los riesgos de exposición alta y de la ruta crítica.

---

## III. Tiempo y Dinero (Modalidad, Plazos y Pagos)

### Cláusula 4 — Tipo de Contrato y Asignación de Riesgo

De acuerdo con la clasificación del *Federal Acquisition Regulation (FAR)* vista en clase, este acuerdo se celebra bajo la modalidad de **Contrato de Precio Fijo (*Fixed-Price*)** sobre la línea base del presupuesto (**`$154.427.000 COP`**), dado que los requisitos de la versión 1.0 están especificados en el Anexo 1 y la línea base ya incorpora una **Reserva de Contingencia de `$14.027.000 COP`** (`≈ 10 %`) para cubrir los riesgos conocidos de exposición alta (`[RSG-01]`, `[RSG-02]`, `[RSG-03]`, `[RSG-04]`, `[RSG-10]`, `[RSG-11]`, `[RSG-14]`).

El Proveedor asume el riesgo de sobrecosto derivado de ineficiencias internas dentro del alcance pactado. Para riesgos **no identificados** o imprevistos externos ajenos al Proveedor, el Cliente mantiene una **Reserva de Gestión de hasta `$7.020.000 COP`** (`5 %` del costo base, techo presupuestal total **`$161.447.000 COP`**), fuera del precio fijo y utilizable únicamente mediante autorización previa y escrita del Cliente.

### Cláusula 5 — Plazo de Ejecución, Hitos y Prórrogas Justificadas

1. **Plazo total:** **seis (6) meses calendario (26 semanas / 182 días calendario)**, con fecha de inicio el **1 de febrero de 2027** y fecha máxima de entrega el **1 de agosto de 2027** (cierre técnico esperado el **18 de julio de 2027**, con 14 días calendario de margen en la ruta crítica).
2. **Cronograma de hitos (`Milestones M1`–`M6`, [[06a-Intro-Estimacion]] y [[06b-Presupuesto-Curva-S]]):**

| Hito | Ventana estimada | Actividades | Entregable principal | Criterio objetivo de cierre |
|---|---|---|---|---|
| **M1** | Mes 1 (Sem 1–4) | `[ACT-01]`–`[ACT-03]` | Línea base, arquitectura, contratos `RI-01`–`RI-09` e infraestructura dev/CI | Firma de acuerdos y arquitectura aprobada sin observaciones bloqueantes |
| **M2** | Meses 1–3 (Sem 2–13) | `[ACT-04]`–`[ACT-06]` | Proveedor seleccionado, PoC en 15 kits y lote inicial de 30 collares | PoC de SDK/OTA aprobada y Acta de Aceptación del lote de 30 collares (`RNF-08`, `≤ 2 %` defecto) |
| **M3** | Meses 2–4 (Sem 6–16) | `[ACT-07]`–`[ACT-10]` | Firmware embebido verificado y versionado (`fw-verified`) | Reporte de verificación independiente aprobando `RNF-01`, `RNF-02`, `RNF-04`, `RNF-05` y `RNF-17` |
| **M4** | Meses 1–4 (Sem 4–16) | `[ACT-11]`–`[ACT-15]` | Backend, app React Native, visor web y panel verificados (`platform-app-verified`) | Reporte de verificación aprobando 32 RF, rendimiento, push `≥ 95 %`, seguridad y `MTTR ≤ 30 min` |
| **M5** | Mes 4 (Sem 17–18) | `[ACT-16]` | Sistema completo integrado extremo a extremo | Reporte de integración (collar + red móvil + backend + app) sin defectos críticos bloqueantes |
| **M6** | Meses 5–6 (Sem 19–26) | `[ACT-17]`–`[ACT-20]` | Validación en campo, publicación v1.0, despliegue inicial, 30 collares cargados y manuales | Reporte beta (`SUS ≥ 80`, GPS `≤ 10 m`), app publicada y **Acta de Entrega Final** |

3. **Prórrogas sin penalización:** el plazo se extenderá día a día, sin lugar a penalización para el Proveedor, cuando se acredite documentalmente que un retraso obedece a: (a) tiempos de revisión o políticas sobrevenientes de **Google Play** o **App Store** (`[ACT-18]`, `[RSG-08]`) pese al envío oportuno por el Proveedor; (b) demoras del Cliente en aprobar hitos o entregar accesos de infraestructura; o (c) fuerza mayor debidamente probada (Cláusula 14).

### Cláusula 6 — Valor Total y Forma de Pago por Hitos

El valor fijo del contrato es de **CIENTO CINCUENTA Y CUATRO MILLONES CUATROCIENTOS VEINTISIETE MIL PESOS M/CTE (`$154.427.000 COP`)**, desglosado en Costo Base (`$140.400.000 COP`: talento humano `$126.830.000`, 45 collares `$9.900.000`, infraestructura/servicios de proyecto `$3.670.000`) más Reserva de Contingencia (`$14.027.000 COP`).

Para reducir el riesgo financiero de ambas partes, el pago se realiza en **seis (6) desembolsos ligados a la aceptación formal de cada hito** (coherentes con el avance de la Curva S en [[06b-Presupuesto-Curva-S]]):

| Hito | % del valor fijo | Valor a facturar (COP) | Condición de desembolso |
|---|---:|---:|---|
| **M1** | 15 % | $23.164.050 | Firma del contrato y aprobación de arquitectura/entornos (`[ACT-03]`) |
| **M2** | 20 % | $30.885.400 | Aprobación de PoC (15 kits) y Acta de Aceptación del lote inicial de 30 collares (`[ACT-06]`) |
| **M3** | 20 % | $30.885.400 | Aprobación del Reporte de Verificación de Rama Firmware (`[ACT-10]`) |
| **M4** | 20 % | $30.885.400 | Aprobación del Reporte de Verificación de Rama Plataforma/App (`[ACT-15]`) |
| **M5** | 10 % | $15.442.700 | Aprobación del Reporte de Integración Extremo a Extremo (`[ACT-16]`) |
| **M6** | 15 % | $23.164.050 | Firma del **Acta de Entrega Final** y cierre contractual (`[ACT-20]`) |
| **Total** | **100 %** | **$154.427.000** | *La Reserva de Gestión (`$7.020.000 COP`) solo se factura si el Cliente aprueba por escrito su uso.* |

Los pagos se efectuarán dentro de los **quince (15) días calendario** siguientes a la radicación de la factura acompañada del Acta de Aceptación del hito correspondiente.

---

## IV. Propiedad Intelectual, Confidencialidad y Protección de Datos

### Cláusula 7 — Propiedad Intelectual y Derechos de Autor

1. **Derechos patrimoniales:** una vez recibida a satisfacción la entrega final y pagado el 100 % del valor pactado, el Proveedor cede de forma exclusiva, irrevocable y sin limitación territorial al Cliente todos los **derechos patrimoniales** sobre el código fuente (firmware propio, backend, app móvil y módulos web) y la documentación desarrollada a la medida para **PetTracker v1.0**, facultándolo para usar, copiar, modificar, distribuir y explotar comercialmente el sistema.
2. **Derechos morales:** conforme al **Convenio de Berna (artículo 6bis)** y la Ley 23 de 1982 de Colombia, los **derechos morales** (reconocimiento de autoría e integridad de la obra) permanecen en cabeza de los integrantes del equipo autor y son inalienables e irrenunciables.
3. **Software de terceros y hardware COTS:** las bibliotecas de código abierto empleadas (incluido React Native y dependencias declaradas) y el SDK propietario del fabricante del collar comercial (`RI-09`) conservan sus respectivas licencias originales, las cuales se documentan íntegramente en la entrega técnica (`[ACT-19]`).

### Cláusula 8 — Confidencialidad, Seguridad de la Información y Datos Personales

1. **Confidencialidad:** el Proveedor se obliga a mantener estricta reserva sobre toda información técnica, comercial, operativa y de usuarios del Cliente a la que acceda durante la ejecución, y a no divulgarla a terceros sin autorización escrita durante la vigencia del contrato y por **dos (2) años calendario** posteriores a su terminación.
2. **Acuerdo expreso sobre cifrado y privacidad (`[RSG-07]`, `[RSG-06]`, `RNF-10`, `RNF-18`):** ambas partes reconocen que el cifrado de extremo a extremo (E2E) literal es técnicamente incompatible con el cálculo de geocercas en servidor, el visor web temporal sin cuenta y la analítica administrativa solicitados en la licitación. En consecuencia, acuerdan como estándar obligatorio de cumplimiento: **cifrado en tránsito `TLS 1.3`**, **cifrado en reposo `AES-256`**, **control de acceso por rol (`RBAC`)**, **enlaces temporales revocables sin datos personales** y **datos estrictamente agregados y anonimizados** en el panel administrativo.
3. **Protección de datos de ubicación en pruebas de campo (`[RSG-20]`, Ley 1581 de 2012):** para la beta cerrada de 14 días (`[ACT-17]`), el Proveedor recabará consentimiento informado expreso de todos los participantes (≥ 12 dueños) para el tratamiento temporal de ubicaciones reales y procederá a anonimizar o eliminar los datos de prueba al concluir el cierre contractual (`[ACT-20]`).

---

## V. Calidad, Aceptación, Garantía, Cambios y Penalizaciones

### Cláusula 9 — Criterios de Aceptación, Frontera del SLA y Procedimiento ante Rechazo

1. **Criterios objetivos de aceptación:** el producto será aceptado únicamente si satisface los requisitos del **Anexo 1** y sus umbrales verificables (`24 h` + `6 h` de batería, `180` registros FIFO con `0 %` pérdida, sync `≤ 60 s`, carga `≤ 3 s`, respuesta y despacho de alertas `≤ 2 s`, entrega de notificaciones `≥ 95 %`, precisión GPS `≤ 10 m` a cielo abierto, `SUS ≥ 80`, disponibilidad `99,9 %` y `MTTR ≤ 30 min`).
2. **Frontera del SLA (`[RSG-12]`):** los umbrales de disponibilidad (`99,9 %`) y recuperación (`MTTR ≤ 30 min`) se verifican mediante arquitectura y simulacro controlado en `[ACT-15]` y `[ACT-16]` y **no obligan al Proveedor a prestar operación 24/7 tras la entrega**. Se excluyen de responsabilidad del Proveedor las degradaciones originadas en cobertura de operadores celulares (GSM/LTE), constelación GNSS, servicios externos de mapas/push o disponibilidad de las tiendas de aplicaciones.
3. **Procedimiento formal de aceptación y rechazo ([[08a-PMP]] Sección 4.5):**
   - Al entregar cada hito, el Cliente dispondrá de **cinco (5) días hábiles** (`M1`–`M5`) y **diez (10) días hábiles** (`M6`) para revisar la evidencia y suscribir el **Acta de Aceptación** o emitir un **Acta de Observaciones** fundamentada exclusivamente en incumplimientos objetivos del Anexo 1.
   - Si existe rechazo fundado, el Proveedor dispondrá de un plazo de subsanación de **diez (10) días hábiles** sin costo adicional para corregir las no conformidades y someter nuevamente el entregable a verificación antes de que proceda penalización alguna.
   - Si el Cliente no se pronuncia dentro del plazo de revisión sin causa justificada por escrito, el entregable se entenderá aceptado para efectos de continuidad del cronograma y facturación del hito.

### Cláusula 10 — Garantía y Soporte Post-Entrega

1. **Garantía de software:** el Proveedor garantiza que el software entregado funcionará conforme a las especificaciones del Anexo 1, libre de defectos críticos o mayores atribuibles a su código, durante **noventa (90) días calendario** contados desde la firma del Acta de Entrega Final. Durante este periodo el Proveedor brindará soporte correctivo sin costo adicional para dichos defectos. Quedan excluidos de la garantía fallos derivados de modificaciones realizadas por terceros, caídas de infraestructura del Cliente, nuevas funcionalidades u operación continua 24/7.
2. **Garantía del lote inicial de 30 collares COTS (`[RSG-16]`, [[07c-Proceso-Adquisicion]]):** el Proveedor entrega los 30 collares previamente aceptados en `M2` con certificado `IP67` de laboratorio tercero y **transfiere íntegramente al Cliente la garantía comercial del fabricante/proveedor**, asistiendo en la entrega del expediente de garantía sin asumir responsabilidad de fabricante original de hardware.

### Cláusula 11 — Gestión de Cambios de Alcance y Escalamiento de Problemas

1. **Control formal de cambios (`[RSG-17]`, [[08a-PMP]] Sección 6.2 y Sección 8.4):** ninguna modificación al alcance, requisitos, arquitectura, cronograma o presupuesto será válida si se solicita de forma verbal o informal. Toda solicitud de cambio deberá registrarse por escrito (GitHub Issues), evaluarse por el Comité de Control de Cambios en máximo **cinco (5) días hábiles** (estimando impacto en ruta crítica, costo y riesgos) y formalizarse mediante **Otrosí / Adenda escrita** firmada por ambas partes antes de su ejecución.
2. **Escalamiento de problemas críticos (`[RSG-02]`):** cualquier riesgo de exposición máxima (nivel 9) o bloqueo que amenace los umbrales comprometidos o el plazo contractual será notificado por el Proveedor al Cliente en un máximo de **dos (2) días hábiles**, acompañado de su plan de contingencia y estado de la reserva correspondiente.

### Cláusula 12 — Penalizaciones por Retraso y Limitación de Responsabilidad

1. **Penalizaciones por mora:** si por causa **exclusivamente imputable al Proveedor** se incumple la fecha comprometida de un hito —una vez agotado el margen de 14 días calendario del cronograma y descontadas las prórrogas justificadas de la Cláusula 5.3—, se aplicará una penalización del **`0,5 %` sobre el valor del hito retrasado** por cada semana completa de atraso *(calculada sobre la fase retrasada y no sobre el total del contrato para preservar proporcionalidad)*.
2. **Límite máximo de penalizaciones:** el monto acumulado de penalizaciones por todo concepto en ningún caso superará el **`10 %` del valor fijo del contrato (`$15.442.700 COP`)**. Alcanzado este tope, el Cliente podrá optar por la terminación anticipada (Cláusula 13).
3. **Limitación de responsabilidad:** la responsabilidad total agregada del Proveedor bajo este contrato se limita al monto efectivamente pagado por el Cliente hasta la fecha del evento. En ningún caso el Proveedor responderá por lucro cesante, daños indirectos ni por la pérdida física, lesión o extravío de mascotas derivados de fallas de red móvil, señal GPS, agotamiento de batería por falta de carga del usuario o condiciones físicas externas.

---

## VI. Conflictos, Terminación, Disposiciones Generales y Firmas

### Cláusula 13 — Terminación Anticipada

El contrato podrá terminarse anticipadamente por: (a) mutuo acuerdo escrito; (b) incumplimiento grave de cualquiera de las partes que no sea subsanado dentro de los **quince (15) días hábiles** siguientes al requerimiento escrito de la parte cumplida; o (c) superación del tope máximo de penalizaciones (`10 %`). En todo escenario de terminación anticipada, las partes suscribirán un acta de liquidación en la cual **el Cliente pagará al Proveedor los hitos ya entregados, aceptados y los trabajos efectivamente ejecutados y verificables** hasta la fecha de terminación, recibiendo a cambio el código y artefactos correspondientes a lo pagado.

### Cláusula 14 — Fuerza Mayor y Caso Fortuito

Ninguna de las partes será responsable por incumplimientos o demoras ocasionados por eventos imprevisibles e irresistibles ajenos a su control (desastres naturales, bloqueos aduaneros generalizados que impidan la importación del lote de collares, fallas masivas de infraestructura cloud o telecomunicaciones globales). La parte afectada notificará por escrito en máximo **tres (3) días hábiles** y el plazo se suspenderá mientras persista el evento; si la suspensión supera **treinta (30) días calendario**, las partes podrán renegociar o terminar por mutuo acuerdo sin penalizaciones.

### Cláusula 15 — Resolución de Disputas

Toda controversia derivada de la interpretación, ejecución o liquidación de este contrato se resolverá de forma escalonada:
1. **Arreglo directo:** negociación entre los representantes designados de ambas partes durante **diez (10) días hábiles**.
2. **Mediación:** de no lograrse acuerdo, las partes acudirán a un proceso de **mediación / conciliación** ante un tercero neutral facilitador en el Centro de Conciliación de la Cámara de Comercio de Medellín (plazo máximo 20 días hábiles).
3. **Arbitraje:** si persiste la disputa, se someterá a decisión obligatoria mediante **arbitraje nacional en derecho** administrado por el Centro de Conciliación, Arbitraje y Amigable Composición de la Cámara de Comercio de Medellín, con árbitro único designado de común acuerdo.

### Cláusula 16 — Ley Aplicable y Disposiciones Generales

1. **Ley aplicable:** este contrato se rige por las leyes de la **República de Colombia** (Código de Comercio, Código Civil, Ley 23 de 1982 sobre derechos de autor y Ley 1581 de 2012 sobre protección de datos personales).
2. **Modificaciones por escrito:** ninguna adición, renuncia o modificación a este contrato surtirá efecto si no consta por escrito y está firmada por los representantes autorizados de ambas partes.
3. **Divisibilidad (*Severability*):** si alguna cláusula o disposición de este contrato fuere declarada nula o inaplicable por autoridad competente, las demás cláusulas conservarán plena validez y exigibilidad.
4. **Acuerdo íntegro:** este documento, junto con el Anexo 1 y [[08a-PMP]], constituye el acuerdo completo entre las partes y prevalece sobre comunicaciones previas.

---

## Firmas

En constancia de aceptación, las partes suscriben el presente contrato en dos ejemplares del mismo tenor en la ciudad de Medellín:

| Por el Cliente | Por el Proveedor (Grupo 11 — PetTracker) |
|---|---|
| **Nombre:** `[Nombre del Representante Legal]` | **Nombre:** Gian Carlo Mier (`@Gmiercrack`) |
| **Rol:** Representante Legal / Patrocinador | **Rol:** Gerente de Proyecto — Consultora Grupo 11 |
| **Firma:** `_______________________________` | **Firma:** `_______________________________` |
| **Fecha:** `____ / ____ / 2027` | **Fecha:** `____ / ____ / 2027` |

---

## Anexo 1 — Especificación de Requisitos y Criterios de Aceptación (Referencia Normativa)

Este Anexo consolida por referencia directa la línea base técnica que rige el cumplimiento del contrato:

1. **Modelo verbal y extensión aprobada:** [[01-Extension-Modelo-Verbal]] (continuidad del rastreo: batería/ahorro `< 15 %`, *buffer* *offline* 180 registros FIFO, sincronización automática e historial de 7 días con exportación GPX/KML).
2. **Actores, necesidades e interfaces externas:** [[02b-Actores]] (7 actores), [[02c-Necesidades-Negocio]] (`N-1`–`N-11`), [[02d-Necesidades-Interesados]] (`NI-01`–`NI-29`) y [[02e-Requisitos-Interfaz]] (`RI-01`–`RI-09`).
3. **Requisitos funcionales y no funcionales:** `32 RF` (`RF-01`–`RF-32`) y `17 RNF` (`RNF-01`–`RNF-18`, con `RNF-03` integrado en `RNF-11`) agrupados en 7 módulos (`MOD-00`–`MOD-06`) en la vista *Registro de Requisitos* del GitHub Project.
4. **Plan de Gestión del Proyecto y línea base financiera:** [[08a-PMP]], [[04b-Declaracion-Alcance]] y [[06b-Presupuesto-Curva-S]].
