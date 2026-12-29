# Base de conocimiento — TADS 🦆

Técnicas Avanzadas de Diseño de Software: materia optativa (Lic. en Cs. de la Computación) y de doctorado, FAMAF-UNC.
Repositorio: <https://github.com/leliel12/tads> · Licencia BSD-3.

Las diapositivas de ediciones anteriores están en [`legacy/`](../legacy/). Las reglas del proyecto, en [`AGENTS.md`](../AGENTS.md).

El cronograma 2027 está en el [README](../README.md) y lo que falta decidir en [planificacion_2027.md](planificacion_2027.md). Lo que sigue resume el material anterior.

## Índice

| Archivo | Contenido |
|---|---|
| [unidad1.md](unidad1.md) | Fundamentos, historia, entropía, caso FATS → feets |
| [unidad1.5.md](unidad1.5.md) | Python y orientación a objetos |
| [unidad2.md](unidad2.md) | Calidad: análisis estático, testing, mutación, profiling |
| [unidad3.md](unidad3.md) | Diseño: principios, patrones, arquitectura |
| [unidad4.md](unidad4.md) | Optimización, concurrencia, JIT, mensajería |
| [estudiantes.md](estudiantes.md) | Presentaciones de estudiantes |
| [codigo_y_entorno.md](codigo_y_entorno.md) | Código de apoyo, dependencias, cómo correr |
| [pendientes.md](pendientes.md) | Links rotos, inconsistencias y posibles bugs |

## La materia en breve

- **Idea central** (`00_intro`): diseñar es distinto de programar; "somos chefs, no cocineros". No hay bala de plata: el software tiene complejidad, conformidad, cambiabilidad e invisibilidad esenciales.
- **Cursado**: lunes y miércoles 14–18 h, Aula 13, asistencia obligatoria; unas 2 h de teoría y 2 h de práctica o exposiciones. Comunicación por Zulip (#TADS).
- **Regularizar**: todos exponen un tema en pareja y hacen un práctico grupal.
- **Aprobar**: ser regular y un práctico final (puede usarse como trabajo de tesis).
- **Formato**: notebooks de Jupyter presentados como diapositivas con RISE.

Los datos de cursado son los que figuran en las diapositivas; conviene revisarlos en cada edición.

## ¿Dónde está cada tema?

| Tema | Dónde |
|---|---|
| Deuda técnica, code smells | U2 `intro_qa`, estudiantes `smells` |
| Testing unitario y cobertura | U2 `utesting_ccoverage` |
| PBT, fuzzing, mutación, tests genéticos, BDD | U2 y estudiantes |
| SOLID, CUPID, GRASP, patrones | U3 |
| Arquitectura limpia, MVC, pipelines, DAGs | U3, estudiantes `dags` |
| GIL, hilos, procesos, subintérpretes | U4 |
| Cómputo distribuido y datos grandes | estudiantes `distributed`, `modin`, `xarray` |
| Metaprogramación | U1.5 `meta`, estudiantes `sh_design` |
| POO pura | estudiantes `smalltalk` |
