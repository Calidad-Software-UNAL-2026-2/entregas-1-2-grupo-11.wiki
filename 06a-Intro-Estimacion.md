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

#### 1.1 ¿Para qué sirve este documento?
Aquí explicamos cómo el equipo de **PetTracker** va a calcular cuánto trabajo requiere el proyecto, cuánto tiempo va a tomar y cuánto va a costar, siguiendo las normas **ISO/IEC/IEEE 12207:2017** y **CMMI** de forma práctica y sin burocracia innecesaria. Para hacer estos cálculos usamos lo que ya definimos en los pasos anteriores: la lista de requisitos, el mapa de procesos (`[[03a-Mapa-Procesos-Caracterizacion]]`), el alcance y las tareas (`[[04b-Declaracion-Alcance]]`), la forma en que trabajaremos en paralelo (`[[04c-Modelo-Ciclo-Vida]]`) y los riesgos (`[[05a-Intro-Gestion-Riesgos]]`). Con todo esto armamos una propuesta realista para entregar el sistema completo en **6 meses**.

#### 1.2 Documentos relacionados
| Documento / Vista | ¿Qué contiene? | ¿Para qué nos sirve aquí? |
| ------ | ------ | ------ |
| Issues + vista **Registro de Requisitos** | Lista de funcionalidades y requisitos de calidad | Sirve para contar qué tan grande es el sistema (FPA) y votar cuánto cuesta hacerlo (Planning Poker) |
| [[02e-Requisitos-Interfaz]] | Conexiones con servicios externos (`RI-01` a `RI-09`) | Ayuda a medir el trabajo de conectar el sistema con mapas, GPS, correo y tiendas |
| [[04b-Declaracion-Alcance]] | Qué incluye el proyecto, el límite de 6 meses y la lista de tareas (EDT `1.1`–`1.7`) | Es la lista de entregables que convertimos en actividades del calendario |
| [[04c-Modelo-Ciclo-Vida]] | Trabajo en paralelo (Rama 1: Collar/Firmware; Rama 2: App/Web/Servidor) | Nos indica qué tareas se hacen al mismo tiempo y cuáles dependen de otras |
| [[05a-Intro-Gestion-Riesgos]] + **Registro de Riesgos** | Problemas que podrían ocurrir | Nos dice cuánto dinero extra reservar por si algo sale mal |
| Issues (`label:actividad`) + vista **Roadmap** | Calendario con fechas, tiempos PERT y tareas críticas | Muestra el cronograma paso a paso del proyecto |
| [[06b-Presupuesto-Curva-S]] | Costos, dinero de respaldo y gasto por semana | Muestra cuánto cuesta el proyecto y cómo se gasta el dinero en el tiempo |

---

### 2. Adaptación de las normas (*tailoring*)

#### 2.1 ISO/IEC/IEEE 12207:2017 — Planificación (6.3.1) y Control (6.3.2)
En el Paso 4 definimos *qué* íbamos a construir (`6.3.1.3 a)`). Ahora definimos *cuánto tiempo, esfuerzo y dinero* nos va a tomar (`6.3.1.3 b)`), y dejamos lista la curva de gastos (`6.3.2.3 b)`) para controlar el proyecto cuando arranque. No aplicamos las partes de "iniciar el trabajo real" ni "medir avances reales" porque en esta entrega estamos preparando el plan y la oferta antes de empezar a programar.

