# Paso 4.1-4.2 — Declaración de Alcance, EDT y Entregables

## 1. Objetivos del proyecto

| Objetivo | Descripción |
| -------- | ----------- |
| Objetivo general | Desarrollar PetTracker, un sistema compuesto por un dispositivo de rastreo GPS para el collar y una aplicación móvil que permita a los dueños localizar y proteger a sus mascotas. |
| Objetivo específico 1 | Diseñar e integrar un dispositivo de rastreo GPS ligero y resistente al agua, apto para colocarse en el collar de la mascota, junto con el firmware necesario para reportar su ubicación. |
| Objetivo específico 2 | Desarrollar una aplicación móvil intuitiva para Android e iOS, donde los dueños puedan registrarse, gestionar la información de sus mascotas y activar el dispositivo. |
| Objetivo específico 3 | Mostrar en un mapa la ubicación de la mascota y notificar al dueño cuando esta salga del área de seguridad definida. |
| Objetivo específico 4 | Permitir compartir la ubicación de la mascota con familiares o amigos y ofrecer funciones de comunidad para compartir experiencias y consejos sobre su cuidado. |
| Objetivo específico 5 | Proveer herramientas de administración y soporte para gestionar usuarios, consultar datos de rastreo y atender consultas o reportes de incidentes. |
| Objetivo específico 6 | Entregar un sistema usable, seguro, confiable, mantenible y compatible con Android e iOS, de acuerdo con los umbrales de calidad definidos para el proyecto. |
| Meta de impacto | Contribuir a la seguridad y bienestar de las mascotas y brindar tranquilidad a sus dueños. La recuperación de una mascota perdida depende también de la cobertura, las condiciones de operación y la respuesta de personas externas; no se garantiza como resultado del sistema. |

## 2. Restricciones del proyecto

| Tipo | Restricción |
| ---- | ----------- |
| Tiempo | La ejecución estimada es de seis meses, incluyendo desarrollo, pruebas y lanzamiento. |
| Aplicación móvil | La aplicación debe desarrollarse para Android e iOS; el modelo verbal propone React Native. |
| Dispositivo de rastreo | El sistema integra un módulo GPS en un dispositivo ligero y resistente al agua que se coloca en el collar. El trabajo de hardware se limita al diseño/prototipo e integración con el dispositivo disponible; no comprende fabricación industrial. |
| Comunicaciones | El dispositivo transmite su ubicación mediante redes móviles. La cobertura y disponibilidad de la red dependen del operador y del entorno. |
| Rendimiento | El tiempo de carga de la aplicación no debe exceder 3 segundos en conexiones estándar y las funciones de rastreo deben responder en un máximo de 2 segundos, según las condiciones de prueba acordadas. |
| Disponibilidad | Se establece como objetivo una disponibilidad del sistema del 99,9%; su verificación dependerá del entorno y las condiciones de operación definidos para las pruebas. |
| Notificaciones | Se establece una tasa mínima de éxito del 95% en la recepción de notificaciones, medida bajo las condiciones de prueba acordadas. |
| Compatibilidad | La solución debe ser compatible con dispositivos móviles y sistemas operativos Android e iOS contemplados en la matriz de pruebas. |
| Escalabilidad | La arquitectura debe facilitar el crecimiento y la incorporación de funcionalidades; no se fija un umbral de usuarios simultáneos que no esté definido en el modelo verbal. |
| Seguridad | La información personal debe protegerse mediante cifrado y deben realizarse pruebas periódicas de vulnerabilidad. |
| Seguridad y privacidad | Los datos sensibles deben protegerse mediante cifrado, incluido el cifrado de extremo a extremo indicado en el modelo verbal, y controles de acceso para usuarios y administradores. La arquitectura debe conciliar la protección de los datos con las funciones administrativas autorizadas. |
| Usabilidad | La aplicación debe ser intuitiva y accesible para usuarios de distintas edades, con una puntuación mínima de 80 en la escala System Usability Scale (SUS). |
| Mantenibilidad | La arquitectura debe permitir incorporar funcionalidades futuras y facilitar el mantenimiento y las actualizaciones. |
| Entorno académico | La declaración delimita el producto y los entregables planificados; no presupone proveedores, servicios comerciales, publicación en tiendas ni operación productiva permanente no acordados para el proyecto. |

## 3. Qué entra en el alcance

