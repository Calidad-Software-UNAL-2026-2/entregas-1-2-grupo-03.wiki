# Paso 5 — Introducción a la Gestión de Riesgos

> Lidera este ejercicio: Juan José (`juanjose8`). Revisión cruzada: Angélica.

## Introducción

RenewPower ejecutará la gestión de riesgos como un proceso continuo durante la fase de inicio y los cuatro incrementos. Juan José mantendrá el registro y facilitará la identificación al cierre de la planificación y en el cierre de cada incremento. Cada dueño de riesgo registrará su estado, actualizará probabilidad e impacto y ejecutará el plan cuando se alcance el disparador definido. El gerente de proyecto revisará los riesgos con nivel Alto o Crítico en una reunión semanal y los revisará con RenewPower en cada acta de incremento. Los riesgos externos se vigilarán aunque su dueño material sea RenewPower.

El registro vive en los issues `[RSG-XX]` con el label `riesgo`; su estado se consulta en la vista **Registro de Riesgos** del GitHub Project. Los cambios se hacen en una única línea base por incremento: se conserva la versión anterior y se registra la fecha de cada actualización.

**Línea base:** Línea base de riesgos v1.0, 30-11-2026: RSG-01 a RSG-12.

## Desarrollo del tailoring

### 1. ISO/IEC/IEEE 12207:2017 — 6.3.4 Risk Management

Norma citada en inglés desde `ISO-IEC-IEEE-12207-2017.txt`. Las traducciones entre corchetes son propias.

#### Propósito y resultados

| Cláusula | Decisión | Justificación en RenewPower |
|---|---|---|
| 6.3.4.1: «The purpose of the Risk Management process is to identify, analyze, treat and monitor the risks continually.» | **Se aplica** | RenewPower tiene dependencias externas y riesgos técnicos que deben vigilarse desde la fase de inicio hasta la entrega final. La identificación no se limita a un taller inicial. |
| 6.3.4.2: «Risks are identified.» | **Se aplica** | Los riesgos se documentan como issues RSG-XX con contexto, causa, efecto y dueño. |
| 6.3.4.2: «Risks are analyzed.» | **Se aplica** | Se usa probabilidad × impacto, VME y umbrales 3 × 3. |
| 6.3.4.2: «Risk treatment options are identified, prioritized, and selected.» | **Se aplica** | Cada riesgo tiene evitar, transferir, mitigar o aceptar y un plan específico. |
| 6.3.4.2: «Appropriate treatment is implemented.» | **Se aplica** | Las mitigaciones requieren actividades preventivas y las contingencias incluyen disparadores. |
| 6.3.4.2: «Risks are evaluated to assess changes in status and progress in treatment.» | **Se aplica** | Cada cierre de incremento reevalúa el perfil y activa o cierra tratamientos. |

#### Actividades y tareas

| Actividad/tarea | Texto normativo | Decisión | Aplicación |
|---|---|---|---|
| 6.3.4.3 a) 1) | «Define the risk management strategy.» | **Se aplica** | Se establecen categorías, escala, umbrales, responsables, revisiones, issues y disparadores. |
| 6.3.4.3 a) 2) | «Define and record the context of the Risk Management process.» | **Se aplica** | El contexto incluye los objetivos, restricciones, RNF, integraciones RI-01 a RI-05 y los cuatro incrementos. |
| 6.3.4.3 b) 1) | «Define and record the risk thresholds and conditions under which a level of risk may be accepted.» | **Se aplica** | Riesgos Críticos y Altos se tratan activamente; Medio se monitoriza; Bajo se acepta o monitoriza según su riesgo residual. |
| 6.3.4.3 b) 2) | «Establish and maintain a risk profile.» | **Se aplica** | El perfil son los issues RSG-XX y su tabla resumen; se conserva la fecha y versión de la línea base. |
| 6.3.4.3 b) 3) | «Periodically provide the relevant risk profile to stakeholders based upon their needs.» | **Se aplica** | El perfil se presenta al gerente semanalmente y a RenewPower al cierre de cada incremento. |
| 6.3.4.3 c) 1) | «Identify risks in the categories described in the risk management context.» | **Se aplica** | La identificación cubre calendario, coste, rendimiento, seguridad, integración, legales y recursos del equipo. |
| 6.3.4.3 c) 2) | «Estimate the likelihood of occurrence and consequences of each identified risk.» | **Se aplica** | Cada riesgo usa una categoría Baja/Media/Alta y una pérdida monetaria para calcular VME. |
| 6.3.4.3 c) 3) | «Evaluate each risk against its risk thresholds.» | **Se aplica** | La matriz determina Crítico, Alto, Medio o Bajo y activa el tratamiento correspondiente. |
| 6.3.4.3 c) 4) | «For each risk that does not meet its risk threshold, define and record recommended treatment strategies and measures.» | **Se aplica** | Los riesgos sobre el umbral tienen plan preventivo y contingencia; el plan registra responsable y disparador. |
| 6.3.4.3 d) 1) | «Identify recommended alternatives for risk treatment.» | **Se aplica** | Se evalúan evitar, transferir, mitigar y aceptar antes de seleccionar una estrategia. |
| 6.3.4.3 d) 2) | «Implement risk treatment alternatives for which the stakeholders determine that actions should be taken to make a risk acceptable.» | **Se aplica** | Las acciones aprobadas pasan a issues de actividad o se añaden al Plan y al presupuesto. |
| 6.3.4.3 d) 3) | «When the stakeholders accept a risk that does not meet its threshold, consider it a high priority and monitor it continually to determine if future risk treatment actions are necessary or if its priority has changed.» | **Se aplica de manera condicional** | Si se acepta un riesgo que no cumple su umbral, se priorizará y monitorizará continuamente. En la línea base v1.0 no hay un ejemplo de ese caso: RSG-12 tiene estrategia Transferir y nivel Medio, dentro del umbral; RenewPower asume la captación y el plan comercial. |
| 6.3.4.3 e) 1) | «Continually monitor risks and the risk management context for changes and evaluate the risks when their state has changed.» | **Se aplica** | Se revisan semanalmente y al cierre de cada incremento. |

