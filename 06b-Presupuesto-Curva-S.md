# Paso 6.2 — Presupuesto y Curva S

Este presupuesto aplica la tarea 3 de `6.3.1.3 b)` de ISO/IEC/IEEE 12207:2017 (*"Define the costs and plan a budget."*) y CMMI **SP 1.4** y **SP 2.1**, según el *tailoring* de [[06a-Intro-Estimacion]]. Parte de las **2.340 horas-persona** adoptadas como línea base de esfuerzo (Planning Poker) y del cronograma de 26 semanas de la vista *Roadmap*.

**Supuestos del presupuesto**
* Cinco integrantes con dedicación parcial de **18 h/semana** cada uno (90 h/semana en total), constante durante las 26 semanas: $5 \times 18 \times 26 = 2.340$ horas-persona.
* Meses del proyecto: mes 1 (semanas 1–4), mes 2 (5–8), mes 3 (9–13), mes 4 (14–18), mes 5 (19–22) y mes 6 (23–26).
* Los costos recurrentes después de la entrega (servidores, planes de datos, licencias y renovación de cuentas) quedan fuera, como dice [[04b-Declaracion-Alcance]] §4.

---

## 1. Costo base: $139.930.000 COP

### 1.1 Talento humano: $126.360.000 COP

| Rol | Integrante | Horas (18 h × 26 sem) | Tarifa (COP/h) | Costo (COP) |
| --- | --- | ---: | ---: | ---: |
| Gerencia de proyecto y arquitectura | `@Gmiercrack` | 468 | $62.000 | $29.016.000 |
| Firmware / IoT | `@Jmedinabe` | 468 | $58.000 | $27.144.000 |
| Backend / plataforma | `@elhalconsas` | 468 | $54.000 | $25.272.000 |
| App móvil y UX | `@MasterJeremito54` | 468 | $50.000 | $23.400.000 |
| Calidad y seguridad | `@manuelrestrepo23` | 468 | $46.000 | $21.528.000 |
| **Total** | | **2.340** | *(media $54.000)* | **$126.360.000** |

### 1.2 Hardware del proveedor (`Adquisición 6.1.1`): $9.900.000 COP

| Concepto | Cantidad | Valor unitario | Costo (COP) | Cuándo se compra |
| --- | ---: | ---: | ---: | --- |
| Collares para desarrollo de firmware (con SDK) | 5 | $220.000 | $1.100.000 | Mes 2 |
| Collares para verificación, integración y pruebas de campo | 10 | $220.000 | $2.200.000 | Mes 2 |
| Lote inicial entregado al cliente con el firmware v1.0 | 30 | $220.000 | $6.600.000 | Mes 4 (aceptado antes de la integración, como exige [[04c-Modelo-Ciclo-Vida]]) |
| **Total** | **45** | | **$9.900.000** | |

### 1.3 Infraestructura y servicios durante el proyecto: $3.670.000 COP

| Concepto | Costo (COP) | Meses |
| --- | ---: | --- |
| Nube para desarrollo, *staging* y pruebas (`EDT 1.1.6`) | $1.800.000 | 1–6 ($300.000/mes) |
| Planes SIM M2M para los collares de prueba | $900.000 | 2–6 ($180.000/mes) |
| Cuentas de desarrollador de Google Play y App Store (`RI-08`) | $500.000 | 5 |
| Cuotas de APIs de mapas y notificaciones en pruebas (`RI-03`, `RI-04`) | $470.000 | 3–5 |
| **Total** | **$3.670.000** | |

**Costo base = $126.360.000 + $9.900.000 + $3.670.000 = $139.930.000 COP.**

---

## 2. Reservas

| Concepto | Valor | Justificación |
| --- | --- | --- |
| Reserva de contingencia | **$13.993.000 COP** *(10 % del costo base)* | Cubre los riesgos **conocidos** de exposición alta (6–9) del Registro de Riesgos ([[05a-Intro-Gestion-Riesgos]] §3.4). Su valor sale de estimar cuánto costaría activar el plan de contingencia de cada uno (tabla 2.1). Forma parte de la línea base del presupuesto y la aprueba la autoridad de aceptación (05a §3.5). |
| Reserva de gestión | **$6.996.500 COP** *(5 % del costo base)* | Cubre imprevistos **no identificados** hoy (por ejemplo, cambios de tarifas de servicios externos o nuevas exigencias de las tiendas de aplicaciones). No entra en la curva S y solo se usa con aprobación formal del cliente. |

