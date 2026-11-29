# Paso 3 — Mapa de Procesos

## 1. Qué se hace aquí y qué se hace en GitHub Actions

Esta página es el lugar donde se caracteriza el **mapa de procesos completo** del proyecto: procesos **estratégicos**, **de apoyo** y **clave/misionales**.

El workflow de GitHub Actions (`.github/workflows/mapa-procesos-paralelo.yml`), que genera `docs/mapa-procesos.md`, **solo representa los procesos clave/misionales** — es decir, los procesos técnicos del ciclo de vida del software. Los procesos estratégicos y de apoyo **no se representan ahí**: se caracterizan únicamente en esta página. La definición formal y el diagrama del **modelo de ciclo de vida** se documentan en [[04c-Modelo-Ciclo-Vida]].

En resumen:

| Tipo de proceso | Dónde se caracteriza |
|---|---|
| Estratégico | Solo aquí |
| De apoyo | Solo aquí |
| Clave / misional | Aquí **y** en `docs/mapa-procesos.md` (vía el workflow de Actions) |

## 2. Selección y tailoring de procesos

De los **30 procesos** de la norma **ISO/IEC/IEEE 12207:2017** se seleccionan **21 procesos distintos**: **6 estratégicos** (que dirigen y controlan el proyecto y los acuerdos de adquisición/suministro), **6 de apoyo** (que proveen infraestructura, configuración, información, medición, aseguramiento de la calidad y análisis) y **9 clave/misionales** (procesos técnicos que producen directamente el software entregado al cliente).

Dado que el proyecto desarrolla dos líneas técnicas concurrentes (firmware del collar y plataforma/app móvil), tres procesos clave —*Definición del diseño (6.4.5)*, *Implementación (6.4.7)* y *Verificación (6.4.9)*— se instancian en ambas ramas, generando **24 bloques de caracterización** en total (12 bloques clave, 100 % sincronizados con `docs/mapa-procesos.md`).

### Procesos omitidos en el *tailoring* (9 de 30)

Los **9 procesos** de ISO/IEC/IEEE 12207:2017 excluidos del alcance del proyecto y su justificación normativa son:

| Cláusula | Proceso omitido | Grupo en la norma | Justificación de la exclusión |
|---|---|---|---|
| 6.2.1 | Gestión del modelo de ciclo de vida | Habilitación organizacional | Proceso a nivel corporativo para estandarizar políticas de ciclos de vida de toda la organización; en PetTracker el ciclo de vida del proyecto se define puntualmente dentro de `Planificación del proyecto (6.3.1)` y `04c-Modelo-Ciclo-Vida`. |
| 6.2.3 | Gestión de portafolio | Habilitación organizacional | La consultora responde a una única licitación (PetTracker); no se administra un portafolio multiprojecto dentro de este alcance. |
| 6.2.4 | Gestión de recursos humanos | Habilitación organizacional | El equipo de 5 integrantes ya está conformado y asignado desde el inicio; la contratación, formación y carrera profesional corresponden a la organización, no al proyecto de 6 meses. |
| 6.2.5 | Gestión de la calidad | Habilitación organizacional | En ISO/IEC/IEEE 12207:2017, `6.2.5` establece las políticas y objetivos de calidad a nivel de **toda la organización**. La calidad **a nivel del proyecto PetTracker** se cubre de forma directa y explícita mediante `Aseguramiento de la calidad (6.3.8)`, `Medición (6.3.7)`, `Verificación (6.4.9)` y `Validación (6.4.11)`. |
| 6.2.6 | Gestión del conocimiento | Habilitación organizacional | Abarca activos reutilizables entre distintos proyectos de la empresa; la trazabilidad y documentación propia de PetTracker se cubren completamente mediante `Gestión de la información (6.3.6)` y `Gestión de la configuración (6.3.5)`. |
| 6.4.1 | Análisis de negocio o misión | Técnicos | La problemática de negocio y el caso de oportunidad vienen definidos por el cliente en el modelo verbal (RFP); su refinamiento en necesidades de negocio (`02c`) se integra directamente al inicio de `Definición de necesidades y requisitos de los interesados (6.4.2)`. |
| 6.4.12 | Operación | Técnicos | Corresponde a la operación diaria 24/7 del sistema tras su lanzamiento; según `04b-Declaracion-Alcance`, el alcance contractual cierra al completar `Transición (6.4.10)` y entregar en producción. |
| 6.4.13 | Mantenimiento | Técnicos | Cubre el soporte correctivo/evolutivo post-entrega (como futuras alertas de salud o módulo de comunidad); queda fuera del contrato inicial de 6 meses. |
| 6.4.14 | Retiro (Disposición) | Técnicos | No aplica durante la construcción y puesta en marcha inicial de la versión `1.0` del sistema. |

