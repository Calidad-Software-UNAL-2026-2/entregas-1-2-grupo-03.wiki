# Paso 4.1-4.2 — Declaración de Alcance, EDT y Entregables

> El alcance se declara desde la consultora que responde a la licitación de RenewPower: es el alcance del proyecto de seis meses que se propone ejecutar.

## 1. Objetivos del proyecto

| Objetivo | Descripción |
| -------- | ----------- |
| OG — General | Entregar a RenewPower, en seis meses y en cuatro incrementos liberados a producción, una plataforma web que permita evaluar, financiar, comprar y hacer seguimiento a sistemas de energía solar (§3), cumpliendo los RNF pactados. |
| OE-1 — Comparar | Poner en producción el comparador de paneles y sistemas con filtros por precio, eficiencia y características técnicas, y las recomendaciones según el perfil energético (§3, §4; N-01). |
| OE-2 — Comprar e instalar | Habilitar la compra con pago integrado y la coordinación de la instalación entre el inversor y el instalador (§3, §4; N-04, N-05). |
| OE-3 — Hacer seguimiento | Mostrar el rendimiento de cada instalación con datos de no más de 15 minutos y alertar del bajo rendimiento en 15 minutos o menos (§3, Paso 1; N-02). |
| OE-4 — Financiar y asesorar | Ofrecer opciones de financiamiento de entidades aliadas, simulación de cuotas y asesoría personalizada (§3; N-03). |
| OE-5 — Operar y medir la adopción | Entregar al administrador las herramientas para gestionar ofertas, dar soporte y seguir las metas de 500 usuarios activos y satisfacción > 80 % (§3, §4; N-06, N-07). |
| OE-6 — Calidad pactada | Cumplir en cada liberación los umbrales de los RNF: respuesta < 2 s, disponibilidad 99,5 %, WCAG 2.1 AA, TLS y auditoría trimestral, SUS > 70, fallas < 1 % (§5, §6; RNF-01 a RNF-12). |

## 2. Restricciones del proyecto

| Tipo | Restricción |
| ---- | ----------- |
| Tiempo | Duración de seis meses (§3), con la primera liberación a producción antes del final del segundo mes para que la captación de usuarios empiece pronto. |
| Tecnológica | React en el frontend, Node.js en el backend y base de datos NoSQL (§3). |
| Gestión | Enfoque ágil con entregas incrementales (§3); equipo fijo de ocho personas de planta de la consultora: un gerente y siete técnicos (el tamaño lo fija el Paso 6, `06a` SP 3.2). |
| Calidad | Los umbrales del enunciado son compromisos contractuales: < 2 s en acciones críticas, 99,5 % de disponibilidad, WCAG, TLS con auditorías trimestrales (dos dentro del proyecto), SUS > 70 y < 1 % de fallas mensuales (§5, §6). |
| Integración | Primera versión limitada a dos fabricantes de inversores con API pública documentada; los demás, por carga de archivo (RI-02, decisión del equipo). |
| Legal | Operación en Colombia: datos personales según la Ley 1581 de 2012 (RNF-12) y datos de pago tokenizados por la pasarela (RNF-11). Supuesto de localización en [02b](02b-Actores). |
| Dependencia del cliente | RenewPower contrata la nube, la pasarela de pagos, los servicios de irradiancia y notificaciones y el auditor de seguridad, y firma los acuerdos con fabricantes, entidades financieras e instaladores. La consultora le recomienda proveedores y los integra, pero no los adquiere (decisión del equipo; ver la exclusión de 6.1.1 en [03a](03a-Mapa-Procesos-Caracterizacion)). Un retraso en esos acuerdos mueve el incremento que los usa. |

## 3. Qué entra en el alcance

