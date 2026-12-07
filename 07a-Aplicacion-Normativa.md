# Paso 7a — Aplicación Normativa: Identificación y Selección de Procesos

## 1. Identificación de procesos involucrados

Identifique qué procesos del ciclo de vida del proyecto (caracterizados en [[03a-Mapa-Procesos-Caracterizacion]]) están involucrados en la gestión de calidad, riesgos y ruta crítica. Complete las tres tablas siguientes.

### 1.1 Procesos vs. requisitos de calidad (no funcionales)

Fuente: los 12 requisitos no funcionales del Paso 2 (RNF-01 a RNF-12, issues `[RNF-XX]`).

Una fila por RNF, con la misma **regla de conteo** de la tabla 1.2: en la primera columna va **solo el proceso donde nace la causa** de que el requisito no se cumpla. Los procesos que solo lo verifican o lo vigilan se nombran en la tercera columna y no se cuentan. Por eso 6.4.9 Verificación y 6.3.8 Aseguramiento de la calidad no aparecen en la primera columna: comprueban la mayoría de los RNF, pero un umbral incumplido no nace en ellos, sino donde se decidió o se construyó lo que falla.

| Proceso del ciclo de vida | ¿Está involucrado en la gestión de requisitos de calidad? (Cuál/Cuáles Requisitos) | Cómo se involucra |
|---|---|---|
| Definición de la arquitectura (6.4.4) | RNF-01 Tiempo de respuesta de las acciones críticas (< 2 s en el percentil 95) | **Nace aquí:** las capas, la caché de lecturas agregadas y la forma de ingerir los datos fijan el techo de rendimiento antes de construir. **Lo controlan:** 6.4.9, con la prueba de carga de 50 usuarios concurrentes, y 6.3.8. |
| Integración (6.4.8) | RNF-02 Frescura de los datos de seguimiento (≤ 15 min) | **Nace aquí:** la antigüedad del dato depende de la frecuencia y los límites de consulta de las APIs de los fabricantes (RI-02). **Lo controlan:** 6.4.4, con el formato interno único de telemetría, y 6.4.9. |
| Operación (6.4.12) | RNF-03 Disponibilidad del servicio (99,5 % mensual) | **Nace aquí:** la disponibilidad se gana o se pierde al operar el servicio: monitoreo cada minuto, atención de caídas y mantenimientos dentro de la ventana anunciada. **Lo controlan:** 6.3.7 Medición, con el monitor externo, y 6.4.4, con las réplicas. |
| Definición del diseño (6.4.5) | RNF-04 Accesibilidad (WCAG 2.1 AA) | **Nace aquí:** el contraste, la navegación con teclado y las etiquetas para lector de pantalla se resuelven en el diseño de la interfaz y de los componentes (guía de estilo de ACT-04). **Lo controla:** 6.4.9, con la auditoría automatizada y la revisión manual. |
| Definición de la arquitectura (6.4.4) | RNF-05 Escalabilidad (escalar horizontalmente sin cambiar el código) | **Nace aquí:** escalar agregando instancias sin tocar el código es una propiedad de la arquitectura (servicios sin estado detrás de un balanceador). **Lo controla:** 6.4.9, con la prueba de carga de ACT-16. |
| Implementación (6.4.7) | RNF-06 Cifrado en tránsito y auditorías de seguridad | **Nace aquí:** los hallazgos críticos de las auditorías salen de cómo se codifica y se configura cada *endpoint*. **Lo controlan:** 6.4.9 y 6.3.8, con las auditorías de ACT-12 y ACT-21. |
| Definición del diseño (6.4.5) | RNF-07 Usabilidad medida con SUS (> 70) | **Nace aquí:** un SUS bajo viene de un diseño de interacción poco intuitivo para usuarios sin conocimientos técnicos. **Lo controla:** 6.4.11, con la prueba SUS de al menos 10 usuarios. |
| Implementación (6.4.7) | RNF-08 Confiabilidad (< 1 % de fallas percibidas al mes) | **Nace aquí:** las fallas que ve el usuario son defectos introducidos al construir. **Lo controlan:** 6.4.9, que los detecta antes de liberar, y 6.4.13, que los corrige en producción. |
| Mantenimiento (6.4.13) | RNF-09 Mantenibilidad (críticos en ≤ 48 h, demás en ≤ 7 días) | **Nace aquí:** los plazos de corrección dependen de cómo se atienden y priorizan los errores en producción. **Lo controla:** 6.3.7, con el tablero de RF-33. |
| Integración (6.4.8) | RNF-10 Oportunidad de la alerta de bajo rendimiento (≤ 15 min) | **Nace aquí:** la alerta depende del flujo entre la ingesta de lecturas (RI-02, RI-04) y el servicio de notificaciones (RI-03). **Lo controla:** 6.4.9. |
| Definición de la arquitectura (6.4.4) | RNF-11 Protección de los datos de pago | **Nace aquí:** que la plataforma nunca guarde la tarjeta y delegue en la tokenización de la pasarela (RI-01) es una decisión de privacidad por diseño. Es la misma causa de RSG-07 en la tabla 1.2. **Lo controlan:** 6.4.8, que conecta la pasarela, y 6.3.8, con la revisión del esquema y de los logs en cada auditoría. |
| Definición de la arquitectura (6.4.4) | RNF-12 Protección de datos personales (Ley 1581 de 2012) | **Nace aquí:** dónde se guardan, se cifran y se envían los datos personales, y dónde queda registrada cada autorización, se decide en la arquitectura. Es la misma causa de RSG-07. **Lo controlan:** 6.4.7, que lo construye, y 6.3.8. |