## 3. Caracterización de procesos seleccionados

### 3.1 Procesos estratégicos

#### Proceso: Adquisición (6.1.1)

- **Tipo:** Estratégico
- **Justificación de la selección:** el collar físico no lo fabrica ni diseña el equipo; se compra a un proveedor externo y debe cumplir los criterios técnicos mínimos de aceptación (peso ≤ 45 g, IP67, módulo GPS/GNSS, módem celular y capacidad de batería/memoria para soportar el firmware).
- **Entradas:** especificaciones del dispositivo (Paso 1, RNF-01, RNF-07, RNF-08); arquitectura del sistema (interfaz entre el firmware y el hardware, `RI-09`); presupuesto del proyecto.
- **Actividades:** preparar la adquisición (definir especificaciones y criterios de aceptación del collar); seleccionar al proveedor; establecer el acuerdo de compra; hacer seguimiento a la entrega de unidades de prueba y del lote inicial; aceptar los collares contra los criterios definidos.
- **Salidas:** proveedor seleccionado; acuerdo de compra; collares de prueba y lote inicial aceptados; acta de aceptación del dispositivo.
- **Recursos:** líder del proyecto; responsable de firmware (evaluación técnica); especificaciones del Paso 1; catálogos y cotizaciones de proveedores.

#### Proceso: Suministro (6.1.2)

- **Tipo:** Estratégico
- **Justificación de la selección:** la consultora entrega el software al cliente como respuesta a la licitación.
- **Entradas:** modelo verbal (RFP) del cliente; PMP; capacidades del equipo.
- **Actividades:** preparar la propuesta; responder a la solicitud del cliente (sustentación); establecer y mantener el contrato; ejecutar lo acordado; entregar el software y la documentación.
- **Salidas:** propuesta (PMP); contrato firmado; software entregado; acta de entrega.
- **Recursos:** equipo consultor completo; plantilla de contrato vista en clase; ISO/IEC/IEEE 16326 para el PMP.

#### Proceso: Planificación del proyecto (6.3.1)

- **Tipo:** Estratégico
- **Justificación de la selección:** el proyecto tiene seis meses y dos líneas de trabajo (firmware y plataforma/app) que deben planearse juntas.
- **Entradas:** contrato y alcance; requisitos (Paso 2); procesos seleccionados (Paso 3); registro de riesgos (Paso 5).
- **Actividades:** definir el proyecto (objetivos, alcance, restricciones, EDT); planificar la gestión del proyecto y la técnica (estimación con puntos de función y Planning Poker, cronograma con PERT y ruta crítica, presupuesto con reservas); activar el proyecto (asignar responsables y recursos).
- **Salidas:** declaración de alcance y EDT (04b); modelo de ciclo de vida (04c); estimación, cronograma y presupuesto (06a, 06b); PMP (08a).
- **Recursos:** equipo de 5 integrantes; GitHub Project (Milestones, vista Roadmap); hoja de cálculo de estimación; ISO/IEC/IEEE 16326.

#### Proceso: Evaluación y control del proyecto (6.3.2)

