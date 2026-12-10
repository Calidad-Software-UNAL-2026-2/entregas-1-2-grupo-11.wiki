# Paso 8.2 — Plan de Gestión del Proyecto (PMP)

> **Esta página es, junto con el contrato, el artefacto de mayor peso en la calificación de la entrega** (ver rúbrica, Componente A — 1.3, y Componente B — 1.4). No se acepta como PMP una lista de enlaces a otras páginas de la wiki. El PMP es un documento propio, redactado, que demuestra dominio integral del proyecto.

## Qué deben hacer, exactamente

1. **Consultar directamente la norma ISO/IEC/IEEE 16326:2009** (o la estructura equivalente vista en clase) e identificar cuáles son sus secciones/apartados. Esto lo hace el equipo — no está resuelto en esta plantilla ni en ninguna otra página del repositorio.
2. Por cada sección de la norma, **identificar qué parte del trabajo ya desarrollado en los Pasos 1 a 7 la cubre**. Es normal que una sola sección de la norma se cubra con información repartida en varias páginas de wiki, varios Issues o una vista del Project — el trabajo de este paso es precisamente hacer esa síntesis.
3. **Redactar, para cada sección de la norma, un resumen narrativo propio** (no copiar/pegar el contenido literal de otras páginas) que explique cómo el proyecto la satisface, y enlazar a la wiki/Issue/Project correspondiente **solo como referencia para quien quiera profundizar en el detalle completo**.
4. Si alguna sección de la norma **no tiene contenido del proyecto que la cubra** (P.D. Son varias), declárenlo explícitamente como una brecha (no la omitan ni la oculten).


## Advertencia

Al realizar el PMP tengan en cuenta el criterio "Rigor normativo" de la matriz de niveles (1.4) de la rúbrica — Pueden llegar a obtener un **Insuficiente** en ese ítem sin importar qué tan completo esté el resto del proyecto.

## 1. Visión general (*Overview*)
 
### 1.1 Resumen del proyecto (*Project summary*)
 
#### 1.1.4 Resumen de cronograma y presupuesto (*Schedule and budget summary*)
 
El cronograma tiene 6 hitos (M1–M6) y 20 actividades `[ACT-XX]`. Con inicio el 1 feb 2027, la ruta crítica dura **167,8 días** esperados (cierre el 18 jul 2027) frente a un plazo de 182 días (1 ago 2027), con **≈ 91 %** de probabilidad de cumplirlo.
 
| Concepto | Valor (COP) |
| --- | ---: |
| Costo base (talento humano $126,83 M + collares $9,9 M + infraestructura $3,67 M) | $140.400.000 |
| Reserva de contingencia | $14.027.000 |
| **Línea base del presupuesto** | **$154.427.000** |
| Reserva de gestión (5 %) | $7.020.000 |
| **Presupuesto total** | **$161.447.000** |
 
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

**Brecha:** los documentos de planificación, alcance y ciclo de vida no establecen un plan específico de mejora de procesos con responsables, revisiones e indicadores. Aunque el mapa contempla Evaluación y control (6.3.2), Medición (6.3.7) y Aseguramiento de la calidad (6.3.8), estos procesos no sustituyen ese plan. Debe definirse cómo se registrarán y evaluarán las mejoras durante la ejecución ([03a-Mapa-Procesos-Caracterizacion](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-11/wiki/03a-Mapa-Procesos-Caracterizacion)).

### 4.3 Plan de infraestructura (*Infrastructure plan*)

