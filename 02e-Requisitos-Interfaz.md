# Paso 2.5 — Requisitos de Interfaz

_Interacciones con otros sistemas o servicios mencionados o inferidos
(APIs, pasarelas de pago, servicios de notificación, etc.)._

| ID | Sistema/Servicio externo | Tipo de interacción | Justificación/Origen | Requisitos relacionados |
|---|---|---|---|---|
| RI-01 | Servicio de posicionamiento GPS/GNSS | El collar recibe señales satelitales mediante su módulo GPS para obtener coordenadas. | Explícito en el modelo verbal (sección 3: "módulos de GPS de bajo costo") y en la extensión del Paso 1. | RF-01, RF-07, RF-16, RNF-07 |
| RI-02 | Red móvil del operador | El collar transmite su ubicación, su nivel de batería y su estado de carga; sincroniza los recorridos almacenados cuando recupera cobertura y recibe comandos de la plataforma. | Explícito en el modelo verbal (sección 3: "comunicación a través de redes móviles") y en la extensión del Paso 1. | RF-08, RF-09, RF-17, RF-18, RNF-05, RNF-17 |
| RI-03 | Servicio de mapas | La aplicación consulta recursos cartográficos para mostrar la ubicación actual, la última ubicación conocida y los recorridos históricos. | Inferido del modelo verbal, que exige visualizar ubicaciones en un mapa; no se especifica proveedor. | RF-01, RF-02, RF-15, RF-19, RF-27 |
| RI-04 | Servicio de notificaciones (Android y iOS) | La plataforma solicita el envío de todas las alertas al teléfono del dueño: salida y reingreso de geocerca, batería al 20 % y al 10 %, pérdida prolongada de señal GPS, carga completa. | Las alertas están descritas en el modelo verbal y en la extensión del Paso 1; el uso de un servicio externo de notificaciones se infiere y no se especifica proveedor. | RF-04, RF-05, RF-07, RF-10, RF-11, RF-14, RNF-11 |
| RI-05 | Servicio de correo electrónico | La plataforma envía el correo de verificación de cuenta y de recuperación de contraseña. | Inferido de RF-24 (registro con validación del correo). | RF-24 |
| RI-06 | Navegador web de terceros | Familiares o amigos abren, sin instalar la app, el enlace temporal de solo lectura. | Inferido del modelo verbal (sección 4: compartir la ubicación con familiares o amigos) y de la decisión de no exigirles un registro. | RF-27, RF-28 |
| RI-07 | Herramientas cartográficas externas (formatos GPX y KML) | La aplicación exporta recorridos en formatos estándar que otras herramientas de mapas pueden abrir. | Decisión del equipo (RF-23). | RF-23 |
| RI-08 | Tiendas de aplicaciones (Google Play y App Store) | Distribución e instalación de la aplicación y de sus actualizaciones. | Inferido del modelo verbal (sección 3: aplicación para Android e iOS y fase de lanzamiento). | RNF-15, RNF-17 |

No se identifica en los insumos una pasarela de pago ni una integración externa con veterinarias u otros sistemas. El backend de PetTracker, la aplicación móvil y el firmware del collar se consideran componentes de software propios del proyecto (no servicios externos), mientras que el hardware físico del collar se adquiere de un proveedor externo (`Adquisición 6.1.1`).