### 2.1 De dónde sale la reserva de contingencia

| Categoría de riesgo (05a §3.3) | Riesgos (exposición P × I) | Qué cubre si se activa la contingencia | Costo (COP) | Mes |
| --- | --- | --- | ---: | --- |
| C1. Proveedor y hardware del collar | `[RSG-01]` (6) | Activar el proveedor alterno precalificado: recomprar 20 collares ($4.400.000) con envío urgente ($413.000) | $4.813.000 | 4 |
| C2. Energía y firmware | `[RSG-02]` (9), `[RSG-14]` (6) | 70 h extra para rediseñar los ciclos de reporte si no se alcanzan 24 h + 6 h | $3.780.000 | 3–4 |
| C6. Integración | `[RSG-11]` (6), `[RSG-10]` (6) | 60 h extra para corregir fallos de protocolo, sincronización u OTA y repetir pruebas | $3.240.000 | 5 |
| C3. Conectividad y posicionamiento | `[RSG-03]` (6), `[RSG-04]` (6) | 40 h extra de pruebas de campo y ajuste de geocercas para evitar falsas alertas | $2.160.000 | 5 |
| **Total** | | | **$13.993.000** | |

> Las horas extra se valoran a la tarifa media de $54.000/h. Los demás riesgos de exposición alta (`[RSG-05]`, `[RSG-06]`, `[RSG-07]`, `[RSG-08]` y `[RSG-13]`) tienen contingencias que no requieren dinero adicional (cláusulas del contrato, margen de 2 semanas antes de la entrega o rediseño dentro de las horas planificadas). `[RSG-16]` (exposición 3) se transfiere al proveedor mediante la garantía de reposición, y el sobrecosto aceptado de `[RSG-15]` (exposición 2) se cubre con el saldo que quede de esta reserva.

**Línea base del presupuesto** = costo base + contingencia = **$153.923.000 COP**.
**Presupuesto total** = línea base + reserva de gestión = **$160.919.500 COP**.

---

## 3. Curva S

Costo planeado por mes y acumulado, construido con el cronograma de la vista *Roadmap* y las tablas anteriores. Es la línea base de valor planificado (PV) contra la que se medirán las variaciones durante la ejecución (`6.3.2.3 b) 3)`).

| Periodo | Entregables EDT en curso | Talento humano | Hardware | Infraestructura | Contingencia | Costo mensual | Costo acumulado | % acumulado |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Mes 1** *(sem 1–4)* | `1.1` Gestión, `1.2` Requisitos, `1.3` Arquitectura | $19.440.000 | $0 | $300.000 | $0 | $19.740.000 | $19.740.000 | 12,8 % |
| **Mes 2** *(sem 5–8)* | `1.4.1` Compra de collares de desarrollo y pruebas; inicio de `1.4` y `1.5` | $19.440.000 | $3.300.000 | $480.000 | $0 | $23.220.000 | $42.960.000 | 27,9 % |
| **Mes 3** *(sem 9–13)* | `1.4.3–1.4.4` Firmware; `1.5.1–1.5.4` Backend y app | $24.300.000 | $0 | $637.000 | $1.890.000 | $26.827.000 | $69.787.000 | 45,3 % |
| **Mes 4** *(sem 14–18)* | `1.4.2` Aceptación del lote inicial, `1.4.5` OTA, `1.5.5–1.5.7` Visor, panel y soporte, `1.6.1–1.6.3` Verificación | $24.300.000 | $6.600.000 | $637.000 | $6.703.000 | $38.240.000 | $108.027.000 | 70,2 % |
| **Mes 5** *(sem 19–22)* | `1.6.4` Integración E2E, `1.6.5` Validación en campo | $19.440.000 | $0 | $1.136.000 | $5.400.000 | $25.976.000 | $134.003.000 | 87,1 % |
| **Mes 6** *(sem 23–26)* | `1.7` Despliegue v1.0, tiendas, carga del lote inicial y cierre | $19.440.000 | $0 | $480.000 | $0 | $19.920.000 | **$153.923.000** | **100,0 %** |
| **Total** | | **$126.360.000** | **$9.900.000** | **$3.670.000** | **$13.993.000** | **$153.923.000** | | |

