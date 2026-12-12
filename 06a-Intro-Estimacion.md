# Paso 6.1 — Introducción a Estimación, Cronograma y Presupuesto

> Lidera este ejercicio de *tailoring*: Nicolás Meza (@Mr-Percival). Revisión cruzada: Jacobo (@Jaurregos).

## Introducción

La estimación parte del tamaño del producto. Contamos los 41 RF con **Análisis de Puntos de Función (FPA), método IFPUG**, por proceso elemental y no por requisito. Ajustamos el conteo con el factor de valor (VAF) de las 14 características generales, justificadas con los RNF, y lo convertimos en horas con la productividad de la diapositiva 53 de la Sesión 06. Con el mismo backlog, los cinco integrantes estimamos en una sesión de **Planning Poker**, con historias de referencia y una velocidad pronosticada por iteración. Las dos técnicas no se convierten una en la otra: se comparan sus totales en semanas.

El **cronograma** sale de la EDT de [04b](04b-Declaracion-Alcance). Cada paquete de trabajo es una actividad `[ACT-XX]` del Project. Su duración más probable (M) es el esfuerzo del paquete dividido entre la dedicación asignada y las 8 horas del día, y se verifica que nadie quede asignado a más del 100 %. La optimista (O) y la pesimista (P) salen de los valores de productividad de la misma diapositiva. En las actividades expuestas al riesgo de integración, P se amplía. Con PERT se obtiene el tiempo esperado y con CPM la ruta crítica. Todo se cuenta en días hábiles, sin los festivos de Colombia. Los cierres de los elementos 2 a 7 de la EDT son los seis Milestones, y el Gantt es la vista **Roadmap**.

El **presupuesto** valora las horas de cada actividad con la tarifa de sus roles. La tarifa es el salario de mercado (Michael Page, 2025) más el factor prestacional colombiano. A la suma se le agrega la reserva de contingencia, que sale de los riesgos del [Paso 5](05a-Intro-Gestion-Riesgos), y así queda la línea base de costos. Fuera de la línea base va la reserva de gestión. El resultado se ve en la curva S de [06b](06b-Presupuesto-Curva-S). Solo se presupuesta el costo de la consultora: la nube, la pasarela, los servicios de irradiancia y notificaciones y el auditor los contrata RenewPower ([04b](04b-Declaracion-Alcance) §2).

## Desarrollo del tailoring

> Normas citadas: ISO/IEC/IEEE 12207:2017 (original en inglés; la traducción entre corchetes es propia) y CMMI para Desarrollo v1.3, traducción oficial al español del SEI (CMU/SEI-2010-TR-033). Las páginas son las del PDF.

### 1. ISO/IEC/IEEE 12207:2017 — 6.3.1 *Project Planning process*

**Contexto que justifica la adaptación.** El propósito del proceso es *"to produce and coordinate effective and workable plans"* (6.3.1.1, pág. 46) [producir y coordinar planes eficaces y viables]. En el Paso 4, RenewPower ya tiene definidos su alcance, su EDT y su ciclo de vida. Lo que falta para que el plan sea viable es su tiempo, su costo y su gente. Por eso este *tailoring*:

- desarrolla completa la actividad b);
- de la actividad a), toma lo que produjo el Paso 4 y **mantiene** lo que la estimación obligó a cambiar;
- de la actividad c), aplica solo lo que puede hacer un proponente antes de la adjudicación.

#### Actividad a) *Define the project*

