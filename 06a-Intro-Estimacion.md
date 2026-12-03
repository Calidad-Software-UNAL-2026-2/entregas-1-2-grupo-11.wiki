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

### 1. Introducción
Este documento establece cómo el equipo de **PetTracker** aborda la **estimación de esfuerzos, el cronograma y el presupuesto** (Paso 6), aplicando una adaptación normativa (*tailoring*) de **ISO/IEC/IEEE 12207:2017** y **CMMI** sobre la línea base de requisitos (`RF-01` a `RF-32`, `RI-01` a `RI-09`), el alcance y EDT (`[[04b-Declaracion-Alcance]]`), el ciclo de vida concurrente (`[[04c-Modelo-Ciclo-Vida]]`) y los riesgos (`[[05a-Intro-Gestion-Riesgos]]`), para cumplir con el plazo de seis (6) meses.

### 2. Tailoring de ISO/IEC/IEEE 12207:2017
En el Paso 4 se ejecutó la actividad `6.3.1.3 a)` (*Definir el proyecto*). Aquí se ejecuta `6.3.1.3 b)` (*Planificar la gestión del proyecto y la gestión técnica*) y parcialmente `6.3.2.3 b)` para fijar la línea base de control (curva S), omitiendo la activación y ejecución operativa por tratarse de la fase de planificación.

| Cláusula ISO/IEC/IEEE 12207:2017 | Decisión | Justificación |
| ------ | ------ | ------ |
| **6.3.1.3 b) tarea 1:** *"Definir y mantener un cronograma del proyecto basado en los objetivos de gestión y técnicos, y en las estimaciones de trabajo"* | **Se aplica** | Traduce los paquetes de la EDT (`1.1`–`1.7`) y las ramas concurrentes en hitos y actividades con tiempos PERT y ruta crítica dentro de 6 meses. |
| **6.3.1.3 b) tarea 2:** *"Definir los logros del proyecto y los criterios de entrada y salida de las etapas"* | **Se aplica** | Define los hitos de arquitectura, recepción de collares (`6.1.1`), integración E2E (`1.6.4`) y liberación `v1.0`. |
| **6.3.1.3 b) tarea 3:** *"Definir y mantener las estimaciones de costo y esfuerzo del proyecto"* | **Se aplica** | Cuantifica el esfuerzo mediante **FPA** y **Planning Poker**, y el presupuesto con tarifas por rol, adquisición de collares y reservas de contingencia/gestión. |
| **6.3.1.3 b) tarea 4:** *"Identificar y planificar los recursos necesarios para el proyecto, incluyendo personal, instalaciones, herramientas y sistemas habilitantes"* | **Se aplica** | Asigna la capacidad semanal de los 5 integrantes, la infraestructura de pruebas (`1.1.6`) y el lote inicial de collares comerciales (`1.4.1–1.4.2`). |
| **6.3.1.3 b) tarea 5:** *"Identificar las interacciones con otras organizaciones y los requisitos de adquisición"* | **Se aplica (acotada)** | Incluye la adquisición de collares GPS comerciales (`6.1.1`) y cuentas de servicios externos (tiendas, mapas, push, correo), sin operación 24/7 post-entrega. |
| **6.3.1.3 b) tarea 6:** *"Generar y comunicar el plan consolidado para la ejecución del proyecto"* | **Parcial** | Publica estimaciones, Roadmap y curva S como insumos para consolidar el PMP (`[[08a-PMP]]`) en el Paso 8. |
| **6.3.1.3 c) Activar el proyecto** | **No se aplica** | Corresponde al inicio operativo tras la firma del contrato, fuera del alcance de esta entrega. |
| **6.3.2.3 b) Evaluar el proyecto** — tarea 1: *"Evaluar el alineamiento del avance del proyecto con los planes y cronogramas"* | **Parcial** | Define la curva S planificada (`[[06b-Presupuesto-Curva-S]]`) como línea base futura, sin seguimiento de ejecución real. |

### 3. Tailoring de CMMI (GG 2 y Planificación del Proyecto — PP)