> La gestión del proyecto (`1.1`: seguimiento, riesgos y configuración) continúa todos los meses dentro de las horas de talento humano. La reserva de gestión ($6.996.500 COP) no se incluye en la curva; al sumarla, el presupuesto total es de **$160.919.500 COP**.

<img width="1500" height="810" alt="Curva-S-PetTracker" src="https://github.com/user-attachments/assets/2c752eb9-a4ef-4125-862f-10191c009277" />


---

## 4. Resumen del trabajo en GitHub Projects

El cronograma de **PetTracker v1.0** está en el Project del equipo (vista *Roadmap*): **6 Milestones** (M1 a M6, que siguen las etapas del ciclo de vida; sus paquetes de la EDT, semana y criterio de cierre están en [[06a-Intro-Estimacion]] §4) y **20 actividades** `[ACT-01]`–`[ACT-20]` (`label:actividad`) a lo largo de **26 semanas**, con **2.340 horas-persona** en total.

* **Trabajo en paralelo.** El Milestone M1 cierra la línea base, la infraestructura y la arquitectura en la semana 4. Desde ahí el cronograma se divide en dos ramas, como en el ciclo de vida concurrente:
  * **Rama 1 (`1.4` Collar y firmware):** compra y aceptación de los collares (`6.1.1`, M2) y firmware (reporte cada 30 s, modo de ahorro bajo el 15 %, memoria offline de 180 registros FIFO, sincronización en $\le 60$ s y OTA) (M3). Cierra en la semana 18.
  * **Rama 2 (`1.5` Plataforma, app y web):** backend con TLS 1.3 y AES-256, motor de geocercas y alertas ($\le 2$ s), app en React Native, visor web de enlaces temporales y panel administrativo (M4). Cierra en la semana 18.
  * **Convergencia y cierre (`1.6` y `1.7`):** integración extremo a extremo (`1.6.4`, M5) hasta la semana 22; validación en campo (`1.6.5`), despliegue v1.0, publicación en las tiendas y carga del firmware en el lote inicial (M6) hasta la semana 26.
* **PERT.** Cada `[ACT-XX]` tiene en su issue la estimación optimista ($O$), más probable ($M$) y pesimista ($P$) en días, el tiempo esperado $t_e = \frac{O + 4M + P}{6}$, la desviación estándar $\sigma = \frac{P - O}{6}$, las predecesoras, los tiempos más tempranos y más tardíos, la holgura y la semana de inicio y fin.
* **Ruta crítica (`label:ruta-critica`).** Las actividades con holgura cero forman la cadena: arquitectura y protocolo IoT (`[ACT-03]`) → kits de desarrollo y validación del SDK (`[ACT-05]`) → firmware offline (180 registros) y sincronización ($\le 60$ s) → verificación del firmware y pruebas de autonomía (24 h + 6 h) (`[ACT-10]`) → integración extremo a extremo (`[ACT-16]`) → validación en campo (`[ACT-17]`) → carga del firmware en el lote inicial y liberación v1.0. Depende del SDK del proveedor del collar (`[RSG-01]`), por eso los riesgos C1 tienen la mayor parte de la contingencia. La aceptación del lote inicial (`[ACT-06]`) tiene holgura porque termina antes de que acabe la verificación del firmware.

**Conclusión.** La carga del equipo se mantiene constante en 90 h/semana; el costo mensual sube en los meses 3 y 4 porque esos meses tienen cinco semanas, se compra el lote inicial y se concentra la contingencia de firmware y del proveedor, y baja al final, cuando solo quedan el despliegue y el cierre. El cronograma y la curva S coinciden mes a mes y terminan en la semana 26 con **$153.923.000 COP** de línea base.