| Parte de la norma ISO/IEC/IEEE 12207:2017 | ¿Se usa? | ¿Por qué? |
| ------ | ------ | ------ |
| **6.3.1.3 b) tarea 1:** *"Definir y mantener un cronograma del proyecto basado en los objetivos de gestión y técnicos, y en las estimaciones de trabajo"* | **Sí** | Para organizar todas las tareas de la EDT en un calendario de 6 meses usando tiempos PERT y detectando las tareas que no se pueden atrasar (ruta crítica). |
| **6.3.1.3 b) tarea 2:** *"Definir los logros del proyecto y los criterios de entrada y salida de las etapas"* | **Sí** | Para marcar puntos clave de control (hitos), como terminar el diseño, recibir los collares, unir el collar con la app y lanzar la versión 1.0. |
| **6.3.1.3 b) tarea 3:** *"Definir y mantener las estimaciones de costo y esfuerzo del proyecto"* | **Sí** | Para calcular las horas de trabajo usando dos métodos (**FPA** y **Planning Poker**) y sumar el costo del equipo, los collares y los fondos de emergencia. |
| **6.3.1.3 b) tarea 4:** *"Identificar y planificar los recursos necesarios para el proyecto, incluyendo personal, instalaciones, herramientas y sistemas habilitantes"* | **Sí** | Para repartir el trabajo entre los 5 integrantes del equipo y asegurar los equipos de prueba y el lote inicial de collares GPS. |
| **6.3.1.3 b) tarea 5:** *"Identificar las interacciones con otras organizaciones y los requisitos de adquisición"* | **Sí (acotada)** | Para incluir en el calendario y presupuesto la compra de los collares comerciales (`6.1.1`) y las cuentas de Google Play, App Store y mapas. |
| **6.3.1.3 b) tarea 6:** *"Generar y comunicar el plan consolidado para la ejecución del proyecto"* | **Parcial** | Dejamos listos el cronograma y el presupuesto aquí para luego unirlos dentro del Plan de Gestión completo (`[[08a-PMP]]`) en el Paso 8. |
| **6.3.1.3 c) Activar el proyecto** | **No** | Porque aún no hemos firmado contrato ni iniciado la construcción real del software. |
| **6.3.2.3 b) Evaluar el proyecto** — tarea 1: *"Evaluar el alineamiento del avance del proyecto con los planes y cronogramas"* | **Parcial** | Solo dibujamos la línea base de gastos esperados (**Curva S**); cuando el proyecto inicie, servirá para comparar lo planeado contra lo gastado. |

#### 2.2 CMMI — Prácticas de organización (GG 2)
Aplicamos **GG 2** para que nuestras estimaciones sean ordenadas, claras y revisadas por todo el equipo:

| Práctica CMMI | ¿Qué pide? | ¿Cómo lo hacemos en PetTracker? |
| ------ | ------ | ------ |
| **GP 2.2 Planificar el proceso** | Tener un orden de trabajo | Seguimos 4 pasos: adaptar normas → calcular horas (FPA y Planning Poker) → armar calendario (PERT) → calcular presupuesto (Curva S). |
| **GP 2.3 Proveer recursos** | Tener herramientas listas | Usamos GitHub (Issues, Project *Roadmap*, Wiki), un archivo de Excel para los cálculos y los documentos de pasos anteriores. |
| **GP 2.4 Asignar responsabilidades** | Definir quién lidera | Un integrante distinto al líder del Paso 5 coordina este paso y guía las votaciones con todo el equipo. |
| **GP 2.6 Administrar la configuración** | Guardar versiones oficiales | El archivo de Excel, las actividades del *Roadmap* y la página del presupuesto quedan guardados como versión oficial en GitHub. |
| **GP 2.7 Identificar e involucrar a los interesados** | Contar con las personas clave | Participan los 5 integrantes del equipo en las estimaciones, y consultamos al profesor o monitor si hay dudas de alcance. |
| **GP 2.10 Revisar el estado con la alta gerencia** | Revisar antes de entregar | Revisamos entre todos que las horas, las fechas y el dinero cuadren antes de presentar la propuesta final. |

*No aplicamos:* **GP 2.1** (políticas de empresa), **GP 2.5** (capacitación extra, porque el equipo ya sabe usar estas técnicas) ni **GP 2.8 / GP 2.9** (auditorías durante la ejecución).

#### 2.3 CMMI — Área de Planificación del Proyecto (PP)
Aquí ejecutamos a fondo los objetivos **SG 1** (estimar) y **SG 2** (armar el plan):

| Práctica CMMI | Decisión | ¿Cómo lo aplicamos? |
| ------ | ------ | ------ |
| **SG 1 Establecer estimaciones** | **Sí** | Calculamos el tamaño, las horas y el costo del proyecto. |
| **SP 1.1 Estimar el alcance del proyecto** | **Ya hecho** | Viene de la lista de tareas de `[[04b-Declaracion-Alcance]]`. |
| **SP 1.2 Estimar atributos de las tareas y de los productos** | **Sí** | Medimos el tamaño funcional con **FPA** (contando datos, pantallas, reportes y conexiones) y la dificultad relativa con **Planning Poker**. |
| **SP 1.3 Definir el ciclo de vida del proyecto** | **Ya hecho** | Viene de `[[04c-Modelo-Ciclo-Vida]]` (trabajo en paralelo entre collar y aplicación). |
| **SP 1.4 Estimar esfuerzo y costo del proyecto** | **Sí** | Convertimos los puntos obtenidos en horas de trabajo y dinero, sumando la compra de collares y los fondos de emergencia. |
| **SG 2 Desarrollar el plan de proyecto** | **Sí** | Convertimos las horas y costos en un calendario y presupuesto realistas. |
| **SP 2.1 Establecer el cronograma y el presupuesto** | **Sí** | Calculamos tiempos con **PERT**, encontramos la **ruta crítica** dentro de los 6 meses y armamos la **Curva S** de gastos. |
| **SP 2.2 Identificar los riesgos del proyecto** | **Ya hecho** | Viene del Paso 5 (`[[05a-Intro-Gestion-Riesgos]]`) y define cuánto dinero guardamos de respaldo. |
| **SP 2.3 Planificar la administración de datos** | **Parcial** | Definimos cómo guardar y conectar los datos en GitHub y Excel para no perder trazabilidad. |
| **SP 2.4 Planificar recursos necesarios** | **Sí** | Repartimos las horas semanales entre los 5 integrantes para que nadie quede sobrecargado y programamos la compra de collares. |
| **SP 2.5, SP 2.6, SP 2.7 y SG 3** | **No** | No incluimos planes de capacitación ni comunicación externa; el documento final del plan (PMP) se arma en el Paso 8. |

