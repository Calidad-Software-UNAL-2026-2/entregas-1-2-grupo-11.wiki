# Entrega 2 · Paso 4a — Ciclo PDCA

> **Tipo de documento:** página de trabajo del equipo. Todo el Paso 4 se documenta en esta página.
>
> Se simula **un (1) ciclo PDCA** sobre uno de los procesos críticos del Paso 3, elegido por el equipo, y se documenta directamente en esta página. El resultado del ciclo queda a criterio del equipo: un ciclo que no alcanza la meta también es válido.

---

## 0. Disparo
 
- **Proceso crítico elegido y por qué:** Adquisición (6.1.1), con sus KPI en [[E2-03b-KPI-Proceso-de-adquisición]]. Lo elegimos porque es el único de los tres procesos críticos que depende de un tercero (el *Proveedor A*), porque la desviación ocurre en el Mes 3, cuando todavía queda tiempo para corregir el proceso antes de la Integración, y porque la Entrega 1 ya dejó documentado el hecho en [[07c-Proceso-Adquisicion]] (sección 4.5), así que el ciclo parte de un dato que el equipo ya registró y no de un caso inventado para este paso.
- **Momento del cronograma en que ocurre:** recepción e inspección del lote inicial de 30 collares en `[ACT-06]` #150, semana 11 del proyecto (día 73, jueves 15 de abril de 2027), dentro del Milestone M2. `[ACT-06]` tiene 41,5 días de holgura antes de `[ACT-16]` #160.
- **KPI que cruzó su umbral de alerta:** KPI-2, Tasa de conformidad en la primera inspección de recepción (`TCPI`).
- **Qué pasó:** al llegar el lote, @Jmedinabe y @manuelrestrepo23 hicieron la inspección de peso, hermeticidad IP67, fijación GPS y autonomía. Como el protocolo de recepción no definía qué pruebas se hacían a todas las unidades y cuáles por muestra, ese día decidieron hacer la prueba de inmersión a las 30 unidades; el peso, la fijación GPS y la autonomía se revisaron por muestra. En la prueba de inmersión, 2 collares tuvieron filtración de agua por el sello del puerto de carga, los dos con la misma falla, y por eso no cumplen `RNF-08` #111. Los otros 28 pasaron todo. Esto activó el disparador de `[RSG-16]` #140 (más de 2 % de unidades defectuosas) y obligó a pedir la reposición por garantía.
- **Valor observado del KPI (línea base del ciclo):** `TCPI = 28 / 30 × 100 = 93,3 %`.
- **Umbral de alerta del KPI:** `< 98 %` en el lote de 30 collares (es decir, 1 o más unidades no conformes), con meta `≥ 98 %`.
- **Por qué es una señal real de desviación y no una variación normal:**
  - El 6,7 % de unidades no conformes es más de 3 veces el 2 % que acepta `[RSG-16]`.
  - Las 2 fallas son iguales (el mismo sello, en el mismo puerto), lo que apunta a una causa de fabricación o de ensamble y no a dos accidentes aislados. Este es el argumento más fuerte, porque el número por sí solo no basta: si el proveedor fabricara con el 2 % de defectos que acepta `[RSG-16]`, la probabilidad de encontrar 2 o más collares defectuosos en un lote de 30 sería de cerca del 12 % (distribución binomial: 1 − 0,98³⁰ − 30 × 0,02 × 0,98²⁹ ≈ 0,12). Lo que descarta la variación normal es que las dos fallas tengan la misma causa.
  - Un collar que deja entrar agua se daña con la lluvia o en un charco, que es justo donde se pierde una mascota, así que el defecto afecta el uso real del producto y no solo un trámite de recepción.
  - Las reposiciones las envía el mismo proveedor, y si no cambia nada en el proceso, el defecto se puede repetir.

## 1. Planificar
 
### 1.1 Diagrama de Ishikawa
 

<img width="1400" height="980" alt="E2-04a-Ishikawa-Adquisicion" src="https://github.com/user-attachments/assets/a01d06ce-c8d2-4d0d-af4b-a2f1c856ffd9" />
 
