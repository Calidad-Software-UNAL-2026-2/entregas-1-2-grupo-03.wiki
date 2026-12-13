# Paso 8.3 — Contrato

**Contrato de prestación de servicios de desarrollo de software — Licitación RenewPower**

Propuesta de contrato que acompaña al [PMP](08a-PMP) v2.1. Se firma al adjudicarse la licitación, el **18-01-2027**, que es también el día de inicio del cronograma. Mientras no haya adjudicación, los datos de identificación de las partes (NIT, dirección, representantes legales y documentos) se dejan para el acta de adjudicación: es una adaptación declarada, porque el ejercicio es precontractual y RenewPower es la empresa del enunciado. Todo lo demás (precio, hitos, pagos, plazos y criterios de aceptación) está fijado y coincide con el PMP.


## Partes

- **El Cliente:** RenewPower, sociedad comercial domiciliada en Colombia, que publicó la licitación.
- **El Proveedor:** la firma consultora del grupo 03 que presenta la oferta, con un equipo de planta de ocho (8) profesionales.

## Preámbulo

1. El Cliente abrió una licitación para contratar el diseño y desarrollo de una plataforma web para comparar, comprar, instalar, seguir la generación y financiar sistemas solares fotovoltaicos.
2. El Proveedor presentó una oferta técnica y económica con entrega incremental, sustentada en las páginas 01 a 07 de esta wiki y en el PMP (08a).
3. Si El Cliente adjudica el contrato a El Proveedor, el acuerdo se rige por las cláusulas siguientes.

## Título I. Objeto, alcance y obligaciones

**Artículo 1. Objeto.** El Proveedor diseñará, construirá, integrará, probará, desplegará en producción y dará garantía correctiva a la "Plataforma RenewPower", sobre React, Node.js y una base de datos NoSQL, según el Anexo 1, que es la línea base para verificar el cumplimiento.

**Artículo 2. Alcance de los entregables.** El desarrollo cubre los módulos MOD-00 a MOD-08, con 41 requisitos funcionales (RF-01 a RF-41) y 12 no funcionales (RNF-01 a RNF-12), registrados como issues del repositorio. Se ejecuta en una fase de inicio y cuatro incrementos (v1 a v4) según el modelo incremental de [04c](04c-Modelo-Ciclo-Vida). En cada hito se entrega el software desplegado, el código fuente versionado y documentado, las actas de prueba y los manuales técnicos y de usuario.

**Artículo 3. Exclusiones.** Según la declaración de alcance ([04b](04b-Declaracion-Alcance)) y el mapa de procesos ([03a](03a-Mapa-Procesos-Caracterizacion)), no son obligaciones de El Proveedor:

- La adquisición o el pago de licencias, nube, pasarela de pagos, servicios de irradiancia, notificaciones o auditoría externa de seguridad.
- Conectores para fabricantes de inversores distintos de los dos (2) del Anexo 1. Los demás fabricantes se atienden con carga manual de archivos (RI-02).
- La operación y el mantenimiento (O&M) después de la entrega final, la mesa de ayuda a usuarios finales y los desarrollos evolutivos.
- Lo que [04b](04b-Declaracion-Alcance) deja fuera del producto: energía eólica; venta, transporte e instalación física de equipos; aprobación y desembolso de créditos, que hace la entidad financiera; cuentas propias para proveedores de tecnología; inicio de sesión con proveedores externos de identidad y aplicaciones móviles nativas; y las campañas de mercadeo para captar usuarios. La meta de 500 usuarios activos es del negocio de El Cliente: El Proveedor entrega la plataforma y la medición de esa meta (RF-33), no la captación.

**Artículo 4. Obligaciones de El Cliente.** Para que la ejecución no se bloquee, El Cliente:

- Contrata y mantiene operativos la nube, la pasarela de pagos con tokenización, el servicio de irradiancia, el proveedor de notificaciones y el auditor externo de seguridad.
- Cumple las fechas límite de la Tabla 2 del PMP, que salen del inicio más tardío de cada actividad dependiente:
  - cuentas de nube y credenciales de *sandbox* de los dos fabricantes: 18-01-2027, día de la firma (ACT-02 y ACT-03);
  - auditor de seguridad contratado para la primera auditoría: 20-04-2027 (ACT-12);
  - acuerdos firmados con las entidades financieras y acceso a su API: 02-06-2027 (ACT-18);
  - auditor contratado para la segunda auditoría: 29-06-2027 (ACT-21).
- Firma los acuerdos con los dos fabricantes de inversores y con los instaladores aliados.
- Designa un interlocutor técnico que revisa los entregables y firma las actas dentro de los plazos pactados, y convoca a los usuarios representativos para las pruebas SUS de cada validación (ACT-08, ACT-13, ACT-17 y ACT-19), desde el 10-03-2027.