La 12207 establece en 6.3.4.3 c) 4) que el tratamiento puede «eliminating the risk, reducing its likelihood of occurrence or severity of consequence, or accepting the risk». La rúbrica del proyecto usa además «transferir». Esta estrategia no aparece como término propio de la 12207, por lo que se documenta como adaptación: el equipo transfiere responsabilidad económica o contractual a RenewPower o a un tercero sin desplazar su obligación de supervisión.

#### 6.3.3 Decision Management

> «The purpose of the Decision Management process is to provide a structured, analytical framework for objectively identifying, characterizing and evaluating a set of alternatives for a decision at any point in the life cycle and select the most beneficial course of action.»

Este proceso **se aplica parcialmente**: solo se usa cuando un riesgo supera el umbral y existen varias respuestas posibles, por ejemplo mantener o cambiar el alcance, degradar un RNF, sustituir una integración o aceptar una contingencia. Se comparan costo, calendario, calidad y riesgo, y se deja la decisión y su justificación registrada.

### 2. CMMI-DEV v1.3 — RSKM: Gestión de Riesgos

RSKM es un área de proceso de Gestión de Proyectos en el nivel de madurez 3. GG 2 se aplica porque el proyecto requiere institucionalizar el proceso, no solo ejecutar un análisis aislado.

| Meta/práctica | Texto normativo verificable | Decisión | Aplicación |
|---|---|---|---|
| Propósito RSKM | «El propósito de la Gestión de Riesgos (RSKM) es identificar problemas potenciales antes de que ocurran, para que las actividades de tratamiento de riesgos puedan planificarse e invocarse según sea necesario a lo largo de la vida del producto o del proyecto para mitigar los impactos adversos sobre la consecución de objetivos.» | **Se aplica** | El registro anticipa los riesgos de integraciones, seguridad, datos, capacidad y cumplimiento. |
| SG 1 Prepararse para la gestión de riesgos | «Prepárese para la gestión de riesgos estableciendo y manteniendo una estrategia para identificar, analizar y mitigar los riesgos.» | **Se aplica** | Esta página define la estrategia. |
| SP 1.1 Determinar las fuentes y las categorías de riesgos | «Determinar las fuentes y las categorías de los riesgos.» | **Se aplica** | Categorías: integración, datos, seguridad, cumplimiento, calendario, alcance, recursos y adopción. |
| SP 1.2 Definir los parámetros de riesgos | «Definir los parámetros usados para analizar y clasificar los riesgos y para controlar el esfuerzo de la gestión de riesgos.» | **Se aplica** | Probabilidad Baja/Media/Alta, impacto Bajo/Medio/Alto, matriz y VME. |
| SP 1.3 Establecer una estrategia de gestión de riesgos | «Establecer y mantener la estrategia que se usará para la gestión de riesgos.» | **Se aplica** | La estrategia incluye issues, revisiones, umbral, responsables, mitigación y contingencia. |
| SG 2 Identificar y analizar los riesgos | «Los riesgos se identifican y analizan para determinar su importancia relativa.» | **Se aplica** | RSG-01 a RSG-12 forman la línea base. |
| SP 2.1 Identificar los riesgos | «Identificar y documentar los riesgos.» | **Se aplica** | Cada riesgo describe contexto, condición y consecuencia. |
| SP 2.2 Evaluar, clasificar y priorizar los riesgos | «Evaluar y clasificar cada riesgo identificado usando las categorías y los parámetros definidos para el riesgo, y determinar su prioridad relativa.» | **Se aplica** | P × I determina nivel y prioridad; el VME determina la reserva. |
| SG 3 Mitigar los riesgos | «Los riesgos son tratados y mitigados de manera apropiada para reducir los impactos adversos sobre la obtención de los objetivos.» | **Se aplica** | Los planes incluyen mitigación y contingencia. |
| SP 3.1 Desarrollar los planes de mitigación de riesgos | «Desarrollar un plan de mitigación de riesgos en concordancia con la estrategia de gestión de riesgos.» | **Se aplica** | Cada RSG identifica acción preventiva, contingencia y disparador. |
| SP 3.2 Implementar los planes de mitigación de riesgos | «Monitorizar el estado de cada riesgo periódicamente e implementar el plan de mitigación de riesgos según sea apropiado.» | **Se aplica** | El estado se revisa semanalmente y al cierre de cada incremento. |