| Categoría | Causa | Explicación |
|---|---|---|
| Personas | Poca experiencia del equipo en aceptación de hardware | El equipo es de software; nadie había recibido antes un lote de dispositivos físicos, y la brecha en sistemas embebidos ya estaba registrada en `[RSG-14]` #138. |
| Personas | Una sola persona concentró la selección, la PoC y la inspección | @Jmedinabe lideró la evaluación del proveedor, la prueba de concepto y la recepción ([[07c-Proceso-Adquisicion]], GP 2.4). La revisión independiente de @MasterJeremito54 (GP 2.9) comprueba que se siguió el procedimiento, pero no si los criterios de recepción eran suficientes, así que nadie revisó por separado si esos criterios cubrían la calidad de fabricación. |
| Proceso | La PoC de los 15 kits no probó hermeticidad | En `[ACT-05]` #149 se probó el firmware «hola mundo», la batería, la OTA y el peso, pero la hermeticidad solo se revisó con el certificado IP67 en papel. |
| Proceso | El acuerdo de suministro no exigía prueba del lote antes del despacho | El acuerdo pedía el certificado IP67 de laboratorio, pero no un reporte de prueba de las unidades que se iban a enviar. |
| Proceso | La recepción no tenía un plan de muestreo definido | No estaba escrito qué pruebas se hacen al 100 % de las unidades y cuáles por muestra, ni con qué criterio se rechaza un lote. |
| Herramientas | El certificado IP67 es del modelo, no de cada unidad | El certificado demuestra que el diseño cumple, pero no que cada collar fabricado quedó bien sellado. |
| Herramientas | Sin equipo propio para probar hermeticidad | La prueba de inmersión se hizo de forma manual y no estaba descrita en ningún protocolo, por lo que no se había planeado para los kits del Mes 2. |
| Proveedor | Posible cambio en el ensamble del sello entre los kits y el lote | Los 15 kits pasaron y el lote no, lo que sugiere un cambio en la línea de ensamble o en el lote de sellos del fabricante. |
| Proveedor | Sin reporte de prueba por unidad | El proveedor no entrega evidencia de las pruebas que hace a cada collar antes de enviarlo. |
| Riesgos | `[RSG-16]` #140 solo tenía respuesta reactiva | La respuesta al riesgo de unidades defectuosas era transferirlo con la garantía de reposición, sin ninguna acción preventiva en el acuerdo. |
| Riesgos | Los criterios se pensaron para el SDK y no para la fabricación | Los criterios de compra se enfocaron en `[RSG-01]` #125 (SDK cerrado o PoC fallida), que era el riesgo más alto, y la calidad de fabricación quedó en segundo plano. |
| Logística | Manipulación en transporte y nacionalización | El lote pasó unos 35 días en envío internacional y aduana, y un golpe o un cambio de temperatura pudo afectar los sellos. |
### 1.2 Cinco porqués

Los porqués no buscan por qué el proveedor fabricó mal el sello, porque eso ocurre en su línea y el equipo no lo controla. Buscan por qué un defecto de fabricación llegó hasta la recepción sin ser detectado, que es lo que mide `TCPI` y lo que el proceso de Adquisición sí puede cambiar. 

Causas seleccionadas del Ishikawa: *el acuerdo no exigía prueba del lote antes del despacho*, *la PoC de los 15 kits no probó hermeticidad* y *`[RSG-16]` solo tenía respuesta reactiva*. Las elegimos porque las tres están bajo control del equipo y se pueden cambiar dentro del proyecto. Las de proveedor y logística no dependen de nosotros, y las de personas se corrigen solas si el proceso queda escrito.
 
| # | ¿Por qué? | Respuesta |
|---|---|---|
| 1 | ¿Por qué llegaron 2 collares con el sello defectuoso? | Porque el proveedor despachó el lote sin una prueba de hermeticidad unidad por unidad que detectara la falla antes del envío. |
| 2 | ¿Por qué el proveedor despachó sin esa prueba? | Porque el acuerdo de suministro no se la exigía; solo pedía el certificado IP67 de laboratorio del modelo. |
| 3 | ¿Por qué el acuerdo solo pedía el certificado del modelo? | Porque el equipo asumió que un certificado del diseño garantizaba que cada unidad del lote quedaba bien sellada. |
| 4 | ¿Por qué nadie cuestionó ese supuesto antes de liberar el lote? | Porque la PoC de los 15 kits salió 100 % conforme (`TCPI` de `[ACT-05]` = 100 %), pero esa PoC no incluía hermeticidad, y ese resultado dio una confianza que no correspondía a lo que se había probado. |
| 5 | ¿Por qué la PoC y el acuerdo no incluían la hermeticidad? | Porque los criterios de adquisición de [[07c-Proceso-Adquisicion]] se diseñaron alrededor del riesgo técnico del SDK (`[RSG-01]`, exposición 6), y la calidad de fabricación (`[RSG-16]`, exposición media) quedó cubierta solo con la garantía de reposición, que actúa después de que el defecto ya llegó. |
 