| Tarea de 6.3.1.3 a) (pág. 47) | Decisión | Justificación en RenewPower |
|---|---|---|
| 1) *"Identify the project objectives and constraints."* [Identificar los objetivos y las restricciones del proyecto] | **Se aplica parcialmente** | Los objetivos y las restricciones vienen de [04b](04b-Declaracion-Alcance) §1-2. Este paso mantiene una restricción: el equipo pasa de cinco a ocho personas (ver PP SP 3.2), porque con cinco no se cumplen el plazo ni la otra restricción de 04b, la primera liberación antes del final del segundo mes. |
| 2) *"Define the project scope as established in the agreement."* [Definir el alcance del proyecto según lo establecido en el acuerdo] | **Se aplica** | Ya lo desarrolló 04b §3-4. El FPA mide exactamente ese alcance: los 41 RF de los nueve módulos. |
| 3) *"Define and maintain a life cycle model that is comprised of stages using the defined life cycle models of the organization."* [Definir y mantener un modelo de ciclo de vida compuesto por etapas] | **Se aplica** | El modelo incremental es el de [04c](04c-Modelo-Ciclo-Vida). Este paso lo "mantiene": reemplaza las semanas indicativas de 04c por las de la red, que quedan muy cerca de las que se habían propuesto (06b). |
| 4) *"Establish a work breakdown structure (WBS) based on the deliverable products or the evolving architecture of the software system."* [Establecer una EDT basada en los productos entregables o en la arquitectura del sistema] | **Se aplica** | Ya lo desarrolló 04b §5. Cada paquete de los elementos 2 a 7 es una actividad `[ACT-XX]`. |
| 5) *"Define and maintain the processes that will be applied on the project."* [Definir y mantener los procesos que se aplicarán en el proyecto] | **Se aplica** | Los procesos están definidos en [03a](03a-Mapa-Procesos-Caracterizacion). La NOTE 1 de esta tarea pide los *"scope and cost parameters (for critically important cost estimation)"*: son las tarifas y los supuestos de 06b. |

#### Actividad b) *Plan project and technical management*: se desarrolla completa

| Tarea de 6.3.1.3 b) (págs. 47-48) | Decisión | Justificación en RenewPower |
|---|---|---|
| 1) *"Define and maintain a project schedule based on management and technical objectives and work estimates."* [Definir y mantener un cronograma basado en los objetivos de gestión y técnicos y en las estimaciones del trabajo] | **Se aplica** | El cronograma sale del esfuerzo FPA de cada paquete de la EDT y de la dedicación de cada rol, que se verifica para que nadie pase del 100 %. Son 23 actividades con PERT y CPM y dos actividades continuas. La NOTE de la tarea incluye *"resources employed"* y *"schedule reserves for risk management"*. La red dura 119,2 días hábiles y el contrato da 123, así que la reserva de cronograma es de 3,8 días y la probabilidad de cumplir es del 81 % (06b). |
| 2) *"Define achievement criteria for the life cycle stage decision gates, delivery dates and major dependencies on external inputs or outputs."* [Definir los criterios de logro de las compuertas de decisión de cada etapa, las fechas de entrega y las dependencias principales de entradas o salidas externas] | **Se aplica** | En 06b, cada Milestone (H1 a H6) tiene su propio criterio. H1, por ejemplo, incluye la decisión de continuar o no tras la prueba de concepto de telemetría. Cada dependencia externa tiene la fecha más tardía que admite la red, sacada del LS de la actividad que la necesita. La más delicada es la firma de los acuerdos con las entidades financieras: debe estar lista antes del 02-06-2027, porque ACT-18 está en la ruta crítica. |
| 3) *"Define the costs and plan a budget."* [Definir los costos y planificar un presupuesto] | **Se aplica** | En [06b](06b-Presupuesto-Curva-S). La NOTE nombra *"infrastructure costs, procurement items, acquired service and enabling system estimates"*: en este proyecto no entran, porque los asume RenewPower, y así se declara para que el presupuesto no se lea incompleto. |
| 4) *"Define roles, responsibilities, accountabilities, and authorities."* [Definir roles, responsabilidades, rendición de cuentas y autoridades] | **Se aplica parcialmente** | Se definen los 8 roles de la consultora y la dedicación de cada uno en cada actividad (hoja PERT-CPM). Las autoridades legales (quién firma actas y quién aprueba cambios) van en el contrato del Paso 8. |
| 5) *"Define the infrastructure and services required."* [Definir la infraestructura y los servicios requeridos] | **Se aplica parcialmente** | Se planifica lo que monta la consultora: los tres entornos con despliegue continuo (ACT-03) y sus herramientas (GitHub). La capacidad de la nube se especifica para que RenewPower la contrate, pero no se costea aquí. |
| 6) *"Plan the acquisition of materials and enabling systems and services supplied from outside the project."* [Planificar la adquisición de materiales, sistemas habilitantes y servicios externos] | **No se aplica** | La consultora no adquiere nada para RenewPower: la nube, la pasarela, los servicios de irradiancia y notificaciones y el auditor los contrata el cliente. Es coherente con la exclusión del proceso 6.1.1 Adquisición en 03a §2.2. |
| 7) *"Generate and communicate a plan for project and technical management and execution, including reviews."* [Generar y comunicar un plan de gestión y ejecución, incluidas las revisiones] | **Se aplica parcialmente** | Aquí se generan el cronograma, el presupuesto y las revisiones al cierre de cada incremento. El plan consolidado es el PMP del Paso 8, que la NOTE 1 de la tarea remite a la ISO/IEC/IEEE 16326. |