#### Metas genéricas GG 2

| Práctica | Cita textual | Decisión y aplicación |
|---|---|---|
| GP 2.1 Establecer una política | «Establecer y mantener una política de la organización para planificar y realizar el proceso.» | **Se aplica parcialmente** | Como consultora hipotética sin una política corporativa formal, el PMP establece la política mínima: todo riesgo sobre el umbral se registra y revisa hasta cerrarse. |
| GP 2.2 Planificar el proceso | «Establecer y mantener el plan para realizar el proceso.» | **Se aplica** | Esta página es el plan de gestión de riesgos; las revisiones son semanales y al cierre de cada incremento. |
| GP 2.3 Proporcionar recursos | «Proporcionar recursos adecuados para realizar el proceso, desarrollar los productos de trabajo y proporcionar los servicios del proceso.» | **Se aplica** | Recursos: GitHub Issues/Project, revisiones del equipo y presupuestación de mitigaciones y contingencias. |
| GP 2.4 Asignar responsabilidad | «Asignar la responsabilidad y la autoridad para realizar el proceso, desarrollar los productos de trabajo y proporcionar los servicios del proceso.» | **Se aplica** | Juan José mantiene el registro; cada riesgo tiene un dueño operativo entre los cinco integrantes y un dueño externo cuando corresponde. |
| GP 2.5 Formar al personal | «Formar a las personas para realizar o dar soporte al proceso según sea necesario.» | **Se aplica parcialmente** | Los integrantes conocen la escala, los umbrales y el formato; no se crea un plan de formación formal adicional. |
| GP 2.6 Controlar los productos de trabajo | «Poner los productos de trabajo seleccionados del proceso bajo los niveles de control apropiados.» | **Se aplica** | La línea base v1.0 se conserva, los cambios quedan en el historial de issues y la wiki. |
| GP 2.7 Identificar e involucrar a las partes interesadas relevantes | «Identificar e involucrar a las partes interesadas relevantes del proceso, según lo planificado.» | **Se aplica** | Se involucra a RenewPower, fabricantes, pasarela, entidad financiera, instaladores y equipo técnico según el riesgo. |
| GP 2.8 Monitorizar y controlar el proceso | «Monitorizar y controlar el proceso frente al plan para realizar el proceso y tomar las acciones correctivas apropiadas.» | **Se aplica** | Las revisiones comparan el estado registrado con los umbrales y disparadores. |
| GP 2.9 Evaluar objetivamente la adherencia | «Evaluar objetivamente la adherencia del proceso y de los productos de trabajo seleccionados frente a la descripción del proceso, estándares y procedimientos, y tratar las no conformidades.» | **Se aplica** | Angélica revisará esta página y los issues RSG por coherencia con el alcance. |
| GP 2.10 Revisar el estado con el nivel directivo | «Revisar con el nivel directivo las actividades, el estado y los resultados del proceso y resolver las cuestiones.» | **Se aplica** | El gerente y RenewPower revisan los riesgos críticos en las juntas de hitos. |

