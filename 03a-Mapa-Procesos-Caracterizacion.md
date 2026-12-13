# Paso 3 — Mapa de Procesos y Modelo de Ciclo de Vida

## 1. Qué se hace aquí y qué se hace en GitHub Actions

Esta página es el lugar donde se caracteriza el **mapa de procesos completo** del proyecto: procesos **estratégicos**, **de apoyo** y **clave/misionales**.

El workflow de GitHub Actions (`.github/workflows/mapa-procesos-flujo-unico.yml`), que genera `docs/mapa-procesos.md`, **solo representa los procesos clave/misionales**. Los procesos estratégicos y de apoyo se caracterizan únicamente en esta página. La definición formal del modelo de ciclo de vida (incremental) está en [04c-Modelo-Ciclo-Vida](04c-Modelo-Ciclo-Vida).

| Tipo de proceso | Dónde se caracteriza |
|---|---|
| Estratégico | Solo aquí |
| De apoyo | Solo aquí |
| Clave / misional | Aquí **y** en `docs/mapa-procesos.md` (vía el workflow de Actions) |

## 2. Selección y tailoring de procesos

El proyecto se mira desde el lugar de la consultora que responde a la licitación de RenewPower: el enunciado funciona como la solicitud del cliente, y lo que la consultora ejecuta es el desarrollo de la plataforma en seis meses con entregas incrementales (§3). Con ese criterio se recorrieron los cuatro grupos de procesos de la ISO/IEC/IEEE 12207:2017 (acuerdo, habilitación organizacional del proyecto, gestión técnica y técnicos) y se seleccionaron 21. Los nombres y números son los de la norma, porque el Paso 7 vuelve sobre ellos con citas textuales.

**Adaptación de la clasificación.** La 12207 no clasifica sus procesos en estratégicos, de apoyo y clave; esa tríada viene de la gestión por procesos y es la que pide el curso. El equipo la aplicó con un criterio explícito. **Estratégico** es el proceso que dirige el proyecto, compromete al proveedor ante el cliente o toma decisiones que cambian alcance, costo o plazo. **De apoyo** es el que presta un servicio a los procesos clave sin transformar por sí mismo la solicitud en producto. **Clave** es el que transforma la solicitud del cliente en la plataforma que el cliente usa. Por eso el grupo de gestión técnica (6.3) queda repartido: planificación, evaluación y control, decisiones y riesgos dirigen; configuración, información, medición y aseguramiento de la calidad sirven.

### 2.1 Procesos seleccionados