**Conteo de la dimensión calidad** (entra al Pareto conjunto de la sección 2):

| Proceso | RNF donde nace la causa | Veces | % | % acumulado |
|---|---|---:|---:|---:|
| Definición de la arquitectura (6.4.4) | RNF-01, RNF-05, RNF-11, RNF-12 | 4 | 33 % | 33 % |
| Integración (6.4.8) | RNF-02, RNF-10 | 2 | 17 % | 50 % |
| Implementación (6.4.7) | RNF-06, RNF-08 | 2 | 17 % | 67 % |
| Definición del diseño (6.4.5) | RNF-04, RNF-07 | 2 | 17 % | 83 % |
| Operación (6.4.12) | RNF-03 | 1 | 8 % | 92 % |
| Mantenimiento (6.4.13) | RNF-09 | 1 | 8 % | 100 % |
| **Total** | | **12** | **100 %** | |

Definición de la arquitectura es el primer proceso del conteo de calidad: ahí nace la causa de un tercio de los RNF, los de rendimiento (RNF-01), escalabilidad (RNF-05) y protección de datos (RNF-11 y RNF-12). Además, en la tabla 1.2 es donde nace RSG-07, el riesgo de incumplir la protección de datos.

**Cambio frente al reparto del 26-10.** El proceso provisional de esta dimensión era 6.3.8 Aseguramiento de la calidad. Con la regla de conteo queda sin marcas, porque asegurar la calidad detecta que un RNF no se cumple pero no origina la falla. Lo que manda es el análisis y no el reparto, así que se caracteriza 6.4.4. El proceso 6.3.8 sigue en el mapa de [03a](03a-Mapa-Procesos-Caracterizacion) y aparece aquí como control de RNF-01, RNF-06, RNF-11 y RNF-12.

### 1.2 Procesos vs. riesgos

Fuente: línea base de riesgos v1.0 (RSG-01 a RSG-12, issues `[RSG-XX]` y [05a](05a-Intro-Gestion-Riesgos)).

Una fila por riesgo. **Regla de conteo:** en la primera columna va **solo el proceso donde nace la causa** del riesgo, que es el que se cuenta en el Pareto. Los procesos que solo lo controlan se nombran en la tercera columna y no se cuentan. Por eso 6.3.4 Gestión de riesgos no aparece en la primera columna: controla los 12 riesgos, pero no origina ninguno.