- Registro de dueños y administración de la información de sus mascotas.
- Diseño/prototipado e integración del dispositivo de rastreo GPS para collar, incluyendo el firmware para reportar la ubicación en modos normal y de ahorro, almacenar hasta 180 registros localmente, sincronizarlos por lotes al recuperar la cobertura y admitir actualizaciones remotas.
- Activación y asociación del dispositivo con la mascota y la cuenta de su dueño.
- Visualización en un mapa de la ubicación actual, la última ubicación conocida y los recorridos históricos, así como configuración de un área de seguridad.
- Notificaciones al dueño cuando la mascota salga del área de seguridad o cuando la batería del dispositivo esté baja; la interfaz con el servicio de notificaciones móviles forma parte de la solución.
- Compartición de la ubicación de la mascota con familiares o amigos autorizados.
- Funciones de comunidad dentro de la aplicación para compartir experiencias y consejos sobre el cuidado de mascotas.
- Panel de administración para gestionar usuarios, analizar datos de rastreo y atender consultas o reportes de incidentes.
- Canal de soporte técnico accesible desde la aplicación.
- Diseño e implementación de la plataforma y la aplicación móvil para Android e iOS, con React Native propuesto para la aplicación.
- Integración con GPS/GNSS, redes móviles, mapas y notificaciones móviles; los proveedores concretos se seleccionarán durante el diseño y no se presuponen en esta declaración.
- Protección de la información sensible y controles de acceso, considerando las necesidades de privacidad tanto de los dueños como de las funciones administrativas.
- Pruebas funcionales, de integración y de validación del dispositivo, firmware, plataforma y aplicación; evaluación de rendimiento, disponibilidad, notificaciones, usabilidad, compatibilidad, seguridad y mantenibilidad según los umbrales definidos.
- Preparación del lanzamiento y documentación técnica y de usuario requerida por el proyecto, dentro de las condiciones académicas acordadas.
- Gestión del alcance, riesgos, estimación, cronograma, presupuesto y demás artefactos de planificación definidos en esta entrega.

## 4. Qué NO entra en el alcance

- Fabricación industrial, producción masiva, certificación regulatoria o comercialización del dispositivo; el proyecto se limita a su diseño/prototipo e integración con hardware disponible.
- Garantía de localización ininterrumpida o de recuperación de una mascota, especialmente cuando no haya señal GPS/GNSS o cobertura de red móvil.
- Desarrollo de aplicaciones de escritorio o de una aplicación web como producto sustituto de las aplicaciones móviles Android e iOS.
- Servicios veterinarios, historias clínicas, diagnóstico o alertas de salud de mascotas; estas últimas se mencionan como posible funcionalidad futura, no como parte de esta versión.
- Gestión de rescates, transporte, búsqueda física de mascotas o coordinación con autoridades y organizaciones externas.
- Integración con pasarelas de pago, redes sociales, plataformas veterinarias u otros servicios no especificados en el modelo verbal, aparte de las interfaces de mapas, GPS/GNSS, red móvil y notificaciones requeridas.
- Operación comercial 24/7, contratación de infraestructura de producción o compra de cuentas de desarrollador para tiendas de aplicaciones, salvo que se acuerde expresamente como parte de la ejecución.
- Implementación de una red social general, comercio de productos o servicios ajenos al rastreo y al intercambio de experiencias y consejos sobre el cuidado de mascotas.
- Incorporación de métricas de capacidad o promesas de servicio que no estén definidas en los requisitos aprobados.

> Los criterios de aceptación detallados de cada requisito se gestionan en
> los issues de requisitos y sus pruebas asociadas. Esta declaración fija
> los límites del producto y del trabajo del proyecto.

## 5. EDT / WBS

La siguiente descomposición organiza el proyecto por entregables y productos de trabajo. Los paquetes pueden convertirse posteriormente en issues o actividades del cronograma.

