# Paso 7a — Aplicación Normativa: Identificación y Selección de Procesos

## 1. Identificación de procesos involucrados

Identifique qué procesos del ciclo de vida del proyecto (caracterizados en [[03a-Mapa-Procesos-Caracterizacion]]) están involucrados en la gestión de calidad, riesgos y ruta crítica. Complete las tres tablas siguientes.

### 1.1 Procesos vs. requisitos de calidad (no funcionales)

| Proceso del ciclo de vida | ¿Está involucrado en la gestión de requisitos de calidad? (Cuál/Cuáles Requisitos) | Cómo se involucra |
|---|---|---|
| | | |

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

| Proceso del ciclo de vida | ¿Está involucrado en la ruta crítica del cronograma? (Cuál/Cuáles Actividades) | Cómo se involucra |
|---|---|---|
| | | |

## 2. Selección consolidada (mínimo 3, principio de Pareto)

A partir de las tres tablas anteriores, seleccione un mínimo de tres (3) procesos que podrían representar la causa raíz de un posible fallo de calidad, cronograma o riesgo.

| Proceso | Relacionado con (calidad / riesgos / ruta crítica) | Justificación de la selección |
|---|---|---|
| [Integración (6.4.8)](07d-Proceso-Integracion) | Riesgos | En la tabla 1.2, 6.4.8 es el proceso donde nace la causa de 4 de los 12 riesgos de la línea base (RSG-01, RSG-03, RSG-05 y RSG-10), un 33 %, y es el primero del conteo de riesgos. Esos riesgos aparecen al unir la plataforma con servicios que la consultora no controla (RI-01, RI-02 y RI-04), suman el 46 % del VME e incluyen los dos únicos riesgos Críticos. |

> Por cada proceso de esta tabla, cree una página de caracterización a partir del molde [[07b-Molde-Caracterizacion-Proceso]] — cree una página nueva (Wiki → New Page) con el nombre `07c-Proceso-<Nombre>` (luego `07d-Proceso-<Nombre>`, y así sucesivamente) y copie en ella el contenido del molde y enlácela desde esta tabla y desde `_Sidebar.md`.