| Proceso de la 12207:2017 | Grupo en la norma | Tipo | Por qué se incluye (en una línea) |
|---|---|---|---|
| 6.1.2 Suministro | Acuerdo | Estratégico | La consultora es el proveedor: firma el contrato (Paso 8) y entrega cada incremento contra él. |
| 6.3.1 Planificación del proyecto | Gestión técnica | Estratégico | Fija alcance, EDT, ciclo de vida, cronograma y presupuesto (Pasos 4 y 6). |
| 6.3.2 Evaluación y control del proyecto | Gestión técnica | Estratégico | Con cuatro entregas incrementales hay que medir el avance al cierre de cada una y corregir antes de la siguiente. |
| 6.3.3 Gestión de decisiones | Gestión técnica | Estratégico | El proyecto tiene decisiones abiertas con efecto en alcance y costo (fabricantes soportados, arquitectura de la ingesta de telemetría, proveedores que se le recomiendan al cliente). |
| 6.3.4 Gestión de riesgos | Gestión técnica | Estratégico | Depende de terceros fuera del control del equipo (APIs de fabricantes, pasarela, entidades financieras); se desarrolla en el Paso 5. |
| 6.2.2 Gestión de la infraestructura | Habilitación organizacional | De apoyo | Es la única excepción del grupo 6.2: no se monta la infraestructura de la organización, sino la del producto del cliente (entornos de desarrollo, pruebas y producción), de la que dependen RNF-03 y RNF-05. |
| 6.3.5 Gestión de la configuración | Gestión técnica | De apoyo | Cada incremento se libera a producción: hace falta controlar versiones del código, de la línea base de requisitos y de cada liberación. |
| 6.3.6 Gestión de la información | Gestión técnica | De apoyo | Los siete roles de `02b` necesitan información distinta, y el cliente necesita informes de estado y manuales. |
| 6.3.7 Medición | Gestión técnica | De apoyo | El enunciado fija la calidad "mediante métricas precisas" (§6): tiempo de respuesta, disponibilidad, SUS, fallas, errores y tiempo de resolución. |
| 6.3.8 Aseguramiento de la calidad | Gestión técnica | De apoyo | Es la materia del proyecto: verificar de forma independiente que productos y procesos cumplen lo pactado. |
| 6.4.2 Definición de necesidades y requisitos de los interesados | Técnico | Clave | Transforma la solicitud del cliente en necesidades de actores (Paso 2, `02b` a `02d`). |
| 6.4.3 Definición de requisitos del sistema/software | Técnico | Clave | Produce los 41 RF y 12 RNF verificables del registro de requisitos. |
| 6.4.4 Definición de la arquitectura | Técnico | Clave | Cinco integraciones externas (`02e`) y RNF exigentes obligan a decidir la arquitectura antes de construir. |
| 6.4.5 Definición del diseño | Técnico | Clave | Modelos de datos, contratos de API y estados de las órdenes que cada incremento implementa. |
| 6.4.7 Implementación | Técnico | Clave | Construcción en React, Node.js y NoSQL (§3). |
| 6.4.8 Integración | Técnico | Clave | Unir frontend, backend y los cinco servicios externos es donde más falla un proyecto de este tipo. |
| 6.4.9 Verificación | Técnico | Clave | Cada RF tiene criterios Dado/Cuando/Entonces y cada RNF un umbral: se prueban antes de liberar. |
| 6.4.11 Validación | Técnico | Clave | RenewPower y usuarios representativos aceptan cada incremento en el entorno de pruebas antes de liberarlo; la satisfacción con usuarios reales se sigue después en operación. |
| 6.4.10 Transición | Técnico | Clave | Cada incremento sale a producción para empezar a captar usuarios (meta de 500 en seis meses). |
| 6.4.12 Operación | Técnico | Clave | Desde la primera liberación hay usuarios reales: la consultora opera la parte técnica (monitoreo, disponibilidad de 99,5 %, soporte técnico de segundo nivel) hasta el cierre del proyecto. |
| 6.4.13 Mantenimiento | Técnico | Clave | Los errores en producción no pueden esperar al incremento siguiente: RNF-09 exige corregir los críticos en 48 horas o menos. |

### 2.2 Procesos que no se incluyen

| Proceso de la 12207:2017 | Por qué no se incluye |
|---|---|
| 6.1.1 Adquisición | La consultora no adquiere productos ni servicios para el proyecto. RenewPower contrata la nube, la pasarela de pagos, los servicios de irradiancia y notificaciones, el auditor de seguridad y los acuerdos con fabricantes y entidades financieras; la consultora le recomienda proveedores (6.3.3) y los integra. Las herramientas de prueba de la consultora son de uso libre. Queda como obligación del cliente en `04b` y en el contrato. |
| 6.2.1 Gestión del modelo de ciclo de vida, 6.2.3 Gestión del portafolio, 6.2.5 Gestión de la calidad, 6.2.6 Gestión del conocimiento | Gobiernan a la organización a lo largo de muchos proyectos (sus modelos, su portafolio, su política de calidad, su conocimiento). Este proyecto adapta un modelo ya conocido (Paso 4) y asegura su calidad con 6.3.8. |
| 6.2.4 Gestión de recursos humanos | El equipo es fijo: ocho personas de planta de la consultora (el tamaño lo fija el Paso 6, `06a` SP 3.2), que se asignan al proyecto y no se reclutan para él; la asignación de personas a tareas se hace dentro de 6.3.1. |
| 6.4.1 Análisis del negocio o de la misión | Lo hizo el cliente al redactar la solicitud (contexto, objetivos y metas del enunciado). La consultora toma ese resultado como entrada de 6.4.2 (`02c`). |
| 6.4.6 Análisis del sistema | El proyecto sí tiene análisis cuantitativos, pero cada uno está atado a una decisión de otro proceso y no amerita uno propio. La capacidad para RNF-05 y el presupuesto de indisponibilidad de RNF-03 se analizan en 6.4.4 con la prueba de concepto. La calibración del umbral de bajo rendimiento (20 % durante tres horas) se revisa en 6.4.11 con los datos de las instalaciones piloto. |
| 6.4.14 Disposición | No hay un sistema anterior que retirar. |