- **Tipo:** Estratégico
- **Justificación de la selección:** hay que detectar a tiempo si una de las dos líneas o el proveedor del collar se retrasan, porque eso afecta la integración y el plazo de seis meses.
- **Entradas:** PMP (cronograma, presupuesto, línea base de riesgos); avance real (issues cerrados, Milestones); mediciones (6.3.7).
- **Actividades:** planificar la evaluación y el control (frecuencia de revisiones, indicadores); evaluar el avance contra el plan y la ruta crítica; controlar el proyecto (acciones correctivas, replanificación, solicitudes de cambio).
- **Salidas:** informes de avance; acciones correctivas; cambios aprobados al plan.
- **Recursos:** líder del proyecto; vista Roadmap y Milestones del GitHub Project; curva S del presupuesto.

#### Proceso: Gestión de decisiones (6.3.3)

- **Tipo:** Estratégico
- **Justificación de la selección:** varias decisiones tienen alternativas con costos distintos y deben quedar documentadas.
- **Entradas:** alternativas planteadas (por ejemplo: frecuencia de reporte del collar, proveedor del hardware, esquema de cifrado en tránsito/reposo y anonimización); requisitos y riesgos relacionados; análisis del sistema (6.4.6).
- **Actividades:** preparar la decisión (definir criterios y responsables); analizar la información de cada alternativa; tomar la decisión, registrarla y comunicarla.
- **Salidas:** registro de decisiones con su justificación.
- **Recursos:** equipo; resultados de 6.4.6; issues o páginas de la wiki para registrar las decisiones.

#### Proceso: Gestión de riesgos (6.3.4)

- **Tipo:** Estratégico
- **Justificación de la selección:** el dominio tiene riesgos técnicos y de negocio altos: cobertura móvil, señal GPS en zonas urbanas densas, autonomía de batería, dependencia del proveedor del collar y privacidad de la ubicación.
- **Entradas:** requisitos (Paso 2); alcance y EDT (Paso 4); supuestos sobre el proveedor del collar.
- **Actividades:** planificar la gestión de riesgos; gestionar el perfil de riesgos; analizar los riesgos (probabilidad por impacto); tratarlos (evitar, transferir, mitigar o aceptar); monitorearlos.
- **Salidas:** registro de riesgos (issues [RSG-XX] y vista "Registro de Riesgos"); planes de respuesta.
- **Recursos:** equipo; formulario de riesgo de GitHub; matriz de probabilidad e impacto.

### 3.2 Procesos de apoyo

#### Proceso: Gestión de la infraestructura (6.2.2)

- **Tipo:** De apoyo
- **Justificación de la selección:** sin un entorno de desarrollo y pruebas no se pueden construir ni verificar las dos líneas de trabajo.
- **Entradas:** arquitectura del sistema; requisitos de compatibilidad (RNF-15); necesidades de prueba del firmware.
- **Actividades:** establecer la infraestructura (repositorio, integración continua, servidores de prueba, kits de desarrollo del collar, teléfonos de la matriz de pruebas); mantenerla disponible durante el proyecto.
- **Salidas:** entornos de desarrollo y prueba operativos.
- **Recursos:** GitHub y GitHub Actions; servicios en la nube; kits de desarrollo del proveedor del collar; teléfonos Android e iOS.

#### Proceso: Gestión de la configuración (6.3.5)

- **Tipo:** De apoyo
- **Justificación de la selección:** el firmware, la plataforma y la app deben mantenerse compatibles entre sí, y el firmware se actualiza a distancia (RNF-17).
- **Entradas:** productos de trabajo (código, documentación, requisitos); solicitudes de cambio.
- **Actividades:** planificar la gestión de la configuración; identificar los elementos de configuración y sus versiones; gestionar los cambios; controlar las versiones que se liberan (incluida la compatibilidad entre versiones de firmware y de plataforma); registrar el estado de la configuración; evaluarla antes de cada entrega.
- **Salidas:** líneas base versionadas; registro de cambios; versiones liberadas compatibles entre sí.
- **Recursos:** Git y GitHub (ramas, etiquetas de versión, releases); issues para solicitudes de cambio.

#### Proceso: Gestión de la información (6.3.6)

