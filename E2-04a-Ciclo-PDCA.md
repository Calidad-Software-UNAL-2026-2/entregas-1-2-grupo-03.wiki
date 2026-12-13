# Entrega 2 · Paso 4a — Ciclo PDCA

> **Tipo de documento:** página de trabajo del equipo. Todo el Paso 4 se documenta en esta página.
>
> Se simula **un (1) ciclo PDCA** sobre uno de los procesos críticos del Paso 3, elegido por el equipo, y se documenta directamente en esta página. El resultado del ciclo queda a criterio del equipo: un ciclo que no alcanza la meta también es válido.

---

## 0. Disparo

- **Proceso crítico elegido y por qué:** Integración (6.4.8), [[E2-03b-KPI-Integracion]]. Es el proceso con más peso en el Pareto de [[07a-Aplicacion-Normativa]]: concentra los dos riesgos Críticos (RSG-01 #88 y RSG-03 #90), el 46 % del VME y dos actividades de la ruta crítica. Un ciclo de mejora aquí protege más valor que en cualquier otro proceso.
- **Momento del cronograma en que ocurre:** semana 17, incremento 3, durante ACT-15 Alertas y mantenimiento (#77), que está en la ruta crítica hacia H4.
- **KPI que cruzó su umbral de alerta:** KPI-1 Pruebas E2E de integración aprobadas en la primera ejecución.
- **Qué pasó:** uno de los dos fabricantes de inversores publicó una versión nueva de su API que cambió el campo de energía de Wh a kWh y el formato de la marca de tiempo. Las pruebas E2E de lectura empezaron a fallar el martes y el miércoles, y el equipo las relanzó pensando que eran fallas pasajeras del *sandbox*. El jueves, en la revisión de interfaces que prevé 07d, se identificó el cambio de la API; para entonces el panel de pruebas ya mostraba una generación 1.000 veces menor y el motor de RF-03 disparaba falsas alertas de bajo rendimiento. Como la prueba llevaba dos días seguidos fallando, se cumplió el disparador de RSG-01. El control de 07d funcionó, pero dos días después del cambio.
- **Valor observado del KPI (línea base del ciclo):** valores diarios de la semana 17: lunes 100 % (12/12), martes 75 % (9/12), miércoles 67 % (8/12), jueves 75 % (9/12) y viernes 75 % (9/12). En la semana, 78 % (47 de 60 ejecuciones aprobadas en la primera corrida).
- **Umbral de alerta del KPI:** valor diario < 95 % durante 2 días hábiles seguidos. Se cruzó el miércoles.
- **Por qué es una señal real de desviación y no una variación normal:** en las semanas 12 a 16 el KPI estuvo entre 96 % y 99 %. La caída no es ruido: las fallas se concentran en una sola integración (fabricante B), se repiten en todas las corridas desde el mismo día y coinciden con el disparador de RSG-01 que fija 07d (la prueba falla dos días seguidos). Además, el defecto llegó a la lógica de alertas, que es el riesgo Crítico RSG-03.

## 1. Planificar

### 1.1 Diagrama de Ishikawa

![Ishikawa — caída de las pruebas E2E de integración](https://raw.githubusercontent.com/wiki/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-03/img/E2-04-ishikawa.png)

Efecto: **KPI-1 de Integración en 78 % (umbral 95 %)**.

| Categoría | Causa | Explicación |
|---|---|---|
| Personas | Nadie es responsable de seguir los cambios de las API de los fabricantes | El líder técnico por integración (respuesta a RSG-10) se definió para construir, no para vigilar las versiones del proveedor después de integrar. |
| Personas | Poca experiencia en integraciones energéticas (RSG-10) | El equipo no reconoció que un salto de 1.000 veces en la generación era un cambio de unidades. |
| Proceso | Las fallas E2E se relanzan sin analizarlas | No hay una regla que diga cuándo una falla del *pipeline* se trata como defecto y cuándo como ruido; se perdieron dos días. |
| Proceso | El contrato de datos existe, pero se verifica a mano y por periodos | 07d define un contrato de datos versionado por cada RI-xx y una revisión de interfaces que detecta los cambios, sin fijar su periodicidad. En este ciclo se supone que esa revisión es manual y se hace en fechas fijas (al empezar cada incremento y en la revisión semanal); nada ejecuta el contrato contra la API real entre una revisión y otra, así que el cambio se detectó dos días tarde. |
| Herramientas | Las pruebas E2E prueban el flujo completo, no el formato | Cuando fallan, no dicen qué campo cambió; el diagnóstico es manual. |
| Herramientas | El simulador de ACT-16 usa el formato viejo | Las pruebas con el simulador seguían pasando y daban una falsa sensación de seguridad. |
| Proveedor (entorno) | El fabricante B publica cambios sin aviso formal | Lo anuncia solo en un *changelog* público; RenewPower no tiene un acuerdo de aviso previo con él. |
| Medición | La validación de rango solo atrapa valores imposibles | La ingesta rechaza lecturas negativas, duplicadas o por encima del máximo físico (07d), pero una lectura 1.000 veces menor es "posible": entra como válida y la interpreta el motor de alertas como bajo rendimiento. |

### 1.2 Cinco porqués

Causas seleccionadas del Ishikawa: "el contrato de datos se verifica a mano y por periodos" y "nadie es responsable de seguir los cambios".

| # | ¿Por qué? | Respuesta |
|---|---|---|
| 1 | ¿Por qué cayó el KPI-1 a 78 %? | Porque las pruebas E2E con el fabricante B fallaron en casi todas las corridas desde el martes. |
| 2 | ¿Por qué fallaron? | Porque el fabricante cambió las unidades y el formato de la hora de su API, y la ingesta siguió leyendo con el formato anterior. |
| 3 | ¿Por qué la ingesta no detectó el cambio? | Porque su validación de rango solo rechaza valores imposibles, y una lectura en kWh leída como Wh sigue siendo un valor posible. El control que sí podía detectarlo, el contrato de datos, no se ejecutó ese día. |
| 4 | ¿Por qué el contrato no se ejecutó ese día? | Porque en 07d el contrato se verifica en la revisión de interfaces, que en este ciclo se supone manual y periódica (07d no fija su periodicidad); entre una revisión y otra lo único automático es la prueba E2E del flujo completo, que dice que algo falló pero no qué. |
| 5 | ¿Por qué solo se verifica a mano? | Porque el plan de RSG-01 se diseñó como respuesta (carga por archivo cuando el cambio ya ocurrió) y no como detección temprana: no se definió una verificación automática del contrato ni un responsable de seguir las versiones de cada API entre revisiones. |

### 1.3 Hipótesis de causa raíz

Las dos causas se agrupan en una sola hipótesis: **el control de cambios de las API externas es manual y periódico**. RSG-01 (#88) reconoce que las API cambian, pero (a) el contrato de datos de 07d no es una prueba automática, así que un cambio de formato se detecta en la siguiente revisión y no cuando ocurre, y (b) nadie es dueño de seguir los anuncios de cada proveedor entre revisiones. Si se corrige esa causa, el KPI-1 debería volver a su nivel normal (96 % a 99 % en las semanas 12 a 16), porque la caída por debajo de ese nivel en la semana 17 se debe toda al cambio detectado tarde. El 1 % a 4 % de fallas que ya había antes viene de otra causa (la lentitud del *sandbox* de la pasarela, RSG-05) y este ciclo no lo ataca. Las demás causas (relanzar sin analizar, el simulador desactualizado) son consecuencias de la misma demora en la detección.

### 1.4 Plan de acción

| Acción | Responsable | Plazo |
|---|---|---|
| Contención: activar el plan de RSG-01 de 07d (el fabricante B pasa a carga diaria por archivo, RNF-02 degradado y usuario informado), corregir el adaptador y reprocesar las lecturas afectadas | Líder técnico de integración; aviso a Juan José como dueño de RSG-01 | Semana 17 (viernes) |
| Convertir el contrato de datos versionado de cada RI-xx en una prueba de contrato automática (fabricantes A y B, pasarela, notificaciones e irradiancia): campos, tipos, unidades y formato de hora; correrla en cada *merge* y cada noche contra el *sandbox* | Desarrollador back end + QA | Semana 18 (piloto solo con el fabricante B) y semana 19 (las 5 API) |
| Agregar a la validación de rango de la ingesta una verificación de plausibilidad: la generación de la lectura frente a la esperada por la irradiancia (RI-04) y la potencia instalada; si difiere más de 10 veces, se marca como sospechosa y no dispara alertas | Desarrollador back end | Semana 18 |
| Asignar un responsable por API que se suscriba al *changelog* del proveedor y revise los cambios en la revisión semanal | Gerente del proyecto | Semana 18 |
| Regla del *pipeline*: una falla E2E que se repite 2 veces se abre como issue `defecto:interfaz` y no se relanza | QA | Semana 18 |
| Actualizar el simulador de ACT-16 para que genere lecturas con los formatos vigentes de los dos fabricantes | Desarrollador back end | Semana 19 |

- **Valor del KPI que se espera alcanzar:** valor diario ≥ 95 % todos los días desde la semana 19 (salir de la alerta) y ≥ 98 % cada día de la semana 20 (meta).

## 2. Hacer

El viernes de la semana 17 se activó la contingencia de RSG-01: el fabricante B pasó a carga diaria por archivo durante el fin de semana, se corrigió el adaptador y el lunes volvió la carga cada 15 minutos; las lecturas de tres días se reprocesaron. En la semana 18 el piloto de pruebas de contrato se hizo solo con el fabricante B: 14 verificaciones (campos, unidades, zona horaria, rango). La regla de "dos fallas = issue" y la verificación de plausibilidad entraron el mismo día. En la semana 19 las pruebas de contrato se extendieron a las otras 4 API.

Desviaciones: el *sandbox* de la pasarela limita las llamadas nocturnas, así que su prueba de contrato quedó en una corrida cada 6 horas en vez de cada *merge*. La actualización del simulador se hizo en la semana 19, como estaba planeada, pero ACT-16 (#78) tiene solo 0,5 días de holgura y cierra en la semana 19 junto con ACT-15, que es crítica, y el ingeniero DevOps no tenía horas libres: se cubrió con 4 horas extra para no consumir la holgura ni arriesgar H4. Ese costo (4 h × COP 142.361, la tarifa del ingeniero DevOps en 06b = COP 569.444) sale de la reserva de contingencia de RSG-01.

## 3. Verificar

| Línea base | Meta | Valor nuevo (simulado) |
|---|---|---|
| 78 % en la semana 17 (diario mínimo 67 %) | ≥ 98 % | Semana 19: 93 % (dos días por debajo de 95 %) · Semana 20: 97 % (todos los días entre 95 % y 98 %) |

- **Comparación con la línea base y con la meta:** el plan **no se cumplió en la semana 19**: se esperaba salir de la alerta y el lunes y martes siguieron por debajo de 95 %, porque las pruebas de contrato de las otras 4 API entraron a mitad de semana y dos de ellas fallaron al principio por diferencias del contrato ya conocidas, que hubo que ajustar. En la semana 20 el KPI salió de la alerta (ningún día por debajo de 95 %) y el agregado semanal quedó en 97 %, 19 puntos sobre la línea base, pero ningún día llegó a la meta del 98 %.
- **¿Se confirma la hipótesis?** Sí, en lo principal. En la semana 20 el fabricante A también cambió un campo opcional; la prueba de contrato lo detectó en la corrida nocturna, antes de cualquier E2E, y se corrigió en medio día. Ninguna falla de la semana 20 vino de un cambio de formato no detectado. El 3 % que falta para el 100 % son fallas de la E2E de pago cuando el *sandbox* de la pasarela responde lento, el mismo nivel de las semanas 12 a 16: esa causa (RSG-05) existía antes del ciclo y no la ataca esta causa raíz.

## 4. Actuar

La mejora es **parcial**: el KPI salió de la alerta, pero no alcanzó la meta del 98 %. Como la causa raíz analizada (cambios de formato no detectados) sí quedó controlada, se estandariza:

| Artefacto | Cambio que se estandariza |
|---|---|
| [07d-Proceso-Integracion](07d-Proceso-Integracion) (definición del proceso) | El contrato de datos versionado de cada RI-xx pasa de documento a prueba automática que corre en cada *merge* y cada noche; un cambio de formato detectado se abre como issue `defecto:interfaz` antes de tocar el código. La validación de la ingesta suma la verificación de plausibilidad. |
| [08a-PMP](08a-PMP) §8 (procesos de soporte, aseguramiento de la calidad) | Pruebas de contrato y verificación de plausibilidad en la ingesta como parte de la estrategia de verificación. |
| [08a-PMP](08a-PMP) §6 (evaluación y control) | La revisión semanal incluye los *changelog* de los proveedores, cada uno con un responsable. |
| Registro de riesgos, RSG-01 (#88) | Se agrega a la respuesta: prueba de contrato y seguimiento del *changelog* como control preventivo. |
| Práctica del equipo | Regla del *pipeline*: "dos fallas iguales = issue; no se relanza". |

Como el KPI no llegó a la meta del 98 %, se registra también:

- **Lección aprendida:** una prueba de punta a punta dice *que* algo falló pero no *qué*; las dependencias externas necesitan pruebas de contrato que fallen primero y con el campo exacto.
- **Siguiente ciclo propuesto:** sobre la falla residual de la pasarela (RSG-05 #92). Hipótesis: la prueba E2E de pago depende del tiempo de respuesta del *sandbox*. Acción candidata: separar la E2E de pago en una prueba con la pasarela simulada (en cada *merge*) y una real con el *sandbox* (cada noche), y medir otra vez el KPI-1 durante dos semanas.
