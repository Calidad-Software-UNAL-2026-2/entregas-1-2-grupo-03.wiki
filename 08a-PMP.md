# Plan de Gestión del Proyecto (PMP) — Plataforma Web RenewPower

---

## Información del Documento (*Title Page*)

| Campo | Detalle |
| :--- | :--- |
| **Nombre del proyecto** | Plataforma Web de Evaluación, Financiamiento, Compra y Seguimiento Solar — **RenewPower** |
| **Identificador del documento** | `PMP-RP-2026-v2.1` (Plan de calidad y mejora continua, Entrega 2) |
| **Fecha de emisión** | 13 de diciembre de 2026 |
| **Organización emisora** | Equipo Consultor — Grupo 03 (Calidad de Software, UNAL Medellín) |
| **Norma de referencia** | ISO/IEC/IEEE 16326:2009 (Cláusula 5 y Figura 1) |

---

## Página de Firmas (*Signature Page*)

| Rol / Responsabilidad | Integrante | Estado | Fecha |
| :--- | :--- | :--- | :--- |
| **Coordinación e integración del PMP (GP)** | Jacobo | Elaborado | 06-11-2026 |
| **Planificación, estimación y presupuesto (§5)** | Nicolás | Elaborado | 06-11-2026 |
| **Gestión de riesgos (§8)** | Juan José | Elaborado | 06-11-2026 |
| **Aseguramiento de calidad (§6, §8) y Revisión cruzada** | Estefanya | Revisado / Aprobado | 07-11-2026 |
| **Entrega del producto (§7)** | Angélica | Elaborado | 06-11-2026 |
| **Aceptación del Cliente (Contraparte)** | Representante Legal — RenewPower | Pendiente de adjudicación | 18-01-2027 |

---

## Historial de Cambios (*Change History*)

El presente PMP se gestiona como un documento vivo durante todo el ciclo de vida del proyecto (ISO/IEC/IEEE 16326:2009, Cláusula 5.1). Toda modificación posterior a la aprobación de la línea base requiere solicitud formal de cambio y actualización de versión.

| Versión | Fecha | Secciones afectadas | Descripción del cambio | Autor(es) |
| :--- | :--- | :--- | :--- | :--- |
| `v0.1` | 04-11-2026 | Preliminares, §1–§4, Tabla de brechas | Estructura base conforme a ISO/IEC/IEEE 16326:2009 y síntesis de Pasos 1 a 4. | Nicolas |
| `v0.9` | 06-11-2026 | §5, §6, §7, §8, §9 | Integración de subsecciones de planificación, control, entrega y procesos de soporte. | Equipo Grupo 03 |
| `v1.0` | 07-11-2026 | Todas las secciones | Incorporación de observaciones de revisión cruzada y consolidación de línea base de oferta. | Equipo Grupo 03 |
| `v1.1` | 12-12-2026 | §1, §5, §6, §8 | Reserva de contingencia cerrada con los VME del Paso 5 (COP 130,6 millones), presupuesto total actualizado a COP 1.053,2 millones y precio de la oferta de COP 1.158,5 millones (utilidad del 10 %); enlaces a las páginas del Paso 7 corregidos; §8 alineado con la selección de procesos de 07a. | Nicolás |
| `v2.0` | 12-12-2026 | Portada, §2, §3, §6, §8, Tabla 3 | Entrega 2: plan de calidad del producto (6 características y 14 medidas ISO/IEC 25023; los 12 RNF llegan a una medida de producto o de calidad en uso), calidad en uso (ISO/IEC 25022), KPI de los 3 procesos críticos con meta y umbral, ciclo PDCA sobre Integración y prácticas de mejora continua. | Equipo Grupo 03 |
| `v2.1` | 13-12-2026 | §4, §5, §6, Tabla 3, Tabla 4 | Estandarización del ciclo PDCA (fase *Actuar*): la revisión semanal incluye los *changelog* de los proveedores. Tabla 4 de correspondencia con la Figura 1 de 16326; §4 alineado con la Tabla 3 sobre 5.4.2 y con las dos auditorías; subcláusulas de la Tabla 3 corregidas. | Estefanya |

*Las versiones v0.1 a v1.0 se trabajaron fuera del repositorio, antes de la fecha prevista para la Entrega 1 (8-11-2026); el PMP se publicó en la wiki el 04-12-2026 a partir de la v1.0.*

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
* Tabla 4: Correspondencia de la Figura 1 de ISO/IEC/IEEE 16326:2009 con este PMP

---

## 1. Project overview (Resumen del proyecto)

El proyecto tiene como propósito diseñar, construir, integrar y liberar a producción una plataforma web para **RenewPower** que permita a los usuarios evaluar, financiar, comprar y hacer seguimiento en tiempo real a sistemas de energía solar fotovoltaica. El alcance abarca **9 módulos** (`MOD-00` Transversal y `MOD-01` a `MOD-08`), **41 requisitos funcionales** (`RF-01` a `RF-41`), **12 requisitos no funcionales** (`RNF-01` a `RNF-12`), la extensión funcional para alertas de bajo rendimiento y solicitudes de mantenimiento (`MOD-07`), y **5 integraciones externas** (`RI-01` a `RI-05`: pasarela de pagos, APIs de dos fabricantes de inversores, notificaciones, irradiancia y entidades financieras). Quedan explícitamente fuera del alcance la energía eólica, la venta/instalación física de equipos, la aprobación/desembolso de créditos, aplicaciones móviles nativas, fabricantes adicionales a los dos iniciales, campañas de mercadeo y la operación posterior al cierre.