La operación y el mantenimiento **después** del cierre del proyecto no están en el alcance (`04b`); 6.4.12 y 6.4.13 se aplican solo entre la primera liberación y el acta final.

## 3. Caracterización de los procesos

Cada proceso sigue el molde de la plantilla (Tipo, Justificación, Entradas, Actividades, Salidas, Recursos). Las actividades siguen las de la norma para cada proceso, aplicadas a RenewPower.

### 3.1 Procesos estratégicos

### Proceso: Suministro (6.1.2)

- **Tipo:** Estratégico
- **Justificación de la selección:** la consultora actúa como proveedor ante RenewPower; todo el proyecto existe por el acuerdo que este proceso establece y cumple.
- **Entradas:** solicitud del cliente (enunciado de RenewPower), capacidades y experiencia del equipo, estimación de costo y plazo (Paso 6).
- **Actividades:** prepararse para el suministro (analizar la solicitud y decidir si se responde); responder a la solicitud con la propuesta (este PMP) y defenderla en la entrevista de licitación; establecer y mantener el acuerdo (contrato con alcance, entregables por incremento y penalizaciones); ejecutar el acuerdo; entregar cada incremento con su acta de aceptación.
- **Salidas:** propuesta (PMP), contrato firmado ([08b-Contrato](08b-Contrato)), actas de entrega de cada incremento, producto final entregado.
- **Recursos:** el equipo de la consultora (ocho personas, `06a`), la estructura de contrato vista en clase, representante de RenewPower como contraparte.

### Proceso: Planificación del proyecto (6.3.1)

- **Tipo:** Estratégico
- **Justificación de la selección:** sin un plan aprobado no hay base para estimar, contratar ni controlar los cuatro incrementos.
- **Entradas:** solicitud del cliente, línea base de requisitos (Paso 2), este mapa de procesos.
- **Actividades:** definir el proyecto (objetivos, restricciones, alcance, modelo de ciclo de vida, EDT y procesos que se aplicarán); planificar la gestión del proyecto y la gestión técnica (estimación FPA y Planning Poker, cronograma PERT con ruta crítica, presupuesto con reservas); activar el proyecto cuando el contrato se firme.
- **Salidas:** [04b-Declaracion-Alcance](04b-Declaracion-Alcance), [04c-Modelo-Ciclo-Vida](04c-Modelo-Ciclo-Vida), estimación, cronograma, presupuesto y curva S (Paso 6), PMP consolidado (Paso 8).
- **Recursos:** GitHub Projects (Milestones y vista Roadmap), hoja de cálculo de estimación, entregas de referencia del semestre anterior.

### Proceso: Evaluación y control del proyecto (6.3.2)

- **Tipo:** Estratégico
- **Justificación de la selección:** el modelo incremental tiene un punto natural de control al final de cada incremento; sin él, un retraso del incremento 1 se arrastra hasta el cierre.
- **Entradas:** PMP, Milestones e issues de actividades, mediciones de 6.3.7, estado de los riesgos (6.3.4).
- **Actividades:** planificar la evaluación (una revisión de avance al cierre de cada iteración y una revisión formal al cierre de cada incremento); evaluar el proyecto (avance real frente a la curva S y a la ruta crítica, RF terminados frente a planeados); controlar (acciones correctivas, replanificación del siguiente incremento, trámite de solicitudes de cambio de alcance según el contrato).
- **Salidas:** informe de estado por incremento, solicitudes de cambio aprobadas o rechazadas, ajustes al cronograma.
- **Recursos:** vista Roadmap del Project, curva S (Paso 6), reuniones con RenewPower.

### Proceso: Gestión de decisiones (6.3.3)

- **Tipo:** Estratégico
- **Justificación de la selección:** varias decisiones del proyecto cambian alcance o costo y deben quedar razonadas por escrito, como ya se hizo con las "decisiones del equipo" de los Pasos 1 y 2.
- **Entradas:** alternativas abiertas: qué dos fabricantes de inversores se soportan (RI-02), arquitectura de la ingesta de telemetría, proveedores de nube, correo e irradiancia que se le recomiendan a RenewPower, y cambios pedidos por el cliente.
- **Actividades:** prepararse para las decisiones (identificar la decisión, quién decide y los criterios); analizar la información (comparar alternativas contra criterios ponderados: costo, riesgo, efecto en los RNF); tomar y gestionar la decisión (registrarla con su justificación y comunicarla). Cuando la decisión implica contratar a un tercero, la consultora recomienda y RenewPower decide y contrata.
- **Salidas:** registro de decisiones con alternativa elegida y motivo; recomendaciones de proveedores al cliente; las decisiones de alcance pasan a 6.3.1 y las de diseño a 6.4.4.
- **Recursos:** matriz de criterios ponderados, wiki del proyecto como registro.

