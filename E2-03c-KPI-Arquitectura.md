# Entrega 2 · Paso 3 — KPI del proceso crítico: Definición de la arquitectura (ISO/IEC/IEEE 12207:2017, 6.4.4)

> **Tipo de documento:** página de trabajo del equipo, creada a partir del molde [[E2-03a-Molde-KPI-Proceso]].

---

## 1. Identificación del proceso
- **Proceso:** Definición de la arquitectura (ISO/IEC/IEEE 12207:2017, 6.4.4)
- **Caracterización en la Entrega 1:** [[07c-Proceso-Arquitectura]]
- **Por qué fue crítico:** en [[07a-Aplicacion-Normativa]] es el primer proceso del conteo de calidad: ahí nacen 4 de los 12 RNF (RNF-01, RNF-05, RNF-11 y RNF-12, el 33 %). También nace el riesgo RSG-07 y la actividad de ruta crítica ACT-02, que abre el proyecto (H1).

## 2. Objetivo GQM
> Objetivo: Analizar el proceso de Definición de la arquitectura con el propósito de controlarlo con respecto a la cobertura de los RNF que impulsan la arquitectura y a la estabilidad de sus decisiones, desde el punto de vista del líder técnico y de QA, en el contexto del proyecto RenewPower.

## 3. Preguntas
| # | Pregunta | Origen (RNF, riesgo o actividad, con `#NN`) |
|---|---|---|
| P1 | ¿Cada RNF que impulsa la arquitectura tiene una decisión registrada y una forma de verificarla antes de construir? | RNF-01 (#43), RNF-05 (#47), RNF-11 (#53), RNF-12 (#54), RSG-07 (#94) |
| P2 | ¿Cuánto trabajo se rehace porque una decisión de arquitectura no se sostuvo? | RNF-01 (#43), RSG-07 (#94) |
| P3 | ¿La arquitectura y la prueba de concepto se cierran en la fecha del plan? | ACT-02 (#64) |

## 4. KPI
| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| KPI-1 RNF impulsores con decisión registrada y verificable | P1 | X = A/B × 100. A = RNF impulsores con un ADR aprobado por *pull request* que nombra el elemento que lo atiende y el criterio con que se verificará. B = RNF impulsores de la arquitectura que nombra 07c (6.4.4.3 a) 1)): 6 (RNF-01, 03, 05, 06, 11 y 12). Son más que los 4 que nacen en este proceso según 07a, porque RNF-03 y RNF-06 nacen en otros procesos pero también condicionan la arquitectura. Dato: carpeta de ADR del repositorio (práctica nueva que propone el Paso 5; 07c solo dice que la decisión y su motivo se registran en 6.3.3), revisada por QA.  Corte: al cerrar ACT-02 (H1) y en la concordancia de cada incremento. | Razón (%) | 100 % en H1 | < 100 % al cerrar H1 | Con 6 RNF impulsores, uno sin decisión es el 17 % de los impulsores sin dueño. RSG-07 nace precisamente de no decidir dónde se guardan y cifran los datos. Por eso meta y umbral coinciden. |
| KPI-2 Retrabajo arquitectónico | P2 | X = A/B × 100. A = horas registradas en issues con la etiqueta `retrabajo:arquitectura` (cambios por una decisión de arquitectura que no se sostuvo: ADR reemplazado, iteración de optimización). B = horas totales registradas en el incremento. Dato: campo de horas del Project. Corte: al cerrar cada incremento. | Razón (%) | ≤ 5 % | > 10 % | 07c ya prevé una iteración de optimización si el p95 llega a 2 s en la prueba de ACT-16, así que algo de retrabajo es esperable. Una iteración de una semana para 2 personas en un incremento de unas 6 semanas para los 8 integrantes del equipo (06b) es cerca del 4 %. La meta pide decisiones que se sostengan; el umbral marca que ya hubo más de una iteración de corrección. |
| KPI-3 Desviación de ACT-02 | P3 | X = fecha real de cierre de ACT-02 − fecha planeada, en días hábiles. Dato: *Roadmap* y cronograma de 06a. Corte: semanal durante las 3 semanas de ACT-02. | Intervalo (días) | 0 días | > 2 días hábiles | ACT-02 está en la ruta crítica y abre el proyecto: cada día de retraso mueve todo el cronograma. Se usa el mismo margen de 2 días que en Integración para tener un criterio uniforme entre los procesos. |