La ejecución está sujeta a restricciones contractuales y técnicas estrictas: un plazo total de **6 meses** (26 semanas, del lunes **18-01-2027** al viernes **16-07-2027**, equivalentes a **123 días hábiles** en Colombia frente a **119,2 días hábiles** de duración de red PERT-CPM), la obligación de liberar la primera versión (`v1`) antes del final del segundo mes (límite el **18-03-2027**), arquitectura web basada en **React**, **Node.js** y **NoSQL**, cumplimiento de umbrales de calidad (`< 2 s` en acciones críticas, `99,5 %` de disponibilidad, `WCAG 2.1 AA`, `TLS` con dos auditorías trimestrales, `SUS > 70` y `< 1 %` de fallas mensuales) y cumplimiento legal en Colombia (**Ley 1581 de 2012** y tokenización de pagos). Asimismo, se asume que RenewPower contrata directamente la infraestructura nube y todos los servicios/acuerdos de terceros.

Para cumplir el cronograma y el esfuerzo total estimado de **6.364 horas** (**368 PF sin ajustar** / **412 PF ajustados**), el equipo fijo de la consultora se dimensionó en **8 integrantes** (1 Gerente de Proyecto y 7 perfiles técnicos). El proyecto se organiza en una **EDT de 8 elementos** y se entrega en **4 incrementos productivos** (`v1` a `v4`) gobernados por **6 hitos de control (`H1` a `H6`)**, con un presupuesto total de la consultora de **COP 1.053,2 millones**: COP 826,8 millones de estimaciones de costo de las actividades, más COP 130,6 millones de reserva de contingencia (suma de los VME de `RSG-01` a `RSG-12`), que forman la línea base de costos de COP 957,4 millones, más COP 95,7 millones de reserva de gestión (10 % de la línea base). Con una utilidad del 10 % (COP 105,3 millones), el precio de la oferta y valor del contrato es de **COP 1.158,5 millones** sin impuestos. Este PMP se revisa al cierre de cada hito y se actualiza bajo control de versiones ante cualquier cambio aprobado de línea base.

*Detalle: [01-Extension-Modelo-Verbal](01-Extension-Modelo-Verbal), [04b-Declaracion-Alcance](04b-Declaracion-Alcance) y [06b-Presupuesto-Curva-S](06b-Presupuesto-Curva-S).*

---

## 2. References (Referencias)

Este plan se estructura conforme a la norma **ISO/IEC/IEEE 16326:2009** (*Systems and software engineering — Life cycle processes — Project management*, Cláusula 5 y Figura 1). Para la caracterización y ejecución de los procesos del ciclo de vida se aplican de forma articulada **ISO/IEC/IEEE 12207:2017** (21 procesos seleccionados en el mapa del proyecto), **ISO/IEC 15288:2008**, **CMMI-DEV v1.3** (áreas de proceso REQM, PP, PMC, RSKM, TS, PI, VER, VAL y PPQA), **BABOK v3** para ingeniería de requisitos e **ISO/IEC 15939:2007** para medición. Para el plan de calidad se aplican además **ISO/IEC 25010:2011** (modelos de calidad del producto y en uso), **ISO/IEC 25023:2016** (medición de la calidad del producto) e **ISO/IEC 25022:2016** (medición de la calidad en uso), con el enfoque **GQM** (Basili) para derivar medidas y KPI, y el ciclo **PDCA** para la mejora.

Como referencias de dominio, costos y cumplimiento normativo se emplean el enunciado de licitación de **RenewPower** (RFP), la *Guía Salarial Tecnología Colombia 2025* de Michael Page (págs. 11–13) junto con el factor prestacional colombiano (`51,85 %`) para el cálculo de tarifas por rol, y la **Ley 1581 de 2012** de protección de datos personales en Colombia (`RNF-12`).

*Detalle: [02a-Tailoring-Normativo-Requisitos](02a-Tailoring-Normativo-Requisitos), [03a-Mapa-Procesos-Caracterizacion](03a-Mapa-Procesos-Caracterizacion), [04a-Tailoring-Normativo-Planificacion-Proyecto](04a-Tailoring-Normativo-Planificacion-Proyecto), [07a-Aplicacion-Normativa](07a-Aplicacion-Normativa), [E2-01a-Seleccion-Caracteristicas](E2-01a-Seleccion-Caracteristicas) y [E2-02a-Calidad-En-Uso](E2-02a-Calidad-En-Uso).*

---

## 3. Definitions (Definiciones)

Para garantizar consistencia terminológica entre la consultora y RenewPower, se establecen las siguientes definiciones operativas del proyecto:

* **FPA / UFP (*Function Point Analysis / Unadjusted Function Points*):** Método de medición funcional del tamaño del software aplicado a los 41 RF (`368 UFP` y `412 PF` ajustados).
* **Incremento (`v1` a `v4`):** Versión funcional del producto integrada, verificada, validada y desplegada en producción tras la firma del acta de aceptación de RenewPower.
* **Línea base de costos vs. Presupuesto total:** La línea base de costos suma las estimaciones de costo de las actividades más la **reserva de contingencia** (derivada del Valor Monetario Esperado — VME de los riesgos); el presupuesto total añade la **reserva de gestión** para riesgos no identificados.
* **PERT / CPM:** Técnicas de estimación probabilística de tres puntos (`O`, `M`, `P`) y determinación de la ruta crítica (holgura cero) sobre las 23 actividades discretas y 2 continuas del proyecto.
* **SUS (*System Usability Scale*):** Métrica estandarizada de usabilidad aplicada al cierre de cada incremento con al menos 10 usuarios representativos (`RNF-07`, umbral `> 70`).
* **GQM (*Goal–Question–Metric*):** Enfoque de Basili que deriva cada medida de un objetivo y una pregunta. Se usa para las medidas `MED-XX` y los KPI de proceso.
* **KPI de proceso:** Indicador del desempeño de un proceso del ciclo de vida (cómo trabaja el equipo), con **meta** (valor esperado) y **umbral de alerta** (valor a partir del cual el proceso se considera desviado). Se distingue de las medidas de producto `MED-XX`.
* **PDCA (*Plan–Do–Check–Act*):** Ciclo de mejora formal que se activa cuando un KPI cruza su umbral de alerta.
* **Identificadores del repositorio:** `MOD-XX` (módulos), `RF-XX` (requisitos funcionales), `RNF-XX` (requisitos no funcionales), `RI-XX` (requisitos de interfaz externa), `ACT-XX` (actividades de red), `H1`–`H6` (hitos de control), `RSG-XX` (riesgos identificados), `CAR-XX` (características de calidad) y `MED-XX` (medidas de calidad del producto).

*Detalle: [02b-Actores](02b-Actores), [02e-Requisitos-Interfaz](02e-Requisitos-Interfaz) y [04b-Declaracion-Alcance](04b-Declaracion-Alcance).*

---

## 4. Project context (Contexto del proyecto)

El proyecto sigue un **modelo de ciclo de vida incremental** compuesto por una fase de inicio (semanas 1 a 3), **cuatro incrementos sucesivos** (`v1` Explorar y registrarse con 14 RF; `v2` Comprar e instalar con 12 RF; `v3` Seguir y alertar con 9 RF; y `v4` Financiar y asesorar con 6 RF), operación técnica continua desde `v1` hasta el cierre, y una etapa de validación y transferencia final en la semana 26. El marco de procesos adopta 21 procesos de ISO/IEC/IEEE 12207:2017 (5 estratégicos, 5 de apoyo y 11 clave), excluyendo formalmente el proceso `6.1.1 Adquisición` porque RenewPower contrata directamente todos los servicios e infraestructura externos. La mejora de procesos (`5.4.2`) se cubre a nivel de proyecto desde la v2.0 (KPI y PDCA, §6); la mejora a nivel de la organización es una brecha declarada (Tabla 3).

La infraestructura técnica se soporta en entornos separados de **desarrollo, pruebas y producción** aprovisionados en la nube de RenewPower y automatizados mediante un *pipeline* de integración y despliegue continuo (`ACT-03`), utilizando GitHub (repositorios, Issues, Projects/Roadmap y Wiki) como entorno de gestión y React, Node.js y NoSQL como pila tecnológica. La **aceptación del producto** exige superar la verificación interna y la validación con el cliente dentro de una ventana de **3 días hábiles** por hito, alcanzando `SUS > 70` (con `≥ 10` usuarios), cero defectos críticos abiertos, cumplimiento de los umbrales de RNF y, en `v2` y `H6`, los informes de las dos auditorías de seguridad (`ACT-12` y `ACT-21`) sin hallazgos críticos.

La organización del proyecto integra un equipo fijo de **8 profesionales** de planta de la consultora (1 Gerente de Proyecto, 1 Líder Técnico/Arquitecto, 2 Desarrolladores Back-End, 2 Desarrolladores Front-End, 1 Ingeniero QA y 1 Ingeniero DevOps), con dedicaciones balanceadas para que ningún rol supere el `100 %` de capacidad. Las interfaces internas se coordinan semanalmente sobre el tablero de GitHub Projects, mientras que las interfaces externas con RenewPower se rigen por fechas límite contractuales (inicio más tardío `LS` de cada actividad dependiente) para la entrega de cuentas nube, credenciales *sandbox* de APIs, acuerdos con fabricantes y entidades financieras, usuarios de prueba y firmas de actas.

*Detalle: [03a-Mapa-Procesos-Caracterizacion](03a-Mapa-Procesos-Caracterizacion), [04b-Declaracion-Alcance](04b-Declaracion-Alcance) y [04c-Modelo-Ciclo-Vida](04c-Modelo-Ciclo-Vida).*