#### Actividad c) *Activate the project*

| Tarea de 6.3.1.3 c) (pág. 48) | Decisión | Justificación |
|---|---|---|
| 1) *"Obtain approval to start the project."* [Obtener la aprobación para iniciar el proyecto] | **No se aplica** | La aprobación es la adjudicación de la licitación. Depende de RenewPower, no de la consultora. El cronograma supone que el proyecto arranca el lunes 18 de enero de 2027. |
| 2) *"Submit requests and obtain commitments for necessary resources to perform the project."* [Solicitar y obtener el compromiso de los recursos necesarios] | **Se aplica parcialmente** | La consultora compromete a los 8 integrantes con su dedicación. Lo que debe aportar RenewPower se pide como obligación del cliente en el contrato, con la fecha más tardía que admite la red (06b): cuentas de nube, credenciales de las APIs, usuarios para SUS, ventanas de aceptación de 3 días y acuerdos financieros. |
| 3) *"Implement project plans."* [Implementar los planes del proyecto] | **No se aplica** | Es la ejecución del proyecto, posterior a la entrega de la oferta. |

**Procesos excluidos de forma explícita.** El **6.3.2 *Project Assessment and Control*** lo caracteriza Jacobo en el Paso 7, y el **6.3.4 *Risk Management***, Juan José en el Paso 5. De ellos se toma solo lo que entra a este paso: el costo esperado de los riesgos, para la reserva de contingencia, y la ruta crítica, como salida hacia el control.

### 2. CMMI-DEV v1.3 — Área de proceso Planificación del Proyecto (PP)

Propósito: «El propósito de la Planificación del Proyecto (PP) es establecer y mantener planes que definan las actividades del proyecto.» (pág. 362)

