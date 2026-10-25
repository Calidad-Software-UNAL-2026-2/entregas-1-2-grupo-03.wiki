# Paso 2.1 — Actores

_Identificar los actores/roles mencionados o inferibles del modelo verbal
y de la extensión del Paso 1._

> Fuente: enunciado de RenewPower (§2 Contexto, §3 Descripción, §4 Requisitos funcionales) y [01-Extension-Modelo-Verbal](01-Extension-Modelo-Verbal). Donde el enunciado deja una ambigüedad, la decisión del equipo se señala como tal.

| Actor/Rol | Descripción | Mencionado explícitamente / Inferido |
|---|---|---|
| **Inversor** | Persona natural o pyme que evalúa, financia y compra un sistema de energía renovable. Usa el comparador, el perfil energético, el financiamiento y el pago. | Explícito (§2 "inversores", §4 "los inversores tendrán acceso a un módulo de comparación"). |
| **Usuario final (propietario de la instalación)** | Quien opera una instalación ya activada: hace seguimiento del rendimiento, recibe alertas y solicita mantenimiento. | Explícito (§2 "usuarios finales", §4 "podrá hacer seguimiento al rendimiento"). **Decisión del equipo:** el inversor y el usuario final pueden ser la misma persona y comparten una sola cuenta; el rol de usuario final lo da tener una instalación activa. |
| **Instalador** | Empresa o técnico que recibe órdenes de instalación, las ejecuta, actualiza su estado y atiende las órdenes de mantenimiento. | Explícito (§2 "instaladores de paneles solares", §4 "panel específico donde recibirán notificaciones de nuevas órdenes"). |
| **Administrador de la plataforma** | Equipo de RenewPower que gestiona el catálogo y las ofertas, aprueba instaladores, analiza el uso de la plataforma y presta soporte técnico. | Explícito (§4 "los administradores de la plataforma tendrán la capacidad de gestionar las ofertas de productos, realizar análisis de datos ... y ofrecer soporte técnico"). |
| **Asesor** | Persona del equipo de RenewPower que atiende las solicitudes de asesoría personalizada y registra las respuestas de las entidades financieras que no tienen integración (RF-17). | Inferido (§3 "asesoría personalizada" no dice quién la presta). **Decisión del equipo:** la asesoría se da en dos niveles, recomendaciones automáticas a partir del perfil energético y un asesor humano a solicitud del inversor. |
| **Entidad financiera** | Banco o cooperativa aliada que publica opciones de financiamiento y recibe solicitudes de preaprobación de crédito. | Explícito como actor (§2 "entidades financieras"); su papel es inferido. **Decisión del equipo:** la entidad publica sus opciones a través del administrador y recibe las solicitudes; la aprobación del crédito ocurre fuera de la plataforma. |
| **Proveedor de tecnología** | Fabricante o distribuidor cuyos paneles y sistemas forman el catálogo. | Explícito (§2 "conecta a los inversores con proveedores de tecnología"). **Decisión del equipo:** en la primera versión no tiene cuenta propia; el administrador carga sus ofertas, porque §4 asigna la gestión de ofertas al administrador. |

## Supuesto de localización

El enunciado no fija el país. El equipo asume **Colombia** (sede del proyecto académico): de ahí la moneda COP (RF-25), el débito bancario PSE (RI-01), el IDEAM como fuente de irradiancia (RI-04) y la Ley 1581 de 2012 sobre datos personales (RNF-12). Si el cliente opera en otro país, cambian principalmente esos cuatro puntos (y detalles menores como "municipio" en RF-09 y "región" en RF-38).

## Glosario de roles usado en los requisitos

- **Visitante:** quien aún no tiene cuenta (solo RF-07).
- **Inversor:** titular de la cuenta antes de tener una instalación activa; también "cliente" cuando se habla desde el instalador.
- **Usuario final** o **usuario con instalación activa:** el mismo titular después de que se activa su instalación (RF-06). En los RF de seguimiento y alertas se dice simplemente "usuario".
- **Usuario registrado:** cualquier titular de cuenta, del tipo que sea, en los RF de acceso (RF-08, RF-40).
- **Usuario de cualquier tipo de cuenta:** igual que el anterior, en los RF transversales a todos los roles (RF-29, RF-34).
- **Instalador, administrador, asesor, entidad financiera, proveedor de tecnología:** como en la tabla de arriba.

## Sistemas externos

No son actores humanos pero interactúan con la plataforma: la pasarela de pagos, los inversores y medidores de las instalaciones, el servicio de notificaciones, el servicio de datos de irradiancia y los sistemas de las entidades financieras. Se documentan como requisitos de interfaz en [02e-Requisitos-Interfaz](02e-Requisitos-Interfaz).

## Ambigüedades del Paso 1 resueltas aquí

| Ambigüedad | Resolución |
|---|---|
| Inversor frente a usuario final | Misma cuenta, dos roles según el momento (antes y después de activar una instalación). |
| Papel de las entidades financieras | Publican opciones y reciben solicitudes de preaprobación; no operan dentro de la plataforma. |
| Quién presta la asesoría | Recomendaciones automáticas del perfil más un asesor humano a solicitud. |
| De dónde salen los datos de "tiempo real" | Del inversor o medidor de la instalación, por la API del fabricante; si no está soportado, carga por archivo (ver `02e` y RF-26). |
