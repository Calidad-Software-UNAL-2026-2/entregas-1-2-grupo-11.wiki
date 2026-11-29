# Paso 4.4 — Modelo de Ciclo de Vida

_Definición formal del modelo de ciclo de vida del proyecto (p. ej.
cascada, paralelo, iterativo, incremental, etc.), a partir del mapa de
procesos generado en el Paso 3 (ver `docs/mapa-procesos.md`)._

## Modelo seleccionado

**Modelo de Desarrollo Concurrente en Ramas Paralelas (Secuencial por Fases con Bifurcación)**

## Orden y relación entre los procesos seleccionados

El ciclo de vida técnico de **PetTracker** se organiza en **cuatro etapas macro** que articulan una definición arquitectónica central, la construcción simultánea de sus dos componentes de software principales y una convergencia final hacia el despliegue en producción:

1. **Etapa 1 — Definición y Arquitectura Base (Flujo Único Inicial):**
   * **Definición de necesidades y requisitos de los interesados (6.4.2)** → **Definición de requisitos del sistema/software (6.4.3)** → **Definición de la arquitectura (6.4.4)**.
   * *Relación:* Estos procesos operan de forma estrictamente secuencial. La salida de la arquitectura del sistema establece los límites técnicos, protocolos de comunicación e interfaces (`RI-01` a `RI-09`) entre el firmware del collar (adquirido a un proveedor externo mediante *Adquisición 6.1.1*) y la plataforma en la nube, actuando como el punto de bifurcación del proyecto.
   * *Acoplamiento con Adquisición (6.1.1):* En paralelo al cierre de la Etapa 1 se inicia la selección del proveedor y compra de kits de desarrollo/collares de prueba, de modo que la Rama Firmware disponga del SDK y unidades físicas desde la Etapa 2 y el lote inicial aceptado esté listo antes de la Etapa 3.

2. **Etapa 2 — Ingeniería de Detalle y Construcción (Ejecución en Dos Ramas Paralelas):**
   Una vez aprobada la arquitectura, el desarrollo de software se divide en dos flujos independientes que avanzan de manera concurrente:
   * **Rama Firmware (Collar IoT):** *Definición del diseño (6.4.5)* → *Implementación (6.4.7)* → *Verificación (6.4.9)*. Se enfoca en la lógica embebida sobre el SDK del proveedor (`RI-09`): reporte periódico (30 s), modo de ahorro de emergencia (< 15 %), almacenamiento local sin conexión (180 registros FIFO), sincronización por lotes (≤ 60 s) y actualización remota (OTA).
   * **Rama Plataforma y App Móvil:** *Definición del diseño (6.4.5)* → *Implementación (6.4.7)* → *Verificación (6.4.9)*. Se concentra en los servicios en la nube (TLS 1.3 en tránsito, cifrado en reposo, motor de alertas y geocercas), analítica anonimizada, panel administrativo, visor web de enlaces compartidos e interfaz móvil en React Native (Android/iOS).
   * *Relación:* Ambas líneas de trabajo avanzan sin bloquearse mutuamente gracias a los contratos de interfaz definidos en la arquitectura (6.4.4) y al soporte de *Gestión de la Configuración (6.3.5)*. Cada rama debe aprobar su propia verificación unitaria y de componentes (6.4.9) antes de continuar.

3. **Etapa 3 — Convergencia e Integración:**
   * **Integración (6.4.8)**.
   * *Relación:* Funciona como punto de sincronización obligatoria (*join*). Requiere la convergencia del firmware verificado, la plataforma/app verificadas y los collares físicos aceptados del proveedor externo mediante el proceso estratégico de *Adquisición (6.1.1)*.

4. **Etapa 4 — Cierre Técnico y Despliegue (Flujo Único Final):**
   * **Validación (6.4.11)** → **Transición (6.4.10)**.
   * *Relación:* Con el sistema completo integrado, se ejecutan pruebas de campo en entorno real (precisión GPS ≤ 10 m a cielo abierto, escenarios de pérdida de cobertura y evaluación de usabilidad SUS ≥ 80) para obtener la aceptación del cliente, habilitando finalmente el despliegue en producción, la carga del firmware en el lote inicial de collares aceptados y la publicación de la aplicación v1.0 en Google Play y App Store.

## Compuertas de calidad (*quality gates*) y manejo de retornos por defectos

Aunque el modelo es secuencial por etapas macro, **no es un ciclo rígido sin retroalimentación**: el paso entre etapas está controlado por compuertas de calidad supervisadas por *Aseguramiento de la Calidad (6.3.8)*, *Medición (6.3.7)* y *Gestión de la Configuración (6.3.5)*:

* **Retorno dentro de cada rama (`6.4.9 → 6.4.7 / 6.4.5`):** Si la verificación de firmware o de plataforma/app detecta incumplimientos de RF o de RNF (consumo energético, pérdida de registros en el buffer FIFO, carga > 3 s o respuesta > 2 s), el defecto se registra y se corrige dentro de la misma rama antes de habilitar la integración.
* **Retorno desde Integración (`6.4.8 → ramas`):** Si al unir firmware, collar físico, red móvil y plataforma aparecen fallos de protocolo, sincronización (> 60 s) o incompatibilidad OTA, se abre una solicitud de cambio controlada en `6.3.5` que devuelve el ajuste a la rama responsable sin reabrir la arquitectura completa salvo causa raíz estructural.
* **Retorno desde Validación (`6.4.11 → 6.4.7 / 6.4.8`):** Si las pruebas de campo o la evaluación SUS (< 80) revelan brechas frente a las necesidades de los interesados, se aplican correcciones acotadas y se re-ejecuta la verificación/integración afectada antes de autorizar `Transición (6.4.10)`.

## Justificación

La adopción de un **modelo concurrente con ramas paralelas** responde a las exigencias técnicas, temporales y operativas de **PetTracker**:

* **Naturaleza híbrida del software (Firmware embebido IoT + Plataforma/App Móvil):** Aunque el equipo no fabrica hardware, el proyecto exige desarrollar simultáneamente firmware embebido para un collar GPS de terceros y una aplicación móvil multiplataforma respaldada por servicios en la nube. Ejecutar ambas líneas de forma puramente secuencial comprometería el plazo de **seis meses** establecido para la entrega.
* **Desacoplamiento mediante contratos de interfaz:** Al formalizar la arquitectura del sistema (6.4.4) y sus interfaces (`RI-01` a `RI-09`) antes de dividir el trabajo, los equipos de firmware y de plataforma/app pueden diseñar, codificar y probar sus módulos en paralelo apoyándose en simuladores, eliminando tiempos muertos.
* **Mitigación temprana de riesgos técnicos:** Exigir una *Verificación (6.4.9)* independiente al cierre de cada rama asegura que los defectos de lógica embebida (como pérdida de datos en los 180 registros locales o exceso de consumo energético) o de rendimiento móvil (**tiempos de carga superiores a 3 segundos o tiempos de respuesta de rastreo superiores a 2 segundos**) se corrijan antes de la etapa de *Integración (6.4.8)* con el hardware físico.
* **Sincronización con la adquisición de hardware:** Este esquema permite alinear el avance técnico con la selección, compra y aceptación del collar comercial del proveedor (*Adquisición 6.1.1*), evitando que los tiempos logísticos del fabricante detengan el desarrollo de la plataforma y la aplicación móvil.

## Diagrama del modelo de ciclo de vida

_(Pendiente de incorporar el diagrama revisado manualmente por el equipo)._