- Los nueve módulos del registro de requisitos (MOD-00 a MOD-08), con sus 41 RF y 12 RNF, repartidos en cuatro incrementos (sección 5 y [04c](04c-Modelo-Ciclo-Vida)).
- La extensión del Paso 1: alertas de bajo rendimiento y solicitud de mantenimiento al instalador (MOD-07).
- Las cinco integraciones de [02e](02e-Requisitos-Interfaz): pasarela de pagos, APIs de dos fabricantes de inversores y medidores, notificaciones, irradiancia y entidades financieras.
- Infraestructura en la nube con entornos de desarrollo, pruebas y producción, y liberación a producción de cada incremento después de su aceptación.
- Operación técnica (monitoreo, disponibilidad, soporte de segundo nivel) y corrección de errores en producción desde la primera liberación hasta el cierre del proyecto, con los plazos de RNF-09.
- Dos auditorías de seguridad (una por trimestre del proyecto) y las pruebas SUS al cierre de cada incremento.
- Manual del administrador, guía del instalador, ayuda en línea para inversores y capacitación del personal de RenewPower.
- La gestión del proyecto: PMP, contrato, seguimiento por incremento, riesgos, calidad y cierre.

## 4. Qué NO entra en el alcance

- **Energía eólica.** El contexto la menciona (§2), pero la descripción se centra en paneles solares (§3) y ningún requisito la cubre.
- **Venta, transporte e instalación física de equipos.** La plataforma intermedia; la instalación la ejecuta el instalador.
- **Aprobación y desembolso de créditos.** Ocurren en la entidad financiera, fuera de la plataforma ([02b](02b-Actores)).
- **Cuentas propias para proveedores de tecnología.** El administrador carga sus ofertas ([02b](02b-Actores)).
- **Inicio de sesión con proveedores externos de identidad y aplicaciones móviles nativas.** La primera versión es web y adaptable a móviles.
- **Fabricantes de inversores adicionales** a los dos de la primera versión.
- **Operación y mantenimiento después del cierre.** La operación es de RenewPower; un eventual soporte posterior se pactaría aparte (Paso 8).
- **Campañas de mercadeo para captar usuarios.** La meta de 500 usuarios activos es del negocio del cliente; el proyecto entrega la plataforma y la medición de esa meta (RF-33), no la captación.
- **Contratación de los servicios externos** (ver la restricción de dependencia del cliente).

> Los criterios de aceptación y las exclusiones no se redactan como
> secciones separadas: quedan cubiertos implícitamente por los
> requisitos no funcionales y por lo declarado aquí como fuera de alcance.

## 5. EDT / WBS

La EDT está orientada a entregables y sigue el modelo incremental de [04c](04c-Modelo-Ciclo-Vida). Cada incremento agrupa módulos del registro de requisitos y termina con su versión aceptada y liberada. Cada uno de los 41 RF aparece una sola vez. Los RNF transversales (MOD-00) se verifican en todos los incrementos. Los hitos del Paso 6 corresponden al cierre de los elementos 2 a 7 (Milestones del repositorio). El elemento 8 es un servicio continuo, no un producto: se incluye para que la EDT cubra todo el trabajo (regla del 100 %) y el Paso 6 le asigne esfuerzo. La propuesta técnica y económica es trabajo previo a la adjudicación y no se costea dentro del proyecto.

<img width="2141" height="1127" alt="04-edt" src="https://github.com/user-attachments/assets/84076898-4819-43fc-b605-d7b7870e2ab7" />