### Proceso: Gestión de riesgos (6.3.4)

- **Tipo:** Estratégico
- **Justificación de la selección:** el proyecto depende de servicios de terceros (APIs de fabricantes, pasarela, entidades financieras, irradiancia) y de datos en tiempo real; esos riesgos condicionan el orden de los incrementos.
- **Entradas:** requisitos (Paso 2), EDT y ciclo de vida (Paso 4), conocimiento del dominio fotovoltaico y del mercado colombiano.
- **Actividades:** planificar la gestión de riesgos; gestionar el perfil de riesgos; analizar los riesgos (probabilidad × impacto); tratarlos (estrategia y plan de acción preventivo o de contingencia); monitorearlos en cada revisión de 6.3.2.
- **Salidas:** registro de riesgos (issues `[RSG-XX]`, vista "Registro de Riesgos"), planes de respuesta, línea base de riesgos.
- **Recursos:** formulario de riesgo de GitHub, responsable asignado por riesgo. Se desarrolla con el *tailoring* del Paso 5 en [05a-Intro-Gestion-Riesgos](05a-Intro-Gestion-Riesgos).

### 3.2 Procesos de apoyo

### Proceso: Gestión de la infraestructura (6.2.2)

- **Tipo:** De apoyo
- **Justificación de la selección:** RNF-03 (99,5 % de disponibilidad) y RNF-05 (escalado horizontal) dependen de la infraestructura, y la primera liberación a producción ocurre en el incremento 1.
- **Entradas:** arquitectura (6.4.4), RNF-03, RNF-05 y RNF-06, restricción tecnológica React, Node.js y NoSQL.
- **Actividades:** establecer la infraestructura (entornos de desarrollo, pruebas y producción en la nube; integración y despliegue continuos; monitoreo de disponibilidad); mantenerla (escalar, renovar certificados TLS, aplicar parches de seguridad).
- **Salidas:** entornos operativos, canal de despliegue automatizado, tablero de monitoreo.
- **Recursos:** proveedor de nube, GitHub Actions, base de datos NoSQL gestionada, servicio de monitoreo.

### Proceso: Gestión de la configuración (6.3.5)

- **Tipo:** De apoyo
- **Justificación de la selección:** con cuatro liberaciones a producción y una línea base de requisitos que puede cambiar, hay que saber en todo momento qué versión tiene cada cosa.
- **Entradas:** código, línea base de requisitos (issues), wiki, configuración de los entornos.
- **Actividades:** planificar la gestión de la configuración; identificar los elementos de configuración (código, requisitos, documentos, configuración de entornos); controlar los cambios (pull requests con revisión, cambios a la línea base solo por solicitud aprobada en 6.3.2); registrar el estado; evaluar la configuración antes de cada liberación; controlar las liberaciones (una versión etiquetada por incremento).
- **Salidas:** líneas base (requisitos, alcance, arquitectura), versiones v1 a v4 etiquetadas, historial de cambios.
- **Recursos:** Git y GitHub (ramas, pull requests, releases), historial de la wiki.

### Proceso: Gestión de la información (6.3.6)

- **Tipo:** De apoyo
- **Justificación de la selección:** cada actor necesita información distinta y el cliente debe recibir informes y manuales para operar la plataforma después del cierre.
- **Entradas:** necesidades de información de RenewPower, instaladores, asesores y entidades financieras; productos de los demás procesos.
- **Actividades:** prepararse para la gestión de la información (qué se informa, a quién, en qué formato y con qué frecuencia); ejecutarla (publicar y mantener la wiki, los informes de estado y los manuales).
- **Salidas:** wiki del proyecto, informes de estado, manual del administrador, guía del instalador, ayuda en línea para inversores.
- **Recursos:** wiki de GitHub, plantillas de informe.

### Proceso: Medición (6.3.7)