```mermaid
flowchart TD
    A[1. Proyecto PetTracker]

    A --> B[1.1 Planificación y gestión]
    B --> B1[1.1.1 Alcance y EDT]
    B --> B2[1.1.2 Riesgos]
    B --> B3[1.1.3 Estimación, cronograma y presupuesto]
    B --> B4[1.1.4 PMP y contrato]

    A --> C[1.2 Ingeniería de requisitos]
    C --> C1[1.2.1 Modelo y extensión verbal]
    C --> C2[1.2.2 Actores y necesidades]
    C --> C3[1.2.3 Requisitos funcionales]
    C --> C4[1.2.4 Requisitos no funcionales y de calidad]
    C --> C5[1.2.5 Requisitos de interfaz]

    A --> D[1.3 Arquitectura y diseño del sistema]
    D --> D1[1.3.1 Arquitectura del dispositivo y firmware]
    D --> D2[1.3.2 Arquitectura de plataforma y aplicación móvil]
    D --> D3[1.3.3 Interfaces de comunicación y seguridad]
    D --> D4[1.3.4 Diseño de interacción y mapas]

    A --> E[1.4 Desarrollo de componentes]
    E --> E1[1.4.1 Prototipo e integración del collar GPS]
    E --> E2[1.4.2 Firmware de ubicación y comunicación]
    E --> E3[1.4.3 Plataforma y servicios de rastreo]
    E --> E4[1.4.4 Aplicación móvil y perfiles]
    E --> E5[1.4.5 Mapas, áreas seguras y notificaciones]
    E --> E6[1.4.6 Compartición, comunidad y soporte]
    E --> E7[1.4.7 Panel de administración y privacidad]

    A --> F[1.5 Verificación y validación]
    F --> F1[1.5.1 Verificación de firmware y dispositivo]
    F --> F2[1.5.2 Verificación de plataforma y aplicación]
    F --> F3[1.5.3 Integración del sistema completo]
    F --> F4[1.5.4 Validación de campo y usabilidad]
    F --> F5[1.5.5 Pruebas de calidad y corrección de defectos]

    A --> G[1.6 Preparación y entrega]
    G --> G1[1.6.1 Documentación técnica]
    G --> G2[1.6.2 Guía de usuario y soporte]
    G --> G3[1.6.3 Preparación del lanzamiento y entrega]
    G --> G4[1.6.4 Revisión final y cierre]
```

## 6. Índice de entregables del proyecto

A continuación se enumeran todos los artefactos que componen este proyecto, dónde viven y qué contienen, a modo de índice rápido de todo el repositorio.