## Título II. Régimen económico y cronograma

**Artículo 5. Modalidad.** Contrato de **precio fijo con pagos por hito, sin ajuste por IPC**.

- La línea base cerrada de requisitos (Paso 2 y [04b](04b-Declaracion-Alcance)) permite fijar el precio y protege el presupuesto de El Cliente.
- Las tarifas están en pesos de 2025 y no se indexan a 2027. Ese riesgo lo asume El Proveedor con su reserva de gestión ([06b](06b-Presupuesto-Curva-S)).
- La incertidumbre de las integraciones externas se maneja con plazo, no con precio: los retrasos causados por terceros que contrata El Cliente dan prórroga sin penalización (Artículo 12), y los cambios de alcance pasan por orden de cambio (Artículo 13).

**Artículo 6. Plazo y cronograma de hitos.** El plazo es de seis (6) meses: 26 semanas, del lunes 18-01-2027 al viernes 16-07-2027 (123 días hábiles en Colombia). Los hitos son los de la Tabla 1 del PMP:

| Etapa | Semanas | Alcance | Hito | Fecha del hito |
|---|---|---|---|---|
| Fase de inicio | S1–S3 | Línea base de requisitos, arquitectura, entornos con CI/CD y prueba de concepto de telemetría (ACT-02) | H1 — Fase de inicio completa | 04-02-2027 |
| Incremento v1 | S4–S9 | Explorar y registrarse (14 RF) | H2 — v1 aceptada y liberada | 15-03-2027 |
| Incremento v2 | S10–S15 | Comprar e instalar (12 RF) y primera auditoría de seguridad (ACT-12) | H3 — v2 aceptada y liberada | 28-04-2027 |
| Incremento v3 | S16–S20 | Seguir y alertar (9 RF; APIs de los 2 fabricantes y carga de archivos) y prueba de carga (RNF-05) | H4 — v3 aceptada y liberada | 02-06-2027 |
| Incremento v4 | S21–S24 | Financiar y asesorar (6 RF) | H5 — v4 aceptada y liberada | 29-06-2027 |
| Cierre | S25–S26 | Segunda auditoría (ACT-21), manuales y transferencia (ACT-23) | H6 — Entrega final y transferencia | 13-07-2027 |

Entre H6 y el fin del plazo quedan tres días hábiles de holgura.

**Artículo 7. Valor y forma de pago.** El valor total es de **COP 1.158.468.112** (mil ciento cincuenta y ocho millones cuatrocientos sesenta y ocho mil ciento doce pesos), más los impuestos de ley. Es el precio de la oferta de [06b](06b-Presupuesto-Curva-S): presupuesto total de COP 1.053.152.829 más la utilidad. Cada pago se hace dentro de los quince (15) días calendario siguientes a la factura, que se presenta con el acta de aceptación del hito firmada o con la constancia de aceptación tácita del Artículo 10:

| Desembolso | Hito | % | Valor (COP) | Pagado acumulado | Costo planeado acumulado (curva S) |
|---|---|---|---|---|---|
| 1 | H1 — Fase de inicio completa | 10 % | 115.846.811 | 10 % | 11,5 % (S3) |
| 2 | H2 — v1 aceptada | 25 % | 289.617.028 | 35 % | 39,2 % (S9) |
| 3 | H3 — v2 aceptada | 20 % | 231.693.622 | 55 % | 61,7 % (S15) |
| 4 | H4 — v3 aceptada | 20 % | 231.693.622 | 75 % | 81,6 % (S20) |
| 5 | H5 — v4 aceptada | 15 % | 173.770.217 | 90 % | 97,5 % (S24) |
| 6 | H6 — Entrega final y transferencia | 10 % | 115.846.812 | 100 % | 100 % (S26) |
| | **Total** | **100 %** | **1.158.468.112** | | |

En porcentaje, el pago acumulado nunca supera el avance planeado de la curva S de [06b](06b-Presupuesto-Curva-S), así que El Cliente no paga por adelantado avance que aún no se ha hecho. El 10 % final se retiene hasta la transferencia y el inicio de la garantía.

## Título III. Propiedad intelectual, datos y seguridad

**Artículo 8. Derechos de autor y titularidad de los datos.**

- **Derechos patrimoniales:** con el pago total (o el de los hitos aceptados, si el contrato termina antes), El Proveedor transfiere a El Cliente, de forma exclusiva, total e irrevocable, los derechos patrimoniales sobre el código fuente, la arquitectura y la documentación hechos para RenewPower.
- **Derechos morales:** según el Convenio de Berna y la Ley 23 de 1982, los derechos morales de paternidad e integridad siguen en cabeza de El Proveedor y de sus autores.
- **Datos:** los datos de generación de los inversores, los registros de usuarios, las cotizaciones y las transacciones pertenecen a El Cliente.

