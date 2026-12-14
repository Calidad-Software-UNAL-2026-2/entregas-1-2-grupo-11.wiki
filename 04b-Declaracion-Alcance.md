# Paso 4.1-4.2 — Declaración de Alcance, EDT y Entregables

## 1. Objetivos del proyecto

| Objetivo | Descripción |
| --- | --- |
| Objetivo general | Desarrollar y desplegar en producción el ecosistema de software **PetTracker** compuesto por firmware embebido (integrado sobre un collar GPS adquirido de un proveedor externo), plataforma backend, aplicación móvil Android/iOS y panel administrativo para que los dueños localicen y monitoreen a sus mascotas de forma continua y segura. |
| Objetivo específico 1 | Definir los criterios técnicos de adquisición del collar GPS comercial (`proceso Adquisición`) y desarrollar e integrar el firmware encargado del reporte periódico de ubicación, modo de ahorro de emergencia, almacenamiento *offline*, sincronización por lotes y actualización remota (OTA). |
| Objetivo específico 2 | Desarrollar una aplicación móvil intuitiva para Android e iOS donde los dueños puedan registrarse, gestionar la información de sus mascotas, vincular su dispositivo y monitorear el estado de conexión y batería del collar. |
| Objetivo específico 3 | Implementar la visualización en mapa de la ubicación en tiempo real, la última ubicación válida conocida, el historial de recorridos, la gestión de áreas seguras y las notificaciones instantáneas de salida/reingreso, batería crítica y pérdida prolongada de señal. |
| Objetivo específico 4 | Habilitar la compartición segura y temporal de la ubicación de la mascota con familiares o amigos mediante enlace de solo lectura (sin requerir registro) para ampliar la red de búsqueda. |
| Objetivo específico 5 | Proveer un panel administrativo y un canal de soporte técnico integrado en la aplicación para gestionar usuarios, atender consultas o reportes de incidentes y analizar datos de rastreo agregados y anonimizados. |
| Objetivo específico 6 | Validar y liberar en producción (incluyendo publicación en Google Play y App Store) una solución usable, segura, confiable, escalable y mantenible que cumpla los umbrales de calidad acordados dentro del plazo de seis meses. |
| Meta de impacto | Contribuir a la seguridad y bienestar de las mascotas y brindar tranquilidad a sus dueños reduciendo el tiempo de reacción ante extravíos. La recuperación física efectiva de una mascota depende también de factores externos (cobertura celular, visibilidad satelital y respuesta humana), por lo que no se garantiza como resultado del software. |

---

## 2. Restricciones del proyecto

### 2.1 Restricciones de gestión y tecnológicas

| Tipo | Restricción |
| --- | --- |
| Tiempo | La ejecución total del proyecto es de **seis (6) meses**, incluyendo análisis, adquisición de hardware de terceros, diseño, desarrollo de firmware y software, integración, validación y despliegue en producción. |
| Alcance netamente de software | El equipo consultor desarrolla exclusivamente componentes de software (firmware del collar, backend/plataforma, app móvil y panel administrativo). **No diseña ni fabrica hardware físico**; el collar GPS se adquiere a un proveedor externo. |
| Plataforma móvil | La aplicación debe operar en **Android 10 (API 29) o superior** e **iOS 16.0 o superior** (hasta la versión estable vigente al lanzamiento), utilizando **React Native**, y ser compatible con la matriz de dispositivos definida por el equipo (`RNF-15`). |
| Comunicaciones externas | La transmisión de datos del collar depende de la red móvil del operador y la obtención de coordenadas depende de la constelación satelital GPS/GNSS. La cobertura celular y la recepción satelital en interiores o cañones urbanos escapan al control del software. |
| Frontera de entrega y operación | El proyecto cubre el despliegue inicial en producción, la carga de firmware en el lote inicial de collares y la publicación de la primera versión en Google Play y App Store (con cuentas e infraestructura productiva dispuestas según acuerdo contractual con el cliente). La operación comercial continua 24/7 y los costos recurrentes post-entrega quedan fuera de este contrato. |

### 2.2 Criterios técnicos de adquisición del collar de terceros (Proceso `Adquisición 6.1.1`)