| Meta / práctica (págs. 364-382) | Decisión | Aplicación en RenewPower |
|---|---|---|
| **SG 1 Establecer las estimaciones.** «Se establecen y mantienen las estimaciones de los parámetros de planificación del proyecto.» | **Se aplica** | — |
| SP 1.1 Estimar el alcance del proyecto. «Establecer una estructura de descomposición del trabajo (WBS) de alto nivel para estimar el alcance del proyecto.» | **Se aplica parcialmente** | La EDT de 04b, con sus 8 elementos y 34 paquetes, se toma como entrada. No se rehace; solo se le asigna esfuerzo a cada paquete. |
| SP 1.2 Establecer las estimaciones de los atributos de los productos de trabajo y de las tareas. «Establecer y mantener las estimaciones de los atributos de los productos de trabajo y de las tareas.» | **Se aplica** | El atributo de tamaño es el FPA: 368 PF sin ajustar y 412 PF ajustados, repartidos por paquete de la EDT. |
| SP 1.3 Definir las fases del ciclo de vida del proyecto. «Definir las fases del ciclo de vida del proyecto sobre las que encuadrar el esfuerzo a planificar.» | **Se aplica parcialmente** | Las fases vienen del modelo incremental de 04c: inicio, cuatro incrementos y entrega final, que son los hitos H1 a H6. Aquí solo se les ponen fechas. |
| SP 1.4 Estimar el esfuerzo y el coste. «Estimar el esfuerzo y el coste del proyecto para los productos de trabajo y para las tareas, basándose en el análisis razonado de la estimación.» | **Se aplica** | El análisis razonado es la productividad de la diap. 53, justificada con los factores que lista la misma diapositiva (sección de estimación, abajo) y contrastada con Planning Poker. |
| **SG 2 Desarrollar un plan de proyecto.** «Se establece y mantiene un plan de proyecto como base para gestionar el proyecto.» | **Se aplica parcialmente** | Se aplican las prácticas de calendario, presupuesto y recursos. El plan integrado es el Paso 8. |
| SP 2.1 Establecer el presupuesto y el calendario. «Establecer y mantener el presupuesto y el calendario del proyecto.» | **Se aplica** | Actividades `[ACT-XX]` con PERT y CPM, Milestones, Roadmap y la curva S de 06b. |
| SP 2.2 Identificar los riesgos del proyecto. «Identificar y analizar los riesgos del proyecto.» | **Se aplica parcialmente** | La identificación y el análisis son de RSKM en el Paso 5. Este paso usa su resultado de dos formas: el costo de los riesgos entra en la reserva de contingencia, y el riesgo de integración RSG-01 amplía la estimación pesimista de las actividades expuestas. |
| SP 2.3 Planificar la gestión de los datos. «Planificar la gestión de los datos del proyecto.» | **No se aplica** | La cubren la gestión de la configuración y de la información (6.3.5 y 6.3.6 en 03a) dentro del PMP. |
| SP 2.4 Planificar los recursos del proyecto. «Planificar los recursos para realizar el proyecto.» | **Se aplica** | Ocho roles con su dedicación por actividad, verificada para que ninguno pase del 100 %, y sus herramientas. |
| SP 2.5 Planificar el conocimiento y las habilidades necesarias. «Planificar las necesidades de conocimiento y de habilidades para realizar el proyecto.» | **No se aplica** | Los perfiles ya tienen la experiencia definida (3 a 8 años). La brecha que sí existe, integrar inversores (RSG-01), se cubre con la prueba de concepto ACT-02 y no con un plan de formación. |
| SP 2.6 Planificar la involucración de las partes interesadas. «Planificar la involucración de las partes interesadas identificadas.» | **Se aplica parcialmente** | El cronograma programa la participación de RenewPower: ventanas de aceptación de 3 días hábiles, usuarios para SUS, el auditor y la fecha límite de los acuerdos financieros. El plan completo de interesados va en el PMP. |
| SP 2.7 Establecer el plan de proyecto. «Establecer y mantener el plan global del proyecto.» | **No se aplica** | Le corresponde al PMP del Paso 8, que integra este paso sin reescribirlo. |
| **SG 3 Obtener el compromiso con el plan.** «Se establecen y mantienen los compromisos con el plan de proyecto.» | **Se aplica** | — |
| SP 3.1 Revisar los planes que afectan al proyecto. «Revisar todos los planes que afectan al proyecto para comprender los compromisos del proyecto.» | **Se aplica** | Se contrastó la estimación con 04b, 04c y 03a. Salieron dos ajustes: el tamaño del equipo y las semanas de 04c, que ahora fija este paso. |
| SP 3.2 Conciliar los niveles de trabajo y de recursos. «Ajustar el plan de proyecto para conciliar los recursos disponibles y los estimados.» | **Se aplica** | El trabajo pide 6.364 h y cinco personas dan 5.200 h en 26 semanas. Además, con cinco la v1 sale el día hábil 51 y el límite es el 44 (04b §2). Se ajustaron los **recursos** y no el alcance, y el equipo pasa a 8 (ver abajo). |
| SP 3.3 Obtener el compromiso con el plan. «Obtener el compromiso de las partes interesadas relevantes responsables de realizar y de dar soporte a la ejecución del plan.» | **Se aplica parcialmente** | El compromiso interno es la estimación de Planning Poker con los cinco y la revisión cruzada. El de RenewPower se obtiene en el contrato (Paso 8), con obligaciones del cliente con fecha. |

#### Meta genérica GG 2 Institucionalizar un proceso gestionado

«El proceso está institucionalizado como un proceso gestionado.» (pág. 136)