**Artículo 9. Confidencialidad y protección de datos (Ley 1581 de 2012).**

- El Proveedor guarda reserva sobre la información técnica, comercial y financiera de El Cliente durante el contrato y tres (3) años después.
- El Proveedor actúa solo como encargado del tratamiento de datos personales (RNF-12). La arquitectura garantiza que la plataforma nunca almacena datos de tarjetas ni de cuentas bancarias: el pago se delega por tokenización a la pasarela que contrata El Cliente (RNF-11).

## Título IV. Calidad, aceptación, garantía y contingencias

**Artículo 10. Criterios y procedimiento de aceptación.** Al entregar cada versión (v1 a v4), El Cliente tiene **tres (3) días hábiles** para ejecutar las pruebas de aceptación, la misma ventana que usan el cronograma y la Tabla 1 del PMP. Cada hito se aprueba con los criterios de su fila en la Tabla 1 del PMP. H1 se aprueba con la línea base de requisitos, la arquitectura, los entornos con CI/CD y la prueba de concepto de telemetría; H6, con el acta de aceptación final, el informe de la segunda auditoría, los manuales y el acta de transferencia. Las versiones v1 a v4 (H2 a H5) se aprueban con:

- Ningún defecto crítico abierto.
- SUS mayor a 70 con al menos 10 usuarios representativos (RNF-07) y accesibilidad WCAG 2.1 nivel AA.
- Tiempo de respuesta menor a 2 segundos en el percentil 95 y alerta de bajo rendimiento en 15 minutos o menos, verificados con el simulador y la prueba de carga.
- Cifrado TLS en todas las comunicaciones.
- En H3, el informe de la primera auditoría de seguridad (ACT-12) sin hallazgos críticos abiertos; en H6, el de la segunda (ACT-21). Son **dos auditorías** en el proyecto, hechas por el auditor que contrata El Cliente.

La disponibilidad (al menos 99,5 %) y la tasa de fallas mensual (menos del 1 %) no se pueden verificar en tres días: se miden en operación desde la v1 (PMP §8) y, si fallan por defectos del código, se corrigen dentro de la garantía del Artículo 11.

Si vencen los tres (3) días hábiles sin objeciones técnicas fundadas en el Anexo 1, el entregable se da por aceptado.

**Artículo 11. Garantía técnica.** El Proveedor da una garantía de tres (3) meses desde el acta de aceptación final (H6). En ese tiempo corrige sin costo los defectos atribuibles al código que desarrolló; el costo lo cubre su reserva de gestión ([06b](06b-Presupuesto-Curva-S)). La garantía es solo correctiva: no incluye la O&M excluida en el Artículo 3 ni fallas causadas por cambios en APIs de terceros, caídas de la nube o intervenciones de personal externo.

**Artículo 12. Penalizaciones y eximentes.**

- **Base:** si El Proveedor se retrasa sin justificación en un hito, paga el 1 % del valor de ese hito (Artículo 7) por cada semana completa de retraso.
- **Tope:** las penalizaciones acumuladas no superan el 10 % del valor total del contrato.
- **Eximentes:** no hay penalización, y el plazo se prorroga en lo mismo, cuando el retraso viene de demoras, fallas o indisponibilidad de terceros que contrata El Cliente (nube, pasarela de pagos, APIs de inversores, irradiancia, notificaciones o auditor), o de la entrega tardía de credenciales del Artículo 4. La tabla "De los riesgos a las cláusulas" indica qué riesgos del registro cubre esta eximente.

**Artículo 13. Control de cambios y escalamiento.**

- **Cambios:** cualquier ajuste al Anexo 1 se pide por escrito. El Proveedor presenta el impacto en alcance, tiempo y costo en un máximo de tres (3) días hábiles, y el cambio se formaliza con una orden de cambio firmada por ambas partes antes de ejecutarse, como fija el control de cambios del PMP (§6).
- **Escalamiento:** las desviaciones técnicas o de cronograma pasan por tres instancias antes del arbitraje: (i) nivel técnico, líder técnico y coordinador del cliente, 2 días hábiles; (ii) nivel gerencial, gerente de proyecto y director del proyecto del cliente, 3 días hábiles; (iii) nivel directivo, representantes legales, 5 días hábiles.

## Título V. Terminación, controversias y disposiciones finales

**Artículo 14. Terminación anticipada.**

- **Por incumplimiento de El Proveedor:** al llegar al tope de penalizaciones (10 %) o por suspender actividades sin justificación más de diez (10) días hábiles. El Cliente paga solo los hitos aceptados y recibe el código desarrollado hasta esa fecha.
- **Por incumplimiento de El Cliente:** mora de más de treinta (30) días calendario en facturas aceptadas, o falta de servicios o credenciales de terceros que paralice el proyecto más de veinte (20) días hábiles. El Cliente paga los hitos aceptados más el avance verificado del incremento en curso.
- **Por mutuo acuerdo o fuerza mayor:** con un acta de liquidación que reconozca lo ejecutado.