- **Tipo:** De apoyo
- **Justificación de la selección:** el enunciado exige métricas precisas (§6), y la evaluación de 6.3.2 y la verificación de 6.4.9 necesitan datos, no impresiones.
- **Entradas:** umbrales de los RNF (RNF-01 a RNF-12), metas del negocio (500 usuarios activos, satisfacción > 80 %), necesidades de información de 6.3.2.
- **Actividades:** prepararse para la medición (definir cada medida, su fórmula, fuente y frecuencia: percentil 95 del tiempo de respuesta, disponibilidad mensual, fallas reportadas, errores y tiempo de resolución, SUS, puntos de función entregados por incremento); ejecutar la medición y entregar los resultados a quien decide.
- **Salidas:** tablero de métricas por incremento, datos para el informe de estado.
- **Recursos:** herramienta de monitoreo de rendimiento, análisis de uso de la plataforma (RF-33), registros de soporte (RF-34).

### Proceso: Aseguramiento de la calidad (6.3.8)

- **Tipo:** De apoyo
- **Justificación de la selección:** da confianza al cliente de que lo entregado y la forma de trabajar cumplen lo pactado; es el núcleo de la materia y de la aplicación normativa del Paso 7.
- **Entradas:** PMP, requisitos con criterios y umbrales, procesos definidos en esta página, resultados de 6.4.9.
- **Actividades:** prepararse para el aseguramiento (plan de calidad con listas de chequeo); evaluar productos (revisión de requisitos, revisión de código, cumplimiento de umbrales); evaluar procesos (si cada incremento siguió los procesos clave en orden); gestionar los registros e informes de calidad; tratar incidentes y problemas (no conformidades con acción correctiva).
- **Salidas:** informes de calidad por incremento, no conformidades y sus acciones.
- **Recursos:** integrante con rol de calidad distinto de quien desarrolla cada parte, listas de chequeo, revisión cruzada en issues.

### 3.3 Procesos clave / misionales

> Estos procesos, además de caracterizarse aquí, quedan representados en `docs/mapa-procesos.md` mediante el workflow de flujo único, en el orden en que se ejecutan dentro de cada incremento (ver `04c`). La validación va antes de la transición: RenewPower acepta cada incremento antes de que llegue a producción. Operación y mantenimiento cierran la cadena porque empiezan con cada liberación y siguen hasta el cierre del proyecto.

### Proceso: Definición de necesidades y requisitos de los interesados (6.4.2)

- **Tipo:** Clave
- **Justificación de la selección:** es el puente entre la solicitud del cliente y lo que se construye; ya se ejecutó para la propuesta (Paso 2) y se repite al inicio de cada incremento con lo aprendido en la validación anterior.
- **Entradas:** enunciado de RenewPower, extensión del Paso 1, necesidades de negocio N-01 a N-07, retroalimentación de la validación del incremento anterior.
- **Actividades:** prepararse (identificar interesados y la estrategia de elicitación); definir las necesidades de cada actor; describir el concepto de operación (compra, instalación, activación, seguimiento, alerta y mantenimiento); transformar las necesidades en requisitos de interesados; analizarlas; gestionar su línea base con el cliente.
- **Salidas:** actores ([02b](02b-Actores)), necesidades de interesados NI-01 a NI-19 ([02d](02d-Necesidades-Interesados)), línea base acordada con RenewPower.
- **Recursos:** BABOK v3, representante de RenewPower, instaladores y una entidad financiera aliada como interesados consultados, wiki.

### Proceso: Definición de requisitos del sistema/software (6.4.3)

- **Tipo:** Clave
- **Justificación de la selección:** convierte las necesidades en requisitos verificables y medibles, que son la base del FPA (Paso 6) y de la verificación.
- **Entradas:** NI-XX, requisitos de interfaz, restricciones del enunciado.
- **Actividades:** prepararse; definir los requisitos (historias con criterios Dado/Cuando/Entonces, RNF con métrica y umbral); analizarlos (ambigüedad, conflictos como RNF-01 frente a RNF-05, factibilidad); gestionarlos (trazabilidad N → NI → RF en el campo Origen, asignación de cada RF a un incremento).
- **Salidas:** módulos MOD-00 a MOD-08, 41 RF y 12 RNF como issues, requisitos de interfaz RI-01 a RI-05 ([02e](02e-Requisitos-Interfaz)), vista "Registro de Requisitos".
- **Recursos:** formularios de issues de GitHub, Project del equipo.

### Proceso: Definición de la arquitectura (6.4.4)