> Estas especificaciones corresponden al **hardware físico suministrado por un proveedor externo**; no implican diseño ni manufactura por parte del equipo, sino requisitos obligatorios de selección y aceptación de compra para hacer viable el firmware:

| Criterio | Especificación mínima de aceptación al proveedor |
| --- | --- |
| Peso y ergonomía | Dispositivo comercial apto para mascotas pequeñas, medianas y grandes, con peso máximo de **45 gramos**. |
| Resistencia ambiental | Certificación de resistencia al agua y polvo **IP67**. |
| Conectividad y posicionamiento | Módulo GPS/GNSS de bajo costo y módem de red móvil compatibles con las bandas locales, con SDK/entorno de programación abierto (`RI-09`) para cargar firmware propio y soportar actualizaciones remotas (OTA). |
| Capacidad de soporte energético y de memoria | Batería recargable y memoria flash interna suficientes para que el firmware alcance la autonomía de **24 h estándar + 6 h ahorro** y almacene al menos **180 registros** sin pérdida. |

### 2.3 Restricciones y umbrales de calidad del firmware y software (Responsabilidad directa del equipo)

| Dimensión | Restricción / Umbral verificable |
| --- | --- |
| Eficiencia energética del firmware | Gestión de ciclos de reporte que garantice **≥ 24 horas** en monitoreo estándar (cada 30 s) y **≥ 6 horas adicionales** en Modo de Ahorro de Emergencia (activado automáticamente al bajar del 15 %, reportando cada 5 min), sobre el collar aceptado. |
| Tolerancia a desconexión (*offline*) | Retención local en firmware de al menos **180 registros (3 horas)** a 1 posición/min (o 1 cada 5 min en modo ahorro) con **0 % de pérdida** dentro de capacidad (política FIFO si se excede), y sincronización automática con la plataforma en **≤ 60 segundos** tras recuperar señal móvil. |
| Rendimiento de aplicación y rastreo | Tiempo de carga de la app y renderizado del historial (hasta 7 días) **≤ 3 segundos** en conexión estándar; tiempo de respuesta de funciones de rastreo y despacho de alertas críticas de batería (20 % y 10 %) **≤ 2 segundos**. |
| Notificaciones | Tasa de éxito mínima del **95 %** en la entrega de notificaciones (geocercas, batería crítica, pérdida prolongada de señal GPS y carga completa) bajo las condiciones de prueba acordadas. |
| Precisión del historial | Meta del equipo de **≤ 10 metros** de precisión espacial para posiciones mostradas en el historial, verificada en espacios a cielo abierto. |
| Disponibilidad y recuperación | Disponibilidad objetivo de la plataforma del **99,9 %** y tiempo medio de recuperación (**MTTR**) **≤ 30 minutos** ante incidentes. |
| Usabilidad | Diseño claro y accesible para usuarios de distintas edades, con puntuación mínima de **80 en la escala SUS** (*System Usability Scale*). |
| Seguridad y privacidad | Protección de datos sensibles mediante **cifrado en tránsito (TLS 1.3)** entre collar, plataforma y aplicación, **cifrado en reposo (AES-256)** en base de datos, **control de acceso por rol** (solo el dueño accede al historial de sus mascotas; enlaces compartidos de solo lectura y temporales) y **datos agregados y anonimizados** en el panel administrativo. _Nota técnica:_ el cifrado de extremo a extremo (E2E estricto) mencionado en el modelo verbal es técnicamente incompatible con el cálculo de geocercas, el despacho de alertas en el servidor, el visor web compartido sin cuenta y la analítica agregada; esta adaptación arquitectónica se declarará y acordará formalmente con el cliente en el Contrato (Paso 8). |
| Escalabilidad y mantenibilidad | Arquitectura modular y desacoplada que permita incorporar futuras funcionalidades (como alertas de salud veterinaria o comunidad) y actualizaciones remotas de firmware sin rehacer el sistema. |

---

## 3. Qué entra en el alcance

### 3.1 Adquisición e integración del collar + desarrollo de firmware
- Definición de especificaciones técnicas de compra, selección de proveedor y pruebas de aceptación de los collares GPS físicos (`Adquisición`).
- Desarrollo, pruebas unitarias y carga de firmware en el collar (a través del SDK del proveedor, `RI-09`) para: reporte periódico (30 s), reporte de nivel de batería y estado de carga, activación automática del Modo de Ahorro de Emergencia (< 15 %, reporte cada 5 min), almacenamiento local *offline* (180 registros FIFO cuando haya GPS sin red celular), sincronización por lotes (≤ 60 s) y actualización remota (OTA).

