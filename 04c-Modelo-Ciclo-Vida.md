# Paso 4.4 — Modelo de Ciclo de Vida

_Definición formal del modelo de ciclo de vida del proyecto (p. ej.
cascada, paralelo, iterativo, incremental, etc.), a partir del mapa de
procesos generado en el Paso 3 (ver `docs/mapa-procesos.md`)._

## Modelo seleccionado

**Modelo de Desarrollo Concurrente en Ramas Paralelas (Secuencial por Fases con Bifurcación)**

## Orden y relación entre los procesos seleccionados

El ciclo de vida técnico de **PetTracker** se organiza en **cuatro etapas macro** que articulan una definición arquitectónica central, la construcción simultánea de sus dos componentes principales y una convergencia final hacia el despliegue:

1. **Etapa 1 — Definición y Arquitectura Base (Flujo Único Inicial):**
   * **Definición de necesidades y requisitos de los interesados (6.4.2)** → **Definición de requisitos del sistema/software (6.4.3)** → **Definición de la arquitectura (6.4.4)**.
   * *Relación:* Estos procesos operan de forma estrictamente secuencial. La salida de la arquitectura del sistema establece los límites técnicos, protocolos de comunicación e interfaces entre el dispositivo físico y la nube, actuando como el punto de bifurcación del proyecto.

2. **Etapa 2 — Ingeniería de Detalle y Construcción (Ejecución en Dos Ramas Paralelas):**
   Una vez aprobada la arquitectura, el desarrollo se divide en dos flujos independientes que avanzan de manera concurrente:
   * **Rama Firmware (Collar IoT):** *Definición del diseño (6.4.5)* → *Implementación (6.4.7)* → *Verificación (6.4.9)*. Se enfoca en la lógica embebida de ahorro de energía, almacenamiento local sin conexión (180 registros) y sincronización por lotes.
   * **Rama Plataforma y App Móvil:** *Definición del diseño (6.4.5)* → *Implementación (6.4.7)* → *Verificación (6.4.9)*. Se concentra en los servicios en la nube, motor de alertas, base de datos e interfaz móvil en React Native.
   * *Relación:* Ambas líneas de trabajo avanzan sin bloquearse mutuamente gracias a los contratos de interfaz definidos en la arquitectura (6.4.4) y al soporte de Gestión de la Configuración (6.3.5). Cada rama debe aprobar su propia verificación unitaria y de componentes (6.4.9) antes de continuar.

3. **Etapa 3 — Convergencia e Integración:**
   * **Integración (6.4.8)**.
   * *Relación:* Funciona como punto de sincronización obligatoria (*join*). Requiere la convergencia del firmware verificado, la plataforma/app verificadas y los collares físicos aceptados del proveedor mediante el proceso de *Adquisición (6.1.1)*.

4. **Etapa 4 — Cierre Técnico y Despliegue (Flujo Único Final):**
   * **Validación (6.4.11)** → **Transición (6.4.10)**.
   * *Relación:* Con el sistema completo integrado, se ejecutan pruebas de campo en entorno real y evaluación de usabilidad (SUS) para obtener la aceptación del cliente, habilitando finalmente el paso a producción y la publicación en tiendas de aplicaciones.

## Justificación

La adopción de un **modelo concurrente con ramas paralelas** responde a las exigencias técnicas, temporales y operativas de **PetTracker**:

* **Naturaleza híbrida del sistema (IoT + Software Móvil/Cloud):** El proyecto requiere desarrollar software embebido para un collar GPS de terceros y, simultáneamente, construir una aplicación móvil multiplataforma respaldada por servicios en la nube. Ejecutar ambas líneas de forma puramente secuencial comprometería el plazo de **seis meses** establecido para la entrega.
* **Desacoplamiento mediante contratos de interfaz:** Al formalizar la arquitectura del sistema (6.4.4) y sus interfaces antes de dividir el trabajo, los equipos de firmware y de software pueden diseñar, codificar y probar sus módulos en paralelo apoyándose en simuladores, eliminando tiempos muertos.
* **Mitigación temprana de riesgos técnicos:** Exigir una *Verificación (6.4.9)* independiente al cierre de cada rama asegura que los defectos de lógica embebida (como pérdida de datos en memoria local) o de rendimiento móvil (tiempos de respuesta superiores a 3 segundos) se corrijan antes de la etapa de *Integración (6.4.8)* con el hardware físico.
* **Sincronización con la adquisición de hardware:** Este esquema permite alinear el avance técnico con la compra y recepción de prototipos del collar (*Adquisición 6.1.1*), evitando que los tiempos logísticos del proveedor detengan el desarrollo de la aplicación móvil.