| Proceso del ciclo de vida | ¿Está involucrado en la gestión de riesgos? (Cuál/Cuáles Riesgos) | Cómo se involucra |
|---|---|---|
| Integración (6.4.8) | RSG-01 Integración con inversores y medidores de distintos fabricantes (Crítico) | **Nace aquí:** cada fabricante expone una API distinta, con formatos, frecuencias y límites diferentes (RI-02). **Lo controlan:** 6.3.4, con el plan del riesgo, y 6.4.4, con el formato interno único de telemetría. |
| Validación (6.4.11) | RSG-02 Pocas instalaciones activas al llegar al incremento 3 (Alto) | **Nace aquí:** la validación de v3 necesita instalaciones reales activas, y las primeras compras se abren en la semana 14. **Lo controlan:** 6.3.4 y 6.4.8, con el simulador de lecturas. |
| Integración (6.4.8) | RSG-03 Telemetría o irradiancia de mala calidad produce falsas alertas (Crítico) | **Nace aquí:** las lecturas incompletas, duplicadas o con hora desincronizada entran por la ingesta de RI-02 y RI-04. **Lo controlan:** 6.3.4 y 6.4.9, que verifica RNF-10. |
| Implementación (6.4.7) | RSG-04 Hallazgos críticos de seguridad antes de v2 (Alto) | **Nace aquí:** los defectos de seguridad están en el código de pagos y datos personales construido antes de la auditoría. **Lo controlan:** 6.3.4, 6.4.9 y 6.3.8. |
| Integración (6.4.8) | RSG-05 Retraso o indisponibilidad de la pasarela de pagos (Alto) | **Nace aquí:** homologación tardía, webhook inconsistente o *sandbox* limitado de la pasarela (RI-01). **Lo controlan:** 6.3.4 y 6.1.2, porque RenewPower contrata la pasarela. |
| Suministro (6.1.2) | RSG-06 Trámite de conexión de autogeneración retrasa la activación (Alto) | **Nace aquí:** es una obligación que el acuerdo deja a RenewPower, que gestiona al operador de red y al instalador. **Lo controla:** 6.3.4. |
| Definición de la arquitectura (6.4.4) | RSG-07 Incumplimiento de protección de datos personales o financieros (Alto) | **Nace aquí:** depende de la privacidad por diseño, es decir, dónde se guardan, cifran y envían los datos (RNF-11 y RNF-12). **Lo controlan:** 6.3.4 y 6.3.8. |
| Validación (6.4.11) | RSG-08 Menos de diez usuarios disponibles para la prueba SUS (Medio) | **Nace aquí:** la prueba SUS de RNF-07 necesita al menos 10 usuarios representativos en cada cierre de incremento. **Lo controlan:** 6.3.4 y 6.1.2, porque RenewPower aporta los usuarios. |
| Definición de necesidades y requisitos de los interesados (6.4.2) | RSG-09 Cambios de alcance de RenewPower durante un incremento (Alto) | **Nace aquí:** las necesidades de RenewPower cambian después de aprobar la línea base del incremento. **Lo controlan:** 6.3.4, 6.3.5 y 6.3.2, con el control de cambios. |
| Integración (6.4.8) | RSG-10 El equipo no tiene experiencia suficiente en integraciones energéticas (Medio) | **Nace aquí:** la falta de experiencia se manifiesta al integrar inversores, telemetría e irradiancia. El proceso de recursos humanos (6.2.4) está fuera del mapa de `03a`. **Lo controlan:** 6.3.4 y 6.4.8, con la prueba de concepto y un líder técnico por integración. |
| Operación (6.4.12) | RSG-11 Catálogo de productos desactualizado (Bajo) | **Nace aquí:** depende de que el administrador cargue precios y ofertas durante la operación. **Lo controla:** 6.3.4. |
| Suministro (6.1.2) | RSG-12 No alcanzar la meta de 500 usuarios activos (Medio) | **Nace aquí:** la captación de usuarios es de RenewPower y quedó fuera del alcance del acuerdo. **Lo controla:** 6.3.4, con las métricas de RF-33. |

**Conteo de la dimensión riesgos** (entra al Pareto conjunto de la sección 2):

| Proceso | Riesgos donde nace la causa | Veces | % | % acumulado |
|---|---|---:|---:|---:|
| Integración (6.4.8) | RSG-01, RSG-03, RSG-05, RSG-10 | 4 | 33 % | 33 % |
| Validación (6.4.11) | RSG-02, RSG-08 | 2 | 17 % | 50 % |
| Suministro (6.1.2) | RSG-06, RSG-12 | 2 | 17 % | 67 % |
| Implementación (6.4.7) | RSG-04 | 1 | 8 % | 75 % |
| Definición de la arquitectura (6.4.4) | RSG-07 | 1 | 8 % | 83 % |
| Definición de necesidades y requisitos de los interesados (6.4.2) | RSG-09 | 1 | 8 % | 92 % |
| Operación (6.4.12) | RSG-11 | 1 | 8 % | 100 % |
| **Total** | | **12** | **100 %** | |

Integración es el primer proceso del conteo de riesgos. Además concentra los dos únicos riesgos Críticos (RSG-01 y RSG-03) y el 46 % del VME del Paso 5: COP 60.200.000 de COP 130.600.000.

### 1.3 Procesos vs. ruta crítica del cronograma