- **Tipo:** Clave
- **Justificación de la selección:** la ingesta de telemetría de dos fabricantes, la pasarela de pagos y los RNF de rendimiento y disponibilidad no se pueden resolver módulo por módulo.
- **Entradas:** RF y RNF (en especial RNF-01, RNF-03, RNF-05, RNF-06 y RNF-11), RI-01 a RI-05, restricción React, Node.js y NoSQL.
- **Actividades:** prepararse (puntos de vista de rendimiento, seguridad e integración); desarrollar modelos y vistas de las arquitecturas candidatas; relacionar la arquitectura con el diseño; evaluar las candidatas contra los RNF, con una prueba de concepto de lectura de datos de los dos fabricantes (riesgo RSG-01); gestionar la arquitectura seleccionada.
- **Salidas:** documento de arquitectura (vistas de componentes y de despliegue), formato interno único de telemetría, resultado de la prueba de concepto, decisión registrada en 6.3.3.
- **Recursos:** integrante con rol de arquitecto, cuentas de prueba de las APIs de fabricantes y de la pasarela (entornos *sandbox*).

### Proceso: Definición del diseño (6.4.5)

- **Tipo:** Clave
- **Justificación de la selección:** cada incremento necesita un diseño concreto de sus módulos antes de construirlos.
- **Entradas:** arquitectura, RF y RNF del incremento, módulos MOD-00 a MOD-08 y sus estados.
- **Actividades:** prepararse; establecer el diseño de cada elemento (modelo de datos NoSQL de usuarios, órdenes, lecturas y alertas; contratos de la API; pantallas accesibles según WCAG 2.1 AA); evaluar alternativas para obtener cada elemento (construir o usar un servicio externo, por ejemplo correo transaccional o cálculo de irradiancia); gestionar el diseño.
- **Salidas:** modelo de datos, especificación de la API, prototipos de pantallas, máquinas de estados de las órdenes.
- **Recursos:** herramienta de prototipado, especificación OpenAPI.

### Proceso: Implementación (6.4.7)

- **Tipo:** Clave
- **Justificación de la selección:** es donde se construye cada RF del incremento.
- **Entradas:** diseño del incremento, estándares de codificación.
- **Actividades:** prepararse (estrategia de ramas y entorno de desarrollo); implementar los componentes en React y Node.js con sus pruebas unitarias; gestionar los resultados (código revisado por pares e integrado al repositorio).
- **Salidas:** componentes del incremento con pruebas unitarias.
- **Recursos:** desarrolladores del equipo, GitHub, canal de integración continua.

### Proceso: Integración (6.4.8)

- **Tipo:** Clave
- **Justificación de la selección:** la plataforma depende de cinco servicios externos; los defectos de interfaz aparecen al unir las piezas, no al construirlas.
- **Entradas:** componentes implementados, entornos *sandbox* de la pasarela, APIs de fabricantes, servicio de irradiancia, servicio de notificaciones y entidades financieras.
- **Actividades:** prepararse (orden de integración: primero los componentes internos y luego cada servicio externo); integrar frontend, backend y servicios externos; gestionar los resultados (defectos de interfaz registrados y corregidos).
- **Salidas:** versión integrada del incremento en el entorno de pruebas, lista de interfaces integradas.
- **Recursos:** entorno de pruebas, credenciales de *sandbox*, simulador de lecturas de instalaciones (para no depender de instalaciones reales).

### Proceso: Verificación (6.4.9)

- **Tipo:** Clave
- **Justificación de la selección:** cada RF tiene criterios de aceptación y cada RNF un umbral numérico; la verificación los comprueba antes de liberar.
- **Entradas:** versión integrada, criterios Dado/Cuando/Entonces, umbrales de los RNF.
- **Actividades:** prepararse (casos de prueba derivados de los criterios); verificar (pruebas funcionales, de rendimiento con 50 usuarios concurrentes para RNF-01, de carga para RNF-05, de accesibilidad para RNF-04, de seguridad para RNF-06 y RNF-11, y de oportunidad de la alerta para RNF-10); gestionar los resultados (defectos registrados y verificación de su corrección).
- **Salidas:** informe de verificación del incremento, defectos registrados.
- **Recursos:** herramientas de pruebas automatizadas, de carga y de accesibilidad (axe o Lighthouse), escáner de seguridad.

### Proceso: Validación (6.4.11)