- **Tipo:** De apoyo
- **Justificación de la selección:** toda la documentación del proyecto vive en GitHub y debe estar organizada y disponible para el equipo y el cliente.
- **Entradas:** documentos y registros que producen todos los procesos.
- **Actividades:** preparar la gestión de la información (qué se documenta, dónde y en qué formato); gestionarla (crear, actualizar, publicar y conservar).
- **Salidas:** wiki, issues y vistas del GitHub Project actualizados; historial de cambios.
- **Recursos:** wiki, issues y GitHub Project; formularios de issues.

#### Proceso: Medición (6.3.7)

- **Tipo:** De apoyo
- **Justificación de la selección:** los RNF de PetTracker se aceptan con cifras, y esas cifras hay que medirlas.
- **Entradas:** métricas y umbrales de los RNF; necesidades de información del control del proyecto (6.3.2).
- **Actividades:** preparar la medición (qué se mide, cómo y cuándo: p95 de respuesta, carga, SUS, disponibilidad, MTTR, autonomía, precisión GPS, avance del proyecto); medir, analizar y reportar los resultados.
- **Salidas:** resultados de las mediciones; reportes para el control del proyecto y para la verificación.
- **Recursos:** herramientas de monitoreo de la plataforma; cuestionario SUS; registros de pruebas de campo; hojas de cálculo.

#### Proceso: Aseguramiento de la calidad (6.3.8)

- **Tipo:** De apoyo
- **Justificación de la selección:** hay que asegurar que productos y procesos cumplan lo acordado antes de entregarlos al cliente.
- **Entradas:** requisitos (en especial los RNF); plan del proyecto; productos de trabajo.
- **Actividades:** preparar el aseguramiento de la calidad; evaluar los productos (revisiones cruzadas entre integrantes, cumplimiento de los RNF); evaluar los procesos (que se siga lo planeado); registrar los resultados; tratar incidentes y problemas encontrados.
- **Salidas:** registros de revisión (comentarios en issues y wiki); no conformidades y su seguimiento.
- **Recursos:** equipo (revisión cruzada); checklist de la rúbrica; resultados de medición (6.3.7).

#### Proceso: Análisis del sistema (6.4.6)

- **Tipo:** De apoyo
- **Justificación de la selección:** varias decisiones de PetTracker dependen de cálculos, no de opiniones.
- **Entradas:** requisitos (RNF-01, RNF-02, RNF-04); especificaciones del collar del proveedor; alternativas en análisis (6.3.3).
- **Actividades:** definir la estrategia de análisis; hacer los análisis (autonomía de la batería según la frecuencia de reporte, capacidad de memoria frente a la duración de una desconexión, carga esperada de la plataforma); gestionar y comunicar los resultados.
- **Salidas:** resultados de análisis que soportan decisiones de arquitectura y diseño.
- **Recursos:** hojas técnicas del collar; hojas de cálculo; responsable de firmware.

### 3.3 Procesos clave / misionales

> Estos 12 bloques técnicos (9 procesos clave de ISO/IEC/IEEE 12207:2017, con 3 desdoblados en ramas paralelas) están representados en `docs/mapa-procesos.md` mediante el workflow `.github/workflows/mapa-procesos-paralelo.yml`.

#### Proceso: Definición de necesidades y requisitos de los interesados (6.4.2)

- **Tipo:** Clave
- **Justificación de la selección:** es el punto de partida: sin entender qué necesitan el dueño, el administrador, soporte y los familiares, no hay qué construir.
- **Entradas:** modelo verbal (RFP); extensión del modelo verbal (Paso 1).
- **Actividades:** preparar la definición; identificar actores y definir sus necesidades; desarrollar el concepto de operación (cómo se usa PetTracker en un extravío real); transformar las necesidades en requisitos de los interesados; analizarlos.
- **Salidas:** actores (02b); necesidades de negocio (02c); necesidades de los interesados (02d).
- **Recursos:** BABOK v3; equipo; wiki.

