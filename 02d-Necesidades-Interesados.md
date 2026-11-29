# Paso 2.3 — Necesidades de los Interesados

_Derivadas de los actores y las necesidades de negocio: qué necesita
cada actor para que se cumpla la necesidad de negocio._

| Interesado | Necesidad | Relacionada con (necesidad de negocio) | Cubierta por |
|---|---|---|---|
| Dueño de mascota | **NI-01** – Ver en un mapa, de forma rápida y en tiempo real, dónde está su mascota para poder ir a buscarla sin demora. | N-1 | RF-01, RF-08, RNF-07, RNF-12, RNF-13 |
| Dueño de mascota | **NI-02** – Ser avisado de inmediato cuando su mascota salga de un área que él definió como segura, antes de que se aleje demasiado. | N-2 | RF-02, RF-03, RF-04, RF-05, RF-06, RNF-11 |
| Dueño de mascota | **NI-03** – Compartir la ubicación de su mascota con familiares o amigos para sumar personas a la búsqueda. | N-3 | RF-23, RF-27 |
| Dueño de mascota | **NI-04** – Registrarse, registrar a su mascota y activar el dispositivo con una aplicación clara, que usuarios de cualquier edad puedan manejar sin conocimientos técnicos. | N-4 | RF-24, RF-25, RF-26, RNF-14 |
| Dueño de mascota | **NI-05** – Tener la certeza de que su información personal y la ubicación de su mascota están protegidas. | N-5 | RF-24, RF-28, RNF-10, RNF-18 |
| Dueño de mascota | **NI-06** – Acceder a consejos de seguridad y compartir experiencias con otros dueños en una comunidad. | N-6 | Fuera de alcance v1.0 _(ver nota 1)_ |
| Dueño de mascota | **NI-07** – Recibir ayuda técnica desde la propia aplicación cuando tenga un problema. | N-7 | RF-29 |
| Dueño de mascota | **NI-08** – Contar con una solución integrada (dispositivo y app) de costo accesible. | N-4 | RNF-15 _(ver nota 2)_ |
| Dueño de mascota | **NI-09** – Saber cuánta batería le queda al collar, si se está cargando y cuándo terminó la carga, y ser avisado antes de que se agote. _(Extensión; el estado de carga lo infirió el equipo en el Paso 2)_ | N-10 | RF-09, RF-10, RF-11, RF-13, RF-14, RNF-11 |
| Dueño de mascota | **NI-10** – Que el collar prolongue su operación cuando la batería esté baja, mientras él busca a su mascota. _(Extensión)_ | N-10 | RF-12, RNF-02 |
| Dueño de mascota | **NI-11** – Conocer la última ubicación válida de su mascota y la hora de ese reporte cuando se pierda la señal móvil, saber si el collar está en línea o fuera de línea y recibir alerta si la falta de señal se prolonga. _(Extensión)_ | N-10, N-1 | RF-07, RF-15, RF-18 |
| Dueño de mascota | **NI-12** – Recuperar el recorrido hecho durante una desconexión cuando el collar vuelva a tener red. _(Extensión)_ | N-10 | RF-16, RF-17, RNF-04, RNF-05 |
| Dueño de mascota | **NI-13** – Consultar los recorridos recientes de su mascota para identificar rutas de escape y zonas que frecuenta. _(Extensión)_ | N-11 | RF-19, RF-20, RF-21, RF-22, RNF-06, RNF-07 |
| Dueño de mascota | **NI-29** – Que el collar adquirido sea ligero, resistente al agua y dure al menos un día completo con una carga para que la mascota pueda llevarlo puesto siempre. _(Ver nota 4)_ | N-1, N-10 | RNF-01, RNF-08 |
| Administrador de la plataforma | **NI-14** – Gestionar usuarios y sus cuentas desde un panel de control. | N-7 | RF-31 |
| Administrador de la plataforma | **NI-15** – Analizar los datos de rastreo (agregados y anonimizados) para detectar problemas y mejorar el servicio. | N-7 | RF-30, RF-32 |
| Administrador de la plataforma | **NI-16** – Recibir y responder reportes de incidentes de los usuarios. | N-7 | RF-29, RF-32 |
| Administrador de la plataforma | **NI-17** – Contar con una plataforma que permita incorporar nuevos servicios (por ejemplo, alertas de salud) sin rehacer el sistema. | N-8 | RNF-16 |
| Administrador de la plataforma | **NI-18** – Proteger los datos de los usuarios y mantener la plataforma disponible, con tiempos de recuperación cortos ante fallos. | N-5, N-7 | RNF-09, RNF-10, RNF-17 |
| Soporte técnico | **NI-19** – Recibir las consultas de los usuarios por un canal integrado en la aplicación para atenderlas con rapidez. | N-7 | RF-29 |
| Soporte técnico | **NI-20** – Poder derivar al administrador los incidentes que no pueda resolver por sí mismo. | N-7 | RF-29 |
| Familiares o amigos | **NI-21** – Acceder de forma sencilla a la ubicación de la mascota que el dueño les compartió, para ayudar a buscarla. | N-3 | RF-27 |
| Familiares o amigos | **NI-22** – Ver únicamente la información que el dueño decidió compartir, sin acceso a otros datos personales. | N-5 | RF-27, RF-28, RNF-18 |
| Veterinarios | **NI-23** – Contar con una plataforma que pueda integrarse en el futuro para ofrecer alertas de salud de la mascota. | N-8 | RNF-16 |
| Veterinarios | **NI-24** – Que sus clientes tengan información y herramientas para prevenir pérdidas y cuidar la seguridad de sus mascotas. | N-6 | Fuera de alcance v1.0 _(ver nota 1)_ |
| Organizaciones de bienestar animal | **NI-25** – Que haya menos mascotas perdidas y se recuperen más rápido, lo que reduce los casos de abandono. | N-1, N-6 | Beneficio indirecto _(ver nota 3)_ |
| Organizaciones de bienestar animal | **NI-26** – Que la comunidad promueva la educación en seguridad y cuidado de las mascotas. | N-6 | Fuera de alcance v1.0 _(ver nota 1)_ |
| Tiendas de mascotas | **NI-27** – Contar con un producto integrado (dispositivo y app) de costo accesible para ofrecer a sus clientes. | N-4 | _(ver nota 2)_ |
| Tiendas de mascotas | **NI-28** – Poder confiar en que el servicio es seguro y fiable, para recomendarlo. | N-5 | RNF-09, RNF-10 |

