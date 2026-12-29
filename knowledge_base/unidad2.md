# Unidad 2: Calidad

Carpeta: [`legacy/unidad2_calidad/`](../legacy/unidad2_calidad/)

## [intro_qa](../legacy/unidad2_calidad/intro_qa.ipynb)
Deuda técnica, code smells, refactoring, calidad de software (Feigenbaum), reglas para programar bien.

## [static_code_analysis](../legacy/unidad2_calidad/static_code_analysis.ipynb)
- **Herramientas**: flake8, black, isort, mypy, pylint, bandit, cloc, radon, wily.
- **Métricas**: LOC; complejidad ciclomática `C = E − N + 2P` (umbral 10–15); complejidad cognitiva; Halstead; índice de mantenibilidad.
- **Acoplamiento**: tipos; inestabilidad `I = Ce / (Ce + Ca)` (eferente y aferente).
- **Cohesión**: tipos; LCOM, MMAC, NHD, SCOM.
- **Tema de TFC**: análisis estático modular multi-lenguaje (plugin para Wily).

## [utesting_ccoverage](../legacy/unidad2_calidad/utesting_ccoverage.ipynb)
- Debugging con ipdb.
- Familia xUnit y pytest: fixtures, markers, parametrización, semillas aleatorias, plugins.
- coverage.py, tipos de cobertura, MC/DC; se sugiere cobertura ≥ 80 %.
- Límites: paradoja del pesticida, efecto Hawthorne.

## [PBT](../legacy/unidad2_calidad/PBT.ipynb)
Tests por ejemplos vs. por propiedades con **Hypothesis**: estrategias (también compuestas), *shrinking*, stateful testing, `target`, inferencia, `assume`, plugin de pytest.

## [mutation](../legacy/unidad2_calidad/mutation.ipynb)
- Mutantes muertos, incompetentes, sobrevivientes y **equivalentes**.
- Puntaje: `MS = D / (T − E)` (detectados / (totales − equivalentes)).
- **cosmic-ray**: `new-config` → `init` → `baseline` → `exec` → `cr-report` / `cr-rate`. También mutmut.
- **Tema de TFC**: métricas avanzadas de mutation testing para Python.

## [06_profiling](../legacy/unidad2_calidad/06_profiling.ipynb)
`time`, `timeit` (variantes de Fibonacci), cProfile (ejemplo iterativo de intervalos de confianza), line_profiler, statprof, memory_profiler, pympler, scalene.
Lema: **nunca confiar en la intuición**; optimizar de forma responsable.
