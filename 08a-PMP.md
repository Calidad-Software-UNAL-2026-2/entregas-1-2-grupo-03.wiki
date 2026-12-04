# Plan de Gestión del Proyecto (PMP) — Plataforma Web RenewPower

---

## Información del Documento (*Title Page*)

| Campo | Detalle |
| :--- | :--- |
| **Nombre del proyecto** | Plataforma Web de Evaluación, Financiamiento, Compra y Seguimiento Solar — **RenewPower** |
| **Identificador del documento** | `PMP-RP-2026-v1.0` (Línea base de planificación inicial) |
| **Fecha de emisión** | 06 de noviembre de 2026 |
| **Organización emisora** | Equipo Consultor — Grupo 03 (Calidad de Software, UNAL Medellín) |
| **Norma de referencia** | ISO/IEC/IEEE 16326:2009 (Cláusula 5 y Figura 1) |

---

## Página de Firmas (*Signature Page*)

| Rol / Responsabilidad | Integrante | Estado | Fecha |
| :--- | :--- | :--- | :--- |
| **Coordinación e integración del PMP (GP)** |  | Elaborado | 06-11-2026 |
| **Planificación, estimación y presupuesto (§5)** |  | Elaborado | 06-11-2026 |
| **Gestión de riesgos (§8)** |  | Elaborado | 06-11-2026 |
| **Aseguramiento de calidad (§6, §8) y Revisión cruzada** |  | Revisado / Aprobado | 07-11-2026 |
| **Entrega del producto (§7)** |  | Elaborado | 06-11-2026 |
| **Aceptación del Cliente (Contraparte)** | Representante Legal — RenewPower | Pendiente de adjudicación | 18-01-2027 |

---

## Historial de Cambios (*Change History*)

El presente PMP se gestiona como un documento vivo durante todo el ciclo de vida del proyecto (ISO/IEC/IEEE 16326:2009, Cláusula 5.1). Toda modificación posterior a la aprobación de la línea base requiere solicitud formal de cambio y actualización de versión.

| Versión | Fecha | Secciones afectadas | Descripción del cambio | Autor(es) |
| :--- | :--- | :--- | :--- | :--- |
| `v0.1` | 04-11-2026 | Preliminares, §1–§4, Tabla de brechas | Estructura base conforme a ISO/IEC/IEEE 16326:2009 y síntesis de Pasos 1 a 4. |  |
| `v0.9` | 06-11-2026 | §5, §6, §7, §8, §9 | Integración de subsecciones de planificación, control, entrega y procesos de soporte. | Equipo Grupo 03 |
| `v1.0` | 07-11-2026 | Todas las secciones | Incorporación de observaciones de revisión cruzada y consolidación de línea base de oferta. |  |

---

## Prefacio (*Preface*)

Este documento constituye el **Plan de Gestión del Proyecto (PMP)** presentado por la firma consultora en respuesta a la licitación de **RenewPower**. Su objetivo es consolidar de manera coherente y trazable el alcance, el ciclo de vida, la planificación de esfuerzo, cronograma y presupuesto, los mecanismos de evaluación y control, la estrategia de entrega incremental y los procesos de soporte del proyecto.

**Adaptación normativa (*Tailoring*) al contexto académico:** El PMP sigue la estructura estándar de la norma **ISO/IEC/IEEE 16326:2009** (Cláusula 5 y Figura 1), adaptada a una propuesta precontractual de carácter académico en la que: (i) la consultora es una organización hipotética sin políticas corporativas previas ni ciclos de mejora organizacional continuo; (ii) los servicios de nube, pasarela de pagos, irradiancia, notificaciones, auditoría de seguridad y acuerdos comerciales con terceros son contratados directamente por el cliente (**RenewPower**), excluyendo el proceso de adquisición (`6.1.1`); y (iii) las cifras de esfuerzo, ruta crítica, riesgos y costos provienen de los artefactos técnicos desarrollados en los Pasos 1 a 7 del repositorio.

---

## Tabla de Contenidos (*Table of Contents*)