#### Proceso: Definición de requisitos del sistema/software (6.4.3)

- **Tipo:** Clave
- **Justificación de la selección:** traduce las necesidades a requisitos medibles que se pueden diseñar, construir y probar.
- **Entradas:** necesidades de negocio y de los interesados (02c, 02d).
- **Actividades:** preparar la definición; definir los requisitos funcionales (historias de usuario con criterios de aceptación), no funcionales (con métrica y umbral) y de interfaz; analizarlos (consistencia, viabilidad); gestionarlos con trazabilidad en los dos sentidos.
- **Salidas:** módulos, RF y RNF como issues; requisitos de interfaz (02e); vista "Registro de Requisitos".
- **Recursos:** BABOK v3; formularios de issues; GitHub Project.

#### Proceso: Definición de la arquitectura (6.4.4)

- **Tipo:** Clave
- **Justificación de la selección:** PetTracker reparte responsabilidades entre un collar de terceros, la red móvil, la plataforma y la app; esa división condiciona todo lo demás.
- **Entradas:** requisitos del sistema/software; requisitos de interfaz (02e, incluyendo `RI-09`); especificaciones del collar adquirido; resultados del análisis del sistema (6.4.6).
- **Actividades:** preparar la definición de la arquitectura; definir los puntos de vista relevantes (dispositivo, comunicación, datos, seguridad); desarrollar y evaluar arquitecturas candidatas; relacionar la arquitectura con el diseño; gestionar la arquitectura seleccionada.
- **Salidas:** arquitectura del sistema (componentes, interfaces y protocolo entre collar y plataforma); decisiones de seguridad y privacidad.
- **Recursos:** arquitecto de software del equipo; herramienta libre de diagramas.

#### Proceso: Definición del diseño, rama firmware (6.4.5)

- **Tipo:** Clave
- **Justificación de la selección:** el firmware debe resolver dentro del collar el modo de ahorro, el almacenamiento offline y la sincronización.
- **Entradas:** arquitectura del sistema; especificaciones del collar adquirido y su SDK (`RI-09`); RF-12, RF-13, RF-14, RF-16, RF-17; RNF-01, RNF-02, RNF-04.
- **Actividades:** preparar el diseño del firmware; diseñar sus elementos (ciclo de reporte normal y de ahorro, almacenamiento en memoria local, sincronización por lotes, actualización remota); evaluar alternativas (librerías del proveedor o desarrollo propio); gestionar el diseño.
- **Salidas:** diseño del firmware.
- **Recursos:** responsable de firmware; documentación técnica del collar.

#### Proceso: Implementación, rama firmware (6.4.7)

- **Tipo:** Clave
- **Justificación de la selección:** construye el software que corre dentro del collar.
- **Entradas:** diseño del firmware; kit de desarrollo del collar.
- **Actividades:** preparar la implementación; programar el firmware; gestionar los resultados (versiones compiladas, defectos encontrados).
- **Salidas:** firmware compilado y versionado.
- **Recursos:** entorno de desarrollo del fabricante del collar; Git.

#### Proceso: Verificación, rama firmware (6.4.9)

- **Tipo:** Clave
- **Justificación de la selección:** el firmware debe cumplir sus requisitos antes de integrarse con la plataforma.
- **Entradas:** firmware compilado; requisitos del firmware (RF y RNF del collar).
- **Actividades:** preparar la verificación (casos de prueba); verificar (consumo en modo normal y de ahorro, 180 registros sin pérdida, sincronización al recuperar la red); gestionar los resultados.
- **Salidas:** firmware verificado; reporte de verificación; defectos registrados.
- **Recursos:** collares de prueba del proveedor; simulación de pérdida de cobertura.

#### Proceso: Definición del diseño, rama plataforma y app (6.4.5)