---

### 3. ¿Cómo lo llevó a cabo el equipo?

Primero, con el alcance, el ciclo de vida y los riesgos ya aprobados, el líder asignado para este paso organizó la sesión de trabajo y preparó el Excel de cálculos y el tablero de GitHub (**GG 2**, **GP 2.2**, **GP 2.3**, **GP 2.4**).

Luego, para saber cuántas horas de trabajo necesitamos (**ISO 6.3.1.3 b) tarea 3**, **CMMI SP 1.2**, **SP 1.4**), usamos dos métodos distintos para comprobar que no nos quedáramos cortos:
1. **Puntos de Función (FPA):** Contamos todas las tablas de datos, conexiones externas, entradas de información, alertas y consultas del sistema, y les dimos mayor peso por la dificultad técnica del collar IoT, el modo sin internet (*offline*) y las geocercas.
2. **Planning Poker:** Los 5 integrantes votamos con cartas de Fibonacci qué tan difícil era cada requisito y cada tarea técnica hasta ponernos de acuerdo.

Después, para armar el calendario (**ISO 6.3.1.3 b) tareas 1, 2, 4, 5**, **CMMI SP 2.1**, **SP 2.4**), convertimos las tareas en actividades dentro de GitHub (`Roadmap`), respetando que el software del collar y la aplicación móvil se desarrollan al mismo tiempo y luego se unen para las pruebas finales. Calculamos el tiempo esperado de cada tarea con **PERT** (mejor caso, caso normal y peor caso) e identificamos la **ruta crítica** para asegurar que todo termine en **26 semanas (6 meses)**.

Por último, calculamos el costo del equipo y de los collares comerciales, sumando dos colchones financieros en `[[06b-Presupuesto-Curva-S]]`: una **reserva de contingencia** (para los riesgos que ya conocemos) y una **reserva de gestión** (para sorpresas imprevistas). Con eso dibujamos la **Curva S** de gastos acumulados (**ISO 6.3.2.3 b)**) y revisamos entre todos que los números tuvieran sentido (**GP 2.6**, **GP 2.10**).

---

## Estimación de esfuerzos (FPA + Planning Poker)

_Desarrollar en una hoja de cálculo externa (Excel/Sheets) y adjuntarla
arrastrándola a este editor. Debajo, agregar la tabla-resumen con los
resultados finales de ambas técnicas._

### Resumen de resultados

| Técnica | Resultado | Observaciones |
|---|---|---|
| FPA | **268 puntos sin ajustar → 327 puntos ajustados (≈ 2.289 horas de trabajo)** | Contamos 7 grupos de datos propios, 3 conexiones externas, 19 entradas de datos, 13 reportes/alertas y 10 consultas. Como el sistema requiere telemetría cada 30 s, guardado *offline* de 180 posiciones y alertas rápidas ($\le 2\text{ s}$), aplicamos un factor de dificultad de **1,22** y **7 horas por punto**. |
| Planning Poker | **156 Story Points (≈ 2.340 horas de trabajo)** | Entre los 5 integrantes votamos la dificultad de los 32 requisitos funcionales y las tareas de gestión, compra de collares, pruebas y lanzamiento. Equivale a **26 semanas (6 meses)** trabajando **90 horas semanales** entre todo el equipo. Ambos métodos dan resultados casi iguales (diferencia de solo **2,2 %**). |

[Estimacion-Esfuerzos-PetTracker.xlsx](https://github.com/user-attachments/files/35818316/Estimacion-Esfuerzos-PetTracker.xlsx)




> El cronograma (hitos, actividades, PERT, ruta crítica) se gestiona en
> el Project del equipo, vista "Roadmap". El presupuesto y la curva S
> se documentan en [[06b-Presupuesto-Curva-S]].