### 1.3 Hipótesis de causa raíz
 
Agrupamos las tres causas en una sola hipótesis: **los criterios de aceptación del proceso de Adquisición cubren el riesgo técnico del SDK, pero no tienen ningún control preventivo de la calidad de fabricación**. Ni el proveedor prueba cada unidad antes de enviarla, ni la PoC ni la recepción tienen una prueba de hermeticidad escrita. Por eso el defecto solo aparece cuando el lote ya llegó, y la única respuesta posible es la garantía, que cuesta 10 días hábiles de reposición.
 
Si la hipótesis es correcta, al exigir un reporte de prueba unidad por unidad antes del despacho y una prueba de inmersión al 100 % en la recepción, los defectos de sello se deberían detectar en el origen y las unidades que lleguen deberían pasar la primera inspección.
 
### 1.4 Plan de acción
 
| Acción | Responsable | Plazo |
|---|---|---|
| Incluir en la adenda de reposición la obligación de que el proveedor envíe, con cada despacho, un reporte de prueba de hermeticidad por número de serie. | @Jmedinabe y @elhalconsas | Antes de confirmar la reposición: viernes 16 de abril de 2027 (día 74) |
| Escribir el protocolo de recepción con plan de muestreo: prueba de inmersión (1 m durante 30 min, como define el grado IP67) al 100 % de las unidades, y peso y fijación GPS por muestra. | @manuelrestrepo23 | Lunes 19 de abril de 2027 (día 77) |
| Agregar la verificación del reporte del proveedor y del protocolo de inmersión a la lista de chequeo de adhesión (GP 2.9) del cierre de M2. | @MasterJeremito54 | Lunes 19 de abril de 2027 (día 77) |
| Aplicar el nuevo protocolo como piloto a las 2 unidades de reposición y hacer seguimiento del cumplimiento de la adenda. | @Jmedinabe, @manuelrestrepo23 y @Gmiercrack | Al recibir la reposición (hasta 10 días hábiles: viernes 30 de abril de 2027, día 88) |
 
- **Valor del KPI que se espera alcanzar:** `TCPI ≥ 98 %` en el envío de reposición, con 0 unidades no conformes en la primera inspección.
 
## 2. Hacer
 
El viernes 16 de abril (día 74), Juan envió al proveedor el reporte fotográfico y los números de serie de los 2 collares defectuosos, y ese mismo día Juan y Samuel negociaron la adenda. Además de la reposición sin costo y la retención del 10 % del pago del lote que ya estaban en [[07c-Proceso-Adquisicion]], la adenda incluyó la obligación nueva de enviar, con cada despacho, un reporte de prueba de hermeticidad por número de serie. El proveedor aceptó sin cobrar más, ya que esa prueba la hace en su línea, solo que no la entregaba. La adenda quedó versionada en GitHub.
 
El lunes 19 de abril (día 77), Manuel dejó escrito el protocolo de recepción: la inmersión de 1 m durante 30 min se hace a todas las unidades, el peso y la fijación GPS se hacen por muestra, y un lote se rechaza si alguna unidad falla la inmersión. Jeremy agregó dos puntos a la lista de chequeo de cierre de M2: que exista el reporte del proveedor y que la inmersión se haya hecho al 100 %.
 
El piloto se hizo a pequeña escala, con el envío de reposición de 2 unidades, que llegó el viernes 30 de abril (día 88), justo en el plazo de 10 días hábiles. Hubo tres desviaciones frente al plan:
 
