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
 
