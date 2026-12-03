# Paso 6.4 — Presupuesto y Curva S

## Reservas

| Concepto | Valor | Justificación |
|---|---|---|
| Reserva de contingencia | **$13.993.000 COP** *(10 % del costo base)* | Dinero separado para cubrir los riesgos que ya identificamos en el Paso 5 (por ejemplo: retrasos en la entrega de los collares comerciales, ajustes en el firmware para evitar falsas alertas de GPS/geocercas o correcciones tras las pruebas de batería y campo). Forma parte de la línea base del presupuesto (**$153.923.000 COP**). |
| Reserva de gestión | **$6.996.500 COP** *(5 % del costo base)* | Dinero extra reservado para imprevistos que no se pueden anticipar hoy (como cambios de tarifas de servicios externos o ajustes inesperados en las tiendas de aplicaciones). No entra en la Curva S y solo se usa con aprobación formal, llevando el presupuesto total a **$160.919.500 COP**. |

## Curva S

## Curva S

_Tabla y gráfico acumulado de costo planeado vs. tiempo (Línea Base del Presupuesto: **$153.923.000 COP**, correspondiente al costo base de $139.930.000 COP más la reserva de contingencia de $13.993.000 COP)._

| Periodo | Fases / Entregables EDT | Costo Mensual (COP) | Costo Acumulado — Curva S (COP) | % Acumulado |
|---|---|---:|---:|---:|
| **Mes 1** *(Sem 1–4)* | `1.1` Gestión, `1.2` Requisitos y `1.3` Arquitectura | $19.649.300 | $19.649.300 | 12,8 % |
| **Mes 2** *(Sem 5–8)* | `1.4.1–1.4.2` Compra de collares (`6.1.1`) + inicio Rama 1 y Rama 2 | $27.398.950 | $47.048.250 | 30,6 % |
| **Mes 3** *(Sem 9–13)* | `1.4` Firmware IoT + `1.5` Backend, App Móvil y Web | $32.698.250 | $79.746.500 | 51,8 % |
| **Mes 4** *(Sem 14–18)* | `1.4.5` OTA + `1.5.6–1.5.7` Panel Admin/Soporte + `1.6.1–1.6.3` Pruebas | $32.698.250 | $112.444.750 | 73,1 % |
| **Mes 5** *(Sem 19–22)* | `1.6.4` Integración E2E + `1.6.5` Validación en campo | $25.598.950 | $138.043.700 | 89,7 % |
| **Mes 6** *(Sem 23–26)* | `1.7` Despliegue `v1.0`, tiendas, carga lote inicial y cierre | $15.879.300 | **$153.923.000** | **100,0 %** |

> **Nota:** La reserva de gestión (**$6.996.500 COP**) no se incluye en la curva de avance mensual; al sumarla al final, el presupuesto total del proyecto es de **$160.919.500 COP**.

<img width="2100" height="1120" alt="Code_Generated_Image" src="https://github.com/user-attachments/assets/3813f2f5-fd20-4ba4-94d0-911ba788a718" />

## Resumen y conclusión del trabajo práctico en GitHub Projects

*Síntesis breve de lo desarrollado en el Project del equipo (cronograma, hitos, PERT, ruta crítica) para quien revise sin tener que interpretar todo directamente desde la herramienta.*

El cronograma operativo de **PetTracker v1.0** se construyó en **GitHub Projects (vista *Roadmap*)** organizando los 7 entregables de la EDT (`1.1` a `1.7`) en **7 Hitos (*Milestones*)** y actividades `[ACT-XX]` (`label:actividad`) distribuidas a lo largo de **26 semanas (6 meses)** para un total de **2.340 horas-persona**:

* **Hitos (*Milestones*) y trabajo en paralelo:** Los hitos `1.1` a `1.3` cierran la planificación, los requisitos y la arquitectura base en las primeras semanas. A partir de ahí, el cronograma se divide en dos ramas simultáneas según nuestro ciclo de vida concurrente:
  * **Rama 1 (`1.4` Collar y Firmware):** Compra y recepción de los collares GPS comerciales (`6.1.1`) y desarrollo del firmware embebido (reporte cada 30 s, modo ahorro $<15\%$, memoria *offline* de 180 registros FIFO, sincronización $\le 60\text{ s}$ y actualización remota OTA).
  * **Rama 2 (`1.5` Plataforma, App y Web):** Desarrollo del backend en la nube (TLS 1.3 / AES-256), motor de geocercas y alertas ($\le 2\text{ s}$), aplicación móvil en React Native (Android/iOS), enlace web temporal de búsqueda y panel administrativo.
  * **Convergencia y cierre (`1.6` y `1.7`):** Ambas ramas se unen en la **integración extremo a extremo (`1.6.4`)** y las **pruebas de campo (`1.6.5`)** (precisión $\le 10\text{ m}$ y usabilidad $\text{SUS} \ge 80$), cerrando en la Semana 26 con el **despliegue `v1.0`**, publicación en Google Play / App Store y carga de firmware en el lote inicial de collares.
* **Cálculo PERT:** Cada actividad `[ACT-XX]` tiene en su Issue los tiempos optimista ($O$), más probable ($M$) y pesimista ($P$) en días laborables, calculando su duración esperada con $t_e = \frac{O + 4M + P}{6}$ y su desviación estándar para absorber variaciones técnicas sin salir de las 26 semanas.
* **Ruta Crítica (`label:ruta-critica`):** El análisis de dependencias y holguras identificó como secuencia crítica (holgura cero) la cadena formada por: *arquitectura y protocolo IoT → criterios y compra/recepción del lote de collares comerciales (`6.1.1`) → firmware de memoria offline FIFO (180 reg.) y sincronización ($\le 60\text{ s}$) → pruebas de autonomía energética (24 h + 6 h) → integración extremo a extremo (E2E) → validación en campo → carga de firmware en lote inicial y liberación `v1.0`*.

**Conclusión:** El cronograma en el *Roadmap* mantiene balanceada la carga semanal de los 5 integrantes (90 h/semana en promedio), asegura que las dependencias físicas del collar comercial no retrasen el desarrollo de la aplicación móvil y coincide mes a mes con el avance financiero de la **Curva S** (**$153.923.000 COP** de línea base), garantizando la entrega completa dentro de los 6 meses acordados.
- 
