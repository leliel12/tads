# Técnicas Avanzadas de Diseño de Software (TADS) 🦆

`Versión. 2027`

----

TADS se ofrece como [optativa](https://digesto.unc.edu.ar/handle/123456789/559517) para la Licenciatura en Ciencias de la Computación y los doctorados en Computación, Física, Matemática y Astronomía en la [FAMAF-UNC](https://famaf.unc.edu.ar/).

[![https://github.com/leliel12/tads](https://img.shields.io/badge/TADS-FAMAF-368aab)](https://github.com/leliel12/tads)

----

## Cronograma 2027 🏫

Del 8 de marzo al 18 de junio, lunes y miércoles, clases de 3 horas. Python es la línea principal.
Quedan flexibles: lun 14/6, mié 16/6. El 24/3 es feriado.

> Cronograma provisorio: falta el decreto oficial de feriados 2027 y revisar asuetos de la facultad.

### Introducción

| # | Fecha | Clase | Contenido | Material previo |
|---|---|---|---|---|
| 1 | lun 8/3 | Por qué diseñar hoy | Fallas célebres, *Mythical Man-Month*, complejidad esencial vs. accidental, *No Silver Bullet*, *The Design of Design* | [00_intro](legacy/unidad1_fundamentos/00_intro.ipynb), [01_hist](legacy/unidad1_fundamentos/01_hist.ipynb), [design_of_design](legacy/students/design_of_design/design_of_design.ipynb) |
| 2 | mié 10/3 | Trabajar con agentes y *Spec Driven Development* | Especificar antes de implementar, dar contexto (`AGENTS.md`), revisar y verificar; BDD/Gherkin como especificación ejecutable | **nuevo**, [behavioral_testing](legacy/students/behavioral_testing/btesting.ipynb) |
| 3 | lun 15/3 | Trabajo integrador | Presentación del problema a implementar y de cómo se va a estudiar el proceso | **nuevo** |

### Python como caso de diseño

| # | Fecha | Clase | Contenido | Material previo |
|---|---|---|---|---|
| 4 | mié 17/3 | Python: objetos y mensajes | Estado, comportamiento, identidad, encapsulamiento, herencia, polimorfismo | [oop](legacy/unidad1.5_python/oop.ipynb) |
| 5 | lun 22/3 | Python: protocolos y composición | Modelo de datos, *dunders*, duck typing, ABC, composición vs. herencia, mixins y traits; Xarray como caso de diseño de API | [omodel](legacy/unidad1.5_python/omodel.ipynb), [oop](legacy/unidad1.5_python/oop.ipynb), [meta](legacy/unidad1.5_python/meta.ipynb), [Xarray](legacy/students/xarray/Xarray.ipynb) |
| 6 | lun 29/3 | Python: errores como parte del diseño | Semipredicado, excepciones, `ExceptionGroup`, warnings | [exceptions](legacy/unidad1.5_python/exceptions.ipynb) |
| 7 | mié 31/3 | Python: abstraer el control | Funciones de orden superior, generadores, decoradores, context managers | [decoradores](legacy/unidad1.5_python/decoradores.ipynb), [oop](legacy/unidad1.5_python/oop.ipynb) |
| 8 | lun 5/4 | Python: metaprogramación y DSLs | `type`, metaclases, `__init_subclass__`; cómo funciona `sh` | [meta](legacy/unidad1.5_python/meta.ipynb), [sh_design](legacy/students/sh_design/sh.ipynb) |

### Otras formas de expresar un problema

| # | Fecha | Clase | Contenido | Material previo |
|---|---|---|---|---|
| 9 | mié 7/4 | Orientación a objetos pura | Smalltalk/Pharo: todo es un objeto, mensajes, bloques, entorno vivo | [smalltalk](legacy/students/smalltalk/smalltalk.ipynb) |
| 10 | lun 12/4 | Declarar en vez de ordenar | Pattern matching, programación lógica (Prolog), parser combinators | [pattern_matching](legacy/unidad1.5_python/pattern_matching.ipynb), [smalltalk](legacy/students/smalltalk/smalltalk.ipynb) |

### Diseño

| # | Fecha | Clase | Contenido | Material previo |
|---|---|---|---|---|
| 11 | mié 14/4 | Simplicidad | KISS, DRY, YAGNI, *worse is better* | [design](legacy/unidad3_diseño/design.ipynb), [cierre](legacy/unidad3_diseño/cierre.ipynb) |
| 12 | lun 19/4 | Abrazar la estupidez | Ideas muy simples que resuelven un problema: Tetris, Final Fantasy (casos a precisar), rollback netcode | [rollback](legacy/students/rollback/rollback.ipynb), **nuevo** |
| 13 | mié 21/4 | Heurísticas OO | Inmutabilidad, invariantes, lenguaje ubicuo, Null Object, Builder | [heuristicas_oo](legacy/unidad3_diseño/heuristicas_oo.ipynb) |
| 14 | lun 26/4 | Principios | SOLID, CUPID, GRASP | [04_solid](legacy/unidad3_diseño/04_solid.ipynb), [cupid_grasp](legacy/unidad3_diseño/cupid_grasp.ipynb) |
| 15 | mié 28/4 | Patrones | Cuáles sobreviven en Python y cuáles se vuelven una función | [patrones](legacy/unidad3_diseño/patrones.ipynb) |
| 16 | lun 3/5 | Arquitectura | Capas y dependencias, MVC y familia, pipelines y DAGs; los grafos como forma de la solución con Dask (Ray, Spark, Modin, Luigi y Airflow se mencionan) | [clean_architecture](legacy/unidad3_diseño/clean_architecture.ipynb), [patrones_arquitectonicos](legacy/unidad3_diseño/patrones_arquitectonicos.ipynb), [dags](legacy/students/dags/dags.ipynb), [distributed](legacy/students/distributed/distributed.ipynb) |
| 17 | mié 5/5 | Taller con agentes | Avanzar el proyecto: especificar, diseñar y revisar lo que produce el agente | **nuevo** |

### Verificación y entropía

| # | Fecha | Clase | Contenido | Material previo |
|---|---|---|---|---|
| 18 | lun 10/5 | Calidad medible | Deuda técnica, code smells, linters, tipos, complejidad, acoplamiento y cohesión | [intro_qa](legacy/unidad2_calidad/intro_qa.ipynb), [static_code_analysis](legacy/unidad2_calidad/static_code_analysis.ipynb), [smells](legacy/students/smells/smells.ipynb) |
| 19 | mié 12/5 | Testing | pytest, fixtures, cobertura y sus límites, mutation testing | [utesting_ccoverage](legacy/unidad2_calidad/utesting_ccoverage.ipynb), [mutation](legacy/unidad2_calidad/mutation.ipynb) |
| 20 | lun 17/5 | Que la máquina busque los casos | Property-based testing y fuzzing (genéticos como mención) | [PBT](legacy/unidad2_calidad/PBT.ipynb), [fuzzy_testing](legacy/students/fuzzy_testing/fuzzy.ipynb), [genetic_testing](legacy/students/genetic_testing/genetic.ipynb) |
| 21 | mié 19/5 | Entropía del software | Software como mecánica estadística: los tests definen el macroestado, `S = log W`, mutation testing como sonda, peso informativo de cada test, Yagua; caso FATS → feets | [02_entropy](legacy/unidad1_fundamentos/02_entropy.ipynb), [from_FATS_to_feets](legacy/unidad1_fundamentos/from_FATS_to_feets.ipynb), paper *Software Entropy* (Fotinós y Cabral) |

### Rendimiento y sistemas

| # | Fecha | Clase | Contenido | Material previo |
|---|---|---|---|---|
| 22 | lun 24/5 | Optimizar y medir | Cuándo y en qué nivel; profiling | [optimizacion](legacy/unidad4_optimizacion/optimizacion.ipynb), [06_profiling](legacy/unidad2_calidad/06_profiling.ipynb) |
| 23 | mié 26/5 | Concurrencia | GIL, hilos, procesos, subintérpretes | [concurrencia](legacy/unidad4_optimizacion/concurrencia.ipynb), [subinterpreters](legacy/unidad4_optimizacion/subinterpreters.ipynb) |
| 24 | lun 31/5 | Sistemas de colas | Desacoplar con mensajes: RabbitMQ (AMQP) vs. Kafka, pub/sub, work queues, persistencia | [amqp_streaming](legacy/unidad4_optimizacion/amqp_streaming.ipynb) |
| 25 | mié 2/6 | Bajar de nivel | Numba, ctypes, extensiones en C | [03_jit](legacy/unidad4_optimizacion/03_jit.ipynb), [C_integration](legacy/unidad4_optimizacion/C_integration.ipynb) |

### Proyectos

| # | Fecha | Clase |
|---|---|---|
| 26 | lun 7/6 | Presentación y comparación de proyectos |
| 27 | mié 9/6 | Presentación y comparación de proyectos |

## Trabajo integrador 🛠️

Se presenta en la clase 3. El objetivo no es aprobar o desaprobar, sino **estudiar el proceso** de diseñar un problema de software complejo apoyándose en inteligencia artificial.

- El trabajo es **grupal**, en grado y en posgrado.
- **Grado:** un problema común para todos.
- **Posgrado:** un problema a medida de cada grupo, probablemente implementando más desde cero.

## Correr las slides de ediciones anteriores

- Entorno virtual en Python >= 3.13
- `$ pip install -r requirements.txt`
- `$ jupyter lab`


## Validar el curso en otra facultad/universidad: 🎓

Si van a validar el curso en otro programa doctoral que no sea del de FaMAF-UNC, van a necesitar:

- [Programa de la materia](https://drive.google.com/file/d/1JLrDJTSMfL6HJ47lxg3HGjnRtR7g-qPm/view) (Versión posgrado)
- CV de los profesores: *Pedir, así les doy el mas actualizado*

## Recursos 🪨

### Editores 📝

Estos son los [editores o IDE](https://realpython.com/lessons/ides-vs-code-editors/) más populares en Python

- [Vim/NeoVim con *fisa-vim-config*](https://vim.fisadev.com/).
- [Emacs con Python mode](https://www.emacswiki.org/emacs/PythonProgrammingInEmacs).
- [Sublime Text](https://www.sublimetext.com/).
- [VisualStudio Code](https://code.visualstudio.com/) (hay que instalar extensiones para cada lenguaje).
- [PyCharm](https://www.jetbrains.com/pycharm/) (IDE).
- [Geany](https://www.geany.org/).
- [Spyder](https://www.spyder-ide.org/) (IDE).


### Bibliografía 📚

- [Dive into Python 3](http://histo.ucsf.edu/BMS270/diveintopython3-r802.pdf) (PDF)
- [How to Think Like a Computer Scientist: Learning with Python 3](https://www.ict.ru.ac.za/Resources/cspw/thinkcspy3/thinkcspy3.pdf) (PDF)
- [Automate the Boring Stuff with Python](https://automatetheboringstuff.com/)
- [Curso de Python para ciencias e ingenierías](https://github.com/mgaitan/curso-python-cientifico)
- [Pro-Git](https://git-scm.com/book/es/v2)

## Ediciones anteriores ⏰

- [Diseño de Software de Cómputo Científico (La materia anterior)](https://github.com/leliel12/diseno_sci_sfw)


![banner](duck.png)
