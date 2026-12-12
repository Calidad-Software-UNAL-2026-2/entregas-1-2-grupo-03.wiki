# Paso 6.4 — Presupuesto y Curva S

> El presupuesto cubre solo el costo de la consultora: su personal y sus herramientas. No incluye la nube, la pasarela de pagos, los servicios de irradiancia y notificaciones ni el auditor de seguridad, porque los contrata RenewPower ([04b](04b-Declaracion-Alcance) §2 y [03a](03a-Mapa-Procesos-Caracterizacion) §2.2). La propuesta es anterior a la adjudicación y tampoco se costea. El cálculo completo está en la hoja de [06a](06a-Intro-Estimacion).

## Tarifas

La tarifa de cada rol es su salario básico mensual promedio de la *Guía Salarial Tecnología Colombia 2025* de Michael Page (págs. 11 a 13), más el factor prestacional, dividido entre 160 h al mes (diap. 65 de la Sesión 06).

| Rol | Referencia (Michael Page 2025) | Salario (COP/mes) | Tarifa (COP/h) |
|---|---|---|---|
| Gerente de proyecto | Digital Project Manager, 5 a 8 años | 16.500.000 | 156.597 |
| Líder técnico y arquitecto | Back End NodeJS, 5 a 8 años | 16.000.000 | 151.852 |
| Desarrollador back end (2) | Back End NodeJS, 3 a 5 años | 12.000.000 | 113.889 |
| Desarrollador front end (2) | Front End React, 3 a 5 años | 12.500.000 | 118.634 |
| Ingeniero DevOps | DevOps, 3 a 5 años | 15.000.000 | 142.361 |
| Analista de calidad (QA) | QA Automation, 3 a 5 años | 12.000.000 | 113.889 |

**Factor prestacional: 51,85 %.** Se compone de prima (8,33 %), cesantías (8,33 %), intereses sobre cesantías (1 %), vacaciones (4,17 %), pensión (12 %), salud (8,5 %), ARL de riesgo I (0,522 %), caja de compensación (4 %), ICBF (3 %) y SENA (2 %). La base legal de cada uno está en la hoja "Tarifas". No se aplica la exoneración del artículo 114-1 del Estatuto Tributario, así que es una estimación conservadora.

**Supuestos:**
- Las tarifas están en pesos de 2025, sin indexar a 2027. El contrato (Paso 8) es de precio fijo sin ajuste por IPC, así que ese riesgo lo asume la consultora con la reserva de gestión.
- Cada persona es de planta de la consultora y se carga al proyecto solo por las horas asignadas en la red. Cuando no tiene actividad asignada, la consultora la reasigna a otros proyectos.

## Costo por elemento de la EDT

| EDT | Elemento | Horas | Costo (COP) |
|---|---|---|---|
| 1 | Gestión del proyecto | 954 | 149.330.899 |
| 2 | Fase de inicio | 494 | 63.070.736 |
| 3 | Incremento 1 — Explorar y registrarse | 1.391 | 173.297.942 |
| 4 | Incremento 2 — Comprar e instalar | 1.264 | 157.630.065 |
| 5 | Incremento 3 — Seguir y alertar | 1.052 | 130.248.330 |
| 6 | Incremento 4 — Financiar y asesorar | 774 | 95.900.898 |
| 7 | Validación y entrega final | 278 | 34.185.644 |
| 8 | Operación técnica y mantenimiento | 157 | 22.379.149 |
| — | Licencias GitHub Team (8 usuarios × 6 meses × USD 4; TRM supuesta de 4.000) | — | 768.000 |
| | **(1) Estimaciones de costo de las actividades** | **6.364** | **826.811.663** |

## Reservas

| Concepto | Valor | Justificación |
|---|---|---|
| Reserva de contingencia | **COP 130.600.000** | Es la suma de los VME de los 12 riesgos **identificados** en el [Paso 5](05a-Intro-Gestion-Riesgos) (tabla de VME de 05a e issues `[RSG-01]` a `[RSG-12]`): cada riesgo aporta su probabilidad por su pérdida estimada. El detalle está en la hoja "Presupuesto". Las acciones de mitigación tienen un costo seguro, así que no van aquí: se agregan como actividades de la línea base. Forma parte de la línea base y la usa el gerente cuando un riesgo identificado se materializa. |
| **(2) Línea base de costos** | **COP 957.411.663** (826.811.663 + 130.600.000) | Estimaciones de las actividades más la reserva de contingencia. Contra esta línea base se mide el avance en el Paso 7 (6.3.2). |
| Reserva de gestión | **10 % de la línea base**: COP 95.741.166 | Cubre lo **no identificado**: trabajo que ningún riesgo del registro anticipa, como cambios regulatorios o errores de estimación que nadie ve hoy. **Va fuera de la línea base.** La administra la dirección de la consultora, no el gerente. Si el contrato (Paso 8) es de precio fijo, queda dentro del precio y RenewPower no la autoriza. Los cambios de alcance no se pagan con ella, sino por el control de cambios. La desviación de la productividad hacia 15 h/PF es una incertidumbre ya identificada, pero el registro del Paso 5 no la incluye como riesgo, así que hoy la cubre esta reserva. |
| **(3) Presupuesto total** | **COP 1.053.152.829** | Línea base más reserva de gestión. Es el costo total que asume la consultora. La reserva de gestión también cubre la garantía correctiva de 3 meses del contrato (Art. 11), que no tiene horas en la EDT porque solo se activa si aparece un defecto. |
| Utilidad de la consultora | **10 % del presupuesto total**: COP 105.315.283 | Es el honorario de la consultora, separado del costo, como lo pide la clase de acuerdos (diap. 33). No es una reserva: es el margen de la oferta. |
| **(4) Precio de la oferta** | **COP 1.158.468.112**, sin impuestos | Presupuesto total más utilidad. Es el valor del contrato ([08b](08b-Contrato), Art. 7). |

