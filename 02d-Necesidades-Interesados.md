# Paso 2.3 — Necesidades de los Interesados

_Derivadas de los actores y las necesidades de negocio: qué necesita
cada actor para que se cumpla la necesidad de negocio._

> Actores en [02b-Actores](02b-Actores); necesidades de negocio en [02c-Necesidades-Negocio](02c-Necesidades-Negocio). Cada fila tiene un ID `NI-XX`; los requisitos de solución (Issues, vista "Registro de Requisitos") citan en su campo *Origen / Trazabilidad* la `NI-XX` de la que se desglosan, y la última columna permite comprobar que ninguna necesidad quedó sin requisito.

| ID | Interesado | Necesidad | Relacionada con (necesidad de negocio) | Requisitos que la cubren |
|---|---|---|---|---|
| NI-01 | Inversor | Comparar paneles y sistemas por precio, eficiencia y características técnicas, con la ficha completa de cada producto. | N-01 | RF-01, RF-11, RF-12, RF-13 |
| NI-02 | Inversor | Recibir recomendaciones ajustadas a su consumo, ubicación y tipo de inmueble, sin tener que evaluar todo el catálogo. | N-01, N-03 | RF-09, RF-10 |
| NI-03 | Inversor | Conocer las opciones de financiamiento de cada producto, simular las cuotas y poder iniciar el trámite de crédito. | N-03 | RF-14, RF-15, RF-17 |
| NI-04 | Inversor | Hablar con alguien que lo oriente cuando el comparador y el simulador no resuelven su duda. | N-03 | RF-16 |
| NI-05 | Inversor | Comprar en línea con un medio de pago confiable, tener comprobante y poder cancelar si la instalación aún no empieza. | N-04 | RF-18, RF-19, RF-20, RF-21 |
| NI-06 | Inversor | Saber quién le instalará, cuándo y cómo va la instalación. | N-05 | RF-18, RF-23, RF-24 |
| NI-07 | Usuario final | Ver cuánto genera su instalación y cuánto representa en ahorro, con datos frescos. | N-02 | RF-02, RF-25, RF-26, RNF-02 |
| NI-08 | Usuario final | Enterarse a tiempo cuando la instalación rinde menos de lo esperado y poder pedir mantenimiento sin buscar al instalador. | N-02, N-06 | RF-03, RF-39, RF-04, RNF-10 |
| NI-09 | Usuario final | Tener el historial de alertas y mantenimientos y un reporte mensual que pueda compartir. | N-02, N-03 | RF-27, RF-28 |
| NI-10 | Instalador | Recibir las órdenes de instalación que le corresponden, aceptarlas o rechazarlas y mantener informado al cliente del avance. | N-05 | RF-22, RF-23, RF-24, RF-06 |
| NI-11 | Instalador | Recibir las solicitudes de mantenimiento de sus instalaciones con el contexto de la falla y poder cerrarlas con un diagnóstico. | N-02, N-05 | RF-05 |
| NI-12 | Instalador | Que su cuenta y sus zonas de cobertura estén aprobadas para poder operar. | N-05, N-07 | RF-07, RF-32 |
| NI-13 | Administrador | Mantener el catálogo al día, controlar qué instaladores operan, reasignar las órdenes que se quedan sin instalador y ajustar los parámetros de operación. | N-07, N-05 | RF-30, RF-32, RF-41, RF-38 |
| NI-14 | Administrador | Medir el uso de la plataforma y la satisfacción para seguir las metas de 500 usuarios y 80 % de satisfacción. | N-06, N-07 | RF-33, RF-36 |
| NI-15 | Administrador | Atender las solicitudes de soporte de todos los roles. | N-07 | RF-34, RF-35 |
| NI-16 | Asesor | Atender las solicitudes de asesoría viendo el perfil y los intereses del inversor, para orientarlo sin repetir preguntas. | N-03 | RF-37, RF-16 |
| NI-17 | Entidad financiera | Publicar sus opciones de financiamiento y recibir solicitudes de preaprobación completas y autorizadas por el inversor. | N-03, N-07 | RF-31, RF-17 |
| NI-18 | Proveedor de tecnología | Que sus productos aparezcan en el comparador con datos técnicos correctos. | N-01, N-07 | RF-30 |
| NI-19 | Todos los roles | Acceder a su cuenta de forma segura, recuperarla si olvidan la contraseña, decidir cómo se les notifica y pedir ayuda cuando algo falla. | N-04, N-05, N-06, N-07 | RF-07, RF-08, RF-40, RF-29, RF-34 |

> Los requisitos funcionales y no funcionales (desglose de estas
> necesidades) se gestionan como **Issues**: cada módulo es un issue padre
> (`tipo:modulo`) y sus requisitos son sub-issues (`tipo:funcional` /
> `tipo:no-funcional`). Se listan, agrupados por módulo, en la vista
> "Registro de Requisitos" del GitHub Project — no en esta página.