- **El reporte del proveedor llegó con un número de serie que no coincidía con la guía de envío.** Era un error de digitación del proveedor, pero no pudimos recibir hasta que lo corrigió, lo que tomó 1 día.
- **El reporte mostraba que el proveedor había probado 3 unidades para enviar 2**, porque una de las 3 falló en su línea y la cambió antes del despacho. No estaba en el plan, pero es la primera evidencia de que el control en origen funciona.
- **No teníamos un recipiente de 1 m de profundidad.** Hicimos la inmersión en un tubo de PVC de 1 m tapado en un extremo, lo que alargó la prueba a unos 45 min por unidad contando el montaje y el secado. Para 2 unidades no fue problema, pero para un lote de 30 serían más de 20 horas de trabajo, y eso queda como dato para la etapa de Actuar.
 
Las 2 unidades pasaron la inmersión, el peso y la fijación GPS en la primera inspección. Gian hizo el seguimiento de la adenda en GitHub Projects, y `[ACT-06]` cerró en el día 89, dentro de su holgura de 41,5 días, sin mover la fecha de `[ACT-16]`.
 
## 3. Verificar
 
| Línea base | Meta | Valor nuevo (simulado) |
|---|---|---|
| `TCPI = 93,3 %` (28 de 30 unidades conformes en la primera inspección del lote) | `TCPI ≥ 98 %` | `TCPI = 100 %` (2 de 2 unidades de reposición conformes en la primera inspección) |
 
- **Comparación con la línea base y con la meta:** el KPI subió de 93,3 % a 100 % y cumple la meta de 98 %. Pero hay que ser honestos con el tamaño de la muestra: con 2 unidades no podemos afirmar que la tasa de defectos del proveedor bajó, porque con la tasa de antes (6,7 %) también era probable que 2 unidades salieran bien por azar.
- **¿Se confirma la hipótesis?** Sí, en parte. La evidencia más fuerte no es el 100 %, sino que el control preventivo detectó un sello defectuoso en la línea del proveedor antes del despacho, que es justo lo que la hipótesis predecía: con una prueba por unidad en origen, el defecto se detecta antes de llegar. Lo que todavía no está demostrado con suficientes datos es que la tasa de conformidad se mantenga en lotes grandes.
 
## 4. Actuar
 
**Si la mejora es suficiente**, indique qué se **estandariza**:
 
Consideramos que la mejora es suficiente para estandarizarla en este proyecto, ya que el costo es bajo (el proveedor ya hacía la prueba y solo había que exigir el reporte) y el control funcionó en el primer envío. Estandarizamos:
 
| Artefacto (definición del proceso de la Entrega 1, sección del PMP, plantilla o práctica del equipo) | Cambio que se estandariza |
|---|---|
| [[07c-Proceso-Adquisicion]], protocolo de recepción (`6.1.1.3 e) 1)`, `SAM SP 2.1`) | Inmersión de 1 m durante 30 min al 100 % de las unidades, peso y fijación GPS por muestra, y rechazo del lote si alguna unidad falla la inmersión. La PoC de kits también incluye la prueba de inmersión. |
| Acuerdo de suministro con el proveedor (plantilla versionada en GitHub, `6.1.1.3 c) 1)`) | Cada despacho debe traer un reporte de prueba de hermeticidad por número de serie, y sin ese reporte no se recibe el envío. |
| [[08a-PMP]], secciones 5.1.3 Plan de adquisición de recursos y 9.2 Plan de adquisición de hardware COTS | Se agrega el protocolo de recepción y el reporte del proveedor como condición para aceptar cada entrega de collares. |
| [[08a-PMP]], sección 8.3 Gestión de riesgos: respuesta a `[RSG-16]` #140 | La respuesta pasa de solo transferir (garantía) a mitigar y transferir: control preventivo en origen y en recepción, y la garantía queda como respaldo. |
| Lista de chequeo de adhesión GP 2.9 del cierre de M2 | Verificar que exista el reporte del proveedor y que la inmersión se haya hecho al 100 % de las unidades. |
 
**Lección aprendida** (aunque el ciclo cumplió la meta): una PoC que sale 100 % conforme solo da confianza sobre lo que de verdad se probó, por eso los criterios de aceptación tienen que cubrir todos los requisitos físicos del collar (`RNF-08` completo) y no solo los que más preocupaban al comprar. También aprendimos que la prueba de inmersión manual toma unos 45 min por unidad, así que para lotes grandes hace falta un recipiente donde se prueben varias unidades a la vez.
 
**Seguimiento propuesto:** confirmar la tasa de conformidad con la siguiente compra grande (el lote de producción que el cliente pida después de la entrega), donde el KPI se medirá sobre todas las unidades y no sobre 2.