Fuente: cronograma PERT/CPM del Paso 6 (11 actividades con holgura 0 y etiqueta `ruta-critica`, hitos `H1` a `H6`).

Una fila por actividad crítica (holgura 0). **Regla de conteo:** en la primera columna va **solo el proceso donde nace la causa** del posible retraso, que es el que se cuenta en el Pareto. Los procesos que solo controlan o participan sin originar el desvío se nombran en la tercera columna y no se cuentan. Por eso `6.3.2 Evaluación y control del proyecto` no aparece en la primera columna en todas las filas: monitorea y controla todo el cronograma, pero solo se cuenta donde nace la causa raíz específica (`ACT-23`).

| Proceso del ciclo de vida | ¿Está involucrado en la ruta crítica del cronograma? (Cuál/Cuáles Actividades) | Cómo se involucra |
|---|---|---|
| Definición de la arquitectura (6.4.4) | ACT-02 Arquitectura y prueba de concepto de telemetría con los dos fabricantes (H1) | **Nace aquí:** si la definición de la arquitectura de ingesta o la prueba de concepto con las API de los dos fabricantes falla o se retrasa, frena el arranque del ciclo hacia v1. **Lo controlan:** 6.3.2, con el seguimiento de hitos y el *Roadmap*, y 6.3.4, si se activa el riesgo asociado. |
| Implementación (6.4.7) | ACT-07 Catálogo, soporte y análisis de uso (MOD-06, parte) (H2) | **Nace aquí:** un retraso en la construcción de estos módulos en React/Node.js/NoSQL desplaza el cierre de v1. **Lo controlan:** 6.3.2, revisando avance semanal y curva S, y 6.4.9 / 6.3.8 en verificación/calidad. |
| Validación (6.4.11) | ACT-08 Validación y liberación de la v1 (H2) | **Nace aquí:** si la validación con el cliente o la prueba SUS de aceptación de la versión 1 no cierra a tiempo, se bloquea la liberación de v1. **Lo controlan:** 6.3.2, como compuerta de autorización del hito H2. |
| Integración (6.4.8) | ACT-09 Pagos y órdenes de compra (MOD-04) (H3) | **Nace aquí:** la integración del flujo de compras y pagos con la pasarela externa puede presentar fallos o demoras de acople. **Lo controlan:** 6.3.2, monitoreando avance de v2, y 6.1.2 / 6.3.4 por dependencia externa. |
| Aseguramiento de la calidad (6.3.8) | ACT-12 Primera auditoría de seguridad (atención y correcciones) (H3) | **Nace aquí:** la ejecución de la auditoría de seguridad y el cierre de sus hallazgos pueden extender el plazo de H3. **Lo controlan:** 6.3.2, evaluando el impacto en el cronograma y la liberación de v2. |
| Integración (6.4.8) | ACT-15 Alertas y mantenimiento (MOD-07 y RF-05) (H4) | **Nace aquí:** la integración de ingesta de datos y alertas sobre instalaciones activas presenta alta complejidad y puede retrasar v3. **Lo controlan:** 6.3.2, con seguimiento semanal, desviación PERT y acciones correctivas si se supera. |
| Validación (6.4.11) | ACT-17 Validación y liberación de la v3 (H4) | **Nace aquí:** si la validación de v3 (instalaciones piloto/lecturas o criterios de aceptación) se demora, frena el paso a v4. **Lo controlan:** 6.3.2, en la revisión de hito H4. |
| Definición de necesidades y requisitos de los interesados (6.4.2) | ACT-18 Financiamiento y asesoría (MOD-03 y RF-31) (H5) | **Nace aquí:** indefiniciones o cambios en las necesidades y condiciones de interesados/entidades financieras atrasan la especificación y entrega de v4. **Lo controlan:** 6.3.2 y 6.3.5 mediante control de cambios y seguimiento de hito H5. |
| Validación (6.4.11) | ACT-19 Validación y liberación de la v4 (H5) | **Nace aquí:** si la validación y aceptación de v4 no se completa a tiempo, se retrasa la entrada al cierre final (H6). **Lo controlan:** 6.3.2, autorizando o reteniendo el avance hacia H6. |
| Aseguramiento de la calidad (6.3.8) | ACT-21 Segunda auditoría de seguridad (atención y correcciones) (H6) | **Nace aquí:** los hallazgos y correcciones de la segunda auditoría de seguridad previa al cierre pueden atrasar la entrega final. **Lo controlan:** 6.3.2, verificando condiciones de cierre en H6. |
| Evaluación y control del proyecto (6.3.2) | ACT-23 Acta de entrega y transferencia a RenewPower (H6) | **Nace aquí:** si falla el consolidado de control, revisión de entregables/métricas y autorización formal de transferencia al final de las 26 semanas, se bloquea el cierre. **Lo controlan:** 6.3.2 (y 6.4.10 en la transición operativa). |