- **Tipo:** Clave
- **Justificación de la selección:** cumplir los requisitos no garantiza que la plataforma resuelva el problema del cliente. Se valida antes de liberar, para que el cliente acepte el incremento antes de que llegue a sus usuarios.
- **Entradas:** versión verificada en el entorno de pruebas, necesidades de negocio N-01 a N-07, criterios de aceptación pactados en el contrato.
- **Actividades:** prepararse (plan de validación con RenewPower y al menos 10 usuarios representativos, inversores e instaladores); validar (pruebas de aceptación de RenewPower sobre los flujos del incremento y prueba SUS según RNF-07, en el entorno de pruebas); gestionar los resultados (acta de aceptación del incremento; los ajustes pasan a 6.4.2 del incremento siguiente). En el incremento 3, como las primeras compras se abren en el incremento 2 y una instalación tarda semanas en activarse, la validación de seguimiento y alertas usa instalaciones piloto y lecturas históricas cargadas por archivo.
- **Salidas:** acta de aceptación del incremento, resultados SUS, solicitudes de ajuste.
- **Recursos:** representante de RenewPower, usuarios representativos, instalaciones piloto, encuesta SUS.

### Proceso: Transición (6.4.10)

- **Tipo:** Clave
- **Justificación de la selección:** cada incremento aceptado se libera a producción para que RenewPower empiece a captar usuarios antes del sexto mes.
- **Entradas:** versión aceptada (acta de 6.4.11), plan de liberación, catálogo inicial de productos.
- **Actividades:** prepararse (plan de despliegue, carga del catálogo, capacitación de los administradores e instaladores que usan lo nuevo del incremento); ejecutar la transición (despliegue a producción y anuncio a los usuarios); gestionar los resultados (incidencias de la liberación).
- **Salidas:** incremento en producción, notas de la versión, personal del cliente capacitado en lo liberado.
- **Recursos:** canal de despliegue continuo, entorno de producción, administradores de RenewPower.

### Proceso: Operación (6.4.12)

- **Tipo:** Clave
- **Justificación de la selección:** desde la semana 8 hay usuarios reales y un compromiso de 99,5 % de disponibilidad. RenewPower opera el negocio (catálogo, ofertas, soporte de primer nivel con RF-35); la consultora opera la parte técnica hasta el cierre.
- **Entradas:** incremento en producción, RNF-03 y RNF-08, solicitudes de soporte escaladas por RenewPower.
- **Actividades:** prepararse para la operación (monitoreo, alarmas y turnos de atención); operar el sistema (vigilar disponibilidad, rendimiento y frescura de los datos); gestionar los resultados (incidentes registrados y medidos); dar soporte técnico de segundo nivel a los administradores. La satisfacción de los usuarios reales se recoge aquí con la encuesta RF-36 desde el incremento 2.
- **Salidas:** informe mensual de disponibilidad y fallas, incidentes registrados, resultados de satisfacción.
- **Recursos:** servicio de monitoreo, análisis de uso de la plataforma (RF-33), integrante de guardia.

### Proceso: Mantenimiento (6.4.13)

- **Tipo:** Clave
- **Justificación de la selección:** un error crítico en producción (por ejemplo, que nadie pueda pagar) no puede esperar a la siguiente liberación; RNF-09 fija 48 horas o menos para los críticos y 7 días para los demás.
- **Entradas:** incidentes y errores reportados en operación, RNF-09.
- **Actividades:** prepararse para el mantenimiento (clasificación de errores por severidad y canal de corrección urgente); ejecutar el mantenimiento (corregir, verificar y liberar la corrección como versión menor); gestionar los resultados (registro de errores y tiempos de resolución). Las mejoras que no son corrección pasan a 6.4.2 del incremento siguiente.
- **Salidas:** correcciones liberadas (versiones menores), registro de errores con su tiempo de resolución.
- **Recursos:** desarrolladores del equipo, canal de despliegue continuo, tablero de errores de RF-33.

## 4. Diagrama del mapa de procesos

Los procesos estratégicos dirigen el proyecto y los de apoyo dan soporte a todos los demás. Los clave transforman la solicitud del cliente en una plataforma en operación, y se repiten en cada incremento. La validación, la operación y el mantenimiento devuelven lo aprendido a los requisitos del incremento siguiente.

<img width="1839" height="1077" alt="03-mapa-procesos" src="https://github.com/user-attachments/assets/83c074f7-ae92-49e8-a253-474564ef411b" />