**Artículo 15. Ley aplicable y cláusula compromisoria.** El contrato se rige por las leyes de Colombia. La controversia que no se resuelva en el escalamiento del Artículo 13 dentro de los quince (15) días hábiles siguientes la decide un tribunal de arbitramento del Centro de Arbitraje y Conciliación de la Cámara de Comercio de Medellín para Antioquia, con un (1) árbitro que falla en derecho según la Ley 1563 de 2012.

**Artículo 16. Integridad, modificaciones y firmas.** Las modificaciones constan por escrito firmado por ambas partes. La nulidad de una cláusula no afecta a las demás. Se firma en dos ejemplares en Medellín el 18-01-2027, si hay adjudicación.

| | Por El Cliente (RenewPower) | Por El Proveedor (consultora, grupo 03) |
|---|---|---|
| Firma | Al adjudicar | Al adjudicar |
| Cargo | Representante legal | Representante legal |
| Fecha | 18-01-2027 | 18-01-2027 |

## Anexo 1. Especificación técnica y línea base

1. **Documentos de referencia:** requisitos del Paso 2 (41 RF y 12 RNF, como issues), interfaces externas RI-01 a RI-05 ([02e](02e-Requisitos-Interfaz)), declaración de alcance [04b](04b-Declaracion-Alcance), modelo de ciclo de vida [04c](04c-Modelo-Ciclo-Vida) y PMP [08a](08a-PMP), Tabla 1.
2. **Tecnología:** React en el *frontend*, Node.js en el *backend* y base de datos NoSQL.
3. **Fabricantes de inversores por API:** los dos (2) fabricantes con API pública documentada que se escogen en la fase de inicio (prueba de concepto ACT-02, hito H1) entre los que tengan acuerdo con El Cliente. Es una lista cerrada de dos; los demás fabricantes solo por carga manual de archivos (RI-02).
4. **Umbrales de aceptación:** los del Artículo 10, tomados de RNF-01 a RNF-12.

## Correspondencia con el PMP

| Tema | Contrato | PMP v2.0 |
|---|---|---|
| Precio | Art. 5 y 7: COP 1.158.468.112, fijo, sin IPC | §5 (precio fijo por hitos, sin IPC); [06b](06b-Presupuesto-Curva-S) |
| Plazo e hitos | Art. 6: 18-01-2027 a 16-07-2027, H1–H6 | §5, Tabla 1 |
| Ventana de aceptación | Art. 10: 3 días hábiles | Tabla 1 (H2) y dependencias de §5 |
| Auditorías de seguridad | Art. 10: dos, en H3 (ACT-12) y H6 (ACT-21) | Tabla 1 (H3 y H6) |
| Garantía | Art. 11: 3 meses, correctiva, con la reserva de gestión | §6, cierre; [06b](06b-Presupuesto-Curva-S) |
| Control de cambios | Art. 13 | §6 |

## De los riesgos a las cláusulas

| Riesgo | Cláusula que lo atiende |
|---|---|
| [RSG-01](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-03/issues/88) Integración con inversores y medidores de distintos fabricantes | Art. 3 (solo dos fabricantes por API), Art. 4 (credenciales el día de la firma), Art. 12 (eximente por APIs de terceros) y Anexo 1, punto 3 |
| [RSG-04](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-03/issues/91) Hallazgos críticos de seguridad antes de v2 | Art. 10 (informe de la primera auditoría sin hallazgos críticos para aceptar H3) |
| [RSG-05](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-03/issues/92) Retraso o indisponibilidad de la pasarela de pagos | Art. 4 (la contrata El Cliente) y Art. 12 (eximente) |
| [RSG-12](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-03/issues/99) No alcanzar la meta de 500 usuarios activos | Art. 3 (la captación es de El Cliente; El Proveedor entrega la medición, RF-33) |
| [RSG-07](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-03/issues/94) Incumplimiento de protección de datos | Art. 9 (encargado del tratamiento y tokenización) |
| [RSG-08](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-03/issues/95) Menos de diez usuarios para la prueba SUS | Art. 4 (El Cliente convoca a los usuarios) y Art. 10 (SUS con al menos 10 usuarios) |
| [RSG-09](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-03/issues/96) Cambios de alcance durante un incremento | Art. 13 (orden de cambio con impacto en alcance, tiempo y costo) |

## Limitaciones de este modelo

Es un contrato de ejercicio académico. No incluye pólizas de cumplimiento, el cálculo de impuestos ni las reglas de la contratación pública, y los datos de identificación de las partes se completan al adjudicar. El precio, los hitos, los pagos, la aceptación y la garantía sí son los del PMP y el presupuesto del equipo.