| Código | Elemento | Paquetes de trabajo y requisitos |
|---|---|---|
| 1 | **Gestión del proyecto** | 1.1 Contrato y actas de entrega parciales · 1.2 Plan del proyecto (PMP, estimación, cronograma, presupuesto) · 1.3 Informes de estado por incremento · 1.4 Registro de riesgos y planes de respuesta · 1.5 Plan de calidad, informes de calidad y tablero de métricas · 1.6 Líneas base y versiones controladas (v1 a v4) · 1.7 Informe de cierre y lecciones aprendidas |
| 2 | **Fase de inicio** | 2.1 Línea base de requisitos aprobada · 2.2 Documento de arquitectura y resultado de la prueba de concepto de telemetría con los dos fabricantes (RSG-01) · 2.3 Entornos de desarrollo, pruebas y producción con despliegue continuo · 2.4 Guía de estilo e interfaz accesible (RNF-04) |
| 3 | **Incremento 1 — Explorar y registrarse** | 3.1 Cuentas y perfil energético, MOD-08 (RF-07, RF-08, RF-40, RF-09, RF-10, RF-29) · 3.2 Comparador, MOD-01 (RF-01, RF-11, RF-12, RF-13) · 3.3 Catálogo, soporte y análisis de uso, MOD-06 (RF-30, RF-34, RF-35, RF-33) · 3.4 Versión v1 aceptada y liberada (informe de verificación, acta de aceptación, notas de versión, capacitación de administradores) |
| 4 | **Incremento 2 — Comprar e instalar** | 4.1 Pagos y órdenes, MOD-04 (RF-18, RF-19, RF-20, RF-21, RNF-11) · 4.2 Panel de instaladores, MOD-05 (RF-22, RF-23, RF-24, RF-06) · 4.3 Gestión de instaladores y operación, MOD-06 (RF-32, RF-41, RF-38, RF-36) · 4.4 Informe de la primera auditoría de seguridad · 4.5 Versión v2 aceptada y liberada (con capacitación de instaladores) |
| 5 | **Incremento 3 — Seguir y alertar** | 5.1 Seguimiento, MOD-02 (RF-26, RF-02, RF-25, RF-27, RNF-02) · 5.2 Alertas y mantenimiento, MOD-07 y MOD-05 (RF-39, RF-03, RF-04, RF-05, RF-28, RNF-10) · 5.3 Simulador de lecturas e informe de la prueba de carga (RNF-05) · 5.4 Versión v3 aceptada y liberada |
| 6 | **Incremento 4 — Financiar y asesorar** | 6.1 Financiamiento y asesoría, MOD-03 y MOD-06 (RF-31, RF-14, RF-15, RF-16, RF-17, RF-37) · 6.2 Versión v4 aceptada y liberada (con capacitación de asesores) |
| 7 | **Validación y entrega final** | 7.1 Acta de aceptación final con resultados SUS · 7.2 Informe de la segunda auditoría de seguridad · 7.3 Manual del administrador, guía del instalador y ayuda en línea · 7.4 Acta de entrega y transferencia a RenewPower |
| 8 | **Operación técnica y mantenimiento (v1 al cierre)** | 8.1 Monitoreo y disponibilidad de producción (RNF-03) · 8.2 Soporte técnico de segundo nivel a los administradores · 8.3 Correcciones de errores liberadas como versiones menores (RNF-09) · 8.4 Mantenimiento de los entornos (certificados, parches, escalado) |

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
| Caracterización: Integración | Wiki: `07d-Proceso-Integracion` | Caracterización del proceso 6.4.8 Integración (ISO/IEC/IEEE 12207) y del área PI (CMMI-DEV v1.3), con cita textual de cada cláusula y narrativa con las interfaces RI-01 a RI-05 y los riesgos RSG-01, RSG-03, RSG-05 y RSG-10. |
| Caracterización: Arquitectura | Wiki: `07c-Proceso-Arquitectura` | Caracterización del proceso 6.4.4 Definición de la arquitectura (ISO/IEC/IEEE 12207) y del área TS, SG 1 y SG 2 (CMMI-DEV v1.3), con cita textual de cada cláusula y narrativa con RNF-01, RNF-05, RNF-11, RNF-12 y el riesgo RSG-07. |
| PMP                                               | Wiki: `08a-PMP`                                                                                    | Estructura del Plan de Gestión del Proyecto según la ISO 16326:2009, con la cobertura explícita de cada sección de la norma a partir de lo desarrollado en los Pasos 1 a 7.                                                                |
| Contrato                                          | Wiki: `08b-Contrato`                                                                               | Contrato del proyecto, según la forma y estructura explicada en clase.                                                                                                                                                                     |

> **Nota:** cualquier página de wiki nueva que se genere durante el proyecto (por ejemplo, al duplicar el molde de caracterización del Paso 7 para procesos adicionales) debe añadirse **tanto a este índice como a la barra de navegación** (`_Sidebar.md`). Un artefacto que no aparece en ninguno de los dos lugares se considera, a efectos prácticos, inexistente para quien lo califica.