**Si se consume la reserva de cronograma** (3,8 días hábiles), el gerente y la operación siguen corriendo, y eso cuesta unos COP 1,5 millones por día hábil. Si el retraso viene de un riesgo identificado, se paga con la contingencia; si no, con la reserva de gestión. La EDT 8 dura hasta la entrega final: si la entrega llega antes de la semana 26, ahí cierra la operación de la consultora y RenewPower recibe la plataforma.

## Curva S

Es el costo acumulado planeado por semana calendario. Cada actividad reparte su costo por igual entre sus días hábiles, desde su inicio más temprano (ES) hasta su fin más temprano (EF). Muestra tres curvas, nombradas como lo hace el PMI: (1) las estimaciones de costo de las actividades, (2) la línea base de costos, que incluye la reserva de contingencia, y (3) el presupuesto total, que suma la reserva de gestión.

![Curva S del proyecto RenewPower](https://raw.githubusercontent.com/wiki/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-03/img/06-curva-s.png)

| Semana | 1 | 3 | 5 | 7 | 9 (v1) | 11 | 13 | 15 (v2) | 17 | 20 (v3) | 22 | 24 (v4) | 26 (entrega) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Acumulado (millones COP) | 31,6 | 95,1 | 176,6 | 258,2 | 323,8 | 380,8 | 461,1 | 510,3 | 580,9 | 674,6 | 745,2 | 806,2 | 826,8 |

La pendiente es casi constante mientras el equipo técnico construye. Se aplana un poco en cada semana de validación, porque solo trabajan QA, DevOps y dos desarrolladores mientras RenewPower acepta, y otra vez al final, con la aceptación, la segunda auditoría y la transferencia. Al cerrar la semana 9, con la v1 aceptada, se ha ejecutado el 39 % del costo de las actividades. La línea base reparte la contingencia en proporción al avance (termina en COP 957,4 millones) y el presupuesto total se dibuja como techo, en COP 1.053,2 millones.

---

## Resumen y conclusión del trabajo práctico en GitHub Projects

**Supuestos del cronograma:**
- El proyecto arranca el lunes 18 de enero de 2027.
- Se cuentan días hábiles de lunes a viernes, sin los festivos de Colombia de 2027 (22, 25 y 26 de marzo; 10 y 31 de mayo; 7 de junio; 5 de julio).
- Un día tiene 8 horas.
- El plazo del contrato son 26 semanas, hasta el 16-07-2027, que equivalen a 123 días hábiles.
- **Criterio de O, M y P:**
  - M es el esfuerzo dividido entre la dedicación asignada y 8 h.
  - En los paquetes medidos con FPA, O sale de 10 h/PF y P de 15 h/PF (diap. 53).
  - En ACT-02, ACT-14, ACT-15 y ACT-18, P se multiplica por 1,25, por el retrabajo si una API no responde como está documentada (RSG-01 y la API financiera).
  - En las validaciones, la ventana de aceptación de RenewPower es de 3 días hábiles, con O = 0,6 M y P = 2 M.
  - Las auditorías y las actas siguen los plazos del tercero.

**Milestones y criterios de logro (6.3.1.3 b) 2)):**