---

## 5. Project planning (Planificación del proyecto)

La planificación del proyecto parte de la medición funcional del tamaño mediante **FPA**, descomponiendo los **41 RF** en **63 procesos elementales** y **17 archivos lógicos**, lo que arroja **368 UFP** y **412 PF ajustados**. Aplicando una productividad base de `12 h/PF`, el desarrollo requiere **4.944 horas**; al incorporar la fase de inicio (`10 %`), validación por incremento (`5 %`), gestión del proyecto, operación técnica y cierre, el esfuerzo total asciende a **6.364 horas**. La conciliación de carga y recursos (`CMMI PP SP 3.2`) demostró que un equipo de 5 personas solo aporta `5.200 h` en 26 semanas y entregaría `v1` en el día hábil `51,2` (incumpliendo el límite del día `44` / `18-03-2027`), por lo que se consolidó un equipo de **8 integrantes** que permite aceptar `v1` en el día hábil `40,6` (`15-03-2027`). No se incluye plan de capacitación técnica del equipo (`5.5.1.4`) porque los roles contratados poseen entre 3 y 8 años de experiencia y la incertidumbre de telemetría se resuelve mediante prueba de concepto (`ACT-02`).

El cronograma se modela mediante una red **PERT-CPM** de **23 actividades discretas** (`ACT-01` a `ACT-23`) y **2 actividades continuas** (gestión y operación técnica), considerando días hábiles en Colombia entre el **18-01-2027** y el **16-07-2027** (`123 días hábiles` disponibles). La ruta crítica tiene una duración esperada de **119,2 días hábiles**, dejando una **reserva de cronograma de 3,8 días hábiles** y una probabilidad de cumplimiento del **81 %**. En las actividades expuestas a incertidumbre de integración externa (`ACT-02`, `ACT-14`, `ACT-15` y `ACT-18`), el escenario pesimista (`P`) se ponderó por `1,25`.

#### Tabla 1: Hitos principales y criterios de logro (`H1` a `H6`)

| Hito | Fecha (Semana) | Criterio de logro y compuerta de decisión |
| :--- | :--- | :--- |
| **H1 — Fase de inicio completa** | 04-02-2027 (S3) | Línea base de requisitos y arquitectura aprobadas; entornos dev/test/prod con CI/CD operativos (`ACT-03`). **Prueba de concepto (`ACT-02`):** recepción de lecturas reales de los 2 fabricantes cada `≤ 15 min` durante 3 días (si uno falla, pasa a carga por archivo según contingencia de `RSG-01`). |
| **H2 — `v1` aceptada y liberada** | 15-03-2027 (S9) | Acta firmada en ventana de 3 días hábiles, `SUS > 70` (`≥ 10` usuarios), 0 defectos críticos abiertos y `v1` (14 RF) en producción antes del límite contractual (`18-03-2027`). |
| **H3 — `v2` aceptada y liberada** | 28-04-2027 (S15) | Criterios de H2 sobre `v2` (12 RF) + informe de primera auditoría de seguridad (`ACT-12`) sin hallazgos críticos abiertos. |
| **H4 — `v3` aceptada y liberada** | 02-06-2027 (S20) | Criterios de H2 sobre `v3` (9 RF) + prueba de carga (`RNF-05`) superada con simulador de lecturas. |
| **H5 — `v4` aceptada y liberada** | 29-06-2027 (S24) | Criterios de H2 sobre `v4` (6 RF); la versión incluye la capacitación de los asesores financieros (EDT 6.2). |
| **H6 — Entrega final y transferencia** | 13-07-2027 (S26) | Acta de aceptación final con SUS, informe de segunda auditoría (`ACT-21`), manuales entregados y acta de transferencia firmada. |

El presupuesto valora las horas de cada rol con base en la *Guía Salarial Tecnología Colombia 2025* (Michael Page) más el `51,85 %` de factor prestacional (ej. Desarrollador Back-End a `COP 113.889/hora`), alcanzando un costo acumulado de las actividades de **COP 826,8 millones** en la semana 26 (con un hito de ejecución del `39 %`, equivalente a **COP 323,8 millones**, al cerrar `v1` en la semana 9). La Curva S diferencia las estimaciones de costo de actividades (COP 826,8 millones), la línea base de costos con la reserva de contingencia de COP 130,6 millones (COP 957,4 millones) y el presupuesto total con la reserva de gestión (**COP 1.053,2 millones**). Sumando la utilidad del 10 %, el precio del contrato es de **COP 1.158,5 millones** ([08b](08b-Contrato)). El contrato es de precio fijo por hitos, sin ajuste por IPC (08b, Art. 5 y 7). No existe plan de adquisición de recursos ni de compras (`5.5.1.3` y `5.5.2.5`) por parte de la consultora, dado que RenewPower asume los costos de nube, pasarela, APIs externas y auditorías bajo los siguientes compromisos temporales:

#### Tabla 2: Compromisos y dependencias externas a cargo de RenewPower

