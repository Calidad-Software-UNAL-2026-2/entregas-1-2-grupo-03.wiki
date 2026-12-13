# Paso 4.4 — Modelo de Ciclo de Vida

_Definición formal del modelo de ciclo de vida del proyecto, a partir del
mapa de procesos del Paso 3 ([03a](03a-Mapa-Procesos-Caracterizacion) y `docs/mapa-procesos.md`)._

## Modelo seleccionado

**Modelo incremental**, con una fase de inicio, cuatro incrementos liberados a producción y una fase de validación y entrega final. Dentro de cada incremento los procesos clave se ejecutan en flujo único, uno tras otro. Por eso el mapa de procesos se genera con el workflow `mapa-procesos-flujo-unico.yml`.

El "enfoque ágil" del enunciado (§3) se aplica dentro de cada incremento. El trabajo se divide en iteraciones cortas, de una a dos semanas según la duración del incremento. En cada iteración se diseñan, implementan, integran y verifican (6.4.5, 6.4.7, 6.4.8 y 6.4.9) un subconjunto de los RF del incremento, priorizados con RenewPower. La validación y la transición (6.4.11 y 6.4.10) se hacen una sola vez, al cerrar el incremento.

En este proyecto, "incremento mayor" (RNF-07) e "iteración mayor" (RNF-04) significan lo mismo: cada uno de los cuatro incrementos que cierra con una versión liberada (v1 a v4).

<img width="2041" height="976" alt="04-ciclo-vida" src="https://github.com/user-attachments/assets/d16c80fd-aa08-4ccd-b19d-a35e9640ee45" />


## Orden y relación entre los procesos seleccionados

**Fase de inicio (semanas 1 a 3, indicativas).** Se ejecutan una vez para todo el producto los primeros procesos clave: definición de necesidades y requisitos de los interesados (6.4.2), definición de requisitos del software (6.4.3) y definición de la arquitectura (6.4.4). El resultado es la línea base de requisitos y la arquitectura de toda la plataforma. En esta fase también se monta la infraestructura (6.2.2) y se hace la prueba de concepto con las APIs de los dos fabricantes. La arquitectura se fija antes de construir porque la ingesta de telemetría, la pasarela y los RNF de rendimiento y disponibilidad afectan a todos los módulos.

**Cada incremento (1 a 4).** Repite la cadena de procesos clave sobre los módulos que le tocan:

1. **6.4.2 y 6.4.3:** se refinan los requisitos del incremento con lo que dejaron la validación y la operación anteriores. Un cambio a la línea base pasa por control de cambios (6.3.5 y 6.3.2).
2. **6.4.4:** solo se ajusta la arquitectura si el incremento la toca, por ejemplo la ingesta de lecturas en el incremento 3.
3. **6.4.5, 6.4.7, 6.4.8 y 6.4.9:** diseño, implementación, integración y verificación, iteración por iteración.
4. **6.4.11:** validación en el entorno de pruebas. RenewPower hace las pruebas de aceptación, se aplica la prueba SUS con al menos 10 usuarios representativos y se firma el acta de aceptación del incremento.
5. **6.4.10:** solo lo aceptado se libera a producción.
6. **6.4.12 y 6.4.13:** desde esa liberación, la consultora opera la parte técnica y corrige los errores en producción con los plazos de RNF-09, sin esperar al incremento siguiente. Esto sigue hasta el cierre del proyecto.

El orden de procesos en `docs/mapa-procesos.md` organiza su descripción y generación, no representa dependencias temporales. Operación y mantenimiento empiezan con la liberación de v1 y continúan en paralelo con los incrementos siguientes hasta el cierre.

La validación va antes de la transición para que el cliente acepte cada entrega antes de que llegue a sus usuarios. Así el acta del contrato (Paso 8) tiene un momento claro. La satisfacción de los usuarios reales (RF-36) se mide después, en operación. Lo que dejan la validación, la operación y el mantenimiento es la entrada de 6.4.2 del incremento siguiente. Esa retroalimentación es lo que hace que el modelo sea incremental y no una cascada repetida.

