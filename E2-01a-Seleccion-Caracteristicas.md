# Entrega 2 · Paso 1a — Selección de características de calidad de producto

> **Tipo de documento:** página de trabajo del equipo. Complete la tabla de la sección 1 en esta misma página. La caracterización y las medidas de cada característica seleccionada **no** van aquí: se registran como issues `[CAR-XX]` y `[MED-XX]` (sección 2).

---
## 1. Selección (ISO/IEC 25010:2011)

Seleccione **como mínimo tres (3)** de las ocho características, teniendo en cuenta los RNF de la Entrega 1, el modelo verbal y su extensión. Justifique por qué se **incluye** cada característica seleccionada y por qué se **excluye** cada una de las restantes. Cuando la justificación se apoye en un RNF, escriba su número precedido de `#`.

| Característica | ¿Se incluye? (Sí / No) | Justificación | Issue `[CAR-XX]` |
|---|---|---|---|
| Adecuación funcional | **Sí** | Lo que vende PetTracker es que el dueño encuentre a su mascota, y eso exige resultados correctos: una posición errada lo manda al lugar equivocado y una alerta de geocerca falsa le quita confianza en el aviso. La precisión ≤ 10 m (#108, RNF-07) se registró en la Entrega 1 como «Rendimiento / Eficiencia», pero en la norma es **Corrección funcional**: mide qué tan exacto es el resultado, no qué tan rápido llega. | `[CAR-01]` #165 |
| Eficiencia de desempeño | **Sí** | Concentra la mayoría de los RNF, porque una mascota extraviada se aleja rápido. **Comportamiento temporal:** carga de la app ≤ 3 s (#115), respuesta de las funciones de rastreo ≤ 2 s (#116), historial ≤ 3 s (#114), despacho de alertas críticas ≤ 2 s (#107) y sincronización offline ≤ 60 s (#113). **Utilización de recursos:** la batería es el recurso escaso del collar; la autonomía de 24 h (#109) y las 6 h del modo ahorro (#110) dependen de cuánto tiempo mantiene el firmware encendidos el GNSS y el módem, aunque en la Entrega 1 se registraron como «Disponibilidad / Fiabilidad». | `[CAR-02]` #166 |
| Compatibilidad | No | Ningún RNF la motiva. La interoperabilidad entre collar, plataforma y servicios externos (mapas, push, correo) ya está fijada por los requisitos de interfaz `RI-01` a `RI-09` y se comprueba en la integración extremo a extremo (`[ACT-16]`). La app no comparte recursos críticos con otros productos del teléfono. El RNF de Android e iOS (#118), registrado como «Compatibilidad», corresponde en la norma a Portabilidad. | — |
| Usabilidad | No | Su único RNF (#117, SUS ≥ 80) mide la percepción de usuarios reales haciendo tareas reales en su contexto, es decir, **calidad en uso**. Se controla en el Paso 2 como Satisfacción ([[E2-02a-Calidad-En-Uso]]) con el cuestionario SUS; medirla también aquí duplicaría el control. | — |
| Fiabilidad | **Sí** | Es el corazón de la extensión del modelo verbal: el rastreo debe seguir funcionando cuando falla la red, justo durante un extravío. **Tolerancia a fallos:** cero pérdida de los 180 registros del buffer offline (#112). **Disponibilidad y Recuperabilidad:** 99,9 % mensual y MTTR ≤ 30 min de la plataforma (#105), más 0 min de caída por despliegues planificados (#120). El peso ≤ 45 g e IP67 (#111), registrado como «Tolerancia ambiental», es un criterio de compra del hardware: se verifica en la aceptación del lote (`[ACT-06]`), no con medidas de software. | `[CAR-03]` #167 |
| Seguridad | **Sí** | La ubicación histórica de una mascota revela la rutina y el domicilio de su dueño. **Confidencialidad:** cifrado TLS 1.3 en tránsito y AES-256 en reposo (#106); control de acceso por rol, enlaces compartidos sin datos personales y panel administrativo con datos anonimizados (#124). | `[CAR-04]` #168 |
| Mantenibilidad | **Sí** | Los collares quedan en el cuello de las mascotas, sin acceso físico: corregirlos solo es posible con actualizaciones remotas (OTA) que no interrumpan el rastreo y vuelvan a la versión anterior si fallan (#120). Además, la plataforma debe admitir servicios nuevos, como alertas de salud, sin tocar los módulos de rastreo, alertas y sincronización (#119). Ambos son **Modificabilidad**. | `[CAR-05]` #169 |
| Portabilidad | No | Su único RNF (#118, Android e iOS y distintos dispositivos; en la norma, **Adaptabilidad**) lo resuelve la elección de React Native, con un solo código para las dos plataformas, y se verifica como aprobado o rechazado en la matriz de teléfonos de la verificación de la Rama 2 (`[ACT-15]`). El collar es un hardware comercial fijo que no se instala ni se porta a otro entorno. | — |

**Resultado:** se seleccionan **5 de las 8** características (Adecuación funcional, Eficiencia de desempeño, Fiabilidad, Seguridad y Mantenibilidad) y se excluyen 3 (Compatibilidad, Usabilidad y Portabilidad).

> **Nota sobre los nombres de la Entrega 1:** el formulario de RNF no usaba exactamente los nombres de la norma. Ubique cada RNF en la característica de la ISO/IEC 25010:2011 que corresponda.

## 2. Caracterización y medidas (en Issues)

La caracterización (definición adaptada al dominio y necesidades o RNF que la motivan) y las medidas de cada característica incluida se registran como issues. Cada medida `[MED-XX]` es sub-issue de su característica `[CAR-XX]` y lleva el label `origen:rnf` u `origen:implicita`.

**Resultado:** 5 características y 15 medidas de la ISO/IEC 25023:2016 (11 provienen de un RNF y 4 son necesidades implícitas). Los 15 RNF ubicados en las características incluidas llegan al menos a una medida.

### 2.1 Características (issues padre)

| Issue | Característica | Responsable | RNF que la motivan | Necesidad implícita identificada |
|---|---|---|---|---|
| `[CAR-01]` #165 | Adecuación funcional | @MasterJeremito54 | #108 | Alertas de geocerca falsas u omitidas por el error del GPS: ningún RNF fija cuántas se toleran. |
| `[CAR-02]` #166 | Eficiencia de desempeño | @elhalconsas | #115, #116, #114, #107, #113, #109, #110 | Reconexión simultánea de muchos collares cuando vuelve la red: los RNF fijan latencias, pero no la carga bajo la que se cumplen. |
| `[CAR-03]` #167 | Fiabilidad | @Jmedinabe | #105, #112, #120 | — |
| `[CAR-04]` #168 | Seguridad | @manuelrestrepo23 | #106, #124 | Autenticación de cada collar ante la plataforma: sin ella, un tercero puede inyectar posiciones falsas. |
| `[CAR-05]` #169 | Mantenibilidad | @Gmiercrack | #119, #120 | Registro suficiente para diagnosticar de forma remota un collar que dejó de reportar. |

### 2.2 Medidas (sub-issues)

| Issue | Padre | Subcaracterística | Medida de referencia (ISO/IEC 25023:2016) | Origen | RNF |
|---|---|---|---|---|---|
| `[MED-01]` #170 | `[CAR-01]` #165 | Corrección funcional | FCr-1-G — Functional correctness (precisión GPS) | `origen:rnf` | #108 |
| `[MED-02]` #171 | `[CAR-01]` #165 | Corrección funcional | FCr-1-G — Functional correctness (alertas de geocerca) | `origen:implicita` | — |
| `[MED-03]` #172 | `[CAR-02]` #166 | Comportamiento temporal | PTb-2-G — Response time adequacy (app móvil) | `origen:rnf` | #115, #116, #114 |
| `[MED-04]` #173 | `[CAR-02]` #166 | Comportamiento temporal | PTb-4-G — Turnaround time adequacy (alertas y sincronización) | `origen:rnf` | #107, #113 |
| `[MED-05]` #174 | `[CAR-02]` #166 | Utilización de recursos | PRu-3-G — Mean I/O devices utilization (radios del collar) | `origen:rnf` | #109, #110 |
| `[MED-06]` #175 | `[CAR-02]` #166 | Capacidad | PCa-1-G — Transaction processing capacity (reconexión masiva) | `origen:implicita` | — |
| `[MED-07]` #176 | `[CAR-03]` #167 | Disponibilidad | RAv-1-G — System availability | `origen:rnf` | #105, #120 |
| `[MED-08]` #177 | `[CAR-03]` #167 | Recuperabilidad | RRe-1-G — Mean recovery time | `origen:rnf` | #105 |
| `[MED-09]` #178 | `[CAR-03]` #167 | Tolerancia a fallos | RFt-1-G — Failure avoidance (buffer offline del collar) | `origen:rnf` | #112 |
| `[MED-10]` #179 | `[CAR-04]` #168 | Confidencialidad | SCo-2-G — Data encryption correctness | `origen:rnf` | #106 |
| `[MED-11]` #180 | `[CAR-04]` #168 | Confidencialidad | SCo-1-G — Access controllability | `origen:rnf` | #124 |
| `[MED-12]` #181 | `[CAR-04]` #168 | Autenticidad | SAu-1-G — Authentication mechanism sufficiency | `origen:implicita` | — |
| `[MED-13]` #182 | `[CAR-05]` #169 | Modificabilidad | MMd-2-G — Modification correctness (nuevos servicios) | `origen:rnf` | #119 |
| `[MED-14]` #183 | `[CAR-05]` #169 | Modificabilidad | MMd-2-G — Modification correctness (OTA del collar) | `origen:rnf` | #120 |
| `[MED-15]` #184 | `[CAR-05]` #169 | Analizabilidad | MAn-1-G — System log completeness | `origen:implicita` | — |

Las medidas #170 y #171, y las medidas #182 y #183, comparten subcaracterística porque miden focos distintos: posición frente a alertas, y cambios del backend frente a actualizaciones del collar. La rúbrica lo admite cuando los objetivos GQM son distintos.

Las necesidades implícitas **no modifican** la línea base de requisitos de la Entrega 1. Solo muestran qué faltó en el levantamiento: las cuatro tienen que ver con el uso real del collar en la calle (error del GPS, caídas de red de zona, suplantación de dispositivos y soporte remoto).

## 3. Vista "Plan de Medición" del Project

La vista **Plan de Medición** (filtro `label:"tipo:medida-producto"`, columna *Labels* visible) está configurada con **Group by → Parent issue**. Las 15 medidas aparecen agrupadas bajo su característica:

| Grupo (Parent issue) | Medidas | `origen:rnf` | `origen:implicita` |
|---|---|---|---|
| `[CAR-01]` #165 Adecuación funcional | `[MED-01]` #170, `[MED-02]` #171 | 1 | 1 |
| `[CAR-02]` #166 Eficiencia de desempeño | `[MED-03]` #172, `[MED-04]` #173, `[MED-05]` #174, `[MED-06]` #175 | 3 | 1 |
| `[CAR-03]` #167 Fiabilidad | `[MED-07]` #176, `[MED-08]` #177, `[MED-09]` #178 | 3 | 0 |
| `[CAR-04]` #168 Seguridad | `[MED-10]` #179, `[MED-11]` #180, `[MED-12]` #181 | 2 | 1 |
| `[CAR-05]` #169 Mantenibilidad | `[MED-13]` #182, `[MED-14]` #183, `[MED-15]` #184 | 3 | 1 |
| **Total** | **15** | **11** | **4** |

Ninguna medida queda en el grupo *No Parent issue*.