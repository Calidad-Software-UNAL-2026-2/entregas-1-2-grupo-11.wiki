# Paso 6.2 — Presupuesto y Curva S

Este presupuesto aplica la tarea 3 de `6.3.1.3 b)` de ISO/IEC/IEEE 12207:2017 (*"Define the costs and plan a budget."*) y CMMI **SP 1.4** y **SP 2.1**, según el *tailoring* de [[06a-Intro-Estimacion]]. Parte de las **2.340 horas-persona** adoptadas como línea base de esfuerzo (Planning Poker) y del cronograma de 26 semanas de la vista *Roadmap*.

**Supuestos del presupuesto**
* Cinco integrantes con **dedicación variable**: en promedio 18 h/semana cada uno (90 h/semana de equipo, $5 \times 18 \times 26 = 2.340$ horas-persona), con picos de hasta 40 h/semana en las etapas de desarrollo y menos al final. Con 18 h/semana fijas no caben las esperas externas (kits, lote, beta, tiendas) y la ruta crítica pasaría de 182 días. Las horas de cada integrante y de cada mes salen del cronograma (hojas `6_PERT_CPM` y `7_Horas_por_Mes` del libro de cálculo).
* Meses del proyecto: mes 1 (semanas 1–4), mes 2 (5–8), mes 3 (9–13), mes 4 (14–18), mes 5 (19–22) y mes 6 (23–26).
* Los costos recurrentes después de la entrega (servidores, planes de datos, licencias y renovación de cuentas) quedan fuera, como dice [[04b-Declaracion-Alcance]] Sección 4.

---

## 1. Costo base: $140.400.000 COP

### 1.1 Talento humano: $126.830.000 COP

| Rol | Integrante | Horas (según cronograma) | Promedio h/semana | Tarifa (COP/h) | Costo (COP) |
| --- | --- | ---: | ---: | ---: | ---: |
| Gerencia de proyecto y arquitectura | `@Gmiercrack` | 480,0 | 18,5 | $62.000 | $29.760.000 |
| Firmware / IoT | `@Jmedinabe` | 452,5 | 17,4 | $58.000 | $26.245.000 |
| Backend / plataforma | `@elhalconsas` | 542,5 | 20,9 | $54.000 | $29.295.000 |
| App móvil y UX | `@MasterJeremito54` | 435,0 | 16,7 | $50.000 | $21.750.000 |
| Calidad y seguridad | `@manuelrestrepo23` | 430,0 | 16,5 | $46.000 | $19.780.000 |
| **Total** | | **2.340** | **90** | *(media $54.200)* | **$126.830.000** |

> Las horas por integrante salen de las actividades que lidera o apoya en el cronograma (hoja `6_PERT_CPM`, "Carga por persona").

### 1.2 Hardware del proveedor (`Adquisición 6.1.1`): $9.900.000 COP

| Concepto | Cantidad | Valor unitario | Costo (COP) | Cuándo se compra |
| --- | ---: | ---: | ---: | --- |
| Collares para desarrollo de firmware (con SDK) | 5 | $220.000 | $1.100.000 | Mes 2 |
| Collares para verificación, integración y pruebas de campo | 10 | $220.000 | $2.200.000 | Mes 2 |
| Lote inicial entregado al cliente con el firmware v1.0 | 30 | $220.000 | $6.600.000 | Mes 3 (llega y se acepta en [ACT-06], antes de la integración, como exige [[04c-Modelo-Ciclo-Vida]]) |
| **Total** | **45** | | **$9.900.000** | |

### 1.3 Infraestructura y servicios durante el proyecto: $3.670.000 COP

| Concepto | Costo (COP) | Meses |
| --- | ---: | --- |
| Nube para desarrollo, *staging* y pruebas (`EDT 1.1.6`) | $1.800.000 | 1–6 ($300.000/mes) |
| Planes SIM M2M para los collares de prueba | $900.000 | 2–6 ($180.000/mes) |
| Cuentas de desarrollador de Google Play y App Store (`RI-08`) | $500.000 | 5 |
| Cuotas de APIs de mapas y notificaciones en pruebas (`RI-03`, `RI-04`) | $470.000 | 3–5 |
| **Total** | **$3.670.000** | |

**Costo base = $126.830.000 + $9.900.000 + $3.670.000 = $140.400.000 COP.**
---

## 2. Reservas

