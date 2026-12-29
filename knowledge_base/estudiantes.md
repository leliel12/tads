# Presentaciones de estudiantes

Carpeta: [`legacy/students/`](../legacy/students/)

| Tema (notebook) | Autoría según el notebook | Unidad en el README |
|---|---|---|
| [Behavioral Testing](../legacy/students/behavioral_testing/btesting.ipynb) | Osiecki Tomás, Ferrante Francisco, Bratti Juan | 2 |
| [DAGs](../legacy/students/dags/dags.ipynb) | Santiago Afonso Osorio, Gonzalo Canavesio, Ignacio Martinez Goloboff | 4 |
| [The Design of Design](../legacy/students/design_of_design/design_of_design.ipynb) | Paula Pacheco, Gaston Strizzolo, Ivan Godoy Beladelli | 1 |
| [Cómputo distribuido](../legacy/students/distributed/distributed.ipynb) | Diego, Franco y Francisco | 4 |
| [Fuzzy Testing](../legacy/students/fuzzy_testing/fuzzy.ipynb) | Vicky, Mateo y Tomy | 2 |
| [Genetic Testing](../legacy/students/genetic_testing/genetic.ipynb) | Ale, Augusto y Juli | 2 |
| [Modin](../legacy/students/modin/modin.ipynb) | Gonzalo Giarda | 4 |
| [Netcode](../legacy/students/rollback/rollback.ipynb) | Manuel Nieto, Ignacio Ramirez, Bruno Volpini | 4 |
| [sh](../legacy/students/sh_design/sh.ipynb) | Agustín Borda, Tomás Eslava, Luigi Finetti | 1 |
| [Smalltalk](../legacy/students/smalltalk/smalltalk.ipynb) | ver notebook | 1 |
| [Code Smells](../legacy/students/smells/smells.ipynb) | Matias Viola Di Venedetto, Juan Cruz Pereyra Carrillo, Federico Di Forte | 3 |
| [Xarray](../legacy/students/xarray/Xarray.ipynb) | no figura | (no está listado) |

## Resúmenes

**Behavioral Testing.** BDD (Daniel North); Gherkin (Feature, Scenario, Given/When/Then, Background, Scenario Outline, tablas); Cucumber, behave, pytest-bdd.

**DAGs.** Orquestación con Bonobo (ETL simple, sin actualizaciones desde 2019), Luigi (Task/Target, scheduler central, sin programación temporal) y Airflow; tabla comparativa.

**The Design of Design** (F. Brooks). Modelo racional y sus críticas; co-evolución, bazar y espiral; colaboración e integridad conceptual; racionalismo vs. empirismo; modelos de usuario ("mejor equivocado que vago"); recurso presupuestado; restricciones; estética; ejemplares; errores de expertos; casos OS/360 y System/360.

**Cómputo distribuido.** Spark (RDD, DataFrame, lazy, DAG de stages, shuffling, MLlib, Structured Streaming), Ray (tasks, actores, DAG, scheduling) y Dask (arrays, delayed, grafos, optimización, schedulers, futures). Observación del trabajo: más núcleos no siempre implica menos tiempo.

**Fuzzy Testing.** Caja negra vs. blanca, guiado por cobertura; poeta/mensajero/oráculo; WFuzz, Hypothesis, HypoFuzz, OSS-Fuzz. Incluye demos con Flask.

**Genetic Testing.** Algoritmos genéticos aplicados a generar tests; fitness por cobertura, detección de fallas o mutación; EvoSuite, DEAP, PyGAD, LEAP. Demo Java/Maven con EvoSuite.

**Modin.** Reemplazo de pandas (`import modin.pandas`) sobre Ray, Dask o unidist; arquitectura por capas, álgebra reducida de operadores (map, reduce, tree-reduce, binary, fold, groupby), particionado, orden lógico vs. físico.

**Netcode.** Latencia; XBAND; delay-based; predicción del lado del cliente en QuakeWorld; rollback y GGPO (predice repitiendo el último input); rollback híbrido con IA.

**sh.** Cómo `sh` convierte `from sh import ls` en un comando: reemplazo del módulo en `sys.modules` (`SelfWrapper`) y un `dict` especial (`Environment`); por qué el REPL falla por cómo `exec` trata subclases de `dict`; excepciones creadas dinámicamente con una metaclase; comandos `contrib` como decoradores. Los notebooks `10_` a `40_` son las partes de `sh.ipynb` (ver `join_notebooks.py`).

**Smalltalk / Pharo.** Historia (Xerox PARC, Dynabook, Alto); "todo es un objeto"; mensajes unarios, binarios y keyword y su precedencia; bloques y colecciones (índices desde 1). Ejemplo: parser combinator de lógica proposicional ([`ParaParser.st`](../legacy/students/smalltalk/ParaParser.st)).

**Code Smells.** Qué son, por qué surgen, refactorización y falta de una taxonomía única. Usa el catálogo de Jerzyk (2022), con ejemplos con y sin smell:

| Categoría | Ejemplo destacado |
|---|---|
| Functional Abusers | Mutable data |
| Lexical Abusers | Inconsistent name |
| Obfuscators | Expresión regular complicada |
| Dispensables | Speculative generality |
| Data Dealers | Message chain |
| Object-Oriented Abusers | Refused bequest |
| Couplers | Feature envy |
| Bloaters | Combinatorial explosion |
| Change Preventers | Shotgun surgery |

Este notebook es muy extenso: se resumió por estructura, no línea por línea.

**Xarray.** `DataArray` y `Dataset`, indexado por etiquetas y fechas, máscaras, broadcasting y alineación, `groupby`/`resample`/`rolling`/`coarsen`, gráficos (matplotlib, cartopy, hvplot) y paralelismo con Dask.