| Práctica genérica | Decisión | Cómo se cumple en el proceso de estimación y planificación |
|---|---|---|
| GP 2.1 Establecer una política de la organización. «Establecer y mantener una política de la organización para planificar y realizar el proceso.» (pág. 136) | **No se aplica** | La consultora es hipotética y no tiene políticas propias; las reglas las fijan la rúbrica y este *tailoring*. |
| GP 2.2 Planificar el proceso. «Establecer y mantener el plan para realizar el proceso.» (pág. 140) | **Se aplica** | El orden es: FPA, Planning Poker, PERT y CPM, presupuesto y curva S. Tiene fecha límite (31-10) y dependencias declaradas con los Pasos 5 y 7. |
| GP 2.3 Proporcionar recursos. «Proporcionar recursos adecuados para realizar el proceso, desarrollar los productos de trabajo y proporcionar los servicios del proceso.» (pág. 145) | **Se aplica** | Hoja de cálculo generada por un script, el material del curso (Sesión 06 y la guía de Planning Poker) y la guía salarial como fuente de tarifas. |
| GP 2.4 Asignar responsabilidad. «Asignar la responsabilidad y la autoridad para realizar el proceso, desarrollar los productos de trabajo y proporcionar los servicios del proceso.» (pág. 152) | **Se aplica** | Nicolás es responsable del proceso y los cinco son responsables de los votos del Planning Poker. Dentro del proyecto, el gerente mantiene el cronograma y el presupuesto. |
| GP 2.5 Formar al personal. «Formar a las personas para realizar o dar soporte al proceso según sea necesario.» (pág. 153) | **Se aplica parcialmente** | Antes de la sesión de Planning Poker el equipo repasa la escala y los errores frecuentes del material del curso, en especial no convertir puntos en horas y no promediar las cartas. |
| GP 2.6 Controlar los productos de trabajo. «Poner los productos de trabajo seleccionados del proceso bajo los niveles de control apropiados.» (pág. 158) | **Se aplica** | La hoja y el script que la genera quedan versionados en el repositorio. Los issues `[ACT-XX]` guardan su propio historial de cambios. El cronograma aprobado es la línea base contra la que el Paso 7 (6.3.2) mide el avance. |
| GP 2.7 Identificar e involucrar a las partes interesadas relevantes. «Identificar e involucrar a las partes interesadas relevantes del proceso, según lo planificado.» (pág. 163) | **Se aplica** | Los cinco estiman en Planning Poker. Juan José aporta los riesgos y su costo, y Jacobo recibe la ruta crítica para el Paso 7 y los hitos de pago para el contrato. |
| GP 2.8 Monitorizar y controlar el proceso. «Monitorizar y controlar el proceso frente al plan para realizar el proceso y tomar las acciones correctivas apropiadas.» (pág. 171) | **No se aplica** | El seguimiento contra el plan es el proceso 6.3.2 y PMC, que caracteriza Jacobo en el Paso 7. Se excluye para no duplicarlo. |
| GP 2.9 Evaluar objetivamente la adherencia. «Evaluar objetivamente la adherencia del proceso y de los productos de trabajo seleccionados frente a la descripción del proceso, estándares y procedimientos, y tratar las no conformidades.» (pág. 178) | **Se aplica** | Jacobo hace la revisión cruzada: contrasta las citas con la norma y las cifras de la hoja con las tablas y los issues. Sus hallazgos se registran en un issue. |
| GP 2.10 Revisar el estado con el nivel directivo. «Revisar con el nivel directivo las actividades, el estado y los resultados del proceso y resolver las cuestiones.» (pág. 185) | **Se aplica** | La estimación y la decisión de pasar a 8 personas se presentan al comité de la licitación (en el curso, el docente y el monitor) en la sustentación. |

### 3. Narrativa de implementación

En RenewPower, la planificación arranca donde la dejó el Paso 4. Los objetivos, el alcance, el modelo de ciclo de vida y la EDT (**6.3.1.3 a) 1) a 4)**) vienen de 04b y 04c, y los procesos (**a) 5)**), de 03a. La EDT es la entrada de **PP SP 1.1**, y los incrementos, la de **SP 1.3**.

Lo primero es medir el producto (**SP 1.2**). Los 41 RF se descomponen en 63 procesos elementales y 17 archivos lógicos, y suman 412 PF. Un ejemplo: RF-17, enviar una solicitud de preaprobación, da tres transacciones (registrar la solicitud, enviarla a la entidad y recibir su respuesta). Registrarla es de complejidad alta porque toca tres archivos. Con 12 h/PF, el desarrollo pide 4.944 h, y con gestión, operación y cierre el proyecto llega a 6.364 h (**SP 1.4**).

Al revisar los planes que afectan al proyecto (**SP 3.1**) apareció un conflicto. Con cinco personas el trabajo no cabe en 26 semanas, y la v1 se aceptaría el día hábil 51 cuando el límite es el 44. El equipo concilió trabajo y recursos (**SP 3.2**) y mantuvo la restricción en el plan (**a) 1)**): pasa a 8 personas sin recortar el alcance, porque recortar dejaría por fuera el financiamiento que pide el enunciado.

Con el esfuerzo y la dedicación de cada rol se arma el cronograma (**6.3.1.3 b) 1)** y **SP 2.1**). La actividad ACT-18, Financiamiento y asesoría, tiene 731 h y siete técnicos asignados, con DevOps al 75 %. Su duración más probable es de 13,5 días y la optimista, con 10 h/PF, de 11,3. La pesimista, con 15 h/PF y un 25 % adicional porque integra la API de las entidades financieras, es de 21,1 días. Eso da un tiempo esperado de 14,4 días.