| Concepto | Valor | Justificación |
| --- | --- | --- |
| Reserva de contingencia | **$14.027.000 COP** *(≈ 10 % del costo base)* | Cubre los riesgos **conocidos** de exposición alta (6–9) del Registro de Riesgos ([[05a-Intro-Gestion-Riesgos]] Secció n3.4). Su valor sale de estimar cuánto costaría activar el plan de contingencia de cada uno (tabla 2.1). Forma parte de la línea base del presupuesto y la aprueba la autoridad de aceptación (05a Sección 3.5). |
| Reserva de gestión | **$7.020.000 COP** *(5 % del costo base)* | Cubre imprevistos **no identificados** hoy (por ejemplo, cambios de tarifas de servicios externos o nuevas exigencias de las tiendas de aplicaciones). No entra en la curva S y solo se usa con aprobación formal del cliente. |

### 2.1 De dónde sale la reserva de contingencia

| Categoría de riesgo (05a Sección 3.3) | Riesgos (exposición P × I) | Qué cubre si se activa la contingencia | Costo (COP) | Mes |
| --- | --- | --- | ---: | --- |
| C1. Proveedor y hardware del collar | `[RSG-01]` (6) | Activar el proveedor alterno precalificado: recomprar 20 collares ($4.400.000) con envío urgente ($413.000) | $4.813.000 | 3 |
| C2. Energía y firmware | `[RSG-02]` (9), `[RSG-14]` (6) | 70 h extra para rediseñar los ciclos de reporte si no se alcanzan 24 h + 6 h | $3.794.000 | 3–4 |
| C6. Integración | `[RSG-11]` (6), `[RSG-10]` (6) | 60 h extra para corregir fallos de protocolo, sincronización u OTA y repetir pruebas | $3.252.000 | 4 |
| C3. Conectividad y posicionamiento | `[RSG-03]` (6), `[RSG-04]` (6) | 40 h extra de pruebas de campo y ajuste de geocercas para evitar falsas alertas | $2.168.000 | 5 |
| **Total** | | | **$14.027.000** | |

> Las horas extra se valoran a la tarifa media de $54.200/h. Los meses siguen el cronograma: el lote se acepta en el mes 3 (C1), el firmware y su verificación terminan en el mes 4 (C2) y la integración extremo a extremo cae al final del mes 4 (C6). Los demás riesgos de exposición alta (`[RSG-05]`, `[RSG-06]`, `[RSG-07]`, `[RSG-08]` y `[RSG-13]`) tienen contingencias que no requieren dinero adicional (cláusulas del contrato, margen de 2 semanas antes de la entrega o rediseño dentro de las horas planificadas). `[RSG-16]` (exposición 3) se transfiere al proveedor mediante la garantía de reposición, y el sobrecosto aceptado de `[RSG-15]` (exposición 2) se cubre con el saldo que quede de esta reserva.

**Línea base del presupuesto** = costo base + contingencia = **$154.427.000 COP**.
**Presupuesto total** = línea base + reserva de gestión = **$161.447.000 COP**.

---

## 3. Curva S

Costo planeado por mes y acumulado, construido con el cronograma de la vista *Roadmap* y las tablas anteriores. Es la línea base de valor planificado (PV) contra la que se medirán las variaciones durante la ejecución (`6.3.2.3 b) 3)`).

| Periodo | Actividades en curso (cronograma) | Talento humano | Hardware | Infraestructura | Contingencia | Costo mensual | Costo acumulado | % acumulado |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Mes 1** *(sem 1–4, 1–28 feb)* | Línea base, infraestructura, arquitectura, selección de proveedor y diseño de plataforma (`[ACT-01]`–`[ACT-04]`, `[ACT-11]`); pedido de kits (`[ACT-05]`) | $23.897.000 | $0 | $300.000 | $0 | $24.197.000 | $24.197.000 | 15,7 % |
| **Mes 2** *(sem 5–8, 1–28 mar)* | Llegada de kits y compra de 15 collares (`[ACT-05]`), diseño e inicio del firmware (`[ACT-07]`, `[ACT-08]`), backend y app (`[ACT-12]`, `[ACT-13]`) | $38.549.000 | $3.300.000 | $480.000 | $0 | $42.329.000 | $66.526.000 | 43,1 % |
| **Mes 3** *(sem 9–13, 29 mar–2 may)* | Firmware (`[ACT-08]`), cierre de backend y app, inicio de visor y panel (`[ACT-14]`), lote inicial aceptado (`[ACT-06]`) | $41.398.000 | $6.600.000 | $637.000 | $6.710.000 | $55.345.000 | $121.871.000 | 78,9 % |
| **Mes 4** *(sem 14–18, 3 may–6 jun)* | OTA (`[ACT-09]`), verificación de firmware y plataforma (`[ACT-10]`, `[ACT-15]`), integración E2E (`[ACT-16]`) | $14.015.000 | $0 | $637.000 | $5.149.000 | $19.801.000 | $141.672.000 | 91,7 % |
| **Mes 5** *(sem 19–22, 7 jun–4 jul)* | Validación en campo y beta de 14 días (`[ACT-17]`), despliegue y carga del lote (`[ACT-19]`), inicio de publicación en tiendas (`[ACT-18]`) | $5.827.000 | $0 | $1.136.000 | $2.168.000 | $9.131.000 | $150.803.000 | 97,6 % |
| **Mes 6** *(sem 23–26, 5 jul–1 ago)* | Publicación v1.0 (`[ACT-18]`) y cierre contractual (`[ACT-20]`, cierre esperado 18 jul); margen de 14 días hasta el 1 ago | $3.144.000 | $0 | $480.000 | $0 | $3.624.000 | **$154.427.000** | **100,0 %** |
| **Total** | | **$126.830.000** | **$9.900.000** | **$3.670.000** | **$14.027.000** | **$154.427.000** | | |