| Artefacto                                         | Ubicación                                                                                          | Contenido, según la rúbrica                                                                                                                                                                                                                |
| ------------------------------------------------- | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Extensión del modelo verbal                       | Wiki: `01-Extension-Modelo-Verbal`                                                                 | Funcionalidad adicional no contemplada explícitamente en el enunciado, junto con el requisito de calidad asociado, señaladas como decisión del equipo.                                                                                     |
| Tailoring de requisitos (referencia)              | Wiki: `02a-Tailoring-Normativo-Requisitos`                                                         | Ejemplo resuelto de _tailoring_ de ISO/IEC/IEEE 12207 y CMMI, articulado con BABOK v3, para el proceso de requisitos. Material de referencia, no es un entregable evaluable por sí mismo.                                                  |
| Actores                                           | Wiki: `02b-Actores`                                                                                | Actores y roles mencionados o inferibles del modelo verbal y de su extensión.                                                                                                                                                              |
| Necesidades del negocio                           | Wiki: `02c-Necesidades-Negocio`                                                                    | El porqué de alto nivel del proyecto: qué problema de negocio resuelve.                                                                                                                                                                    |
| Necesidades de los interesados                    | Wiki: `02d-Necesidades-Interesados`                                                                | Necesidades derivadas de los actores y de las necesidades de negocio: qué requiere cada actor para que la necesidad de negocio se satisfaga.                                                                                               |
| Requisitos de interfaz                            | Wiki: `02e-Requisitos-Interfaz`                                                                    | Interacciones con otros sistemas o servicios mencionados o inferidos (APIs, pasarelas de pago, notificaciones, etc.).                                                                                                                      |
| Requisitos funcionales/no funcionales             | Issues: módulos (`tipo:modulo`, issues padre) y requisitos (`tipo:funcional` / `tipo:no-funcional`, sub-issues) + Project, vista **Registro de Requisitos** | Requisitos de solución: funcionales, agrupados por módulo del sistema, y no funcionales.                                                                                                                                                   |
| Mapa de procesos (completo)                       | Wiki: `03a-Mapa-Procesos-Caracterizacion`                                                           | Selección justificada de los procesos del ciclo de vida (estratégicos, de apoyo y clave), con su desglose de Entradas, Actividades, Salidas y Recursos, y el diagrama del mapa de procesos resultante.                                     |
| Mapa de procesos (clave, generado)                | `docs/mapa-procesos.md`                                                                            | Representación interactiva, generada por el workflow de GitHub Actions, de las Entradas, Actividades, Salidas y Recursos de los procesos clave seleccionados.                                                                              |
| Tailoring de planificación (referencia)           | Wiki: `04a-Tailoring-Normativo-Planificacion-Proyecto`                                             | Ejemplo resuelto de _tailoring_ de ISO/IEC/IEEE 12207 y CMMI para el proceso de planificación del proyecto. Material de referencia, no es un entregable evaluable por sí mismo.                                                            |
| Alcance, EDT y entregables                        | Wiki: `04b-Declaracion-Alcance`                                                                    | Objetivos, restricciones, declaración de alcance (qué entra y qué no entra en el proyecto) y Estructura de Desglose del Trabajo (EDT/WBS), con su diagrama correspondiente.                                                                |
| Modelo de ciclo de vida                           | Wiki: `04c-Modelo-Ciclo-Vida`                                                                      | Definición formal y justificada del modelo de ciclo de vida del proyecto, a partir del mapa de procesos del Paso 3, con su representación gráfica.                                                                                         |
| Introducción a gestión de riesgos                 | Wiki: `05a-Intro-Gestion-Riesgos`                                                                   | _Tailoring_ de ISO/IEC/IEEE 12207 y CMMI aplicado a la gestión de riesgos, con cita textual de las cláusulas seleccionadas, e introducción de cómo el equipo la abordará.                                                                  |
| Registro de riesgos                               | Issues (label `riesgo`) + Project, vista **Registro de Riesgos**                                   | Riesgos identificados, documentados con causa, efecto, responsable, análisis cualitativo (probabilidad × impacto) y plan de acción, consolidados como línea base de riesgos del proyecto.                                                  |
| Introducción a estimación + FPA/Planning Poker    | Wiki: `06a-Intro-Estimacion`                                                                        | _Tailoring_ de ISO/IEC/IEEE 12207 y CMMI aplicado a la estimación, el cronograma y el presupuesto, con cita textual de las cláusulas seleccionadas; estimación de esfuerzos mediante Análisis de Puntos de Función (FPA) y Planning Poker. |
| Cronograma, PERT y ruta crítica                   | Issues (label `actividad`) + Project, vista **Roadmap**                                            | Cronograma por hitos y actividades, con estimación PERT (optimista, más probable, pesimista), análisis de ruta crítica y diagrama de Gantt.                                                                                                |
| Presupuesto y curva S                             | Wiki: `06b-Presupuesto-Curva-S`                                                                     | Presupuesto con reservas de contingencia y de gestión, integrado en una tabla o gráfico de curva S.                                                                                                                                        |
| Aplicación normativa (identificación y selección) | Wiki: `07a-Aplicacion-Normativa`                                                                   | Identificación de los procesos involucrados en la gestión de calidad, riesgos y ruta crítica, y selección justificada de un mínimo de tres procesos críticos, siguiendo el principio de Pareto.                                            |
| Caracterización de procesos (una por proceso)     | Wiki: `07b-Molde-Caracterizacion-Proceso` (molde, no se modifica) y una página por proceso (`07c-Proceso-<Nombre>`, `07d-Proceso-<Nombre>`, ...)                  | Caracterización de cada proceso seleccionado según ISO/IEC/IEEE 12207 y CMMI, con cita textual de cada cláusula, y narrativa de implementación que integra explícitamente todos los elementos seleccionados.                               |
| PMP                                               | Wiki: `08a-PMP`                                                                                    | Estructura del Plan de Gestión del Proyecto según la ISO 16326:2009, con la cobertura explícita de cada sección de la norma a partir de lo desarrollado en los Pasos 1 a 7.                                                                |
| Contrato                                          | Wiki: `08b-Contrato`                                                                               | Contrato del proyecto, según la forma y estructura explicada en clase.                                                                                                                                                                     |

> **Nota:** cualquier página de wiki nueva que se genere durante el proyecto (por ejemplo, al duplicar el molde de caracterización del Paso 7 para procesos adicionales) debe añadirse **tanto a este índice como a la barra de navegación** (`_Sidebar.md`). Un artefacto que no aparece en ninguno de los dos lugares se considera, a efectos prácticos, inexistente para quien lo califica.