### 3.2 Plataforma backend, aplicación móvil y panel administrativo
- Registro y autenticación de dueños (con verificación por correo), gestión de perfiles de mascotas y activación/vinculación del collar.
- Visualización en mapa de la ubicación en tiempo real, estado del collar (en línea / fuera de línea), última ubicación válida conocida con marca temporal e historial de recorridos de hasta 7 días con exportación a formatos estándar **GPX y KML**.
- Configuración y gestión de áreas seguras (geocercas) y motor de notificaciones para salida/reingreso de geocerca, batería crítica (20 % y 10 %), carga completa y pérdida prolongada de señal GPS.
- Compartición segura de la ubicación de la mascota con familiares o amigos mediante enlace temporal de solo lectura accesible desde navegador web, sin requerir cuenta ni instalación de la app.
- Panel administrativo web para gestión de cuentas de usuarios, consulta de métricas y datos de rastreo agregados/anonimizados y atención/escalamiento de reportes de incidentes.
- Canal de soporte técnico integrado en la aplicación móvil.
- Integración con servicios e interfaces externas necesarias (`RI-01` a `RI-09`: GPS/GNSS, red móvil, mapas, notificaciones push, correo electrónico, navegador web, formatos GPX/KML, tiendas de aplicaciones y hardware/SDK del collar).

### 3.3 Calidad, transición y gestión del proyecto
- Verificación independiente de las ramas de firmware y plataforma/app, integración extremo a extremo (collar + red móvil + plataforma + app) y validación en campo con usuarios y mascotas (incluyendo prueba SUS y pruebas de precisión a cielo abierto).
- Despliegue inicial de la plataforma en entorno de producción, carga del firmware en el lote inicial de collares aceptados, publicación de la primera versión en Google Play y App Store y entrega de documentación técnica y manuales de usuario.
- Gestión integral del proyecto y artefactos normativos de planificación (requisitos, mapa de procesos, alcance/EDT, riesgos, estimación, cronograma, presupuesto, aplicación normativa, PMP y contrato).

---

## 4. Qué NO entra en el alcance

- **Comunidad de usuarios y módulo educativo:** por decisión formal del equipo para esta primera versión, **no se incluye** ningún foro de sugerencias, red social interna, muro de publicaciones ni sección interactiva de consejos o intercambio de experiencias entre dueños dentro de la aplicación (las necesidades `NI-06`, `NI-24` y `NI-26` quedan postergadas para versiones futuras).
- **Diseño, prototipado o fabricación de hardware:** el proyecto es netamente de software e integración de firmware; **no incluye** diseño electrónico (PCB), diseño industrial/mecánico de carcasas, prototipado de hardware propio, fabricación masiva, comercialización ni certificación regulatoria/homologación de equipos de radiofrecuencia (el hardware se adquiere listo de un proveedor externo).
- **Operación comercial 24/7 y costos recurrentes post-entrega:** una vez completado el despliegue inicial y firmada el acta de entrega en producción, quedan fuera de este alcance la operación diaria de la plataforma, el soporte a usuarios finales, el mantenimiento evolutivo y el pago recurrente de servidores en la nube, planes de datos/SIM celulares, licencias de mapas/notificaciones o renovaciones de cuentas de desarrollador.
- **Garantía de localización continua o recuperación física:** el sistema no garantiza posicionamiento ininterrumpido en ausencia de cobertura celular o señal GPS (p. ej., sótanos o edificaciones densas), ni asume tareas de búsqueda física, rescate, transporte o coordinación con autoridades.
- **Servicios veterinarios o de salud:** no se incluyen historias clínicas, diagnósticos, monitoreo biométrico ni alertas de salud de mascotas (previsto solo como extensión futura mediante una arquitectura escalable).
- **Plataformas sustitutas e integraciones no solicitadas:** no se desarrollan aplicaciones de escritorio ni una aplicación web completa que sustituya a las apps móviles Android/iOS (salvo el visor de solo lectura para enlaces compartidos y el panel administrativo), ni integraciones con pasarelas de pago, redes sociales externas, tiendas de mascotas o sistemas de veterinarias.

