# Paso 7f — Caracterización del proceso: Validación

## 1. Identificación del proceso

- **Nombre del proceso:** Validación — ISO/IEC/IEEE 12207:2017 §6.4.11 y CMMI-DEV v1.3, área VAL (Validation).
- **Relacionado con (de la tabla de selección de 07a):** Riesgos y ruta crítica.
- **Justificación de la selección:** Validación suma 5 de 35 marcas (14,3 %): dos riesgos (RSG-02 y RSG-08) y tres actividades críticas (ACT-08, ACT-17 y ACT-19). Es el tercer proceso por frecuencia. Además, la aceptación de cada incremento es una compuerta previa a su liberación.
- **Límite con verificación:** 6.4.9 comprueba que el producto cumple los requisitos especificados; 6.4.11 comprueba con RenewPower y usuarios representativos que el incremento satisface sus necesidades y uso previsto. La verificación precede a esta validación.

Las referencias que siguen identifican las cláusulas seleccionadas; las descripciones son síntesis propias, no transcripciones de las normas. La referencia ISO está en §6.4.11.1 y §6.4.11.3 (páginas 97–98 del PDF compartido). Las prácticas CMMI-DEV v1.3 VAL y sus identificadores se verificaron en las páginas 406–411 del PDF compartido. Antes de cerrar esta caracterización, el equipo debe incorporar las citas textuales autorizadas que exige el molde.

## 2. Caracterización según ISO/IEC/IEEE 12207:2017

| Actividad / cláusula | Decisión | Aplicación en RenewPower |
|---|---|---|
| §6.4.11 — preparación de la validación | **Se aplica** | Para cada incremento se identifica qué necesidades de negocio, requisitos de interesados y criterios de aceptación se validarán. Se coordinan participantes, versión candidata, entorno de pruebas, datos y calendario con RenewPower. |
| §6.4.11 — ejecución de la validación | **Se aplica** | Después de la verificación, RenewPower ejecuta pruebas de aceptación sobre los flujos del incremento. Participan al menos 10 usuarios representativos en la medición SUS de RNF-07. En el incremento 3 se usan instalaciones piloto y lecturas históricas cargadas por archivo, según 04c. |
| §6.4.11 — gestión de resultados | **Se aplica** | Se documentan resultados, aceptación, defectos y solicitudes de ajuste. Una versión que no satisface los criterios no se libera; las solicitudes de cambio se evalúan y pasan al incremento siguiente mediante los controles del proyecto. |

## 3. Caracterización según CMMI-DEV v1.3

| Área de proceso / objetivo / práctica | Decisión | Aplicación en RenewPower |
|---|---|---|
| VAL — SG 1: preparación para la validación | **Se aplica** | Define alcance, productos, usuarios, entorno y criterios antes de evaluar una versión. |
| VAL — SP 1.1: selección de productos para validar | **Se aplica** | Selecciona la versión candidata de cada incremento y los flujos que corresponden a sus requisitos. |
| VAL — SP 1.2: establecimiento del entorno de validación | **Se aplica** | Usa el entorno de pruebas; para seguimiento y alertas prepara instalaciones piloto y datos históricos. |
| VAL — SP 1.3: establecimiento de procedimientos y criterios | **Se aplica** | Reutiliza los criterios de aceptación acordados con RenewPower y el umbral SUS > 70 de RNF-07. |
| VAL — SG 2: validación del producto | **Se aplica** | La aceptación del cliente y la evaluación con usuarios se realizan antes de cada transición a producción. |
| VAL — SP 2.1: ejecución de la validación | **Se aplica** | RenewPower ejecuta pruebas de aceptación; los usuarios representativos participan en la medición SUS prevista. |
| VAL — SP 2.2: análisis de resultados | **Se aplica** | Compara los resultados con los criterios, registra defectos y deja trazabilidad entre hallazgos, requisitos e incremento. |
| GG 2 — institucionalización de un proceso gestionado | **Se aplica** | La validación tiene responsables, planificación, recursos, participación del cliente, control de evidencias y revisión de resultados dentro de cada hito. |

## 4. Narrativa de implementación consolidada

Al cerrar cada incremento, el equipo entrega a RenewPower una versión que ya pasó la verificación de 6.4.9. Antes de empezar, acuerda qué necesidades y flujos se probarán, quiénes participarán, qué entorno se usará y cuáles son los criterios de aceptación. RenewPower ejecuta las pruebas de aceptación y al menos 10 usuarios representativos responden la encuesta SUS. Para la versión que incorpora seguimiento y alertas, el equipo prepara instalaciones piloto y lecturas históricas para validar sin depender de un volumen de instalaciones activas que todavía no existe. Se registran resultados y defectos ligados a requisitos; solo las versiones aceptadas pasan a transición. Los ajustes se evalúan para el siguiente incremento, conservando el control de cambios y la trazabilidad.
