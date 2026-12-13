# Entrega 2 · Paso 3 — KPI del proceso crítico: Integración (ISO/IEC/IEEE 12207:2017, 6.4.8)

> **Tipo de documento:** página de trabajo del equipo, creada a partir del molde [[E2-03a-Molde-KPI-Proceso]].

---

## 1. Identificación del proceso
- **Proceso:** Integración (ISO/IEC/IEEE 12207:2017, 6.4.8)
- **Caracterización en la Entrega 1:** [[07d-Proceso-Integracion]]
- **Por qué fue crítico:** en [[07a-Aplicacion-Normativa]], Integración es el primer proceso del conteo de riesgos: ahí nacen RSG-01, RSG-03, RSG-05 y RSG-10, que incluyen los dos únicos riesgos Críticos y el 46 % del VME (COP 60.200.000 de COP 130.600.000). Además, ahí nacen RNF-02 y RNF-10 y dos actividades de la ruta crítica (ACT-09 y ACT-15).

## 2. Objetivo GQM
> Objetivo: Analizar el proceso de Integración con el propósito de controlarlo con respecto a la estabilidad de las interfaces externas (fabricantes, pasarela de pagos, notificaciones e irradiancia) y al cumplimiento de sus puntos de control, desde el punto de vista del líder técnico, en el contexto del proyecto RenewPower (26 semanas, 4 incrementos).

## 3. Preguntas
| # | Pregunta | Origen (RNF, riesgo o actividad, con `#NN`) |
|---|---|---|
| P1 | ¿Las integraciones con las API externas siguen funcionando cada vez que se integra código nuevo, o se rompen sin que el equipo lo note a tiempo? | RSG-01 (#88), RSG-05 (#92), RNF-02 (#44) |
| P2 | ¿Cuántos defectos de interfaz (formato, unidades, hora, duplicados) se escapan de la integración y los encuentra una etapa posterior? | RSG-03 (#90), RNF-10 (#52) |
| P3 | ¿Los puntos de control de integración de la ruta crítica se cumplen en la fecha del plan? | ACT-09 (#71), ACT-15 (#77), RSG-10 (#97) |

## 4. KPI
| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| KPI-1 Pruebas E2E de integración aprobadas en la primera ejecución | P1 | X = A/B × 100. A = ejecuciones de la suite E2E de integración (lectura de los dos fabricantes, pago en el *sandbox*, envío de la notificación) aprobadas sin reintentos en el día. B = ejecuciones del día (una por cada *merge* a la rama principal más la nocturna). Dato: historial del pipeline de CI (GitHub Actions). Corte: diario (cada día hábil); en la revisión semanal de 6.3.2 se presentan los valores diarios y el agregado de la semana como resumen. | Razón (%) | ≥ 98 % cada día | Valor diario < 95 % durante 2 días hábiles seguidos | El umbral sale de 07d: si fallan más del 5 % de las pruebas E2E de pago se activa el plan de RSG-05, y el disparador de RSG-01 es que la prueba falle dos días seguidos. La meta deja margen para fallas ajenas al código (caída del *sandbox*). |
| KPI-2 Defectos de interfaz escapados | P2 | X = A/B × 100. A = defectos de interfaz (formato, unidades, zona horaria, lecturas duplicadas o faltantes, *webhook* de pago) encontrados en validación (6.4.11) o en producción. B = total de defectos de interfaz encontrados en el incremento, sin importar dónde. Dato: issues con la etiqueta `defecto:interfaz` y el campo "fase de detección". Corte: al cerrar cada incremento. | Razón (%) | ≤ 10 % | > 20 % | Las falsas alertas (RSG-03, Crítico) nacen de defectos de interfaz que pasan la integración; cuanto más tarde se detectan, más caro es corregirlos. 10 % es una decisión del equipo: como mucho 1 de cada 10 defectos de interfaz se escapa; el doble indica que la estrategia de pruebas de integración no está funcionando. |
| KPI-3 Desviación del punto de control de integración | P3 | X = fecha real − fecha planeada, en días hábiles, del punto de control de integración de cada incremento (en v2, el flujo de pago de ACT-09 en el *sandbox*; en v3, la alerta de ACT-15 con el simulador de ACT-16). Dato: *Roadmap* del Project y cronograma de 06a. Corte: en cada hito. | Intervalo (días; negativo = adelantado) | 0 días | > 2 días hábiles | ACT-09 y ACT-15 tienen holgura cero: cada día de retraso mueve H3 o H4. 2 días es el margen que se puede recuperar dentro de la semana sin mover el hito (07d pide las credenciales del *sandbox* 5 días hábiles antes de ACT-09; si se pierden más de 2, ya no hay tiempo de recuperar). |