1. [Project overview (Resumen del proyecto)](#1-project-overview-resumen-del-proyecto)
2. [References (Referencias)](#2-references-referencias)
3. [Definitions (Definiciones)](#3-definitions-definiciones)
4. [Project context (Contexto del proyecto)](#4-project-context-contexto-del-proyecto)
5. [Project planning (Planificación del proyecto)](#5-project-planning-planificación-del-proyecto)
6. [Project assessment and control (Evaluación y control del proyecto)](#6-project-assessment-and-control-evaluación-y-control-del-proyecto)
7. [Product delivery (Entrega del producto)](#7-product-delivery-entrega-del-producto)
8. [Supporting process plans (Planes de procesos de soporte)](#8-supporting-process-plans-planes-de-procesos-de-soporte)
9. [Additional plans (Planes adicionales)](#9-additional-plans-planes-adicionales)
* [Declaración de Brechas Normativas (ISO/IEC/IEEE 16326:2009)](#declaración-de-brechas-normativas-isoiecieee-163262009)

### Índice de Tablas (*List of Tables*)
* Tabla 1: Hitos principales y criterios de logro (`H1` a `H6`)
* Tabla 2: Compromisos y dependencias externas a cargo de RenewPower
* Tabla 3: Declaración de brechas frente a ISO/IEC/IEEE 16326:2009

---

## 1. Project overview (Resumen del proyecto)

El proyecto tiene como propósito diseñar, construir, integrar y liberar a producción una plataforma web para **RenewPower** que permita a los usuarios evaluar, financiar, comprar y hacer seguimiento en tiempo real a sistemas de energía solar fotovoltaica. El alcance abarca **9 módulos** (`MOD-00` Transversal y `MOD-01` a `MOD-08`), **41 requisitos funcionales** (`RF-01` a `RF-41`), **12 requisitos no funcionales** (`RNF-01` a `RNF-12`), la extensión funcional para alertas de bajo rendimiento y solicitudes de mantenimiento (`MOD-07`), y **5 integraciones externas** (`RI-01` a `RI-05`: pasarela de pagos, APIs de dos fabricantes de inversores, notificaciones, irradiancia y entidades financieras). Quedan explícitamente fuera del alcance la energía eólica, la venta/instalación física de equipos, la aprobación/desembolso de créditos, aplicaciones móviles nativas, fabricantes adicionales a los dos iniciales, campañas de mercadeo y la operación posterior al cierre.

La ejecución está sujeta a restricciones contractuales y técnicas estrictas: un plazo total de **6 meses** (26 semanas, del lunes **18-01-2027** al viernes **16-07-2027**, equivalentes a **123 días hábiles** en Colombia frente a **119,2 días hábiles** de duración de red PERT-CPM), la obligación de liberar la primera versión (`v1`) antes del final del segundo mes (límite el **18-03-2027**), arquitectura web basada en **React**, **Node.js** y **NoSQL**, cumplimiento de umbrales de calidad (`< 2 s` en acciones críticas, `99,5 %` de disponibilidad, `WCAG 2.1 AA`, `TLS` con dos auditorías trimestrales, `SUS > 70` y `< 1 %` de fallas mensuales) y cumplimiento legal en Colombia (**Ley 1581 de 2012** y tokenización de pagos). Asimismo, se asume que RenewPower contrata directamente la infraestructura nube y todos los servicios/acuerdos de terceros.

Para cumplir el cronograma y el esfuerzo total estimado de **6.364 horas** (**368 PF sin ajustar** / **412 PF ajustados**), el equipo fijo de la consultora se dimensionó en **8 integrantes** (1 Gerente de Proyecto y 7 perfiles técnicos). El proyecto se organiza en una **EDT de 8 elementos** y se entrega en **4 incrementos productivos** (`v1` a `v4`) gobernados por **6 hitos de control (`H1` a `H6`)**, con un presupuesto total de la consultora de **COP 826,8 millones** (incluyendo reserva de contingencia en la línea base de costos y reserva de gestión). Este PMP se revisa al cierre de cada hito y se actualiza bajo control de versiones ante cualquier cambio aprobado de línea base.

*Detalle: [01-Extension-Modelo-Verbal](01-Extension-Modelo-Verbal.md), [04b-Declaracion-Alcance](04b-Declaracion-Alcance.md) y [06b-Presupuesto-Curva-S](06b-Presupuesto-Curva-S.md).*

---

## 2. References (Referencias)

Este plan se estructura conforme a la norma **ISO/IEC/IEEE 16326:2009** (*Systems and software engineering — Life cycle processes — Project management*, Cláusula 5 y Figura 1). Para la caracterización y ejecución de los procesos del ciclo de vida se aplican de forma articulada **ISO/IEC/IEEE 12207:2017** (21 procesos seleccionados en el mapa del proyecto), **ISO/IEC 15288:2008**, **CMMI-DEV v1.3** (áreas de proceso REQM, PP, PMC, RSKM, TS, PI, VER, VAL y PPQA), **BABOK v3** para ingeniería de requisitos e **ISO/IEC 15939:2007** para medición.

Como referencias de dominio, costos y cumplimiento normativo se emplean el enunciado de licitación de **RenewPower** (RFP), la *Guía Salarial Tecnología Colombia 2025* de Michael Page (págs. 11–13) junto con el factor prestacional colombiano (`51,85 %`) para el cálculo de tarifas por rol, y la **Ley 1581 de 2012** de protección de datos personales en Colombia (`RNF-12`).

*Detalle: [02a-Tailoring-Normativo-Requisitos](02a-Tailoring-Normativo-Requisitos.md), [03a-Mapa-Procesos-Caracterizacion](03a-Mapa-Procesos-Caracterizacion.md), [04a-Tailoring-Normativo-Planificacion-Proyecto](04a-Tailoring-Normativo-Planificacion-Proyecto.md) y [07a-Aplicacion-Normativa](07a-Aplicacion-Normativa.md).*

---

## 3. Definitions (Definiciones)

Para garantizar consistencia terminológica entre la consultora y RenewPower, se establecen las siguientes definiciones operativas del proyecto:

* **FPA / UFP (*Function Point Analysis / Unadjusted Function Points*):** Método de medición funcional del tamaño del software aplicado a los 41 RF (`368 UFP` y `412 PF` ajustados).
* **Incremento (`v1` a `v4`):** Versión funcional del producto integrada, verificada, validada y desplegada en producción tras la firma del acta de aceptación de RenewPower.
* **Línea base de costos vs. Presupuesto total:** La línea base de costos suma las estimaciones de costo de las actividades más la **reserva de contingencia** (derivada del Valor Monetario Esperado — VME de los riesgos); el presupuesto total añade la **reserva de gestión** para riesgos no identificados.
* **PERT / CPM:** Técnicas de estimación probabilística de tres puntos (`O`, `M`, `P`) y determinación de la ruta crítica (holgura cero) sobre las 23 actividades discretas y 2 continuas del proyecto.
* **SUS (*System Usability Scale*):** Métrica estandarizada de usabilidad aplicada al cierre de cada incremento con al menos 10 usuarios representativos (`RNF-07`, umbral `> 70`).
* **Identificadores del repositorio:** `MOD-XX` (módulos), `RF-XX` (requisitos funcionales), `RNF-XX` (requisitos no funcionales), `RI-XX` (requisitos de interfaz externa), `ACT-XX` (actividades de red), `H1`–`H6` (hitos de control) y `RSG-XX` (riesgos identificados).

*Detalle: [02b-Actores](02b-Actores.md), [02e-Requisitos-Interfaz](02e-Requisitos-Interfaz.md) y [04b-Declaracion-Alcance](04b-Declaracion-Alcance.md).*

---

## 4. Project context (Contexto del proyecto)

El proyecto sigue un **modelo de ciclo de vida incremental** compuesto por una fase de inicio (semanas 1 a 3), **cuatro incrementos sucesivos** (`v1` Explorar y registrarse con 14 RF; `v2` Comprar e instalar con 12 RF; `v3` Seguir y alertar con 9 RF; y `v4` Financiar y asesorar con 6 RF), operación técnica continua desde `v1` hasta el cierre, y una etapa de validación y transferencia final en la semana 26. El marco de procesos adopta 21 procesos de ISO/IEC/IEEE 12207:2017 (5 estratégicos, 5 de apoyo y 11 clave), excluyendo formalmente el proceso `6.1.1 Adquisición` porque RenewPower contrata directamente todos los servicios e infraestructura externos. No se implementa un plan de mejora continua de procesos organizacionales (`5.4.2`) dado el alcance acotado de una única entrega académica.

La infraestructura técnica se soporta en entornos separados de **desarrollo, pruebas y producción** aprovisionados en la nube de RenewPower y automatizados mediante un *pipeline* de integración y despliegue continuo (`ACT-03`), utilizando GitHub (repositorios, Issues, Projects/Roadmap y Wiki) como entorno de gestión y React, Node.js y NoSQL como pila tecnológica. La **aceptación del producto** exige superar la verificación interna y la validación con el cliente dentro de una ventana de **3 días hábiles** por hito, alcanzando `SUS > 70` (con `≥ 10` usuarios), cero defectos críticos abiertos, cumplimiento de los umbrales de RNF y, en `v2` y `H6`, los informes de las dos auditorías de seguridad trimestrales sin hallazgos críticos.

La organización del proyecto integra un equipo fijo de **8 profesionales** de planta de la consultora (1 Gerente de Proyecto, 1 Líder Técnico/Arquitecto, 2 Desarrolladores Back-End, 2 Desarrolladores Front-End, 1 Ingeniero QA y 1 Ingeniero DevOps), con dedicaciones balanceadas para que ningún rol supere el `100 %` de capacidad. Las interfaces internas se coordinan semanalmente sobre el tablero de GitHub Projects, mientras que las interfaces externas con RenewPower se rigen por fechas límite contractuales (inicio más tardío `LS` de cada actividad dependiente) para la entrega de cuentas nube, credenciales *sandbox* de APIs, acuerdos con fabricantes y entidades financieras, usuarios de prueba y firmas de actas.

*Detalle: [03a-Mapa-Procesos-Caracterizacion](03a-Mapa-Procesos-Caracterizacion.md), [04b-Declaracion-Alcance](04b-Declaracion-Alcance.md) y [04c-Modelo-Ciclo-Vida](04c-Modelo-Ciclo-Vida.md).*

---

## 5. Project planning (Planificación del proyecto)

*(Responsable de síntesis: **Nicolás** — integrar/verificar narrativa final con cifras de `06a` y `06b`)*

La planificación del proyecto parte de la medición funcional del tamaño mediante **FPA**, descomponiendo los **41 RF** en **63 procesos elementales** y **17 archivos lógicos**, lo que arroja **368 UFP** y **412 PF ajustados**. Aplicando una productividad base de `12 h/PF`, el desarrollo requiere **4.944 horas**; al incorporar la fase de inicio (`10 %`), validación por incremento (`5 %`), gestión del proyecto, operación técnica y cierre, el esfuerzo total asciende a **6.364 horas**. La conciliación de carga y recursos (`CMMI PP SP 3.2`) demostró que un equipo de 5 personas solo aporta `5.200 h` en 26 semanas y entregaría `v1` en el día hábil `51,2` (incumpliendo el límite del día `44` / `18-03-2027`), por lo que se consolidó un equipo de **8 integrantes** que permite aceptar `v1` en el día hábil `40,6` (`15-03-2027`). No se incluye plan de capacitación técnica del equipo (`5.5.1.4`) porque los roles contratados poseen entre 3 y 8 años de experiencia y la incertidumbre de telemetría se resuelve mediante prueba de concepto (`ACT-02`).

El cronograma se modela mediante una red **PERT-CPM** de **23 actividades discretas** (`ACT-01` a `ACT-23`) y **2 actividades continuas** (gestión y operación técnica), considerando días hábiles en Colombia entre el **18-01-2027** y el **16-07-2027** (`123 días hábiles` disponibles). La ruta crítica tiene una duración esperada de **119,2 días hábiles**, dejando una **reserva de cronograma de 3,8 días hábiles** y una probabilidad de cumplimiento del **81 %**. En las actividades expuestas a incertidumbre de integración externa (`ACT-02`, `ACT-14`, `ACT-15` y `ACT-18`), el escenario pesimista (`P`) se ponderó por `1,25`.

#### Tabla 1: Hitos principales y criterios de logro (`H1` a `H6`)

| Hito | Fecha (Semana) | Criterio de logro y compuerta de decisión |
| :--- | :--- | :--- |
| **H1 — Fase de inicio completa** | 04-02-2027 (S3) | Línea base de requisitos y arquitectura aprobadas; entornos dev/test/prod con CI/CD operativos (`ACT-03`). **Prueba de concepto (`ACT-02`):** recepción de lecturas reales de los 2 fabricantes cada `≤ 15 min` durante 3 días (si uno falla, pasa a carga por archivo según contingencia de `RSG-01`). |
| **H2 — `v1` aceptada y liberada** | 15-03-2027 (S9) | Acta firmada en ventana de 3 días hábiles, `SUS > 70` (`≥ 10` usuarios), 0 defectos críticos abiertos y `v1` (14 RF) en producción antes del límite contractual (`18-03-2027`). |
| **H3 — `v2` aceptada y liberada** | 28-04-2027 (S15) | Criterios de H2 sobre `v2` (12 RF) + informe de primera auditoría de seguridad (`ACT-12`) sin hallazgos críticos abiertos. |
| **H4 — `v3` aceptada y liberada** | 02-06-2027 (S20) | Criterios de H2 sobre `v3` (9 RF) + prueba de carga (`RNF-05`) superada con simulador de lecturas. |
| **H5 — `v4` aceptada y liberada** | 29-06-2027 (S24) | Criterios de H2 sobre `v4` (6 RF) + capacitación a asesores financieros. |
| **H6 — Entrega final y transferencia** | 13-07-2027 (S26) | Acta de aceptación final con SUS, informe de segunda auditoría (`ACT-21`), manuales entregados y acta de transferencia firmada. |

El presupuesto valora las horas de cada rol con base en la *Guía Salarial Tecnología Colombia 2025* (Michael Page) más el `51,85 %` de factor prestacional (ej. Desarrollador Back-End a `COP 113.889/hora`), alcanzando un total acumulado de **COP 826,8 millones** en la semana 26 (con un hito de ejecución del `39 %`, equivalente a **COP 323,8 millones**, al cerrar `v1` en la semana 9). La Curva S diferencia las estimaciones de costo de actividades, la línea base de costos (con reserva de contingencia) y el presupuesto total (con reserva de gestión). No existe plan de compras ni adquisiciones (`5.5.3`) por parte de la consultora, dado que RenewPower asume los costos de nube, pasarela, APIs externas y auditorías bajo los siguientes compromisos temporales:

#### Tabla 2: Compromisos y dependencias externas a cargo de RenewPower

| Entregable / Compromiso de RenewPower | Actividad dependiente | Fecha límite (`LS`) |
| :--- | :--- | :--- |
| Cuentas de nube y credenciales API/sandbox de los 2 fabricantes | `ACT-02` y `ACT-03` (ruta crítica) | 18-01-2027 (firma) |
| Usuarios representativos para SUS y ventana de aceptación de 3 días | `ACT-08`, `ACT-13`, `ACT-17`, `ACT-19` | 10-03-2027 (primera validación) |
| Auditor de seguridad contratado para primera auditoría | `ACT-12` (ruta crítica) | 20-04-2027 |
| Acuerdos firmados con entidades financieras y acceso a su API | `ACT-18` (ruta crítica) | 02-06-2027 |
| Auditor de seguridad contratado para segunda auditoría | `ACT-21` (ruta crítica) | 29-06-2027 |

*Detalle: [06a-Intro-Estimacion](06a-Intro-Estimacion.md) y [06b-Presupuesto-Curva-S](06b-Presupuesto-Curva-S.md).*

---