---

## 5. EDT / WBS

La siguiente Estructura de Desglose del Trabajo (EDT/WBS) organiza el proyecto por entregables y paquetes de trabajo alineados con la declaración de alcance (secciones 3 y 4), el mapa de procesos del Paso 3 (`03a`) y el modelo de ciclo de vida concurrente (`04c`). Cada paquete servirá de base para los hitos (*Milestones*) y actividades (`[ACT-XX]`) del cronograma en el Paso 6.

> **Criterios de coherencia con el alcance (regla del 100 %):**
> - **Ramas técnicas concurrentes (`04c`):** los entregables **1.4** (adquisición de collar comercial `6.1.1` y firmware embebido) y **1.5** (plataforma backend, app móvil React Native y componentes web autorizados) representan las dos líneas de construcción paralelas que convergen en **1.6.4 Integración extremo a extremo**.
> - **Exclusiones respetadas (Sección 4):** no existen paquetes de trabajo para comunidad/educación (`NI-06`, `NI-24`, `NI-26`), diseño/prototipado/fabricación o homologación de hardware propio, operación comercial 24/7 ni costos recurrentes post-entrega, rescate físico ni garantía de cobertura continua, servicios veterinarios/salud, ni plataformas o integraciones no solicitadas (app de escritorio, app web sustituta, pasarelas de pago o redes sociales externas).