Como complemento opcional del proceso de planificación, **PP SP 2.2 Identificar los riesgos del proyecto** se aplica parcialmente. RSKM realiza la identificación y el tratamiento detallado; PP SP 2.2 aporta los riesgos al plan y los incluye en el cronograma y presupuesto.

## Escala cualitativa y VME

La clase usa P × I con una escala numérica. Para este proyecto se adapta a 3 × 3 porque el formulario solo permite Baja, Media y Alta:

| Probabilidad | Equivalencia | Significado |
|---|---|---|
| Baja | 20 % | 1: ocurre rara vez durante el proyecto. |
| Media | 40 % | 2: es razonablemente posible antes de una liberación. |
| Alta | 60 % | 3: es probable que ocurra sin medidas adicionales. |

| Impacto | Valor | Significado en RenewPower |
|---|---:|---|
| Bajo | 1 | Se absorbe dentro de una iteración sin exceder el costo o la calidad pactada. |
| Medio | 2 | Retrasa una iteración o degrada un RNF sin incumplir su umbral contractual. |
| Alto | 3 | Retrasa más de dos semanas un hito o incumple un RNF contractual. |

| P × I | Nivel | Respuesta |
|---|---|---|
| 1-2 | Bajo | Monitorizar o aceptar pasivamente. |
| 3-5 | Medio | Dueño identificado, revisión quincenal y plan de contingencia si existe pérdida relevante. |
| 6-8 | Alto | Tratar activamente y revisar semanalmente. |
| 9 | Crítico | Escalar al gerente y a RenewPower; ejecutar mitigación y contingencia. |

Se usa el VME = probabilidad × pérdida estimada en COP. La suma de los VME es la reserva de contingencia inicial, que el presupuesto del Paso 6 incorpora ([06b](06b-Presupuesto-Curva-S)).

| Riesgo | Probabilidad | Pérdida estimada | VME |
|---|---:|---:|---:|
| RSG-01 | 60 % | COP 45.000.000 | COP 27.000.000 |
| RSG-02 | 40 % | COP 18.000.000 | COP 7.200.000 |
| RSG-03 | 60 % | COP 22.000.000 | COP 13.200.000 |
| RSG-04 | 40 % | COP 35.000.000 | COP 14.000.000 |
| RSG-05 | 40 % | COP 25.000.000 | COP 10.000.000 |
| RSG-06 | 40 % | COP 22.000.000 | COP 8.800.000 |
| RSG-07 | 40 % | COP 38.000.000 | COP 15.200.000 |
| RSG-08 | 40 % | COP 10.000.000 | COP 4.000.000 |
| RSG-09 | 40 % | COP 30.000.000 | COP 12.000.000 |
| RSG-10 | 40 % | COP 25.000.000 | COP 10.000.000 |
| RSG-11 | 20 % | COP 10.000.000 | COP 2.000.000 |
| RSG-12 | 40 % | COP 18.000.000 | COP 7.200.000 |
| **Total** | | | **COP 130.600.000** |

## Relación entre estrategias

| Estrategia del proyecto | Tratamiento 12207 | Tratamiento CMMI |
|---|---|---|
| Evitar | Eliminate the risk; reducir la causa antes de que ocurra. | Evitar el riesgo: cambiar o reducir requisitos mientras se siguen cumpliendo las necesidades del usuario final. |
| Transferir | No aparece como término específico. Se adapta como reasignación contractual o económica del impacto. | Transferir el riesgo: reasignar requisitos para reducir riesgos. |
| Mitigar | Reduce likelihood of occurrence or severity of consequence. | Controlar el riesgo y desarrollar planes de mitigación. |
| Aceptar | Accepting the risk. | Reconocer el riesgo sin tomar ninguna acción inmediata. |

## Introducción operativa

La identificación será liderada por Juan José y apoyada por Nicolás, Estefa, Angélica y Jacobo. Los riesgos se extraen del EDT, las interfaces, los RNF, el modelo incremental y las revisiones de cada incremento. Se describen como condición → consecuencia y se documentan con identificador, categoría, probabilidad, impacto, pérdida, VME, responsable, estrategia, plan, disparador y riesgo residual.

Los riesgos se revisan al inicio de la planificación, una vez por semana y al cierre de cada incremento. Un riesgo Crítico o Alto se presenta al gerente; si supera su autoridad o afecta el contrato, se escala a RenewPower. El estado se actualiza en el issue y en la matriz, y los nuevos riesgos pasan por el mismo proceso de clasificación.
