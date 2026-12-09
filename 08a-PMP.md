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

PetTracker sigue un modelo secuencial por fases con una bifurcación en dos ramas paralelas. La definición de necesidades y requisitos conduce a la arquitectura; luego avanzan en paralelo Firmware y Plataforma/App, cada uno con diseño, implementación y verificación. Las ramas verificadas convergen en Integración, seguida de Validación y Transición. La arquitectura y las interfaces permiten el trabajo paralelo, mientras que las compuertas y los retornos por defectos evitan integrar componentes que no hayan sido verificados ([04c-Modelo-Ciclo-Vida](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-11/wiki/04c-Modelo-Ciclo-Vida)).

El cronograma agrupa el trabajo en seis hitos: M1, línea base, infraestructura y arquitectura; M2, proveedor y collares aceptados; M3, firmware verificado; M4, plataforma, app y web verificadas; M5, integración; y M6, validación, publicación y entrega. La ruta crítica estimada es de **167,8 días**, dentro del plazo de 182 días. La implementación del firmware (`[ACT-08]`) es la actividad de mayor duración, con 51,8 días. Los procesos y sus relaciones se describen en [03a-Mapa-Procesos-Caracterizacion](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-11/wiki/03a-Mapa-Procesos-Caracterizacion) y [04c-Modelo-Ciclo-Vida](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-11/wiki/04c-Modelo-Ciclo-Vida).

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
 