- **Tipo:** Clave
- **Justificación de la selección:** la plataforma y la app concentran la mayoría de los requisitos funcionales (mapa, geocercas, alertas, historial, compartir, administración).
- **Entradas:** arquitectura del sistema; RF y RNF de los módulos MOD-01 a MOD-06; requisitos de interfaz (02e).
- **Actividades:** preparar el diseño; diseñar los elementos de la plataforma (servicios, base de datos, motor de alertas) y de la app (pantallas, navegación); evaluar alternativas (servicios de mapas y de notificaciones); gestionar el diseño.
- **Salidas:** diseño de la plataforma y de la app.
- **Recursos:** equipo de desarrollo de plataforma y app; React Native (modelo verbal); herramienta de prototipos de interfaz.

#### Proceso: Implementación, rama plataforma y app (6.4.7)

- **Tipo:** Clave
- **Justificación de la selección:** construye la plataforma y la app que usan el dueño, el administrador, soporte y los familiares.
- **Entradas:** diseño de la plataforma y de la app.
- **Actividades:** preparar la implementación; construir la plataforma y la app; gestionar los resultados (versiones, defectos).
- **Salidas:** plataforma y app construidas y versionadas.
- **Recursos:** React Native; framework del backend; servicios externos de mapas, notificaciones y correo; Git.

#### Proceso: Verificación, rama plataforma y app (6.4.9)

- **Tipo:** Clave
- **Justificación de la selección:** la plataforma y la app deben cumplir sus requisitos antes de integrarse con el collar.
- **Entradas:** plataforma y app construidas; RF y RNF de la plataforma y la app.
- **Actividades:** preparar la verificación; verificar (criterios de aceptación de los RF, tiempo de carga de 3 s, respuesta de 2 s, compatibilidad en la matriz de teléfonos); gestionar los resultados.
- **Salidas:** plataforma y app verificadas; reporte de verificación; defectos registrados.
- **Recursos:** entorno de pruebas; matriz de teléfonos (RNF-15); herramientas de pruebas automatizadas.

#### Proceso: Integración (6.4.8)

- **Tipo:** Clave
- **Justificación de la selección:** une el firmware, el collar del proveedor, la plataforma y la app; es donde aparecen los problemas que ninguna rama ve sola.
- **Entradas:** firmware verificado; plataforma y app verificadas; collares aceptados (6.1.1).
- **Actividades:** preparar la integración (orden y entorno); integrar paso a paso: firmware en el collar, collar con la plataforma por red móvil, plataforma con la app; gestionar los resultados.
- **Salidas:** sistema completo integrado; reporte de integración.
- **Recursos:** collares del proveedor; plataforma en entorno de pruebas; teléfonos de prueba.

#### Proceso: Validación (6.4.11)

- **Tipo:** Clave
- **Justificación de la selección:** verificar que el software cumple los requisitos no basta; hay que comprobar que en una situación real ayuda a encontrar a una mascota.
- **Entradas:** sistema integrado; necesidades de los interesados (02d); RNF de usabilidad y precisión.
- **Actividades:** preparar la validación (escenarios de uso real); validar con usuarios y mascotas (pruebas de campo en ciudad, prueba SUS con usuarios de varias edades, aceptación del cliente); gestionar los resultados.
- **Salidas:** reporte de validación; aceptación del cliente.
- **Recursos:** usuarios de prueba; mascotas con collar; cuestionario SUS; representante del cliente.

#### Proceso: Transición (6.4.10)

- **Tipo:** Clave
- **Justificación de la selección:** el software solo genera valor cuando el cliente lo tiene funcionando en producción.
- **Entradas:** sistema validado; aceptación del cliente.
- **Actividades:** preparar la transición; ejecutarla (desplegar la plataforma, publicar la app en Google Play y App Store, cargar el firmware en el lote inicial de collares aceptados, entregar documentación al cliente); gestionar los resultados.
- **Salidas:** sistema en producción; app publicada; acta de entrega.
- **Recursos:** cuentas de desarrollador en las tiendas; infraestructura de producción; manuales de uso.

## 4. Diagrama del mapa de procesos

![Mapa de Procesos PetTracker — ISO/IEC/IEEE 12207:2017](imagenes/mapa-procesos-pettracker.jpeg)