| Entregable / Compromiso de RenewPower | Actividad dependiente | Fecha límite (`LS`) |
| :--- | :--- | :--- |
| Cuentas de nube y credenciales API/sandbox de los 2 fabricantes | `ACT-02` y `ACT-03` (ruta crítica) | 18-01-2027 (firma) |
| Usuarios representativos para SUS y ventana de aceptación de 3 días | `ACT-08`, `ACT-13`, `ACT-17`, `ACT-19` | 10-03-2027 (primera validación) |
| Auditor de seguridad contratado para primera auditoría | `ACT-12` (ruta crítica) | 20-04-2027 |
| Acuerdos firmados con entidades financieras y acceso a su API | `ACT-18` (ruta crítica) | 02-06-2027 |
| Auditor de seguridad contratado para segunda auditoría | `ACT-21` (ruta crítica) | 29-06-2027 |

*Detalle: [06a-Intro-Estimacion](06a-Intro-Estimacion) y [06b-Presupuesto-Curva-S](06b-Presupuesto-Curva-S).*

---

## 6. Project assessment and control (Evaluación y control del proyecto)

La evaluación y el control del proyecto se rigen por los procesos **ISO/IEC/IEEE 12207 `6.3.2` (*Project Assessment and Control*)** y **CMMI-DEV `PMC`**, combinando seguimiento semanal continuo sobre el *Roadmap* de GitHub Projects y la Curva S con revisiones formales de compuerta en cada uno de los seis hitos (`H1` a `H6`). En cada ciclo se contrastan el avance real, el consumo de horas de los 8 integrantes, el gasto acumulado y las fechas de las actividades de ruta crítica (`ACT-02` a `ACT-23`) frente a la línea base para detectar desvíos tempranos.

El **control de cambios de alcance, requisitos, cronograma y presupuesto** opera mediante solicitudes formalizadas en Issues. Ningún cambio sobre la línea base de los 41 RF, 12 RNF, la arquitectura o los hitos se ejecuta sin evaluación previa de impacto en esfuerzo, costo y ruta crítica: los cambios técnicos internos que no alteran el contrato son aprobados por el Líder Técnico, QA y el Gerente de Proyecto, mientras que cualquier modificación que afecte alcance contractual, plazos, precios o compromisos externos requiere aprobación escrita de RenewPower y actualización de este PMP. Si una actividad crítica supera su desviación estándar PERT, el Gerente de Proyecto activa acciones correctivas, reasigna holguras o gestiona el uso de la reserva de contingencia (si responde a un riesgo identificado) o de la reserva de gestión (si es un imprevisto, a razón aproximada de `COP 1,5 millones` por día hábil adicional de estructura).

**Indicadores de proceso.** El control se apoya en tres KPI por cada proceso crítico de [07a](07a-Aplicacion-Normativa), cada uno con meta y umbral de alerta: Integración (6.4.8, [E2-03b](E2-03b-KPI-Integracion)): pruebas E2E aprobadas en la primera ejecución, defectos de interfaz escapados y desviación del punto de control; Definición de la arquitectura (6.4.4, [E2-03c](E2-03c-KPI-Arquitectura)): RNF impulsores con decisión registrada, retrabajo arquitectónico y desviación de `ACT-02`; Evaluación y control (6.3.2, [E2-03d](E2-03d-KPI-Evaluacion-Control)): SPI y CPI sobre la Curva S de 06b y tiempo de cierre de las acciones correctivas. Se revisan en la reunión semanal de desempeño; toda desviación que cruce un umbral se registra como issue `accion-correctiva`.

**Mejora formal (PDCA).** Si un KPI permanece en alerta después de la acción correctiva, o la retrospectiva del incremento lo decide, se abre un ciclo PDCA documentado en la wiki. El primer ciclo ([E2-04a](E2-04a-Ciclo-PDCA)), sobre Integración, se estandarizó en 07d y en este plan: desde la v2.1, la revisión semanal incluye los *changelog* de los proveedores de cada interfaz (RI-01 a RI-05), cada uno con un responsable del equipo.

La gestión de subcontratistas (`5.6.6`) no aplica por ausencia de subcontratación. El **cierre del proyecto** (`ACT-23`, hito `H6`) formaliza la entrega de manuales de operación, administración y usuario, el cierre de incidencias abiertas, la firma del acta de aceptación final y transferencia a RenewPower, y la documentación de lecciones aprendidas. Tras H6 hay una garantía correctiva de 3 meses con cargo a la reserva de gestión (08b, Art. 11; [06b](06b-Presupuesto-Curva-S)).

*Detalle: [07a-Aplicacion-Normativa](07a-Aplicacion-Normativa), [07c-Proceso-Arquitectura](07c-Proceso-Arquitectura), [07d-Proceso-Integracion](07d-Proceso-Integracion) y [07e-Proceso-Evaluacion](07e-Proceso-Evaluacion).*

---

## 7. Product delivery (Entrega del producto)

