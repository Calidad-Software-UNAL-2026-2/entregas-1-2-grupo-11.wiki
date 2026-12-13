# Entrega 2 · Paso 2a — Calidad en uso

> **Tipo de documento:** página de trabajo del equipo. Todo el Paso 2 se documenta en esta página. La calidad en uso siempre se define para **un usuario, una tarea y un contexto** determinados (ISO/IEC 25010:2011 y medidas de la ISO/IEC 25022:2016).

> **Idea central para PetTracker.** El Paso 1 mide si el producto cumple sus propiedades: la alerta sale en ≤ 2 s (`[MED-04]` #173), la app carga en ≤ 3 s (`[MED-03]` #172) y la posición tiene un error ≤ 10 m (`[MED-01]` #170). Este paso mide si, con esas propiedades, un dueño real **logra lo que necesita**: configurar el collar sin ayuda, saber a dónde ir cuando su mascota se escapa y querer seguir usando el sistema. Un sistema puede cumplir todos los `[MED-XX]` y aun así fallar aquí, por ejemplo si un dueño de 65 años no encuentra en el mapa dónde está su perro.

---

## 1. Escenarios de uso

Los actores salen de [[02b-Actores]]. Todos los escenarios se ejecutan en la **validación en campo `[ACT-17]` (semanas 19–21)**: una beta cerrada de 14 días en los canales de prueba de Google Play y App Store (`[RSG-20]` #144), con al menos 12 dueños y sus mascotas, de los cuales al menos 3 son mayores de 60 años (`RNF-14` #117). Cada participante usa su propio teléfono y un collar del lote de prueba, y firma un consentimiento para el uso de sus ubicaciones reales (`[RSG-06]` #130).

| Escenario | Actor | Tarea | Condiciones |
|---|---|---|---|
| **ESC-01 · Configuración inicial** | Dueño de mascota, de cualquier edad y sin conocimientos técnicos (`NI-04`) | Dejar a la mascota protegida desde cero: crear la cuenta y verificar el correo (`RF-24` #96), registrar el perfil de la mascota (`RF-25` #97), vincular el collar con su código QR (`RF-26` #98) y crear la geocerca de su casa (`RF-02` #74). | En su casa, con su propio teléfono (Android, incluidos equipos de gama baja, o iOS), por Wi‑Fi o 4G. Collar nuevo y cargado. **Sin ayuda del equipo:** solo cuenta con lo que ofrece la app. Si el participante usa el canal de soporte (`RF-29` #101), la tarea cuenta como hecha *con* ayuda. El sistema rechaza geocercas de menos de 20 m de radio (`RF-02`, criterio 2). |
| **ESC-02 · Respuesta a un escape** | Dueño de mascota | Al recibir una alerta de salida de geocerca (`RF-04` #76), abrir la app, identificar dónde está la mascota (`RF-01` #73) y decidir hacia dónde ir. | El dueño está ocupado en otra cosa y fuera del área segura; usa el teléfono con una mano, a la luz del día y con 4G. El collar está en modo estándar (reporta cada 30 s). **El escape se simula:** una persona del equipo saca el collar de la geocerca caminando, o lleva a la mascota con correa; nunca se deja escapar a un animal. El participante no sabe a qué hora ocurrirá. Este escenario se ejecuta en los cuatro contextos de la sección 3.4: dueño menor o mayor de 60 años, Android o iOS, y collar con o sin cobertura celular. Sin cobertura, la app muestra la última ubicación válida y la hora de ese reporte (`RF-15` #87), además del estado «Fuera de línea» (`RF-18` #90). |
| **ESC-03 · Uso cotidiano durante la beta** | Dueño de mascota | Usar PetTracker en su rutina real durante 14 días: consultar la ubicación, atender las alertas de batería y cargar el collar (`RF-09` a `RF-14`), revisar el historial (`RF-19` #91) y compartir la ubicación con un familiar al menos una vez (`RF-27` #99). | Con su propia mascota y en su barrio, sin guion ni observador. Se presentan las condiciones reales del dominio: zonas con mala señal entre edificios, cortes de cobertura y alertas que el sistema operativo del teléfono puede retrasar (`[RSG-05]` #129). |

**Actores sin escenario propio en este plan.** *Familiares o amigos* solo ven la posición actual en el visor web (`RF-27`). Esa tarea es una versión reducida de ESC-02 y su control de privacidad ya se mide en el producto (`[MED-11]` #180). *Administrador* y *Soporte técnico* trabajan sobre el panel; su experiencia se controla con `[MED-08]` #177 y `[MED-15]` #184. La prioridad de la calidad en uso es el dueño, que es quien busca a la mascota (decisión de la extensión, [[01-Extension-Modelo-Verbal]]).

## 2. Selección de características de calidad en uso

| Característica | ¿Se incluye? (Sí / No) | Justificación |
|---|---|---|
| Efectividad | **Sí** | PetTracker solo protege a la mascota si el dueño termina bien la configuración. Un dueño que no logra vincular el collar o crear la geocerca no recibe ninguna alerta, aunque el producto funcione perfectamente. El modelo verbal exige que usuarios de todas las edades naveguen sin dificultad (`RNF-14` #117, `NI-04`). Se mide en ESC-01. |
| Eficiencia | **Sí** | En un escape, el recurso escaso es el tiempo del dueño. El cliente pidió que el sistema ahorre segundos: alerta en ≤ 2 s (`RNF-11` #107), carga en ≤ 3 s (`RNF-12` #115) y respuesta en ≤ 2 s (`RNF-13` #116). Esos segundos se pierden si la interfaz hace que el dueño tarde minutos en entender dónde está su mascota. Ningún RNF fija el tiempo de la tarea completa: es una **necesidad implícita**. Se mide en ESC-02. |
| Satisfacción | **Sí** | Es el único RNF de usabilidad de la Entrega 1: SUS ≥ 80 (`RNF-14` #117), que además es criterio de aceptación del cliente ([[04b-Declaracion-Alcance]] sección 2.3, paquete EDT 1.6.5). En el Paso 1 se decidió no medir la Usabilidad como característica de producto para controlarla aquí ([[E2-01a-Seleccion-Caracteristicas]]). Se mide en ESC-03. |
| Ausencia de riesgo | No | Los riesgos del dominio son que la mascota no se recupere y que se exponga la rutina del dueño. Sus medidas en la ISO/IEC 25022 (sección 8.5) se obtienen con estadísticas de uso o analítica del negocio a lo largo de la operación. En una beta de 14 días con 12 participantes y escapes simulados no ocurrirán consecuencias reales que contar. Esos riesgos se controlan donde sí pueden medirse antes de la entrega: alertas correctas (`[MED-02]` #171), a tiempo (`[MED-04]` #173), plataforma disponible (`[MED-07]` #176) y datos protegidos (`[MED-10]` #179, `[MED-11]` #180), además de `[RSG-04]`, `[RSG-05]` y `[RSG-06]`. Dentro de la Cobertura del contexto (sección 3.4) se exige que ninguna prueba termine con el dueño yendo a un lugar equivocado. |
| Cobertura del contexto | **Sí** | PetTracker se usa en contextos muy distintos, y la Entrega 1 los exige de forma explícita: personas de todas las edades (`RNF-14`, con al menos 3 mayores de 60 años), Android e iOS con las mismas funciones (`RNF-15` #118) y, sobre todo, un collar sin cobertura celular, que es la razón de ser de la extensión (`RF-15`, `RF-16`, `RF-18`). Si el sistema funciona bien solo para un usuario joven con iPhone y buena señal, falla justo en los casos que se le prometieron al cliente. Solo se mide **Completitud del contexto**: los contextos ya están especificados. **Flexibilidad** (contextos no previstos, como zonas rurales o mascotas grandes) queda fuera de la versión 1.0. |

**Resultado:** se incluyen **4 de las 5** características (Efectividad, Eficiencia, Satisfacción y Cobertura del contexto) y se excluye Ausencia de riesgo.

## 3. Medidas de calidad en uso

Las medidas se recolectan en la validación en campo `[ACT-17]`, que es el único momento con un producto completo y usuarios reales. Para Efectividad y Satisfacción se hace además una medición **formativa** con prototipos navegables en `[ACT-11]` (preventivo de `[RSG-13]` #137). Esa medición sirve para corregir el diseño a tiempo, pero no cuenta para el umbral.

| Característica | Objetivo (Basili) | Medida 25022 (código y nombre) | Escenario | Métrica y definición operativa | Escala | Umbral y justificación | Características de producto (Paso 1) que la influyen |
|---|---|---|---|---|---|---|---|
| Efectividad | Analizar el flujo de configuración inicial de la app móvil con el propósito de evaluarlo con respecto a la efectividad, desde el punto de vista del dueño de mascota, en el contexto de la primera configuración en casa y sin ayuda (ESC-01). | **Ef-1-G** Tasks completed | ESC-01 | X_t = A_t / B_t por cada una de las 4 tareas: participantes que la completan correctamente y sin ayuda / participantes que la intentan. Ver ficha 3.1. | Razón, [0, 1] | **X_t ≥ 0,90 en cada tarea** (con 12 participantes, como máximo 1 puede fallar en cada tarea). Una tarea fallida deja a la mascota sin protección. *Decisión del equipo* (ficha 3.1). | Usabilidad (excluida en el Paso 1 y controlada aquí); `[CAR-01]` #165 (la geocerca se guarda correctamente); `[CAR-04]` #168 (autenticación al vincular el collar, `[MED-12]` #181); `[CAR-02]` #166 (`[MED-03]` #172) |
| Eficiencia | Analizar la app móvil y el canal de alertas con el propósito de evaluarlos con respecto a la eficiencia, desde el punto de vista del dueño de mascota, en el contexto de la respuesta a un escape de su mascota (ESC-02). | **Ey-1-G** Task time | ESC-02 | T = segundos desde que el dueño abre la alerta de salida hasta que indica correctamente dónde está la mascota. Ver ficha 3.2. | Razón (segundos) | **≥ 90 % de los intentos exitosos con T ≤ 30 s**: el dueño sabe a dónde ir antes de que el collar envíe la siguiente posición. *Necesidad implícita* (ficha 3.2). | `[CAR-02]` #166 (`[MED-03]` #172, `[MED-04]` #173); `[CAR-01]` #165 (`[MED-01]` #170, `[MED-02]` #171); `[CAR-03]` #167 (`[MED-07]` #176) |
| Satisfacción | Analizar PetTracker (app y collar) con el propósito de evaluarlo con respecto a la satisfacción, desde el punto de vista del dueño de mascota, en el contexto de 14 días de uso cotidiano con su propia mascota (ESC-03). | **SUs-1-G** Overall satisfaction (con el cuestionario SUS) | ESC-03 | Puntaje SUS de cada participante (0–100) y su media. Ver ficha 3.3. | Intervalo, 0–100 | **Media ≥ 80**, con al menos 12 participantes y al menos 3 de ellos mayores de 60 años (`RNF-14` #117). | `[CAR-02]` #166 (`[MED-05]` #174: la autonomía decide cada cuánto se carga el collar); `[CAR-01]` #165 (`[MED-02]` #171: las falsas alarmas cansan al dueño); `[CAR-03]` #167 (`[MED-09]` #178: huecos en el recorrido) |
| Cobertura del contexto | Analizar PetTracker con el propósito de evaluarlo con respecto a la completitud del contexto, desde el punto de vista del dueño de mascota, en el contexto de la respuesta a un escape con distintos usuarios, teléfonos y cobertura del collar (ESC-02). | **CCm-1-G** Context completeness | ESC-02 | X = A / B: contextos con usabilidad y riesgo aceptables / contextos requeridos (B = 4). Ver ficha 3.4. | Razón, [0, 1] | **X = 1** (4 de 4). Cada contexto es un grupo de dueños que el cliente pidió atender (`RNF-14`, `RNF-15`, extensión offline). | `[CAR-03]` #167 (`[MED-09]` #178 en el contexto sin cobertura); `[CAR-02]` #166 (`[MED-03]` #172 en gama baja, `[MED-04]` #173 en la sincronización); `[CAR-01]` #165 (`[MED-01]` #170). Portabilidad (excluida en el Paso 1) influye en C1 y C2. |

### 3.1 Ficha — Efectividad · Ef-1-G *Tasks completed* · ESC-01

- **Pregunta:** ¿qué proporción de dueños deja a su mascota protegida, con cada paso de la configuración hecho correctamente y sin ayuda?
- **Función (adaptada):** la norma calcula X = A/B (tareas completadas / tareas intentadas). Aquí se calcula **una X por tarea** para saber cuál falla: X_t = A_t / B_t, donde *t* ∈ {cuenta, perfil, vinculación, geocerca}.
  - **A_t:** participantes que completan la tarea *t* correctamente y sin ayuda.
  - **B_t:** participantes que intentan la tarea *t*.
- **Cuándo una tarea es «correcta».** Se verifica contra el sistema, no con lo que diga el participante:
  - Cuenta: el correo está verificado.
  - Perfil: la mascota existe con nombre.
  - Vinculación: la plataforma recibe posiciones de ese collar asignadas a esa mascota.
  - Geocerca: está guardada, contiene el domicilio y tiene un radio ≥ 20 m.
- **Cuándo una tarea es «sin ayuda».** No cuenta si el participante usa el canal de soporte (`RF-29`), si le pregunta al observador o si alguien más hace la tarea por él.
- **Fuente del dato:** formato de observación de la sesión, grabación de pantalla y eventos del backend (cuenta verificada, collar vinculado, geocerca creada).
- **Cuándo se recolecta:** sesión moderada el primer día de la beta `[ACT-17]` (semana 19), en la casa de cada participante. La versión formativa se hace en `[ACT-11]` con un prototipo.
- **Umbral (decisión del equipo; ningún RNF lo fija):** X_t ≥ 0,90. Con 12 participantes, eso significa que como máximo uno puede no completar cada tarea. Si 2 de cada 12 dueños (17 %) no logran vincular el collar o crear la geocerca, en operación 1 de cada 6 mascotas quedaría sin alertas, y eso es incompatible con el «todas las edades» del modelo verbal. Además, se revisa por separado el resultado de los mayores de 60 años: si alguno falla, se analiza aunque el total cumpla.

### 3.2 Ficha — Eficiencia · Ey-1-G *Task time* · ESC-02

- **Pregunta:** ¿cuánto tarda un dueño, desde que recibe la alerta de escape, en saber dónde está su mascota?
- **Función:** X = T, en segundos, por cada intento exitoso. Como indicador del grupo se usa la proporción de intentos exitosos con T ≤ 30 s. La ISO/IEC 25022 (Anexo D.3.4) admite expresar el criterio como un porcentaje de usuarios que completa la tarea dentro de un tiempo.
- **Definición operativa:**
  - **Inicio:** el participante abre la notificación de salida. Se toma del evento de apertura que registra la app. No se cuenta el tiempo antes de que mire el teléfono, porque ese tiempo no depende del producto.
  - **Fin:** el participante señala en el mapa, o le indica al observador, el punto donde está la mascota.
  - **Intento exitoso:** el punto indicado está a **≤ 30 m** de la posición que registra el collar en ese instante. Esa tolerancia es el radio mínimo de una geocerca (20 m, `RF-02` #74) más el error permitido del GPS (10 m, `RNF-07` #108): exigirle al dueño más precisión que la del propio sistema no tendría sentido. Los intentos fallidos no entran en T: se cuentan en la ficha 3.4.
  - Si la alerta nunca llega al teléfono, el intento se registra aparte. Eso sirve como evidencia en campo de la tasa de entrega ≥ 95 % de `RNF-11` (#107), que `[MED-04]` dejó para este paso, y del riesgo `[RSG-05]`.
- **Fuente del dato:** eventos de la app (apertura de la notificación) y formato del observador, con su reloj sincronizado con la hora de la plataforma.
- **Cuándo se recolecta:** en `[ACT-17]` (semanas 19–21), **un escape simulado por participante** en un momento que el participante no conoce. Con 12 participantes se reúnen al menos 12 intentos. Se hace uno solo por persona para que las sesiones quepan en las 30 h estimadas para `[ACT-17]`: 12 × 1,5 h de configuración + 12 × 1 h de escape = 30 h.
- **Umbral (necesidad implícita; ningún RNF fija el tiempo de la tarea):** ≥ 90 % de los intentos exitosos con T ≤ 30 s. Con 12 intentos exitosos, eso significa al menos 11 en ≤ 30 s (0,90 × 12 = 10,8, que se redondea a 11).
  - **Por qué 30 s:** el collar reporta cada 30 s (extensión del modelo verbal). Se espera que el dueño ya sepa a dónde ir antes de que llegue la siguiente posición.
  - **Por qué es alcanzable:** el producto consume como mucho unos 5 s de ese margen (≤ 3 s de carga, `[MED-03]`, y ≤ 2 s de respuesta del rastreo); el resto es lectura del mapa.
  - **Calibración:** el valor se confirma o se ajusta con el prototipo en `[ACT-11]` antes de comprometerlo.

### 3.3 Ficha — Satisfacción · SUs-1-G *Overall satisfaction* con SUS · ESC-03

- **Pregunta:** después de dos semanas con su mascota, ¿qué tan satisfecho está el dueño con PetTracker?
- **Función (adaptada):** la norma suma las respuestas a un cuestionario (X = ΣA_i). Se usa el **SUS** de 10 ítems (escala 1 a 5), con la recodificación y el escalado propios de ese cuestionario. Así lo exige `RNF-14` y lo permite la nota de la rúbrica.
  - Puntaje de cada participante: SUS_p = 2,5 × [Σ (r_i − 1) en los ítems impares + Σ (5 − r_i) en los ítems pares]. Cada ítem aporta de 0 a 4 puntos y el resultado va de 0 a 100, según el procedimiento de puntuación del autor del cuestionario (Brooke, *SUS – A quick and dirty usability scale*, sección «Scoring SUS»).
  - Puntaje del grupo: X = media de los SUS_p. Solo se interpreta el puntaje total: el autor advierte que los ítems sueltos no tienen significado por sí solos.
- **Reglas de aplicación (Brooke, sección «Using SUS»):**
  - Se aplica después del uso y antes de cualquier conversación con el equipo, para que esa conversación no influya en las respuestas.
  - Se pide responder cada ítem de inmediato, sin pensarlo mucho.
  - Todos los ítems deben quedar respondidos. Si el participante no sabe qué contestar, marca el punto central (3). Un cuestionario incompleto no se cuenta.
- **Fuente del dato:** cuestionario SUS en una traducción al español ya publicada (versión validada de Sevilla-González et al., «Spanish Version of the System Usability Scale for the Assessment of Electronic Tools: Development and Validation», *JMIR Human Factors*, 7(4), e21161, 2020), aplicado dentro de la app o en un formulario enviado al terminar la beta. Se usa una traducción publicada y no una propia para que el puntaje se pueda comparar con la tabla de interpretación. El participante responde pensando en las dos semanas completas de uso.
- **Cuestionario que se aplica.** Se usan tal cual la instrucción y los 10 ítems de la versión en español de Sevilla-González et al. (2020, *Multimedia Appendix 2*, licencia CC BY 4.0), sin cambiar el texto. El cuestionario dice «la herramienta» para referirse al sistema evaluado. Antes de empezar se le aclara al participante: «la herramienta es PetTracker, la app y el collar que usó durante estas dos semanas».

  *Instrucción:* «Por favor seleccione de cada uno de los enunciados la opción que mejor describa su experiencia con la herramienta electrónica. Un puntaje de 1 significa que usted se encuentra totalmente en desacuerdo con el enunciado, mientras que un puntaje en 5 significa que está totalmente de acuerdo, un puntaje de 3 significaría que usted se encuentra neutral con el enunciado.»

  | N.º | Enunciado | Sentido | Aporte al puntaje |
  |---|---|---|---|
  | 1 | Me gustaría usar esta herramienta frecuentemente. | Positivo | r − 1 |
  | 2 | Considero que esta herramienta es innecesariamente compleja. | Negativo | 5 − r |
  | 3 | Considero que la herramienta es fácil de usar. | Positivo | r − 1 |
  | 4 | Considero necesario el apoyo de personal experto para poder utilizar esta herramienta. | Negativo | 5 − r |
  | 5 | Considero que las funciones de la herramienta están bien integradas. | Positivo | r − 1 |
  | 6 | Considero que la herramienta presenta muchas contradicciones. | Negativo | 5 − r |
  | 7 | Imagino que la mayoría de las personas aprenderían a usar esta herramienta rápidamente. | Positivo | r − 1 |
  | 8 | Considero que el uso de esta herramienta es tedioso. | Negativo | 5 − r |
  | 9 | Me sentí muy confiado al usar la herramienta. | Positivo | r − 1 |
  | 10 | Necesité saber bastantes cosas antes de poder empezar a usar esta herramienta. | Negativo | 5 − r |

  Escala: 1 = Totalmente en desacuerdo … 5 = Totalmente de acuerdo; *r* es la respuesta del participante. La traducción conserva el orden del original (ítems impares positivos y pares negativos), así que la fórmula de la función adaptada se aplica sin cambios.
- **Cuándo se recolecta:** al terminar los 14 días de `[ACT-17]` (semana 21). La SUS preliminar sobre el prototipo en `[ACT-11]` es formativa: es el disparador de `[RSG-13]` y no cuenta para la aceptación.
- **Umbral:** media ≥ 80 con al menos 12 participantes, de los cuales al menos 3 son mayores de 60 años. Lo fijan el modelo verbal (sección 6) y `RNF-14`.
  - La media de los mayores de 60 años se reporta por separado como **señal de alerta** (no es un umbral): 3 personas no bastan para concluir, pero una diferencia grande indica dónde rediseñar.
  - **Interpretación del 80.** Se usa la escala con curva de Sauro y Lewis, publicada en Lewis y Sauro (2018, Tabla 1, p. 161) y construida con los resultados de 241 estudios y encuestas de usabilidad industriales. En ella, el promedio del SUS es 68 (centro de la calificación C, percentil 50) y un puntaje de **80 cae en el rango 78,9–80,7: calificación A−, percentil 85–89**. Es decir, el umbral pide que PetTracker sea percibido como más usable que cerca del 85 % de los sistemas de esa base. Los mismos autores señalan (p. 161) que 80 se usa cada vez más en la industria como meta para una experiencia «por encima del promedio». Como referencia complementaria, en la escala de adjetivos de Bangor, Kortum y Miller (2009, Tabla 3, p. 118), un 80 queda entre la media de los sistemas calificados como «bueno» (71,4) y la de los calificados como «excelente» (85,5).
  - **Por qué esa exigencia tiene sentido en PetTracker:** la app la usarán dueños de todas las edades, incluidos mayores de 60 años y personas sin conocimientos técnicos (`RNF-14`), y su función crítica se usa bajo estrés, durante un escape. Una usabilidad apenas promedio (cerca de 68) haría que un dueño dude justo cuando cada segundo cuenta.
  - **Referencias:** Lewis, J. R. y Sauro, J. (2018). Item Benchmarks for the System Usability Scale. *Journal of Usability Studies*, 13(3), 158–167. Bangor, A., Kortum, P. y Miller, J. (2009). Determining What Individual SUS Scores Mean: Adding an Adjective Rating Scale. *Journal of Usability Studies*, 4(3), 114–123.

### 3.4 Ficha — Cobertura del contexto · CCm-1-G *Context completeness* · ESC-02

- **Pregunta:** ¿en cuántos de los contextos en que el cliente pidió que PetTracker funcione logra el dueño ubicar a su mascota tras un escape?
- **Función:** X = A / B, donde A son los contextos con usabilidad y riesgo aceptables y B los contextos requeridos.
- **Contextos requeridos (B = 4).** Se aplica la reducción por inspección del Anexo A.3 de la norma: no se prueban todas las combinaciones, sino las que pueden cambiar el resultado. Se supone que la plataforma del teléfono no interactúa con la edad del usuario; si las pruebas formativas muestran lo contrario, se agregan contextos.

  | Contexto | Usuario | Teléfono | Collar | Origen |
  |---|---|---|---|---|
  | C1 | Dueño de 18 a 59 años | Android de gama baja o media | Con cobertura, a cielo abierto | `RNF-15` #118, `RNF-12` #115 |
  | C2 | Dueño de 18 a 59 años | iOS | Con cobertura, a cielo abierto | `RNF-15` #118 |
  | C3 | Dueño de 60 años o más | Su propio teléfono | Con cobertura, a cielo abierto | `RNF-14` #117 |
  | C4 | Cualquier dueño | Su propio teléfono | Sin cobertura celular, con GPS a cielo abierto | Extensión offline: `RF-15` #87, `RF-16` #88, `RF-17` #89, `RF-18` #90 |

- **Cuándo un contexto es «aceptable».** Debe cumplir las tres condiciones siguientes:
  1. Al menos el 90 % de los intentos son exitosos. Con 3 participantes por contexto, eso significa 3 de 3.
  2. Al menos el 90 % de los intentos exitosos tienen T ≤ 30 s (ficha 3.2).
  3. **Riesgo aceptable:** ningún intento termina con el dueño dirigiéndose a un lugar equivocado.
- **El caso C4.** El corte se provoca con un **modo de prueba del firmware** que apaga el módem celular y deja activo el GPS. Así, el corte es igual para los 3 participantes y se puede repetir. Este modo lo incluye la Rama Firmware (`[ACT-08]`) y sirve también para las pruebas de `[MED-09]` (#178), confirmado en [[07d-Proceso-Implementacion]] y [[07e-Proceso-Verificacion]]. Que el dueño lea la última posición como si fuera en vivo es justo el error de riesgo de la condición 3. Por eso, en C4 el intento es exitoso solo si el dueño:
  - identifica la última ubicación válida y su hora;
  - reconoce que no es una posición en vivo;
  - después de la reconexión, encuentra el tramo sincronizado del recorrido.
- **Fuente del dato:** los mismos registros de las fichas 3.1 y 3.2, agrupados por contexto. Como cada participante hace un solo escape simulado, los 12 participantes se reparten así:
  - 3 en C1 (Android, menores de 60 años);
  - 3 en C2 (iOS, menores de 60 años);
  - 3 en C3 (mayores de 60 años, que cumplen el mínimo de `RNF-14`);
  - 3 en C4 (sin cobertura).

  Al reclutar, el equipo verifica que haya al menos 3 usuarios de iOS. Si no se consiguen, se registra como riesgo en lugar de unir C1 y C2.
- **Cuándo se recolecta:** escapes simulados de `[ACT-17]`, semanas 19–21.
- **Umbral:** X = 1. Cada contexto representa a un grupo de dueños que el cliente pidió atender. Un contexto que falla significa que ese grupo (los mayores, los usuarios de un teléfono barato o quien pierde la señal) no puede encontrar a su mascota en una emergencia.
  - **Límite declarado:** con 3 personas por contexto, el resultado no es una prueba estadística. Indica que no hay evidencia de un problema en ese contexto. La norma advierte que la confianza depende del número de usuarios (sección 6.3).