El proyecto requiere GitHub para gestionar el repositorio, la documentación y las actividades; kits de desarrollo y collares aceptados para Firmware e Integración; nube para desarrollo y pruebas; y teléfonos Android/iOS para comprobar compatibilidad. Se prevén 15 collares para desarrollo y pruebas en el mes 2, el lote inicial de 30 en el mes 3 y nube durante los seis meses ([03a-Mapa-Procesos-Caracterizacion](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-11/wiki/03a-Mapa-Procesos-Caracterizacion), [08a-PMP, §5.1.3](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-11/wiki/08a-PMP#513-plan-de-adquisici%C3%B3n-de-recursos-resource-acquisition-plan)).

**Brechas:** falta definir los modelos de teléfono y las versiones de sistema operativo de la matriz de compatibilidad. También deben confirmarse los proveedores y la configuración de los ambientes antes de las actividades que los requieran.

### 4.4 Métodos, herramientas y técnicas (*Methods, tools, and techniques*)

Los requisitos funcionales y no funcionales se gestionan como Issues. GitHub se emplea para mantener los artefactos y los cambios; React Native está propuesto para la aplicación móvil y el firmware utilizará el entorno del fabricante del collar. Para estimar el esfuerzo se emplearon FPA y Planning Poker; para las actividades se usa PERT y sus dependencias se administran en la vista Roadmap. Los resultados y métodos de planificación se resumen en [06a-Intro-Estimacion](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-11/wiki/06a-Intro-Estimacion) y [06b-Presupuesto-Curva-S](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-11/wiki/06b-Presupuesto-Curva-S).

**Brecha:** aún deben seleccionarse el framework de backend, los proveedores de mapas y notificaciones y las herramientas de pruebas automatizadas.

### 4.5 Plan de aceptación del producto (*Product acceptance plan*)

La aceptación se basa en los umbrales de calidad definidos para el producto y en las compuertas del ciclo de vida. Entre los criterios están la autonomía de 24 horas más 6 horas en modo de ahorro, el almacenamiento de 180 registros sin pérdida, la sincronización en un máximo de 60 segundos, la carga de la app en 3 segundos o menos, la respuesta del rastreo en 2 segundos o menos, el éxito de notificaciones de al menos 95 %, la precisión GPS de hasta 10 metros a cielo abierto y una puntuación SUS mínima de 80. También se deben verificar los requisitos de seguridad y privacidad definidos para el sistema. La Validación ocurre después de la Integración y antes de la Transición ([04b-Declaracion-Alcance](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-11/wiki/04b-Declaracion-Alcance), [04c-Modelo-Ciclo-Vida](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-11/wiki/04c-Modelo-Ciclo-Vida)).

**Brecha:** el procedimiento formal de aceptación final, el formato del acta y el tratamiento de un eventual rechazo deben acordarse en el contrato ([08b-Contrato](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-11/wiki/08b-Contrato)).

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

La dedicación estimada por persona y la asignación de actividades se presentan en las secciones 5.1.2 y 5.2.3 de este PMP ([08a-PMP, §5](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-11/wiki/08a-PMP#5-planificaci%C3%B3n-del-proyecto-project-planning)).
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
 
Se compran 15 collares de desarrollo y pruebas en el mes 2, y el lote inicial de 30 se recibe y acepta en el mes 3. La nube de desarrollo y pruebas corre los 6 meses, los planes SIM desde el mes 2 y las cuentas de Google Play y App Store se abren en el mes 5. **Teléfonos de prueba.** Para verificar la compatibilidad (`RNF-15`), la infraestructura incluye una matriz de teléfonos Android e iOS ([[03a-Mapa-Procesos-Caracterizacion]], procesos 6.2.2, 6.4.8 y 6.4.9). El presupuesto no les asigna costo, así que se asume que los aporta el equipo. **Brecha:** la composición de la matriz (modelos y versiones de sistema operativo) todavía no está definida.
 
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
 
**Ruta crítica:** `[ACT-01]` → `04` → `05` → `07` → `08` → `09` → `10` → `16` → `17` → `18` → `20`. La manda el collar: la actividad más larga es la implementación del firmware (`[ACT-08]`, 51,8 días). La rama de plataforma y app tiene 13,2 días de holgura, y entre el cierre esperado y el vencimiento quedan 14 días de margen. El detalle está en los issues y en [[06b-Presupuesto-Curva-S]] §4.
 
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
 
---
 
## 6. Evaluación y control del proyecto (*Project assessment and control*)
 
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


 ## 8. Planes de procesos de apoyo (*Supporting process plans*)

La ISO/IEC/IEEE 16326:2009 pide, para cada proceso de apoyo, roles, responsabilidades, autoridad, calendario, presupuesto, recursos, factores de riesgo y productos de trabajo. También pide justificar explícitamente cualquier plan ausente. Esta sección se construye con la caracterización de los procesos de apoyo y estratégicos del mapa de procesos ([03a-Mapa-Procesos-Caracterizacion](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-11/wiki/03a-Mapa-Procesos-Caracterizacion)) y, en el caso de riesgos, con el ejercicio de *tailoring* y el Registro de Riesgos ([05a-Intro-Gestion-Riesgos](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-11/wiki/05a-Intro-Gestion-Riesgos)).

**Brecha común a esta sección:** salvo en la gestión de riesgos, que tiene reserva de contingencia, el esfuerzo de los procesos de apoyo está incluido en las 2.340 horas-persona de la línea base (sección 5.1.1), pero no se desglosa por proceso.

### 8.1 Supervisión del proyecto y ambiente de trabajo (*Project supervision and work environment*)

[Fuera del alcance de este borrador: no lo alimentan los Pasos 3 ni 5.]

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

`[RSG-16]` se transfiere al proveedor mediante la garantía de reposición del acuerdo de compra, y el sobrecosto aceptado de `[RSG-15]` se cubre con el saldo de la contingencia. La contingencia solo se libera cuando se cumple el disparador, con aprobación de la autoridad de aceptación. La reserva de gestión, de $7.020.000, cubre riesgos no identificados y solo se usa con aprobación del cliente (sección 6.4).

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
- **Responsable:** líder de calidad y seguridad (Manuel Restrepo).

**Brecha:** no hay calendario de auditorías de proceso ni criterios escritos de entrada y salida para cada compuerta.

### 8.7 Medición (*Measurement*)

El proceso 6.3.7 se incluyó porque los RNF de PetTracker se aceptan con cifras.

- **Medidas de producto:** autonomía en modo normal y de ahorro, registros perdidos en el *buffer*, tiempo de sincronización, tiempo de carga y de respuesta (p95), tasa de entrega de notificaciones, precisión GPS, SUS, disponibilidad y MTTR.
- **Medidas de proyecto:** CPI y SPI (sección 6.4) y avance por Milestone (sección 6.3).
- **Medidas de riesgo:** los disparadores del Registro de Riesgos son, en sí mismos, medidas.

**Brechas:** no hay una definición formal de cada medida (fórmula, fuente de datos, frecuencia y responsable de recolectarla) ni un procedimiento de validación de los datos. Los umbrales viven en los issues RNF, pero la forma de medirlos durante la ejecución no está unificada.

### 8.8 Revisiones y auditorías (*Reviews and audits*)

[Fuera del alcance de este borrador: no lo alimentan los Pasos 3 ni 5.]

### 8.9 Verificación y validación (*Verification and validation*)

**Verificación (6.4.9).** Se ejecuta por rama antes de la Integración:

- **Rama Firmware:** consumo en modo normal y de ahorro, 180 registros sin pérdida y sincronización al recuperar la red. Usa collares de prueba y simulación de pérdida de cobertura.
- **Rama Plataforma/App:** criterios de aceptación de los RF, carga ≤ 3 s, respuesta ≤ 2 s y compatibilidad en la matriz de teléfonos (`RNF-15`).

**Validación (6.4.11).** Se ejecuta con el sistema integrado:

- pruebas de campo en ciudad, incluida la precisión GPS ≤ 10 m a cielo abierto;
- prueba SUS ≥ 80 con usuarios de varias edades;
- aceptación del cliente.

**Independencia.** Desarrollan los responsables de cada rama, y Calidad y Seguridad participa en las revisiones y compuertas de ambas (sección 4.6.2).

**Brechas:** no están elegidas las herramientas de pruebas automatizadas (sección 4.4) ni está definida la composición de la matriz de teléfonos (sección 5.1.3).