**Enfoque de entrega.** RenewPower se entrega en cuatro versiones liberadas a producción, siguiendo el modelo incremental: v1 (Explorar y registrarse, 14 RF) en el hito H2 (15-03-2027), v2 (Comprar e instalar, 12 RF) en H3 (28-04-2027), v3 (Seguir y alertar, 9 RF) en H4 (02-06-2027) y v4 (Financiar y asesorar, 6 RF) en H5 (29-06-2027). La entrega final y la transferencia son el hito H6 (13-07-2027). Cada versión se integra según la estrategia de integración (12207 6.4.8 y CMMI PI SP 3.4, ver 07d): primero los componentes internos y luego cada servicio externo contra su *sandbox*. Después pasa por verificación (6.4.9) y validación (6.4.11), y solo sale a producción con el acta de aceptación de RenewPower: SUS mayor a 70 con al menos 10 usuarios (RNF-07), ningún defecto crítico abierto y, en v2, el informe de la primera auditoría sin hallazgos críticos abiertos.

**Flujo de información.** Dentro del equipo, cada integración deja sus resultados y anomalías en issues con la interfaz afectada (RI-01 a RI-05). Si una anomalía cumple el disparador de un riesgo, el dueño del RSG-xx lo recibe. Hacia afuera, RenewPower recibe en cada hito el informe de verificación, las notas de versión y el acta para firmar. RenewPower, a su vez, debe entregar a tiempo lo que contrata: las credenciales de *sandbox* de la pasarela cinco días hábiles antes de ACT-09, los acuerdos con los dos fabricantes antes de la prueba de concepto (H1) y los acuerdos con las entidades financieras antes del 02-06-2027. La consultora no adquiere ninguno de esos servicios (6.1.1 excluido).

**Empaquetado y entrega.** No hay entrega física. Cada versión se despliega por el *pipeline* de despliegue continuo del entorno de pruebas a producción (ACT-03), etiquetada con su número de versión y con la posibilidad de volver a la versión anterior. Un ejemplo es la contingencia de RSG-04: congelar los pagos y revertir a una versión sin cobro. Si un fabricante no supera la prueba de concepto, v3 se entrega con ese fabricante por carga de archivo, como dice la contingencia de RSG-01.

**Documentación para el cliente.** Cada versión lleva notas de versión y capacitación para los administradores de RenewPower (EDT 3.4). En la entrega final (H6) se entregan los manuales de usuario, de operación y de mantenimiento, el informe de la segunda auditoría y el acta de entrega firmada.

*Detalle: [04c-Modelo-Ciclo-Vida](04c-Modelo-Ciclo-Vida), [06b-Presupuesto-Curva-S](06b-Presupuesto-Curva-S) (criterios de H1 a H6) y [07d-Proceso-Integracion](07d-Proceso-Integracion).*

---

## 8. Supporting process plans (Planes de procesos de soporte)

* **Gestión de riesgos (`5.8.3` — Juan José):** Se ejecuta conforme a ISO/IEC/IEEE 12207 `6.3.4` y CMMI `RSKM` sobre una línea base de **12 riesgos identificados (`RSG-01` a `RSG-12`)** clasificados en categorías de integración, datos, seguridad, cumplimiento, calendario, alcance, recursos y adopción. Cada riesgo documenta contexto, condición, consecuencia, probabilidad, impacto, Valor Monetario Esperado (`VME`, base para la reserva de contingencia), responsable, estrategia (evitar, mitigar, aceptar o transferir contractualmente a RenewPower), disparador y plan de contingencia (como la carga por archivo en `RSG-01` o la reversión de pagos en `RSG-04`). El registro se revisa semanalmente y al cierre de cada incremento; los riesgos críticos o altos se escalan al Gerente de Proyecto o a RenewPower si afectan el contrato.
* **Aseguramiento de la calidad (`5.8.6` — Estefanya):** El plan de aseguramiento de la calidad se rige por CMMI-DEV PPQA. El proceso 12207 6.3.8 no se caracteriza en el Paso 7 porque, con la regla de conteo de [07a](07a-Aplicacion-Normativa), ningún RNF nace en él; la calidad del producto se controla desde los procesos donde nacen los RNF, como la definición de la arquitectura (6.4.4, [07c](07c-Proceso-Arquitectura)). El aseguramiento opera de manera independiente a la ejecución directa de cada tarea, mediante listas de chequeo, revisiones cruzadas entre integrantes y evaluaciones periódicas de adherencia a estándares y ejecución de procesos por incremento. Incluye la verificación de privacidad y seguridad desde el diseño —cumplimiento de tokenización de pagos (RNF-11) y Ley 1581 de 2012 (RNF-12)— y el control de los umbrales de calidad exigidos (tiempos de respuesta < 2 s, disponibilidad del 99,5 %, accesibilidad WCAG 2.1 AA, tasa de fallas mensuales < 1 %, puntaje SUS > 70 con ≥ 10 usuarios y resultados de las auditorías de seguridad en H3 y H6), documentando informes de calidad y no conformidades hasta su cierre. El **plan de calidad del producto** (ISO/IEC 25010 y 25023) se registra en la wiki ([E2-01a](E2-01a-Seleccion-Caracteristicas)) y en los issues `CAR-01` a `CAR-06`, con sus 14 medidas `MED-01` a `MED-14`. La **calidad en uso** (ISO/IEC 25022, [E2-02a](E2-02a-Calidad-En-Uso)) se evalúa en la prueba con usuarios de cada incremento mayor (`SUS > 70`). La estrategia de verificación incluye **pruebas de contrato** por interfaz externa y verificación de plausibilidad de las lecturas, estandarizadas por el ciclo PDCA.
* **Gestión de configuración, información y decisiones (`5.8.2`, `5.8.4`, `5.8.5`):** Todo código, diagrama de arquitectura, plan y documentación vive bajo control de versiones en GitHub, etiquetando formalmente las líneas base en `H1` (requisitos y arquitectura) y en cada liberación (`v1` a `v4`). Las decisiones técnicas y arquitectónicas críticas (como la selección de arquitectura modular replicada en `ACT-02`) se registran con alternativas y justificación (`6.3.3`). La comunicación interna opera mediante tablero Kanban/Roadmap e Issues trazables por `RF`, `RNF` y `RI`, mientras que los reportes formales hacia RenewPower se canalizan mediante informes de verificación, notas de versión y actas por hito (`6.3.6`).
* **Medición, revisiones, auditorías y V&V (`5.8.7`, `5.8.8`, `5.8.9`):** El desempeño se mide mediante indicadores de avance de hitos, desviación de cronograma/costo (Curva S), densidad de defectos (`< 1 %` fallas mensuales), tiempos de respuesta (`< 2 s`), disponibilidad (`99,5 %`) y puntajes `SUS > 70` (`6.3.7`). Cada incremento atraviesa revisión cruzada de pares, pruebas funcionales y no funcionales (incluyendo prueba de carga en `v3` y las dos auditorías externas de seguridad en `v2` y `H6`), verificación (`6.4.9`) y validación con usuarios y RenewPower (`6.4.11`). Las medidas de producto `MED-XX` se recolectan en el momento que fija cada issue (pruebas de carga, auditorías, cierre de mes), y los KPI de proceso en la revisión semanal (§6). Las **prácticas de mejora continua** ([E2-05a](E2-05a-Practicas-Mejora-Continua)) son: pruebas de contrato automatizadas, integración continua con regresión E2E en cada PR, ADR revisados por pares, revisión semanal de desempeño con la Curva S y retrospectiva al cierre de cada incremento.

