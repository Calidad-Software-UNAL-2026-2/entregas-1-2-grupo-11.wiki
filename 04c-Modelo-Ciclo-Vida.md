# Paso 4.4 — Modelo de Ciclo de Vida

_Definición formal del modelo de ciclo de vida del proyecto (p. ej.
cascada, paralelo, iterativo, incremental, etc.), a partir del mapa de
procesos generado en el Paso 3 (ver `docs/mapa-procesos.md`)._

## Modelo seleccionado

**Modelo de Desarrollo Concurrente en Ramas Paralelas (Secuencial por Fases con Bifurcación)**

## Orden y relación entre los procesos seleccionados

A partir de los 12 procesos clave caracterizados en el Paso 3, el ciclo de vida de **PetTracker** se estructura en **cuatro etapas macro** que combinan una fase inicial de definición única, una ejecución simultánea en dos líneas técnicas independientes y una fase final de convergencia y entrega:

1. **Etapa 1 — Definición y Arquitectura Base (Flujo Único Inicial):**
   * **Definición de necesidades y requisitos de los interesados (6.4.2)** → **Definición de requisitos del sistema/software (6.4.3)** → **Definición de la arquitectura (6.4.4)**.
   * *Relación:* Estos tres procesos operan de manera estrictamente secuencial. La salida de la arquitectura del sistema establece los límites técnicos, protocolos de comunicación e interfaces entre el collar físico y la nube, actuando como el punto de bifurcación del proyecto.

2. **Etapa 2 — Ingeniería de Detalle y Construcción (Ejecución en Dos Ramas Paralelas):**
   Una vez aprobada la arquitectura, el desarrollo se divide en dos flujos independientes que avanzan de forma simultánea:
   * **Rama A (Firmware del Collar):** *Definición del diseño, rama firmware (6.4.5)* → *Implementación, rama firmware (6.4.7)* → *Verificación, rama firmware (6.4.9)*. Se enfoca en la lógica embebida de ahorro de energía, almacenamiento local offline (180 registros) y sincronización por lotes.
   * **Rama B (Plataforma Backend y App Móvil):** *Definición del diseño, rama plataforma y app (6.4.5)* → *Implementación, rama plataforma y app (6.4.7)* → *Verificación, rama plataforma y app (6.4.9)*. Se concentra en los servicios en la nube, motor de alertas, base de datos e interfaz móvil en React Native.
   * *Relación:* Ambas ramas operan sin bloquearse mutuamente gracias a los contratos de interfaz definidos en la arquitectura (6.4.4) y al soporte continuo de Gestión de la Configuración (6.3.5). Cada rama debe superar su propia verificación unitaria y de componentes (6.4.9) antes de avanzar.

3. **Etapa 3 — Convergencia e Integración:**
   * **Integración (6.4.8)**.
   * *Relación:* Actúa como punto de sincronización obligatoria (*join*). Requiere tres entradas simultáneas: el firmware verificado (Rama A), la plataforma y app verificadas (Rama B) y los collares físicos aceptados del proveedor mediante el proceso estratégico de *Adquisición (6.1.1)*.

4. **Etapa 4 — Cierre Técnico y Despliegue (Flujo Único Final):**
   * **Validación (6.4.11)** → **Transición (6.4.10)**.
   * *Relación:* Con el sistema completamente integrado, se ejecutan las pruebas de campo en entorno real y pruebas de usabilidad (SUS) para obtener la aceptación del cliente, habilitando finalmente el paso a producción y publicación en tiendas de aplicaciones.

## Justificación

La elección de un **modelo concurrente con ramas paralelas** responde directamente a las características técnicas, temporales y de dominio de **PetTracker**:

* **Naturaleza híbrida del dominio (IoT + Software Móvil/Cloud):** El sistema exige construir software embebido para un dispositivo físico de terceros (collar GPS) y, al mismo tiempo, desarrollar una aplicación móvil multiplataforma con servicios en la nube. Ejecutar ambas líneas en serie haría inviable cumplir con el plazo de **seis meses** estipulado en el modelo verbal.
* **Desacoplamiento mediante arquitectura e interfaces:** Al definir formalmente la arquitectura (6.4.4) y los requisitos de interfaz (02e) antes de bifurcar el trabajo, los equipos de firmware y de plataforma pueden diseñar, codificar y verificar sus componentes en paralelo utilizando simuladores, reduciendo tiempos muertos.
* **Control de riesgos de integración temprana:** Exigir un proceso de *Verificación (6.4.9)* independiente al final de cada rama asegura que los defectos de lógica embebida (como pérdida de paquetes en memoria local) o de rendimiento móvil (tiempos de carga > 3s) se detecten antes de la costosa etapa de *Integración (6.4.8)* con el hardware físico real.
* **Sincronización con la cadena de suministro:** Este modelo permite alinear el desarrollo técnico con el proceso estratégico de *Adquisición (6.1.1)*, dando margen para gestionar tiempos de entrega y pruebas de prototipos con el proveedor de los collares sin detener el avance del desarrollo de la aplicación móvil.