> La gestión del proyecto (`1.1`: seguimiento, riesgos y configuración) continúa todos los meses dentro de las horas de talento humano. El talento humano de cada mes sale de las horas que el cronograma ubica en ese mes, valoradas a la tarifa de quienes ejecutan cada actividad (hoja 7_Horas_por_Mes). El gasto se concentra en los meses 2 y 3, cuando corren en paralelo el firmware, el backend y la app; al final quedan la validación, la publicación y el cierre, que son sobre todo esperas. La reserva de gestión ($7.020.000 COP) no se incluye en la curva; al sumarla, el presupuesto total es de **$161.447.000 COP**.

<img width="1500" height="810" alt="Curva-S-PetTracker" src="https://github.com/user-attachments/assets/5407eff4-8fcb-4c10-a53f-fb57e6efc781" />


---

## 4. Resumen del trabajo en GitHub Projects

El cronograma de **PetTracker v1.0** está en el Project del equipo (vista *Roadmap*): **6 Milestones** (M1 a M6, que siguen las etapas del ciclo de vida) y **20 actividades** `[ACT-01]`–`[ACT-20]` (`label:actividad`) a lo largo de **26 semanas**, con **2.340 horas-persona** en total. El detalle de cada hito y actividad está en [[06a-Intro-Estimacion]] Sección 4.

* **Trabajo en paralelo.** El Milestone M1 (`[ACT-01]`–`[ACT-03]`) cierra la línea base, la infraestructura y la arquitectura. Desde ahí el cronograma se divide en dos ramas, como en el ciclo de vida concurrente:
  * **Rama 1 (M2 y M3):** selección del proveedor, kits de desarrollo y aceptación del lote inicial (`[ACT-04]`–`[ACT-06]`, proceso `6.1.1`), y firmware con reporte cada 30 s, modo de ahorro bajo el 15 %, memoria offline de 180 registros FIFO, sincronización en $\le 60$ s y OTA con *rollback*, hasta su verificación (`[ACT-07]`–`[ACT-10]`).
  * **Rama 2 (M4):** diseño, backend con TLS 1.3 y AES-256, motor de geocercas y alertas ($\le 2$ s), app en React Native, visor web de enlaces temporales y panel administrativo, hasta su verificación (`[ACT-11]`–`[ACT-15]`).
  * **Convergencia y cierre (M5 y M6):** la integración extremo a extremo (`[ACT-16]`) necesita el lote aceptado (`[ACT-06]`), el firmware verificado (`[ACT-10]`) y la plataforma verificada (`[ACT-15]`). Le siguen la validación en campo (`[ACT-17]`), la publicación en las tiendas (`[ACT-18]`), el despliegue y la carga del lote inicial (`[ACT-19]`) y el cierre contractual (`[ACT-20]`).