*Detalle: [03a-Mapa-Procesos-Caracterizacion](03a-Mapa-Procesos-Caracterizacion), [05a-Intro-Gestion-Riesgos](05a-Intro-Gestion-Riesgos) y [07c-Proceso-Arquitectura](07c-Proceso-Arquitectura).*

---

## 9. Additional plans (Planes adicionales)

Dada la naturaleza del proyecto y el alcance acordado con RenewPower, **no se requieren planes adicionales** fuera de los desarrollados en las secciones 1 a 8 de este PMP. Los aspectos de seguridad de la información, tokenización de pagos (`RNF-11`) y cumplimiento de protección de datos personales en Colombia (**Ley 1581 de 2012**, `RNF-12`) se encuentran integrados directamente en la definición de arquitectura (`07c`), la gestión de riesgos (`05a`) y las dos auditorías de seguridad programadas en los hitos `H3` y `H6`.

---

## Declaración de Brechas Normativas (ISO/IEC/IEEE 16326:2009)

En cumplimiento del rigor normativo exigido para la aplicación de la norma **ISO/IEC/IEEE 16326:2009**, se declaran explícitamente las subcláusulas que no son cubiertas por el proyecto y su justificación técnica y contractual:

#### Tabla 3: Declaración de brechas frente a ISO/IEC/IEEE 16326:2009

| Subcláusula de ISO/IEC/IEEE 16326:2009 | Elemento no cubierto | Justificación en el proyecto RenewPower |
| :--- | :--- | :--- |
| **5.4.2 *Process improvement plan*** | Plan de mejora continua de procesos organizacionales | Cubierta a nivel de proyecto desde la v2.0: KPI con meta y umbral por proceso crítico (§6), ciclo PDCA formal ([E2-04a](E2-04a-Ciclo-PDCA)) y prácticas de mejora continua ([E2-05a](E2-05a-Practicas-Mejora-Continua)). Sigue sin cubrirse la mejora a nivel de la organización, porque la consultora es hipotética. |
| **5.5.1.4 *Project staff training plan*** | Plan formal de capacitación técnica del equipo de desarrollo | Los 8 perfiles asignados cuentan con experiencia verificada (3 a 8 años). La única brecha técnica del dominio (integración con APIs de inversores, `RSG-01`) se resuelve mediante prueba de concepto en `ACT-02`. La capacitación prevista en la EDT es para usuarios/administradores de RenewPower. |
| **5.5.1.3 *Resource acquisition plan* y 5.5.2.5 *Procurement plan*** | Plan de compras y adquisición de servicios/infraestructura | La consultora no adquiere servicios externos: RenewPower contrata directamente la nube, la pasarela de pagos, irradiancia, notificaciones y auditorías de seguridad (coherente con la exclusión del proceso `6.1.1` en `03a`). |
| **5.6.6 *Subcontractor management plans*** | Plan de gestión y control de subcontratistas | El proyecto se ejecuta íntegramente con los 8 integrantes de planta de la consultora sin subcontratación de terceros. |
| **5.8.1 *Project supervision and work environment*** | Descripción del entorno de trabajo del equipo (espacios, herramientas y horarios) | La supervisión se cubre con la reunión semanal sobre GitHub Projects (§6). El entorno de trabajo es el de planta de la consultora y no se detalla en esta propuesta. |
| **5.9 *Additional plans*** | Planes complementarios o regulatorios especiales adicionales | No existen requisitos regulatorios o de seguridad adicionales que demanden planes independientes fuera de lo cubierto en arquitectura (`07c`), riesgos (`05a`) y auditorías (`H3` y `H6`). |

