# Entrega 2 · Paso 3 — KPI del proceso crítico: Evaluación y control del proyecto (ISO/IEC/IEEE 12207:2017, 6.3.2)

> **Tipo de documento:** página de trabajo del equipo, creada a partir del molde [[E2-03a-Molde-KPI-Proceso]].

---

## 1. Identificación del proceso
- **Proceso:** Evaluación y control del proyecto (ISO/IEC/IEEE 12207:2017, 6.3.2)
- **Caracterización en la Entrega 1:** [[07e-Proceso-Evaluacion]]
- **Por qué fue crítico:** en [[07a-Aplicacion-Normativa]] §1.3 controla toda la ruta crítica (las 11 actividades con holgura cero) y es el proceso donde nace la causa de ACT-23 (acta de entrega y transferencia, H6). Además controla el riesgo RSG-09, de cambios de alcance.

## 2. Objetivo GQM
> Objetivo: Analizar el proceso de Evaluación y control del proyecto con el propósito de controlarlo con respecto al cumplimiento del cronograma y del presupuesto y a la rapidez con que se corrigen las desviaciones, desde el punto de vista del gerente del proyecto, en el contexto del proyecto RenewPower (26 semanas, 6 hitos).

## 3. Preguntas
| # | Pregunta | Origen (RNF, riesgo o actividad, con `#NN`) |
|---|---|---|
| P1 | ¿El avance real sigue la curva S planeada? | ACT-23 (#85), ruta crítica de 07a §1.3 |
| P2 | ¿El costo real se mantiene dentro de lo presupuestado para el trabajo hecho? | Presupuesto y curva S de 06b, ACT-23 (#85) |
| P3 | ¿Las acciones correctivas que se abren en la revisión semanal se cierran a tiempo? | RSG-09 (#96), ACT-15 (#77) (ejemplo de 07e) |

## 4. KPI
| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| KPI-1 Índice de desempeño del cronograma (SPI) | P1 | X = EV/PV. PV = valor planeado acumulado a la semana, tomado de la curva S de [06b](06b-Presupuesto-Curva-S). EV = suma del presupuesto de las actividades terminadas más la fracción de las que están en curso (0 %, 50 % o 100 %, según su estado en el Project). Dato: Project y 06b. Corte: semanal. | Razón | ≥ 0,95 | < 0,90 | La E1 no definió valor ganado; este KPI se construye sobre la curva S de 06b. La reserva de cronograma es de solo 3,8 días hábiles sobre 123 (06a, 06b), cerca del 3 %, así que la meta exige ir casi en línea con el plan (0,95 tolera el ruido de la regla 0/50/100). Por debajo de 0,90 el atraso acumulado ya es el triple de esa reserva y no se recupera sin acción correctiva. |
| KPI-2 Índice de desempeño del costo (CPI) | P2 | X = EV/AC. AC = costo real acumulado (horas registradas × tarifa por rol de 06b). EV igual que en KPI-1. Dato: horas del Project y tarifas de 06b. Corte: semanal. | Razón | ≥ 0,95 | < 0,90 | Con un CPI de 0,90 sostenido, el costo final se pasa en un 11 % (1/0,90), más que la reserva de gestión de 06b (10 % de la línea base, COP 95.741.166), que es lo único que cubre lo no identificado. Se usan los mismos cortes que el SPI para que ambos se lean juntos. |
| KPI-3 Tiempo de cierre de las acciones correctivas | P3 | X = mediana de (fecha de cierre − fecha de apertura), en días hábiles, de los issues con la etiqueta `accion-correctiva` cerrados en el periodo. Dato: issues del repositorio. Corte: semanal. | Razón (días) | ≤ 5 días hábiles | > 10 días hábiles | La revisión es semanal: una acción abierta un lunes debería estar cerrada para la revisión siguiente. Si pasan dos revisiones sin cerrarla, la desviación (por ejemplo, ACT-15 retrasada más de su desviación estándar PERT, el ejemplo de 07e) ya se comió la holgura del incremento. |