### Notas sobre necesidades sin requisito funcional directo en esta versión

1. **Nota 1 — Comunidad y educación (`NI-06`, `NI-24`, `NI-26`):** El modelo verbal menciona una comunidad de usuarios, pero por decisión formal del equipo en el Paso 4 (ver `04b-Declaracion-Alcance`) el módulo de comunidad, foros y publicación de consejos **no entra en el alcance de esta primera versión (v1.0)** para priorizar la entrega en 6 meses del núcleo de rastreo resiliente. Por tanto, estas necesidades no generan requisitos funcionales en este ciclo y quedan postergadas para versiones futuras.
2. **Nota 2 — Costo accesible (`NI-08`, `NI-27`):** No es una funcionalidad del software; se atiende mediante la selección de un collar GPS comercial de bajo costo en el proceso de Adquisición (`6.1.1`), el presupuesto (Paso 6) y el contrato (Paso 8). `RNF-15` cubre únicamente la accesibilidad tecnológica (compatibilidad de la app con teléfonos de gama baja).
3. **Nota 3 — Reducción de abandono (`NI-25`):** Es un beneficio indirecto derivado de satisfacer `NI-01`, `NI-02` y `NI-03`; no requiere funciones propias.
4. **Nota 4 — Criterios físicos del collar (`NI-29`):** El equipo no diseña ni fabrica hardware; el peso máximo (≤ 45 g) y la protección IP67 (ambos consolidados en `RNF-08`) se exigen como criterios técnicos de compra y aceptación al proveedor externo (`Adquisición 6.1.1`), mientras que la autonomía operativa de 24 h (+ 6 h en ahorro, `RNF-01`/`RNF-02`) se garantiza mediante la gestión energética del firmware desarrollado sobre dicho dispositivo. _(El identificador `NI-29` se agrupa junto a las demás necesidades del Dueño de mascota conservando su código original para no alterar referencias existentes en Issues)._

> Los requisitos funcionales y no funcionales (desglose de estas
> necesidades) se gestionan como **Issues**: cada módulo es un issue padre
> (`tipo:modulo`) y sus requisitos son sub-issues (`tipo:funcional` /
> `tipo:no-funcional`). Se listan, agrupados por módulo, en la vista
> "Registro de Requisitos" del GitHub Project — no en esta página.