#### Tabla 4: Correspondencia de la Figura 1 de ISO/IEC/IEEE 16326:2009 con este PMP

La Figura 1 de la norma propone el contenido del PMP. Esta tabla dice dónde se cubre cada subcláusula y cuáles son brechas (Tabla 3).

| Subcláusula de 16326 (cláusula del PMP) | Dónde se cubre | Estado |
| :--- | :--- | :--- |
| 5.1.1.1–5.1.1.4 Resumen: propósito, supuestos y restricciones, entregables, resumen de cronograma y presupuesto (1.1.1–1.1.4) | §1 | Cubierta |
| 5.1.2 Evolución del plan (1.2) | Historial de cambios | Cubierta |
| 5.2 Referencias (2) | §2 | Cubierta |
| 5.3 Definiciones (3) | §3 | Cubierta |
| 5.4.1 Modelo de proceso (4.1) | §4, primer párrafo; [03a](03a-Mapa-Procesos-Caracterizacion) y [04c](04c-Modelo-Ciclo-Vida) | Cubierta |
| 5.4.2 Plan de mejora de procesos (4.2) | §6 (KPI y PDCA); [E2-04a](E2-04a-Ciclo-PDCA) y [E2-05a](E2-05a-Practicas-Mejora-Continua) | Parcial: solo a nivel de proyecto (Tabla 3) |
| 5.4.3 Infraestructura (4.3) y 5.4.4 Métodos, herramientas y técnicas (4.4) | §4, segundo párrafo | Cubierta |
| 5.4.5 Aceptación del producto (4.5) | §4, segundo párrafo; Tabla 1; [08b](08b-Contrato), Art. 10 | Cubierta |
| 5.4.6.1–5.4.6.3 Organización: interfaces externas, internas y responsabilidades (4.6.1–4.6.3) | §4, tercer párrafo; Tabla 2; página de firmas y §8 | Cubierta |
| 5.5.1.1 Estimación (5.1.1) y 5.5.1.2 Personal (5.1.2) | §5; [06a](06a-Intro-Estimacion) | Cubierta |
| 5.5.1.3 Adquisición de recursos (5.1.3) | Tabla 2 (lo provee RenewPower) | Brecha declarada (Tabla 3) |
| 5.5.1.4 Capacitación del personal (5.1.4) | — | Brecha declarada (Tabla 3) |
| 5.5.2.1–5.5.2.4 Actividades, cronograma, recursos y presupuesto (5.2.1–5.2.4) | §5, Tabla 1; [06b](06b-Presupuesto-Curva-S) | Cubierta |
| 5.5.2.5 Compras (5.2.5) | — | Brecha declarada (Tabla 3) |
| 5.6.1 Gestión de requisitos (6.1) y 5.6.2 Control de cambios de alcance (6.2) | §6, segundo párrafo | Cubierta |
| 5.6.3 Control del cronograma (6.3) y 5.6.4 Control del presupuesto (6.4) | §6, primer y segundo párrafo; [07e](07e-Proceso-Evaluacion) | Cubierta |
| 5.6.5 Plan de aseguramiento de la calidad (6.5) | §8, Aseguramiento de la calidad; [E2-01a](E2-01a-Seleccion-Caracteristicas) | Cubierta |
| 5.6.6 Subcontratistas (6.6) | — | No aplica (Tabla 3) |
| 5.6.7 Cierre del proyecto (6.7) | §6, último párrafo | Cubierta |
| 5.7 Entrega del producto (7) | §7 | Cubierta |
| 5.8.1 Supervisión y entorno de trabajo (8.1) | §6, primer párrafo (reunión semanal sobre GitHub Projects) | Parcial: el entorno de trabajo es una brecha declarada (Tabla 3) |
| 5.8.2 Decisiones (8.2), 5.8.4 Configuración (8.4) y 5.8.5 Información (8.5) | §8, tercera viñeta | Cubierta |
| 5.8.3 Riesgos (8.3) | §8, primera viñeta; [05a](05a-Intro-Gestion-Riesgos) | Cubierta |
| 5.8.6 Aseguramiento de la calidad (8.6) | §8, segunda viñeta | Cubierta |
| 5.8.7 Medición (8.7), 5.8.8 Revisiones y auditorías (8.8) y 5.8.9 V&V (8.9) | §8, cuarta viñeta | Cubierta |
| 5.9 Planes adicionales (9) | §9 | No aplica (Tabla 3) |