```mermaid
%%{init: {'flowchart': {'curve': 'basis', 'nodeSpacing': 16, 'rankSpacing': 28, 'padding': 10}}}%%
flowchart TD
    ROOT("1. Proyecto PetTracker<br/>Ecosistema de Software v1.0 · 6 meses")

    ROOT --- B1("1.1 Gestión, planificación<br/>y soporte")
    B1 --- B1_1("1.1.1 Mapa de procesos:<br/>estratégicos, apoyo y clave (03a)")
    B1_1 --- B1_2("1.1.2 Alcance, EDT y ciclo<br/>de vida concurrente (04b, 04c)")
    B1_2 --- B1_3("1.1.3 Gestión y Registro de<br/>Riesgos (05a, Issues)")
    B1_3 --- B1_4("1.1.4 Estimación FPA/Planning Poker,<br/>PERT y presupuesto curva S (06)")
    B1_4 --- B1_5("1.1.5 Aplicación normativa, procesos<br/>críticos, PMP ISO 16326 y contrato")
    B1_5 --- B1_6("1.1.6 Infraestructura dev/pruebas y<br/>gestión de configuración (6.2.2, 6.3.5)")

    ROOT --- B2("1.2 Ingeniería de<br/>requisitos")
    B2 --- B2_1("1.2.1 Extensión del modelo verbal:<br/>continuidad de rastreo (01)")
    B2_1 --- B2_2("1.2.2 Actores y necesidades<br/>sin comunidad v1.0 (02b–02d)")
    B2_2 --- B2_3("1.2.3 Requisitos funcionales por<br/>módulo y RNF verificables (Issues)")
    B2_3 --- B2_4("1.2.4 Requisitos de interfaz externa<br/>RI-01 a RI-09 (02e)")

    ROOT --- B3("1.3 Arquitectura y<br/>diseño")
    B3 --- B3_1("1.3.1 Arquitectura modular/escalable,<br/>análisis (6.4.6) y protocolo IoT")
    B3_1 --- B3_2("1.3.2 Seguridad y privacidad: TLS 1.3,<br/>cifrado en reposo, roles y anonimización")
    B3_2 --- B3_3("1.3.3 Diseño técnico del firmware<br/>embebido — Rama Firmware (6.4.5)")
    B3_3 --- B3_4("1.3.4 Diseño de backend, app React Native,<br/>visor web y panel admin (6.4.5)")

    ROOT --- B4("1.4 Collar (6.1.1) y<br/>Firmware · Rama 1")
    B4 --- B4_1("1.4.1 Criterios compra collar (≤45 g,<br/>IP67, GPS/GNSS, SDK) y proveedor")
    B4_1 --- B4_2("1.4.2 Recepción y aceptación de collares<br/>comerciales (prueba y lote inicial)")
    B4_2 --- B4_3("1.4.3 Firmware: reporte cada 30 s,<br/>nivel de batería y estado de carga")
    B4_3 --- B4_4("1.4.4 Firmware: ahorro bajo 15 % (5 min),<br/>modo offline 180 FIFO y sync ≤60 s")
    B4_4 --- B4_5("1.4.5 Firmware: actualización remota<br/>(OTA) y pruebas unitarias embebidas")

    ROOT --- B5("1.5 Plataforma, app<br/>y web · Rama 2")
    B5 --- B5_1("1.5.1 Backend: ingestión IoT, TLS 1.3/reposo,<br/>sync por lotes y motor de alertas")
    B5_1 --- B5_2("1.5.2 Integración servicios externos<br/>(GPS/GNSS, red móvil, mapas, push, correo)")
    B5_2 --- B5_3("1.5.3 App React Native (Android/iOS):<br/>registro/correo, mascotas, collar y batería")
    B5_3 --- B5_4("1.5.4 App: mapa real, última ubicación,<br/>geocercas, historial 7 días y GPX/KML")
    B5_4 --- B5_5("1.5.5 Visor web temporal de solo lectura<br/>para familiares/amigos (sin cuenta)")
    B5_5 --- B5_6("1.5.6 Panel administrativo web: usuarios,<br/>analítica anonimizada e incidentes")
    B5_6 --- B5_7("1.5.7 Canal de soporte técnico integrado<br/>en la app móvil y escalamiento")

    ROOT --- B6("1.6 Verificación,<br/>integración y validación")
    B6 --- B6_1("1.6.1 Verificación firmware: 24 h + 6 h,<br/>180 reg. 0 % pérdida, sync ≤60 s y OTA")
    B6_1 --- B6_2("1.6.2 Verificación app/backend: carga ≤3 s,<br/>resp. ≤2 s, notif. ≥95 % y Android/iOS")
    B6_2 --- B6_3("1.6.3 Verificación seguridad (TLS/reposo),<br/>disp. 99,9 %, MTTR ≤30 min y defectos")
    B6_3 --- B6_4("1.6.4 Integración extremo a extremo:<br/>collar + firmware + red móvil + nube + app")
    B6_4 --- B6_5("1.6.5 Validación en campo: precisión ≤10 m<br/>a cielo abierto, SUS ≥80 y aceptación")

    ROOT --- B7("1.7 Transición v1.0<br/>y cierre (sin op. 24/7)")
    B7 --- B7_1("1.7.1 Documentación técnica del<br/>sistema y manuales de usuario")
    B7_1 --- B7_2("1.7.2 Despliegue inicial en producción<br/>(infraestructura del cliente)")
    B7_2 --- B7_3("1.7.3 Publicación primera versión (v1.0)<br/>en Google Play y App Store")
    B7_3 --- B7_4("1.7.4 Carga de firmware en lote inicial<br/>de collares aceptados y acta de entrega")
    B7_4 --- B7_5("1.7.5 Revisión final y cierre contractual<br/>(sin operación comercial 24/7)")

    classDef rootStyle fill:#DC3B33,stroke:#991B1B,stroke-width:2px,color:#FFFFFF,font-weight:bold
    classDef l1Blue fill:#2563EB,stroke:#1D4ED8,stroke-width:2px,color:#FFFFFF,font-weight:bold
    classDef l2Blue fill:#EFF6FF,stroke:#93C5FD,stroke-width:1.5px,color:#1E3A8A
    classDef l1Teal fill:#0D9488,stroke:#0F766E,stroke-width:2px,color:#FFFFFF,font-weight:bold
    classDef l2Teal fill:#F0FDFA,stroke:#5EEAD4,stroke-width:1.5px,color:#115E59
    classDef l1Violet fill:#7C3AED,stroke:#6D28D9,stroke-width:2px,color:#FFFFFF,font-weight:bold
    classDef l2Violet fill:#F5F3FF,stroke:#C4B5FD,stroke-width:1.5px,color:#5B21B6
    classDef l1Orange fill:#EA580C,stroke:#C2410C,stroke-width:2px,color:#FFFFFF,font-weight:bold
    classDef l2Orange fill:#FFF7ED,stroke:#FDBA74,stroke-width:1.5px,color:#9A3412
    classDef l1Emerald fill:#059669,stroke:#047857,stroke-width:2px,color:#FFFFFF,font-weight:bold
    classDef l2Emerald fill:#ECFDF5,stroke:#6EE7B7,stroke-width:1.5px,color:#065F46
    classDef l1Rose fill:#E11D48,stroke:#BE123C,stroke-width:2px,color:#FFFFFF,font-weight:bold
    classDef l2Rose fill:#FFF1F2,stroke:#FDA4AF,stroke-width:1.5px,color:#9F1239
    classDef l1Sky fill:#0284C7,stroke:#0369A1,stroke-width:2px,color:#FFFFFF,font-weight:bold
    classDef l2Sky fill:#F0F9FF,stroke:#7DD3FC,stroke-width:1.5px,color:#075985

    class ROOT rootStyle
    class B1 l1Blue
    class B1_1,B1_2,B1_3,B1_4,B1_5,B1_6 l2Blue
    class B2 l1Teal
    class B2_1,B2_2,B2_3,B2_4 l2Teal
    class B3 l1Violet
    class B3_1,B3_2,B3_3,B3_4 l2Violet
    class B4 l1Orange
    class B4_1,B4_2,B4_3,B4_4,B4_5 l2Orange
    class B5 l1Emerald
    class B5_1,B5_2,B5_3,B5_4,B5_5,B5_6,B5_7 l2Emerald
    class B6 l1Rose
    class B6_1,B6_2,B6_3,B6_4,B6_5 l2Rose
    class B7 l1Sky
    class B7_1,B7_2,B7_3,B7_4,B7_5 l2Sky

    linkStyle 0,7,12,17,23,31,37 stroke:#94A3B8,stroke-width:2px
    linkStyle 1,2,3,4,5,6 stroke:#60A5FA,stroke-width:2px
    linkStyle 8,9,10,11 stroke:#2DD4BF,stroke-width:2px
    linkStyle 13,14,15,16 stroke:#A78BFA,stroke-width:2px
    linkStyle 18,19,20,21,22 stroke:#FB923C,stroke-width:2px
    linkStyle 24,25,26,27,28,29,30 stroke:#34D399,stroke-width:2px
    linkStyle 32,33,34,35,36 stroke:#FB7185,stroke-width:2px
    linkStyle 38,39,40,41,42 stroke:#38BDF8,stroke-width:2px
```

