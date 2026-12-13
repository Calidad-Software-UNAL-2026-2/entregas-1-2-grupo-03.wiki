# Entrega 2 · Paso 1a — Selección de características de calidad de producto

> **Tipo de documento:** página de trabajo del equipo. Complete la tabla de la sección 1 en esta misma página. La caracterización y las medidas de cada característica seleccionada **no** van aquí: se registran como issues `[CAR-XX]` y `[MED-XX]` (sección 2).

---

## 1. Selección (ISO/IEC 25010:2011)

Seleccione **como mínimo tres (3)** de las ocho características, teniendo en cuenta los RNF de la Entrega 1, el modelo verbal y su extensión. Justifique por qué se **incluye** cada característica seleccionada y por qué se **excluye** cada una de las restantes. Cuando la justificación se apoye en un RNF, escriba su número precedido de `#`.

| Característica | ¿Se incluye? (Sí / No) | Justificación | Issue `[CAR-XX]` |
|---|---|---|---|
| Adecuación funcional | Sí | Ningún RNF la nombra, pero el valor de la plataforma depende de que sus funciones den el resultado correcto: una alerta de bajo rendimiento (RF-03) calculada mal, o un comparador que filtra mal (RF-01), lleva al inversor o al usuario final a decisiones de compra o de mantenimiento equivocadas, y las falsas alertas son el riesgo Crítico RSG-03 (#90). Se registra como **necesidad implícita**: el levantamiento de la Entrega 1 no fijó un requisito de completitud ni de corrección funcional. | [CAR-01 #123](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-03/issues/123) |
| Eficiencia de desempeño | Sí | Es la característica con más RNF: #43 (acciones críticas en < 2 s), #44 (datos con ≤ 15 min de antigüedad), #47 (100 usuarios concurrentes) y #52 (alerta en ≤ 15 min). El "tiempo real" del modelo verbal (§3) es el núcleo del seguimiento de las instalaciones. | [CAR-02 #114](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-03/issues/114) |
| Compatibilidad | No | La interoperabilidad con la pasarela de pagos, los inversores y medidores, el servicio de notificaciones, la irradiancia y las entidades financieras ya está acotada como requisitos de interfaz (RI-01 a RI-05, [02e-Requisitos-Interfaz](02e-Requisitos-Interfaz)) y se controla en el proceso de Integración ([07d-Proceso-Integracion](07d-Proceso-Integracion)), que se mide con KPI de proceso en el Paso 3. Ningún RNF la pide y la plataforma no comparte entorno con otros productos (coexistencia). | — |
| Usabilidad | Sí | #46 (WCAG 2.1 AA) y el modelo verbal §5: "cualquier persona, independientemente de su nivel técnico". Además, los formularios de pago y de perfil energético necesitan protección contra errores de usuario (necesidad implícita). El SUS de #49 se trata como Satisfacción en el Paso 2, porque mide el efecto en el usuario y no una propiedad del producto. | [CAR-03 #101](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-03/issues/101) |
| Fiabilidad | Sí | #45 (99,5 % de disponibilidad mensual) y #50 (menos del 1 % de fallas reportadas al mes, modelo verbal §6). Sin datos disponibles, el seguimiento y las alertas pierden su sentido. | [CAR-04 #108](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-03/issues/108) |
| Seguridad | Sí | #48 (TLS ≥ 1.2 y auditorías), #53 (datos de pago) y #54 (datos personales bajo la Ley 1581 de 2012). Es la característica con mayor impacto legal y de confianza (RSG-04 #91, RSG-07 #94). | [CAR-05 #104](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-03/issues/104) |
| Mantenibilidad | Sí | El modelo verbal (§6) pide evaluar la mantenibilidad por "la cantidad de bugs reportados y el tiempo promedio de resolución", y #51 (RNF-09) lo concreta en plazos de corrección según la severidad. La ISO/IEC 25023 mide la modificabilidad justamente comparando el tiempo de las modificaciones con un tiempo esperado (MMd-1-G). Para RenewPower importa porque un error que impide pagar o ver el seguimiento cuesta ventas y confianza mientras no se corrige. | [CAR-06 #109](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-03/issues/109) |
| Portabilidad | No | Es una aplicación web que se usa desde el navegador; no se instala ni se migra entre plataformas dentro del alcance ([04b-Declaracion-Alcance](04b-Declaracion-Alcance)). El uso desde el celular queda cubierto por la accesibilidad y la operabilidad (Usabilidad). | — |

> **Nota sobre los nombres de la Entrega 1:** el formulario de RNF no usaba exactamente los nombres de la norma. Ubique cada RNF en la característica de la ISO/IEC 25010:2011 que corresponda.

## 2. Caracterización y medidas (en Issues)

Por cada característica incluida:

1. Cree un issue con el formulario **Característica de calidad** (`[CAR-XX]`): definición adaptada al dominio y necesidades o RNF que la motivan. Asigne al integrante responsable.
2. Cree **como mínimo dos (2)** medidas de la ISO/IEC 25023:2016 con el formulario **Medida de calidad de producto** (`[MED-XX] <Subcaracterística>: <nombre de la medida>`). Se recomienda que sean de subcaracterísticas distintas, aunque no es obligatorio.
3. Asocie cada medida a su característica como **sub-issue**. Se hace desde la medida, después de crearla: abra el issue `[MED-XX]` → en el panel derecho, **Relationships** → **Add parent** → busque el issue `[CAR-XX]` y selecciónelo.
4. Agregue a cada medida el label `origen:rnf` o `origen:implicita`.

Mínimo esperado: **3 características y 6 medidas en total**. Las necesidades implícitas **no modifican** la línea base de requisitos de la Entrega 1: se registran como tales (con el label `origen:implicita`) y muestran qué faltó en el levantamiento de requisitos.

## 3. Vista "Plan de Medición" del Project

El equipo docente ya agregó al Project del equipo la vista **Plan de Medición** (una tabla filtrada por `label:"tipo:medida-producto"`, con la columna *Labels* visible). Falta un ajuste que debe hacer el equipo, **una sola vez**:

1. Abra el Project del equipo y seleccione la pestaña **Plan de Medición**.
2. Abra el menú de la vista (la flecha junto al nombre de la pestaña) → **Group by** → **Parent issue**.
3. Pulse **Save** para guardar la vista.

Así se ven todas las medidas agrupadas bajo su característica, y se distingue a simple vista cuáles provienen de un RNF y cuáles son necesidades implícitas. Una medida que aparece en el grupo *No Parent issue* aún no se ha asociado a su característica.
