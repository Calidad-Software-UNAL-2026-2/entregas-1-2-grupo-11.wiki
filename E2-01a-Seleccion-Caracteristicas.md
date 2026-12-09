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

Por cada característica incluida:

1. Cree un issue con el formulario **Característica de calidad** (`[CAR-XX]`): definición adaptada al dominio y necesidades o RNF que la motivan. Asigne al integrante responsable.
2. Cree **como mínimo dos (2)** medidas de la ISO/IEC 25023:2016 con el formulario **Medida de calidad de producto** (`[MED-XX] <Subcaracterística>: <nombre de la medida>`). Se recomienda que sean de subcaracterísticas distintas, aunque no es obligatorio.
3. Asocie cada medida a su característica como **sub-issue**. Se hace desde la medida, después de crearla: abra el issue `[MED-XX]` → en el panel derecho, **Relationships** → **Add parent** → busque el issue `[CAR-XX]` y selecciónelo.
4. Agregue a cada medida el label `origen:rnf` o `origen:implicita`.

Mínimo esperado: **3 características y 6 medidas en total**. Las necesidades implícitas **no modifican** la línea base de requisitos de la Entrega 1: se registran como tales (con el label `origen:implicita`) y muestran qué faltó en el levantamiento de requisitos.

## 3. Vista "Plan de Medición" del Project

El equipo docente ya agregó al Project del equipo la vista **Plan de Medición** (una tabla filtrada por `label:"tipo:medida-producto"`, con la columna *Labels* visible). Falta un ajuste que debe hacer el equipo, **una sola vez**:

1. Abra el Project del equipo y seleccione la pestaña **Plan de Medición**.
2. Abra el menú de la vista (la flecha junto al nombre de la pestaña) → **Group by** → **Parent issue**.
3. Pulse **Save** para guardar la vista.

Así se ven todas las medidas agrupadas bajo su característica, y se distingue a simple vista cuáles provienen de un RNF y cuáles son necesidades implícitas. Una medida que aparece en el grupo *No Parent issue* aún no se ha asociado a su característica.