CPM muestra que la ruta crítica pasa por estas actividades:
- la prueba de concepto de telemetría;
- el catálogo y el soporte;
- la v1;
- los pagos y la primera auditoría;
- las alertas y la v3;
- el financiamiento y la v4;
- la segunda auditoría y la transferencia.

Suma 119,2 días hábiles (semana 26) con σ = 4,4 días, y la reserva hasta el plazo del contrato es de 3,8 días. Cada hito tiene su criterio y cada dependencia externa su fecha límite (**b) 2)**). Los acuerdos financieros, por ejemplo, deben estar firmados antes del 02-06-2027. Esa fecha también es una forma de involucrar al cliente (**SP 2.6**). La ampliación de la estimación pesimista por RSG-01 es la forma en que el riesgo del Paso 5 entra al plan (**SP 2.2**).

Para el presupuesto (**b) 3)**), cada actividad se valora con la tarifa de sus roles (**b) 4)** y **SP 2.4**). Un desarrollador back end de 3 a 5 años gana en promedio COP 12.000.000 al mes (Michael Page, 2025). Con el 51,85 % de prestaciones, cuesta COP 113.889 por hora. La infraestructura que monta la consultora (**b) 5)**) es ACT-03. Lo que se compra afuera no se planifica (**b) 6)**), porque lo contrata RenewPower. Todo se consolida en el PMP del Paso 8 (**b) 7)**). Allí se piden los recursos y compromisos del cliente (**c) 2)**) y se obtiene el compromiso con el plan (**SP 3.3**).

El proceso se institucionaliza con las prácticas genéricas:
- **GP 2.2** fija el orden y la fecha del trabajo.
- **GP 2.3** da la hoja y las fuentes.
- **GP 2.4** asigna los responsables.
- **GP 2.5**: el equipo repasa la técnica antes de la sesión.
- **GP 2.6** pone la hoja y el script bajo control de versiones, y el cronograma aprobado queda como línea base.
- **GP 2.7** involucra a Juan José, con los riesgos, y a Jacobo, con la ruta crítica y los pagos.
- **GP 2.9**: Jacobo verifica las citas y las cifras.
- **GP 2.10**: el resultado se presenta al comité en la sustentación.

---

## Estimación de esfuerzos (FPA + Planning Poker)

El detalle completo está en la hoja de cálculo adjunta.
- **Fórmulas:** la complejidad, los PF, el VAF, el esfuerzo, TE, σ, la holgura, las tarifas, el costo de cada actividad (horas × tarifas de la hoja "Tarifas") y los totales.
- **Valores que calcula el script generador:** O, M, P, ES, EF, LS, LF y la curva S.

