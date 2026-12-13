# PMP + Contrato — Entrega 1

Bienvenido a la wiki del proyecto. Usa el menú lateral (`_Sidebar.md`)
para navegar entre secciones.

## Equipo y liderazgo de los ejercicios de *tailoring*

Cada uno de los cinco integrantes debe liderar y poder defender **un**
ejercicio completo de *tailoring* (ISO/IEC/IEEE 12207 y CMMI). Los
ejercicios son: Paso 5, Paso 6 y los tres procesos mínimos del Paso 7.
Registren aquí el reparto antes de empezar.

| Integrante (usuario de GitHub) | Ejercicio de *tailoring* que lidera |
|---|---|
| Juan José (`juanjose8`) | Paso 5 — gestión de riesgos |
| Nicolás (`Mr-Percival`) | Paso 6 — estimación, cronograma y presupuesto |
| Estefa (`ebohorquez`) | Paso 7 — proceso 1 (calidad): Definición de la arquitectura (12207 §6.4.4).
| Angélica (`angosorioga-beep`) | Paso 7 — proceso 2 (riesgo): Integración (12207 §6.4.8), provisional |
| Jacobo (`Jaurregos`) | Paso 7 — proceso 3: Evaluación y control del proyecto (12207 §6.3.2) |

Además: Estefa sube el Paso 3 al repo oficial, Angélica el Paso 4 y Jacobo lidera el Paso 8 (PMP y contrato).

> Reparto acordado en la reunión del 26-10. Los procesos del Paso 7 son provisionales hasta la selección por Pareto de `07a`, que hacen Estefa, Angélica y Jacobo cuando estén los riesgos (Paso 5) y la ruta crítica (Paso 6).

## Estado de la entrega

| Paso | Contenido | Dónde vive | Estado |
|---|---|---|---|
| 1 | Extensión del modelo verbal | [[01-Extension-Modelo-Verbal]] | ✅ publicada |
| 2 | Actores, necesidades, requisitos de interfaz | [[02b-Actores]], [[02c-Necesidades-Negocio]], [[02d-Necesidades-Interesados]], [[02e-Requisitos-Interfaz]] | ✅ publicada |
| 2 | Módulos y requisitos funcionales/no funcionales | Pestaña Issues + vista "Registro de Requisitos" del Project | ✅ publicada |
| 3 | Caracterización del mapa de procesos | [[03a-Mapa-Procesos-Caracterizacion]] | ✅ Publicada en la wiki |
| 3 | Mapa de procesos (clave) | `docs/mapa-procesos.md` (generado por Actions) | ✅ El workflow corrió en verde (11 de 11 jobs) |
| 4 | Declaración de alcance, EDT y entregables | [[04b-Declaracion-Alcance]] | ✅ publicada |
| 4 | Modelo de ciclo de vida | [[04c-Modelo-Ciclo-Vida]] | ✅ publicada |
| 5 | Introducción y tailoring de gestión de riesgos | [[05a-Intro-Gestion-Riesgos]] | ✅ publicada en la wiki oficial |
| 5 | Registro de riesgos | Pestaña Issues + vista "Registro de Riesgos" del Project | ✅ 12 issues creados |
| 6 | Introducción, tailoring y estimación (FPA + Planning Poker) | [[06a-Intro-Estimacion]] | ✅ Sesión del 12-12-2026 y resultados registrados |
| 6 | Cronograma (hitos, PERT, ruta crítica) | Milestones + Issues + vista "Roadmap" del Project | ✅ publicada |
| 6 | Presupuesto y curva S | [[06b-Presupuesto-Curva-S]] | ✅ publicada |
| 7 | Aplicación normativa: selección | [[07a-Aplicacion-Normativa]] | ✅ publicada |
| 7 | Caracterización de cada proceso | [[07c-Proceso-Arquitectura]], [[07d-Proceso-Integracion]], [[07e-Proceso-Evaluacion]] | ✅ publicada |
| 8 | PMP | [[08a-PMP]] | ✅ publicada |
| 8 | Contrato | [[08b-Contrato]] | ✅ publicada |

> Marca ✅ cuando un artefacto esté listo. Recuerden que cualquier
> integrante debe poder explicar cualquier sección en la sustentación.

<!-- entrega-2 -->
## Entrega 2 — Plan de calidad + actualización del PMP

La Entrega 2 se trabaja en este mismo repositorio, en esta wiki y en el mismo Project. Las páginas nuevas tienen el prefijo `E2-` y están en la sección **Entrega 2** del menú lateral.

> **El repositorio cambió de nombre: ahora es `entregas-1-2-grupo-03`,** porque aquí se trabajan las Entregas 1 y 2, que se califican juntas. Todo el contenido, los issues, la wiki y el Project siguen igual, y GitHub redirige el nombre anterior. Cada integrante debe actualizar su clon local con:
>
> ```
> git remote set-url origin https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-03.git
> ```

| Paso | Contenido | Dónde vive | Estado |
|---|---|---|---|
| 1 | Selección de características de producto | [[E2-01a-Seleccion-Caracteristicas]] | ✅ publicada |
| 1 | Características y medidas de producto | Issues `[CAR-XX]` y `[MED-XX]` + vista "Plan de Medición" del Project | ✅ 6 CAR y 14 MED |
| 2 | Escenarios, selección de características y medidas de calidad en uso | [[E2-02a-Calidad-En-Uso]] | ✅ publicada |
| 3 | KPI de cada proceso crítico | [[E2-03b-KPI-Integracion]], [[E2-03c-KPI-Arquitectura]], [[E2-03d-KPI-Evaluacion-Control]] (molde: [[E2-03a-Molde-KPI-Proceso]]) | ✅ publicada |
| 4 | Un ciclo PDCA | [[E2-04a-Ciclo-PDCA]] | ✅ publicada |
| 5 | Prácticas de mejora continua | [[E2-05a-Practicas-Mejora-Continua]] | ✅ publicada |
| 6 | PMP actualizado con historial de revisiones | [[08a-PMP]] (la misma página de la Entrega 1) | ✅ v2.0 |

**Paso 6 — historial de revisiones.** Al inicio de [[08a-PMP]] agreguen una tabla como esta, en lenguaje natural. La versión de la Entrega 1 es la primera:

| Versión | Fecha | Secciones que cambiaron | Por qué |
|---|---|---|---|
| 1.0 | _(fecha de cierre de la Entrega 1)_ | Versión inicial | Entrega 1 |
| 2.0 | | | |

**Paso 6 — revisión cruzada.** Antes de consolidar el PMP, cada artefacto lo revisa un integrante distinto de quien lo elaboró. Dejen evidencia de esa revisión: comentarios en los issues o commits de verificación en las páginas de la wiki.

> Marca ✅ cuando un artefacto esté listo. Recuerden que cualquier integrante debe poder explicar cualquier medida, KPI o parte del ciclo PDCA en la sustentación.