**Conteo de la dimensión ruta crítica** (entra al Pareto conjunto de la sección 2):

| Proceso | Actividades donde nace la causa | Veces | % | % acumulado |
|---|---|---:|---:|---:|
| Validación (6.4.11) | ACT-08, ACT-17, ACT-19 | 3 | 27,3 % | 27,3 % |
| Integración (6.4.8) | ACT-09, ACT-15 | 2 | 18,2 % | 45,5 % |
| Aseguramiento de la calidad (6.3.8) | ACT-12, ACT-21 | 2 | 18,2 % | 63,7 % |
| Definición de la arquitectura (6.4.4) | ACT-02 | 1 | 9,1 % | 72,8 % |
| Definición de necesidades y requisitos de los interesados (6.4.2) | ACT-18 | 1 | 9,1 % | 81,9 % |
| Implementación (6.4.7) | ACT-07 | 1 | 9,1 % | 91,0 % |
| Evaluación y control del proyecto (6.3.2) | ACT-23 | 1 | 9,1 % | 100,0 % |
| **Total** | | **11** | **100 %** | |

Validación (`6.4.11`), Integración (`6.4.8`) y Aseguramiento de la calidad (`6.3.8`) concentran 7 de las 11 actividades con holgura cero (63,7 % del conteo de ruta crítica). De forma transversal, Evaluación y control del proyecto (`6.3.2`) controla el cumplimiento de hitos y desvíos en toda la cadena crítica.

## 2. Selección consolidada (mínimo 3, principio de Pareto)

A partir de las tres tablas anteriores, seleccione un mínimo de tres (3) procesos que podrían representar la causa raíz de un posible fallo de calidad, cronograma o riesgo.

| Proceso | Relacionado con (calidad / riesgos / ruta crítica) | Justificación de la selección |
|---|---|---|
| [Integración (6.4.8)](07d-Proceso-Integracion) | Riesgos, calidad y ruta crítica | En la tabla 1.2, 6.4.8 es el proceso donde nace la causa de 4 de los 12 riesgos de la línea base (RSG-01, RSG-03, RSG-05 y RSG-10), un 33 %, y es el primero del conteo de riesgos. También origina 2 RNF en la tabla 1.1 (RNF-02 y RNF-10) y 2 actividades críticas en la tabla 1.3 (ACT-09 y ACT-15), así que aparece en las tres dimensiones y es el primero del conteo conjunto, con 8 de 35 marcas (23 %). Esos fallos aparecen al unir la plataforma con servicios que la consultora no controla (RI-01 a RI-04); los cuatro riesgos suman el 46 % del VME e incluyen los dos únicos riesgos Críticos. |
| [Definición de la arquitectura (6.4.4)](07c-Proceso-Arquitectura) | Calidad y riesgos | En la tabla 1.1, 6.4.4 es el proceso donde nace la causa de 4 de los 12 RNF (RNF-01, RNF-05, RNF-11 y RNF-12), un 33 %, y es el primero del conteo de calidad. En la tabla 1.2 también origina RSG-07 (protección de datos, Alto). El rendimiento, la escalabilidad y la privacidad se deciden antes de construir y se corrigen caro después. |
| [Evaluación y control del proyecto (6.3.2)](07e-Proceso-Evaluacion-Control-Proyecto) | Ruta crítica | En la tabla 1.3, 6.3.2 es causa directa de cierre en `ACT-23` (1 de 11 actividades críticas, 9,1 %) y actúa como control transversal en los 6 hitos (`H1` a `H6`). Al tener cuatro incrementos encadenados (`v1` a `v4`) en 26 semanas y 11 actividades con holgura cero, detectar tarde o no corregir un desvío en un incremento arrastra el retraso hasta el cierre y compromete la entrega final. |

> Por cada proceso de esta tabla, cree una página de caracterización a partir del molde [[07b-Molde-Caracterizacion-Proceso]] — cree una página nueva (Wiki → New Page) con el nombre `07c-Proceso-<Nombre>` (luego `07d-Proceso-<Nombre>`, y así sucesivamente) y copie en ella el contenido del molde y enlácela desde esta tabla y desde `_Sidebar.md`.