* **PERT.** Cada `[ACT-XX]` tiene en su issue O, M y P en días calendario, el tiempo esperado $t_e = \frac{O + 4M + P}{6}$, la desviación estándar $\sigma = \frac{P - O}{6}$, ES/EF/LS/LF y la holgura. M sale de las horas de Planning Poker de cada actividad (dedicación variable, máx. 40 h/persona/semana) más las esperas externas (proveedor, beta de 14 días, revisión de tiendas, firma del cliente); O y P se ajustan según la exposición de los riesgos vinculados del Paso 5. Detalle en la hoja `6_PERT_CPM` del libro adjunto en [[06a-Intro-Estimacion]].
* **Ruta crítica (`label:ruta-critica`).** `[ACT-01]` → `[ACT-04]` → `[ACT-05]` → `[ACT-07]` → `[ACT-08]` → `[ACT-09]` → `[ACT-10]` → `[ACT-16]` → `[ACT-17]` → `[ACT-18]` → `[ACT-20]`. La manda el **collar**: selección del proveedor y espera de los kits (`[RSG-01]`), firmware con *buffer* offline y sincronización (`[RSG-02]`, `[RSG-14]`), OTA y prueba de autonomía, antes de la integración, la beta de 14 días y la publicación. Duración esperada: **167,8 días** (cierre esperado el 18 jul 2027) frente a un plazo de 182 días; σ de la ruta = 10,5 días; **probabilidad de cumplir el plazo ≈ 91 %**. La rama de plataforma (`[ACT-11]`–`[ACT-15]`) tiene 13,2 días de holgura. Por eso la mayor parte de la contingencia está en C1 (proveedor) y C2 (energía y firmware).

### Diagrama de red del cronograma (PERT/CPM)

Cada nodo muestra el tiempo esperado (TE) y la holgura (H) en días calendario. En rojo, la ruta crítica.

```mermaid
flowchart LR
  ACT01["ACT-01<br/>TE 7,2 · H 0,0"]
  ACT02["ACT-02<br/>TE 5,2 · H 30,0"]
  ACT03["ACT-03<br/>TE 8,3 · H 13,2"]
  ACT04["ACT-04<br/>TE 5,2 · H 0,0"]
  ACT05["ACT-05<br/>TE 25,2 · H 0,0"]
  ACT06["ACT-06<br/>TE 42,0 · H 41,5"]
  ACT07["ACT-07<br/>TE 11,7 · H 0,0"]
  ACT08["ACT-08<br/>TE 51,8 · H 0,0"]
  ACT09["ACT-09<br/>TE 6,8 · H 0,0"]
  ACT10["ACT-10<br/>TE 13,2 · H 0,0"]
  ACT11["ACT-11<br/>TE 13,7 · H 13,2"]
  ACT12["ACT-12<br/>TE 48,2 · H 13,2"]
  ACT13["ACT-13<br/>TE 49,3 · H 34,0"]
  ACT14["ACT-14<br/>TE 22,0 · H 13,2"]
  ACT15["ACT-15<br/>TE 8,5 · H 13,2"]
  ACT16["ACT-16<br/>TE 5,3 · H 0,0"]
  ACT17["ACT-17<br/>TE 17,3 · H 0,0"]
  ACT18["ACT-18<br/>TE 15,7 · H 0,0"]
  ACT19["ACT-19<br/>TE 5,2 · H 10,5"]
  ACT20["ACT-20<br/>TE 8,5 · H 0,0"]
  ACT01 --> ACT02
  ACT01 --> ACT03
  ACT01 --> ACT04
  ACT04 --> ACT05
  ACT05 --> ACT06
  ACT03 --> ACT07
  ACT05 --> ACT07
  ACT07 --> ACT08
  ACT08 --> ACT09
  ACT09 --> ACT10
  ACT03 --> ACT11
  ACT02 --> ACT12
  ACT11 --> ACT12
  ACT11 --> ACT13
  ACT12 --> ACT14
  ACT13 --> ACT15
  ACT14 --> ACT15
  ACT06 --> ACT16
  ACT10 --> ACT16
  ACT15 --> ACT16
  ACT16 --> ACT17
  ACT17 --> ACT18
  ACT17 --> ACT19
  ACT18 --> ACT20
  ACT19 --> ACT20
  classDef critica fill:#fecaca,stroke:#b91c1c,stroke-width:2px
  class ACT01,ACT04,ACT05,ACT07,ACT08,ACT09,ACT10,ACT16,ACT17,ACT18,ACT20 critica
```

**Ruta crítica:** ACT-01 → ACT-04 → ACT-05 → ACT-07 → ACT-08 → ACT-09 → ACT-10 → ACT-16 → ACT-17 → ACT-18 → ACT-20 · Duración esperada: 167,83 días (cierre esperado 18 jul 2027) · Probabilidad de cumplir el plazo de 182 días: ≈ 91 %.

**Conclusión.** El cronograma cierra en 167,8 días esperados (18 jul 2027), con 14 días de margen frente al plazo y ≈ 91 % de probabilidad de cumplirlo. La dedicación del equipo es variable: se concentra en los meses 2 y 3, cuando el firmware, el backend y la app avanzan en paralelo, y baja al final, cuando dominan las esperas de la beta, las tiendas y el cliente. Por eso la curva S sube rápido hasta el mes 3 (78,9 %) y luego se aplana, hasta los **$154.427.000 COP** de línea base en el mes 6.