[Estimacion-Paso6-RenewPower.xlsx](https://raw.githubusercontent.com/wiki/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-03/Estimacion-Paso6-RenewPower.xlsx)

### FPA (IFPUG)

| Tipo de función | Cantidad | PF |
|---|---|---|
| ILF (archivos lógicos internos) | 14 | 101 |
| EIF (archivos de interfaz externa) | 3 | 15 |
| EI (entradas externas) | 37 | 138 |
| EO (salidas externas) | 10 | 55 |
| EQ (consultas externas) | 16 | 59 |
| **UFP (sin ajustar)** | **80** | **368** |

**Decisiones de conteo:**
- **Archivos.** Los ILF salen del modelo lógico de datos y no de las colecciones NoSQL.
- **Regla de los EIF.** Un sistema externo cuenta como EIF solo si una transacción consulta sus datos en él sin guardarlos. Es el caso de la pasarela de pagos (el comprobante se consulta allá y el dato de pago no se guarda, RNF-11), del servicio de notificaciones y del de irradiancia. Lo que la plataforma recibe y guarda es un ILF mantenido por una EI, y su origen no se cuenta otra vez como EIF. Así pasa con las lecturas de los fabricantes (ILF-09) y con la respuesta de la entidad financiera (ILF-14). Por eso **la telemetría se cuenta una sola vez**.
- **Notificaciones.** El envío es parte de la transacción que lo dispara. Solo es una EO propia cuando la notificación es el requisito mismo: RF-22, la nueva orden al instalador, y RF-03, la alerta.
- **FTR.** Cada transacción cuenta los archivos que exigen sus criterios de aceptación. Por ejemplo, la lista de órdenes de mantenimiento del instalador (RF-05) lee la instalación, la alerta, las lecturas y la orden: 4 FTR, complejidad alta.

**Ajuste y productividad:**
- **VAF.** TDI = 47, así que VAF = 0,65 + 0,01 × 47 = **1,12**. Las calificaciones más altas son:
  - con 5: comunicación de datos y entrada en línea;
  - con 4: rendimiento (RNF-01), eficiencia del usuario (RNF-04 y RNF-07), actualización en línea, facilidad de operación (RNF-03 y RNF-08) y facilidad de cambio (RNF-09).
- **PF ajustados = 368 × 1,12 = 412 PF.**
- **Productividad: 12 h/PF.** Se toma la fila *"Plataformas cloud-native maduras 8 – 15"* de la diap. 53, porque el sistema es web, en la nube, con React, Node.js y NoSQL, y tiene despliegue continuo desde la fase de inicio. Dentro del rango se ubica por encima del punto medio, por tres de los factores que lista la misma diapositiva:
  - las **integraciones externas** (cinco, según 02e);
  - la **calidad requerida** (99,5 %, WCAG 2.1 AA, dos auditorías y SUS > 70);
  - la **experiencia del equipo**, que no ha integrado inversores (RSG-01).

  La **automatización DevOps** empuja en sentido contrario, y por eso no se llega a 15. El valor se fijó antes de calcular la duración, no despejándolo de ella.
- **Esfuerzo FPA: 412 × 12 = 4.944 h**, es decir, 30,9 meses-persona de 160 h (diap. 65). El rango va de 4.120 h con 10 h/PF (el piso de "Sistema empresarial mediano 10 – 15") a 6.180 h con 15 h/PF.

**Qué cubre el FPA y qué se estima aparte:**
- **Qué cubre el FPA:** según la diap. 66, va de análisis a despliegue: análisis 20 %, diseño 20 %, desarrollo 35 %, testing 20 % y despliegue 5 %.
- **Reparto en el plan:**
  - El 10 % se adelanta a la fase de inicio, con el análisis y la arquitectura globales de 04c.
  - El 5 % de despliegue va a la validación y liberación de cada incremento.
  - El resto es la construcción de cada paquete.
  - La prueba de carga (ACT-16) sale del testing del incremento 3.
  - Las correcciones en producción (EDT 8.3) las hacen los desarrolladores dentro de la iteración en curso, con cargo al testing de su incremento.
- **Fuera del FPA**, porque no son desarrollo del producto, se estiman aparte:
  - la gestión (EDT 1, con el gerente a tiempo completo): 954 h;
  - la operación desde la v1 (EDT 8, con DevOps al 25 %): 157 h;
  - la atención de las dos auditorías, la aceptación final del cliente, los manuales y la transferencia: 308 h.

  En total, el proyecto suma **6.364 h**.

| Incremento | UFP | Esfuerzo FPA (h) | Construcción en la red (h) |
|---|---|---|---|
| 1 — Explorar y registrarse | 115 | 1.545 | 1.314 |
| 2 — Comprar e instalar | 102 | 1.370 | 1.165 |
| 3 — Seguir y alertar | 87 | 1.169 | 994 (incluye la prueba de carga) |
| 4 — Financiar y asesorar | 64 | 860 | 731 |

La columna de construcción es el 85 % del esfuerzo FPA, porque el 10 % va a la fase de inicio y el 5 % a la validación de cada incremento.

**Conciliación de trabajo y recursos (PP SP 3.2):**
- **Con cinco personas no cabe.** Cinco personas dan 5 × 26 semanas × 40 h = 5.200 h, y el proyecto pide 6.364 h.
- **La v1 llegaría tarde.** Aun sin cuellos de botella, con cinco técnicos la v1 se aceptaría el día hábil 51,2. El límite de 04b es el día 44 (18-03-2027).
- **Por qué ocho:**
  - Con seis técnicos, la v1 llegaría el día 43,7, sin margen y sin contar las dependencias.
  - Con siete técnicos, el cálculo ideal da 38,3, y la red real, con sus dependencias, da 40,6 (15-03-2027).

  Por eso el equipo es de **8 personas: un gerente de proyecto y 7 técnicos** (líder técnico, dos back end, dos front end, DevOps y QA).
- **Qué cambia en otros pasos.** La decisión modificó la restricción de gestión de 04b (antes "equipo fijo de cinco integrantes"), la mención del equipo en 04c y los recursos de 03a; las tres páginas ya dicen ocho personas. El proceso 6.2.4, Gestión de recursos humanos, sigue excluido: el personal es de planta de la consultora y se asigna al proyecto, no se recluta para él.

### Planning Poker

> **Sesión hecha el 12-12-2026, híbrida, con los cinco integrantes.** Estaba planeada antes del 31-10 y se hizo después; se declara el desfase. El procedimiento de abajo quedó fijado en esta página desde el 26-10, antes de votar, para que el resultado no pareciera ajustado al FPA, y se aplicó tal como estaba.

- **Procedimiento:** el del material del curso. Se usa la escala Fibonacci modificada (1, 2, 3, 5, 8, 13, 20, 40, 100), las cartas se revelan a la vez, no se promedian y se juegan como máximo tres rondas. Regla de cierre: si en la tercera ronda no hay unanimidad, gana la carta más votada y, si hay empate, la mayor; si una historia pasa de seis minutos, la regla se aplica a la última ronda.
- **Quién vota:** los cinco integrantes del grupo, en representación de los siete técnicos de la consultora (SP 3.2): Juan José (líder técnico), Nicolás (back end y facilitador), Estefa (front end), Angélica (QA) y Jacobo (DevOps). El Product Owner es RenewPower. Sus dudas se resuelven con los criterios de aceptación del registro de requisitos, y no vota; lo que los criterios no resolvieron quedó anotado como supuesto en la hoja.
- **Historias de referencia:** RF-08, iniciar sesión (2 puntos), y RF-18, crear una orden de compra (5 puntos). El material pide historias ya terminadas y no las hay, así que se adoptan las mejor entendidas y se declara esa adaptación.
- **Velocidad:** no hay historial. Se pronostica planificando una iteración de dos semanas (04c): el equipo elige las historias que cree que cabrían con los 7 técnicos, y la suma de sus puntos es la velocidad pronosticada. No se usa una tasa fija de horas por punto, porque el material del curso lo desaconseja (tabla 13).
- **Comparación con el FPA:**
  - El Planning Poker da sus semanas de construcción como el total de puntos dividido entre la velocidad, por dos semanas.
  - Esas semanas se comparan con las de construcción de la red, que son los incrementos 1 a 4 sin validaciones.
  - Si difieren más de un 20 %, se revisan las tres historias más dispersas. Ninguna técnica se ajusta para que coincida con la otra.
- **Resultado:** 232 puntos en 41 historias (39 votadas y las 2 de referencia). 4 cerraron en la primera ronda, 28 en la segunda y 7 en la tercera. Cuatro se cerraron por la regla y no por unanimidad: RF-10, RF-12 y RF-22 por mayoría de 4 a 1 en la tercera ronda, y RF-26 en la segunda ronda, por la carta más votada (20, con 3 de 5 votos), al pasar de seis minutos. En la iteración 1 cupieron RF-07, RF-08, RF-40, RF-09 y RF-10, así que la velocidad pronosticada es de 28 puntos: 232 / 28 = 8,29 iteraciones de dos semanas, unas 16,6 semanas de construcción.
- **Comparación con el FPA:** la red da 16,3 semanas de construcción (81,5 días hábiles de los incrementos 1 a 4, sin validaciones ni auditorías). La diferencia es de +1,8 %, dentro del umbral del 20 %, así que no se revisan historias. Esta comparación es la conciliación de PP SP 3.2.
- **Evidencia:** la fecha, los participantes, los votos por ronda y por persona, la dispersión, la regla de cierre de cada historia y los supuestos, en la hoja "Planning Poker".

### Resumen de resultados

| Técnica | Resultado | Observaciones |
|---|---|---|
| FPA | 412 PF → 4.944 h (30,9 meses-persona), con un rango de 4.120 a 6.180 h | IFPUG con VAF 1,12 y 12 h/PF (diap. 53). Con gestión, operación y cierre, 6.364 h. El tamaño obliga a un equipo de 8: gerente y 7 técnicos (SP 3.2) |
| Planning Poker | 232 puntos; velocidad de 28 puntos por iteración → 8,29 iteraciones, 16,6 semanas de construcción | Frente a 16,3 semanas de la red PERT: +1,8 %, dentro del ±20 %. Sin convertir PF en puntos |

---

> El cronograma (hitos, actividades, PERT, ruta crítica) se gestiona en
> el Project del equipo, vista "Roadmap". El presupuesto y la curva S
> se documentan en [06b-Presupuesto-Curva-S](06b-Presupuesto-Curva-S).