---

## 6. Índice de entregables del proyecto

A continuación se enumeran todos los artefactos que componen este proyecto, dónde viven y qué contienen, a modo de índice rápido de todo el repositorio.

| Artefacto | Ubicación | Contenido, según la rúbrica |
| --- | --- | --- |
| Extensión del modelo verbal | Wiki: `01-Extension-Modelo-Verbal` | Funcionalidad adicional no contemplada explícitamente en el enunciado, junto con el requisito de calidad asociado, señaladas como decisión del equipo. |
| Tailoring de requisitos (referencia) | Wiki: `02a-Tailoring-Normativo-Requisitos` | Ejemplo resuelto de _tailoring_ de ISO/IEC/IEEE 12207 y CMMI, articulado con BABOK v3, para el proceso de requisitos. Material de referencia, no es un entregable evaluable por sí mismo. |
| Actores | Wiki: `02b-Actores` | Actores y roles mencionados o inferibles del modelo verbal y de su extensión. |
| Necesidades del negocio | Wiki: `02c-Necesidades-Negocio` | El porqué de alto nivel del proyecto: qué problema de negocio resuelve. |
| Necesidades de los interesados | Wiki: `02d-Necesidades-Interesados` | Necesidades derivadas de los actores y de las necesidades de negocio: qué requiere cada actor para que la necesidad de negocio se satisfaga. |
| Requisitos de interfaz | Wiki: `02e-Requisitos-Interfaz` | Interacciones con otros sistemas o servicios mencionados o inferidos (APIs, notificaciones, mapas, tiendas, SDK del collar, etc.). |
| Requisitos funcionales/no funcionales | Issues: módulos (`tipo:modulo`, issues padre) y requisitos (`tipo:funcional` / `tipo:no-funcional`, sub-issues) + Project, vista **Registro de Requisitos** | Requisitos de solución: funcionales, agrupados por módulo del sistema, y no funcionales. |
| Mapa de procesos (completo) | Wiki: `03a-Mapa-Procesos-Caracterizacion` | Selección justificada de los procesos del ciclo de vida (estratégicos, de apoyo y clave), con su desglose de Entradas, Actividades, Salidas y Recursos, y el diagrama del mapa de procesos resultante. |
| Mapa de procesos (clave, generado) | `docs/mapa-procesos.md` | Representación interactiva, generada por el workflow de GitHub Actions, de las Entradas, Actividades, Salidas y Recursos de los procesos clave seleccionados. |
| Tailoring de planificación (referencia) | Wiki: `04a-Tailoring-Normativo-Planificacion-Proyecto` | Ejemplo resuelto de _tailoring_ de ISO/IEC/IEEE 12207 y CMMI para el proceso de planificación del proyecto. Material de referencia, no es un entregable evaluable por sí mismo. |
| Alcance, EDT y entregables | Wiki: `04b-Declaracion-Alcance` | Objetivos, restricciones, declaración de alcance (qué entra y qué no entra en el proyecto) y Estructura de Desglose del Trabajo (EDT/WBS), con su diagrama correspondiente. |
| Modelo de ciclo de vida | Wiki: `04c-Modelo-Ciclo-Vida` | Definición formal y justificada del modelo de ciclo de vida del proyecto, a partir del mapa de procesos del Paso 3, con su representación gráfica. |
| Introducción a gestión de riesgos | Wiki: `05a-Intro-Gestion-Riesgos` | _Tailoring_ de ISO/IEC/IEEE 12207 y CMMI aplicado a la gestión de riesgos, con cita textual de las cláusulas seleccionadas, e introducción de cómo el equipo la abordará. |
| Registro de riesgos | Issues (label `riesgo`) + Project, vista **Registro de Riesgos** | Riesgos identificados, documentados con causa, efecto, responsable, análisis cualitativo (probabilidad × impacto) y plan de acción, consolidados como línea base de riesgos del proyecto. |
| Introducción a estimación + FPA/Planning Poker | Wiki: `06a-Intro-Estimacion` | _Tailoring_ de ISO/IEC/IEEE 12207 y CMMI aplicado a la estimación, el cronograma y el presupuesto, con cita textual de las cláusulas seleccionadas; estimación de esfuerzos mediante Análisis de Puntos de Función (FPA) y Planning Poker. |
| Cronograma, PERT y ruta crítica | Issues (label `actividad`) + Project, vista **Roadmap** | Cronograma por hitos y actividades, con estimación PERT (optimista, más probable, pesimista), análisis de ruta crítica y diagrama de Gantt. |
| Presupuesto y curva S | Wiki: `06b-Presupuesto-Curva-S` | Presupuesto con reservas de contingencia y de gestión, integrado en una tabla o gráfico de curva S. |
| Aplicación normativa (identificación y selección) | Wiki: `07a-Aplicacion-Normativa` | Identificación de los procesos involucrados en la gestión de calidad, riesgos y ruta crítica, y selección justificada de un mínimo de tres procesos críticos, siguiendo el principio de Pareto. |
| Caracterización de procesos (una por proceso) | Wiki: `07b-Molde-Caracterizacion-Proceso` (molde, no se modifica) y una página por proceso (`07c-Proceso-<Nombre>`, `07d-Proceso-<Nombre>`, ...) | Caracterización de cada proceso seleccionado según ISO/IEC/IEEE 12207 y CMMI, con cita textual de cada cláusula, y narrativa de implementación que integra explícitamente todos los elementos seleccionados. |
| PMP | Wiki: `08a-PMP` | Estructura del Plan de Gestión del Proyecto según la ISO 16326:2009, con la cobertura explícita de cada sección de la norma a partir de lo desarrollado en los Pasos 1 a 7. |
| Contrato | Wiki: `08b-Contrato` | Contrato del proyecto, según la forma y estructura explicada en clase. |

> **Nota:** cualquier página de wiki nueva que se genere durante el proyecto (por ejemplo, al duplicar el molde de caracterización del Paso 7 para procesos adicionales) debe añadirse **tanto a este índice como a la barra de navegación** (`_Sidebar.md`). Un artefacto que no aparece en ninguno de los dos lugares se considera, a efectos prácticos, inexistente para quien lo califica.
