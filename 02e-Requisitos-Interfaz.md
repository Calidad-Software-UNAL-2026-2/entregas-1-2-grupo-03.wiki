# Paso 2.5 — Requisitos de Interfaz

_Interacciones con otros sistemas o servicios mencionados o inferidos
(APIs, pasarelas de pago, servicios de notificación, etc.)._

> Identificación de las interacciones, sin especificación técnica del protocolo (alcance acotado, como indica `02a` para CMMI SP 2.3). Los nombres de proveedores entre paréntesis son ejemplos, no decisiones de arquitectura. Cada fila indica los requisitos que dependen de ella.

| ID | Sistema/Servicio externo | Tipo de interacción | Justificación/Origen |
|---|---|---|---|
| RI-01 | **Pasarela de pagos** (tarjeta de crédito/débito y débito bancario PSE; p. ej. Wompi, PayU, Mercado Pago) | La plataforma inicia el pago, la pasarela confirma por respuesta directa o webhook; consulta de estado para pagos sin respuesta; solicitud de reembolso. La pasarela tokeniza los datos de pago: la plataforma nunca los almacena. | Explícito: §3 "integración de sistemas de pago", §4 "sistema de pago integrado". Usada por RF-19, RF-21; restringida por RNF-11. |
| RI-02 | **APIs de monitoreo de inversores y medidores inteligentes** (fabricantes soportados en la primera versión: dos con API pública documentada) | Lectura periódica de la energía generada por instalación, por consulta programada o envío del fabricante, con una antigüedad máxima de 15 min (RNF-02). Cada API se traduce a un formato interno único de telemetría. Si el fabricante no está soportado, carga de lecturas por archivo. | Inferido: §3 "información en tiempo real sobre el rendimiento de las instalaciones" no dice de dónde salen los datos; ambigüedad resuelta en [01-Extension-Modelo-Verbal](01-Extension-Modelo-Verbal). Usada por RF-26, RF-02, RF-03. Origen del riesgo RSG-01. |
| RI-03 | **Servicio de notificaciones** (correo transaccional y notificaciones push web) | Envío saliente de notificaciones a usuarios e instaladores según sus preferencias (RF-29); registro de entrega. | Explícito: §4 "recibirán notificaciones de nuevas órdenes". Ampliado por la extensión del Paso 1 (alertas). Configurada por RF-29. Usada por todos los RF que notifican o envían correos: RF-03, RF-04, RF-05, RF-07, RF-16, RF-17, RF-19, RF-21, RF-22, RF-23, RF-24, RF-32, RF-34, RF-35, RF-37, RF-40 y RF-41. |
| RI-04 | **Servicio de datos de irradiancia solar / meteorológicos** (p. ej. NASA POWER, IDEAM, Solcast) | Consulta por ubicación de la irradiancia medida o estimada, para calcular la generación esperada de cada instalación y la capacidad sugerida en las recomendaciones. | Inferido: decisión del equipo en la extensión del Paso 1 (la referencia de bajo rendimiento usa "la irradiancia medida o estimada para la zona"). Usada por RF-39 (referencia de las alertas, RF-03) y RF-10. |
| RI-05 | **Sistemas de las entidades financieras aliadas** | Envío de solicitudes de preaprobación con los datos autorizados por el inversor y recepción de la respuesta (preaprobado, rechazado, requiere documentos). Por API cuando la entidad la ofrece; si no, por correo estructurado con radicado registrado por el asesor. | Explícito como actor (§2 "entidades financieras"); la integración es inferida (ver `02b`). Usada por RF-17, RF-31; restringida por RNF-12. |

## Interacciones consideradas y descartadas en la primera versión

- **Cuentas de los proveedores de tecnología** para cargar sus propios productos: §4 asigna la gestión de ofertas al administrador, así que no se integra (ver `02b`).
- **Inicio de sesión con proveedores de identidad externos** (Google, etc.): el enunciado no lo menciona; el registro propio (RF-07) basta para la primera versión.