| Milestone | Fecha (semana) | Criterio de logro |
|---|---|---|
| H1 — Fase de inicio completa | 04-02-2027 (S3) | La línea base de requisitos está aprobada por RenewPower y la arquitectura, aprobada, y los tres entornos despliegan solos. **Prueba de concepto:** si se reciben lecturas reales de los dos fabricantes cada 15 minutos o menos durante 3 días, se continúa con las APIs. Si una API falla, ese fabricante entra por carga de archivo, que es la contingencia de RSG-01. |
| H2 — v1 aceptada y liberada | 15-03-2027 (S9) | Acta de aceptación firmada dentro de la ventana de 3 días, SUS > 70 con al menos 10 usuarios (RNF-07), ningún defecto crítico abierto y la versión en producción. Debe ocurrir antes del 18-03-2027 (04b §2). |
| H3 — v2 aceptada y liberada | 28-04-2027 (S15) | Los mismos de H2, y el informe de la primera auditoría sin hallazgos críticos abiertos. |
| H4 — v3 aceptada y liberada | 02-06-2027 (S20) | Los mismos de H2, y la prueba de carga de RNF-05 superada con el simulador. |
| H5 — v4 aceptada y liberada | 29-06-2027 (S24) | Los mismos de H2. |
| H6 — Entrega final y transferencia | 13-07-2027 (S26) | Acta de aceptación final con SUS, informe de la segunda auditoría, manuales entregados y acta de entrega firmada. |

**Dependencias externas.** La fecha límite de cada una es el inicio más tardío (LS) de la actividad que la necesita. Se pactan como obligaciones de RenewPower en el contrato.

| Lo que aporta RenewPower | Actividad que lo necesita | A más tardar |
|---|---|---|
| Cuentas de nube y credenciales de las APIs de los dos fabricantes | ACT-02 y ACT-03 (ruta crítica) | 18-01-2027 (en la firma) |
| Usuarios para SUS y la ventana de aceptación de 3 días | ACT-08, ACT-13, ACT-17 y ACT-19 | Al inicio de cada validación (la primera, el 10-03-2027) |
| Auditor contratado para la primera auditoría | ACT-12 (ruta crítica) | 20-04-2027 |
| Acuerdos firmados con las entidades financieras y acceso a su API | ACT-18 (ruta crítica) | 02-06-2027 |
| Auditor para la segunda auditoría | ACT-21 (ruta crítica) | 29-06-2027 |

**Actividades:**
- Son 23 issues, `[ACT-01]` a `[ACT-23]`, uno por paquete de trabajo de los elementos 2 a 7.
- El cuerpo de cada uno trae PERT (O, M, P, TE y σ), CPM (ES, EF, LS, LF y holgura), predecesoras y semanas. En el panel lateral van su Milestone y sus fechas.
- Los elementos 1 (gestión) y 8 (operación) son las actividades continuas `[ACT-24]` y `[ACT-25]`. Duran lo que dure la red y no la mueven, y con ellas la EDT cumple la regla del 100 %.
- **Cómo se encadenan.** Cada incremento empieza cuando se acepta el anterior, porque lo que deja la validación es la entrada de su refinamiento de requisitos ([04c](04c-Modelo-Ciclo-Vida)). La primera auditoría corre en paralelo con la validación de la v2, porque ambas prueban la misma versión candidata. Los manuales se escriben mientras se valida la v4.
- **Carga de cada rol.** La red se verificó para que ningún rol pase del 100 % en ningún día, contando las dedicaciones parciales y la operación.

**Ruta crítica (label `ruta-critica`):**
- **Recorrido:** ACT-02 (prueba de concepto de telemetría), ACT-07 (catálogo, soporte y análisis de uso), ACT-08 (v1), ACT-09 (pagos), ACT-12 (primera auditoría), ACT-15 (alertas y mantenimiento), ACT-17 (v3), ACT-18 (financiamiento), ACT-19 (v4), ACT-21 (segunda auditoría) y ACT-23 (transferencia).
- **Duración:** **119,2 días hábiles**, con fin el 13-07-2027, en la semana 26.
- **σ de la ruta:** 4,4 días. Es la raíz de la suma de las varianzas de esa única cadena, no de las actividades paralelas.
- **Reserva de cronograma:** 3,8 días hábiles hasta el plazo del contrato. La probabilidad de terminar a tiempo es de un 81 % (z = 0,87).
- **Advertencia:** hay rutas casi críticas, con holguras de 2 días o menos: ACT-01, 03, 04, 05, 06, 10, 14, 16, 20 y 22. Por eso esa probabilidad es optimista: un retraso en cualquiera de ellas también mueve la entrega.
- **Lectura honesta:** el plan cabe en seis meses, pero con poco margen. Las dependencias de la tabla de arriba son la mayor amenaza al plazo.

**Roadmap:** es el Gantt del Project, armado con las Start date y Target date de cada issue y agrupado por Milestone.

**Consistencia con el Paso 4.** Las semanas de [04c](04c-Modelo-Ciclo-Vida) eran indicativas, y desde ahora **manda este paso**. La red queda muy cerca de lo que se había propuesto:

| Fase | En la red | En 04c (indicativas) |
|---|---|---|
| Inicio | semanas 1 a 3 | 1 a 3 |
| Incremento 1 | 3 a 9 | 4 a 8 |
| Incremento 2 | 9 a 15 | 9 a 14 |
| Incremento 3 | 15 a 20 | 15 a 20 |
| Incremento 4 | 20 a 24 | 21 a 23 |
| Entrega final | 23 a 26 | 24 a 26 |