| Objetivo / Práctica CMMI | Decisión | Aplicación en PetTracker |
| ------ | ------ | ------ |
| **GG 2 (GP 2.2, 2.3, 2.4, 2.6, 2.7, 2.10)** | **Se aplica** | Proceso planificado en 4 etapas (GP 2.2) con GitHub y Excel (GP 2.3), liderado por un integrante distinto al del Paso 5 (GP 2.4), versionado como línea base (GP 2.6), con consenso del equipo (GP 2.7) y revisión interna previa a la entrega (GP 2.10). Se omiten GP 2.1, 2.5, 2.8 y 2.9 por alcance académico y de planificación inicial. |
| **SG 1 — SP 1.2 Estimar atributos de las tareas y de los productos** | **Se aplica** | Tamaño funcional mediante **FPA** (`ILF`, `EIF`, `EI`, `EO`, `EQ` + ajuste VAF) y complejidad relativa mediante **Planning Poker** (Story Points). *(SP 1.1 y SP 1.3 ya cubiertos en `04b` y `04c`)*. |
| **SG 1 — SP 1.4 Estimar esfuerzo y costo del proyecto** | **Se aplica** | Convierte AFP y Story Points en horas-persona y costos por rol, sumando adquisición de collares (`6.1.1`) y reservas. |
| **SG 2 — SP 2.1 Establecer el cronograma y el presupuesto** | **Se aplica** | Define actividades con tiempos PERT ($t_e = \frac{O + 4M + P}{6}$), **ruta crítica** en 26 semanas (6 meses) y **curva S** (`[[06b-Presupuesto-Curva-S]]`). *(SP 2.2 ya cubierto en `05a`)*. |
| **SG 2 — SP 2.3 Planificar la administración de datos** | **Parcial** | Estructura la trazabilidad entre GitHub Issues, *Roadmap*, Wiki y Excel. |
| **SG 2 — SP 2.4 Planificar recursos necesarios** | **Se aplica** | Balancea las horas semanales de los 5 integrantes y programa la compra de collares e infraestructura de pruebas. |
| **SP 2.5, SP 2.6, SP 2.7 y SG 3 (SP 3.1–3.3)** | **No se aplican** | Capacitación y comunicaciones externas fuera de alcance; el PMP se consolida en el Paso 8 (`[[08a-PMP]]`). |

### 4. Cómo lo aborda el equipo
Liderado por un integrante distinto al del Paso 5 (**GP 2.4**), el equipo aplicó **FPA** sobre los 32 requisitos funcionales y 9 interfaces externas y contrastó el resultado mediante **Planning Poker** en escala Fibonacci (**SP 1.2, SP 1.4**). Luego transformó los paquetes de la EDT (`1.1`–`1.7`) en actividades en el *Roadmap* respetando el ciclo de vida concurrente (`[[04c-Modelo-Ciclo-Vida]]`), calculando tiempos **PERT** y la **ruta crítica** dentro de los 6 meses (**SP 2.1, SP 2.4**). Finalmente, valorizó las horas y los collares comerciales sumando las reservas de contingencia (Paso 5) y de gestión para construir la **curva S** en `[[06b-Presupuesto-Curva-S]]` (**GP 2.6, GP 2.10**).

---

## Estimación de esfuerzos (FPA + Planning Poker)

_Desarrollar en una hoja de cálculo externa (Excel/Sheets) y adjuntarla
arrastrándola a este editor. Debajo, agregar la tabla-resumen con los
resultados finales de ambas técnicas._

### Resumen de resultados

| Técnica | Resultado | Observaciones |
|---|---|---|
| FPA | **268 UFP / 327 AFP ≈ 2.289 horas-persona** | Conteo IFPUG (7 ILF, 3 EIF, 19 EI, 13 EO, 10 EQ) ajustado con $VAF = 1,22$ ($TDI = 57$) y productividad de $7\text{ h/AFP}$. |
| Planning Poker | **156 Story Points (SP) ≈ 2.340 horas-persona** | Votación Fibonacci de los 5 integrantes sobre `RF-01` a `RF-32` y paquetes EDT (`1.1`–`1.7`) a $15\text{ h/SP}$ (26 semanas / 6 meses). |


[Estimacion-Esfuerzos-PetTracker.xlsx](https://github.com/user-attachments/files/35818316/Estimacion-Esfuerzos-PetTracker.xlsx)




> El cronograma (hitos, actividades, PERT, ruta crítica) se gestiona en
> el Project del equipo, vista "Roadmap". El presupuesto y la curva S
> se documentan en [[06b-Presupuesto-Curva-S]].