| Incremento | Semanas (indicativas) | Módulos y RF | Por qué en ese orden |
|---|---|---|---|
| 1 — Explorar y registrarse | 4 a 8 | MOD-08, MOD-01 y RF-30, RF-34, RF-35, RF-33 (14 RF) | El comparador y el registro son lo primero que ve un inversor. Liberarlos en el segundo mes da más de cuatro meses para acercarse a los 500 usuarios activos. El soporte y el análisis de uso salen desde la primera liberación, porque RNF-08 y RNF-09 se miden con ellos y RenewPower necesita saber desde el principio si va camino a la meta. Los indicadores de RF-33 sobre módulos posteriores (pagos, alertas) se muestran cuando esos módulos se liberan. |
| 2 — Comprar e instalar | 9 a 14 | MOD-04, MOD-05 sin RF-05, y RF-32, RF-41, RF-38, RF-36 (12 RF) | Cierra el flujo principal del enunciado (§4): elegir, pagar e instalar. Incluye la primera auditoría de seguridad, que coincide con el primer trimestre y con la llegada de los pagos. |
| 3 — Seguir y alertar | 15 a 20 | MOD-02, MOD-07 y RF-05 (9 RF) | Necesita instalaciones activadas (RF-06, incremento 2). Es la integración más riesgosa (RSG-01); la prueba de concepto de la fase de inicio la anticipa. Las primeras compras se abren en la semana 14 y una instalación tarda semanas en conectarse, así que en estas semanas habrá pocas instalaciones activas. Por eso la prueba de carga de RNF-05 usa el simulador de lecturas, y la validación usa instalaciones piloto y lecturas históricas cargadas por archivo. Ese bajo número de instalaciones activas es un riesgo que debe recoger el Paso 5. |
| 4 — Financiar y asesorar | 21 a 23 | MOD-03 y RF-31 (6 RF) | Depende de que RenewPower firme acuerdos con entidades financieras, una negociación comercial que toma tiempo. Mientras tanto, la compra con pago directo (incremento 2) ya funciona. |
| Validación y entrega final | 24 a 26 | Ninguno nuevo | Aceptación final, segunda auditoría de seguridad (segundo trimestre), manuales, capacitación y transferencia. |

Las semanas son una distribución inicial para verificar que el modelo cabe en seis meses. Las fechas definitivas salen del PERT y la ruta crítica del Paso 6.

**Procesos estratégicos y de apoyo.** No forman parte de la cadena. Acompañan todo el ciclo:

- **Suministro (6.1.2):** abre el proyecto con el contrato y lo cierra con el acta de entrega final. Cada incremento termina con un acta parcial.
- **Planificación (6.3.1):** se ejecuta en la fase de inicio y se ajusta al cierre de cada incremento.
- **Evaluación y control (6.3.2):** revisa el avance al cierre de cada iteración y de cada incremento.
- **Gestión de riesgos (6.3.4):** se revisa en esos mismos puntos.
- **Gestión de decisiones (6.3.3):** se activa cuando surge una decisión abierta.
- **Procesos de apoyo (6.2.2, 6.3.5 a 6.3.8):** corren en paralelo a todos los incrementos. Cada liberación es una versión controlada (v1 a v4), y la medición y el aseguramiento de la calidad emiten su informe en cada cierre.

## Justificación

- **Lo pide el enunciado.** §3 fija un "enfoque ágil que permitirá realizar entregas incrementales". Una cascada entregaría todo al sexto mes y lo contradice.
- **La meta de negocio exige usuarios desde temprano.** Captar 500 usuarios activos en seis meses (§3) no es posible si la plataforma sale al final. Con el modelo incremental, la primera versión está en producción en la semana 8, y la meta se mide desde ese día.
- **El dominio tiene un orden natural.** No se puede hacer seguimiento a una instalación que no se ha comprado ni activado. Por eso el orden de los incrementos sigue el recorrido del cliente: comparar, comprar e instalar, hacer seguimiento.
- **Adelantar lo riesgoso sin desordenar el valor.** La integración con los fabricantes es el mayor riesgo técnico. No se adelanta el módulo entero, porque no tendría instalaciones que medir, pero su prueba de concepto sí va en la fase de inicio. Toma del modelo en espiral la idea de atacar el riesgo pronto, sin su costo de ciclos de prototipo completos.
- **La licitación necesita un alcance cerrado y estimable.** Un modelo puramente iterativo, sin alcance fijo por entrega, no permite contar puntos de función por incremento ni pactar entregables y penalizaciones en el contrato (Paso 8). El incremental sí, porque cada incremento tiene sus RF asignados.
- **No se eligió un modelo paralelo.** No hay ramas de trabajo independientes, como el hardware frente al software de un proyecto IoT. La plataforma lee datos de inversores ya existentes por sus APIs, y el equipo de ocho personas (`06a`) trabaja sobre una sola base de código.
- **Las métricas de calidad tienen dónde medirse.** RNF-07 pide la prueba SUS al cierre de cada incremento y RNF-06 una auditoría por trimestre. El modelo da un punto fijo para cada medición.
