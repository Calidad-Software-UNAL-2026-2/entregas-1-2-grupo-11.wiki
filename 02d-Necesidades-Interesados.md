# Paso 2.3 — Necesidades de los Interesados.

_Derivadas de los actores y las necesidades de negocio: qué necesita
cada actor para que se cumpla la necesidad de negocio._

| Interesado | Necesidad | Relacionada con (necesidad de negocio) | Cubierta por |
|---|---|---|---|
| Dueño de mascota | **NI-01** – Ver en un mapa, de forma rápida y en tiempo real, dónde está su mascota para poder ir a buscarla sin demora. | N-1 |RF-01, RF-08, RNF-07, RNF-12, RNF-13 |
| Dueño de mascota | **NI-02** – Ser avisado de inmediato cuando su mascota salga de un área que él definió como segura, antes de que se aleje demasiado. | N-2 | RF-02, RF-03, RF-04, RF-05, RF-06, RNF-11 |
| Dueño de mascota | **NI-03** – Compartir la ubicación de su mascota con familiares o amigos para sumar personas a la búsqueda. | N-3 | RF-23, RF-27 |
| Dueño de mascota | **NI-04** – Registrarse, registrar a su mascota y activar el dispositivo con una aplicación clara, que usuarios de cualquier edad puedan manejar sin conocimientos técnicos. | N-4 | RF-24, RF-25, RF-26, RNF-14 |
| Dueño de mascota | **NI-05** – Tener la certeza de que su información personal y la ubicación de su mascota están protegidas. | N-5 | RF-24, RF-28, RNF-10, RNF-18 |
| Dueño de mascota | **NI-06** – Acceder a consejos de seguridad y compartir experiencias con otros dueños en una comunidad. | N-6 | ver notas |
| Dueño de mascota | **NI-07** – Recibir ayuda técnica desde la propia aplicación cuando tenga un problema. | N-7 | RF-29 |
| Dueño de mascota | **NI-08** – Contar con una solución integrada (dispositivo y app) de costo accesible. | N-4 | RNF-15 (ver nota 2) |
| Dueño de mascota | **NI-09** – Saber cuánta batería le queda al collar, si se está cargando y cuándo terminó la carga, y ser avisado antes de que se agote. _(Extensión, el estado de carga lo infirio el equipo en paso 2)_  | N-10 | RF-09, RF-10, RF-11, RF-13, RF-14, RNF-11 |
| Dueño de mascota | **NI-10** – Que el collar prolongue su operación cuando la batería esté baja, mientras él busca a su mascota. _(Extensión)_ | N-10 | RF-12, RNF-02 |
| Dueño de mascota | **NI-11** – Conocer la última ubicación válida de su mascota y la hora de ese reporte cuando se pierda la señal móvil. _(Extensión)_ | N-10, N-1 | RF-07, RF-15, RF-18 |
| Dueño de mascota | **NI-12** – Recuperar el recorrido hecho durante una desconexión cuando el collar vuelva a tener red. _(Extensión)_ | N-10 | RF-16, RF-17, RNF-04, RNF-05 |
| Dueño de mascota | **NI-13** – Consultar los recorridos recientes de su mascota para identificar rutas de escape y zonas que frecuenta. _(Extensión)_ | N-11 | RF-19, RF-20, RF-21, RF-22, RNF-06, RNF-07 |
| Dueño de mascota | **NI-29** – Que el collar sea ligero, resistente al agua y dure al menos un día completo con una carga para que la mascota pueda llevarlo puesto siempre. | N-1, N-10 | RNF-01, RNF-08, RNF-19 |
| Administrador de la plataforma | **NI-14** – Gestionar usuarios y sus cuentas desde un panel de control. | N-7 | RF-31 |
| Administrador de la plataforma | **NI-15** – Analizar los datos de rastreo para detectar problemas y mejorar el servicio. | N-7 | RF-30, RF-32 |
| Administrador de la plataforma | **NI-16** – Recibir y responder reportes de incidentes de los usuarios. | N-7 | RF-29, RF-32 |
| Administrador de la plataforma | **NI-17** – Contar con una plataforma que permita incorporar nuevos servicios (por ejemplo, alertas de salud) sin rehacer el sistema. | N-8 | RNF-16 |
| Administrador de la plataforma | **NI-18** – Proteger los datos de los usuarios y mantener la plataforma disponible, con tiempos de recuperación cortos ante fallos. | N-5, N-7 | RNF-09, RNF-10, RNF-17 |
| Soporte técnico | **NI-19** – Recibir las consultas de los usuarios por un canal integrado en la aplicación para atenderlas con rapidez. | N-7 | RF-29 |
| Soporte técnico | **NI-20** – Poder derivar al administrador los incidentes que no pueda resolver por sí mismo. | N-7 | RF-29 |
| Familiares o amigos | **NI-21** – Acceder de forma sencilla a la ubicación de la mascota que el dueño les compartió, para ayudar a buscarla. | N-3 | RF-27 |
| Familiares o amigos | **NI-22** – Ver únicamente la información que el dueño decidió compartir, sin acceso a otros datos personales. | N-5 | RF-27, RF-28, RNF-18 |
| Veterinarios | **NI-23** – Contar con una plataforma que pueda integrarse en el futuro para ofrecer alertas de salud de la mascota. | N-8 | RNF-16 |
| Veterinarios | **NI-24** – Que sus clientes tengan información y herramientas para prevenir pérdidas y cuidar la seguridad de sus mascotas. | N-6 | ver notas |
| Organizaciones de bienestar animal | **NI-25** – Que haya menos mascotas perdidas y se recuperen más rápido, lo que reduce los casos de abandono. | N-1, N-6 | ver notas |
| Organizaciones de bienestar animal | **NI-26** – Que la comunidad promueva la educación en seguridad y cuidado de las mascotas. | N-6 | ver notas |
| Tiendas de mascotas | **NI-27** – Contar con un producto integrado (dispositivo y app) de costo accesible para ofrecer a sus clientes. | N-4 | ver notas |
| Tiendas de mascotas | **NI-28** – Poder confiar en que el servicio es seguro y fiable, para recomendarlo. | N-5 | RNF-09, RNF-10 |

**Necesidades sin requisito de solución en esta versión**

 **(NI-06, NI-24, NI-26):Comunidad y educación.** El modelo verbal menciona
   una comunidad de usuarios, pero la decisión de incluirla en el alcance se
   toma en el Paso 4 (ver 04b-Declaracion-Alcance). Mientras no se incluya, no
   tiene requisitos funcionales.

 **(NI-08, NI-27): Costo accesible.** No es una capacidad del software: se
   atiende con la elección de componentes de bajo costo, el presupuesto
   (Paso 6) y el contrato. RNF-15 cubre solo la parte de accesibilidad
   tecnológica (que la app funcione en teléfonos de gama baja).

 **(NI-25): Menos abandono.** Es un beneficio indirecto que resulta de cumplir
   NI-01, NI-02 y NI-03; no requiere funciones propias.

> Los requisitos funcionales y no funcionales (desglose de estas
> necesidades) se gestionan como **Issues**: cada módulo es un issue padre
> (`tipo:modulo`) y sus requisitos son sub-issues (`tipo:funcional` /
> `tipo:no-funcional`). Se listan, agrupados por módulo, en la vista
> "Registro de Requisitos" del GitHub Project — no en esta página.
